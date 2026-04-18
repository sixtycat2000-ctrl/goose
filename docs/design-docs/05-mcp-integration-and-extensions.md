# MCP Integration and Extension System

## 1. MCP Protocol Overview

Goose implements the Model Context Protocol (MCP) as its primary mechanism for extending agent capabilities. MCP is a JSON-RPC-based protocol that defines how a client (Goose) communicates with servers (extensions) to discover tools, invoke them, read resources, and manage prompts.

The Goose MCP stack lives across two crates:

- `crates/goose-mcp/` -- built-in MCP server implementations (developer tools, memory, computer controller, etc.) and the standalone `goose mcp` CLI runner.
- `crates/goose/` -- the client infrastructure: `ExtensionManager`, `McpClient`, `ExtensionConfig`, validation, malware checking, and configuration persistence.

Goose uses the `rmcp` Rust crate as its MCP transport and protocol layer. The `rmcp` crate provides typed models for requests, responses, and notifications; transport abstractions for stdio, HTTP, and Unix domain sockets; and a `RunningService` wrapper that handles the MCP initialize/initialized handshake.

### Protocol Version

Goose advertises MCP protocol version `V_2025_03_26` during client initialization. The client capabilities advertised during the handshake include:

- **Roots** -- the client provides the current working directory as a root URI via `list_roots`.
- **Sampling** -- the client can fulfill `create_message` requests by calling its configured LLM provider.
- **Elicitation** -- the client supports `create_elicitation` for structured user input forms.
- **Extensions** -- the client advertises the `io.modelcontextprotocol/ui` extension when running in desktop mode, signaling support for MCP Apps HTML resources.

### Request Lifecycle

Every MCP request passes through the following layers:

1. The agent decides to call a tool based on LLM output.
2. `ExtensionManager::dispatch_tool_call` resolves the prefixed tool name to a specific extension's client.
3. `McpClient::send_request_with_context` injects session ID and working directory into the request metadata (`Extensions._meta`).
4. The request is sent over the transport (stdio pipe, HTTP connection, or Unix domain socket).
5. The server processes the request and returns a result or error.
6. The result is propagated back to the agent.

Cancellation is supported via `CancellationToken`. If the token fires or the request times out, the client sends a `cancelled` notification to the server.

### Timeout Handling

Each extension has a configurable timeout (default 300 seconds). The client wraps every request in a `tokio::select!` that races the response against a timeout and a cancellation signal. On timeout, a cancel message is sent to the server before returning `ServiceError::Timeout`.


## 2. Extension Types

Goose supports eight extension transport types, each represented as a variant of the `ExtensionConfig` enum defined in `crates/goose/src/agents/extension.rs`.

### Stdio

The `Stdio` variant launches a child process and communicates over stdin/stdout pipes. This is the most common transport for third-party extensions installed via package managers.

Configuration fields:
- `name` -- identifier string
- `description` -- human-readable description
- `cmd` -- the executable to launch (e.g., `uvx`, `npx`)
- `args` -- arguments passed to the command
- `envs` -- direct environment variable mappings (type `Envs`)
- `env_keys` -- names of secrets to look up from the Goose keyring/config
- `timeout` -- optional timeout in seconds
- `bundled` -- whether this is a bundled extension
- `available_tools` -- allowlist of tool names (empty = all tools)

The child process's working directory is set to the session's working directory. PATH is resolved via `SearchPaths` which includes npm binary directories. The `AGENT_SESSION_ID` environment variable is injected for session-aware extensions.

### StreamableHttp

The `StreamableHttp` variant connects to an MCP server over HTTP using the MCP Streamable HTTP specification. This supports remote extensions and services.

Configuration fields:
- `name`, `description` -- identification
- `uri` -- the HTTP endpoint URL
- `envs`, `env_keys` -- environment variable resolution (used for URI/header substitution)
- `headers` -- custom HTTP headers (supports `$VAR` and `${VAR}` env substitution)
- `timeout` -- optional timeout
- `socket` -- optional Unix domain socket path for HTTP-over-UDS transport
- `bundled`, `available_tools` -- same as stdio

The URI and header values support environment variable substitution using `$VAR` and `${VAR}` syntax. This allows secrets from the keyring to be injected into URLs and authorization headers without hardcoding them.

OAuth support is built in: if the server returns an HTTP 401 with an `AuthRequired` challenge, the client automatically initiates an OAuth flow via `oauth_flow()` and retries with an authenticated transport.

### Frontend

The `Frontend` variant represents tools provided by the Goose desktop UI. These tools are registered by the frontend application at runtime and dispatched back to the UI for execution.

Configuration fields:
- `name`, `description`
- `tools` -- a `Vec<rmcp::model::Tool>` defining the available tools
- `instructions` -- usage instructions for the LLM
- `bundled`, `available_tools`

Frontend extensions cannot be added via `add_extension` -- they must be registered via `add_client`. Attempting to add a Frontend extension as a server extension returns an error.

### Builtin

The `Builtin` variant represents MCP servers compiled into the Goose binary. These servers run as in-process tokio tasks communicating over `tokio::io::duplex` pipes.

Configuration fields:
- `name`, `description`
- `display_name` -- name shown in the UI
- `timeout` -- optional timeout
- `bundled` -- typically `true`
- `available_tools`

Built-in servers are registered in `crates/goose-mcp/src/lib.rs` via the `BUILTIN_EXTENSIONS` static map, which maps names like `"developer"`, `"memory"`, `"computercontroller"`, `"autovisualiser"`, and `"tutorial"` to spawn functions. These spawn functions create the server and call `server.serve(transport)` in a spawned tokio task.

When running inside a Docker container, built-in extensions are launched as child processes using `docker exec` instead of in-process duplex pipes.

### Platform

The `Platform` variant represents extensions that run directly in the agent process with full access to the agent context, session manager, and extension manager.

Configuration fields:
- `name`, `description`
- `display_name`
- `bundled`
- `available_tools`

Platform extensions are registered in the `PLATFORM_EXTENSIONS` static map in `crates/goose/src/agents/platform_extensions/mod.rs`. Each entry includes a `client_factory` function that creates an `McpClientTrait` implementation directly.

Platform extensions can be marked with special flags:
- `unprefixed_tools` -- tools are exposed without the `extension__tool` prefix
- `hidden` -- extension is not shown in UI or search results
- `default_enabled` -- whether the extension is enabled by default

### SSE (deprecated)

The `Sse` variant exists solely for config file backward compatibility. Any attempt to add an SSE extension returns `ExtensionError::ConfigError("SSE is unsupported, migrate to streamable_http")`. The system emits warnings during config loading for any SSE entries.

### InlinePython

The `InlinePython` variant allows executing inline Python code as an MCP server. The code is written to a temporary file and executed via `uvx --with mcp python <file>`.

Configuration fields:
- `name`, `description`
- `code` -- the Python source code
- `timeout` -- optional timeout
- `dependencies` -- optional list of Python package dependencies (passed via `--with`)
- `available_tools`

The temporary directory is held alive for the lifetime of the extension to prevent the file from being garbage collected.


## 3. ExtensionConfig and Configuration

### ExtensionConfig Enum

`ExtensionConfig` is the central data type for extension configuration, defined in `crates/goose/src/agents/extension.rs`. It uses `#[serde(tag = "type")]` for tagged union serialization, meaning each variant is serialized with a `"type"` discriminator field.

```
ExtensionConfig::Stdio     ->  {"type": "stdio", "name": "...", "cmd": "...", ...}
ExtensionConfig::Builtin   ->  {"type": "builtin", "name": "...", ...}
ExtensionConfig::StreamableHttp -> {"type": "streamable_http", "uri": "...", ...}
ExtensionConfig::Frontend  ->  {"type": "frontend", "tools": [...], ...}
ExtensionConfig::Platform  ->  {"type": "platform", "name": "...", ...}
ExtensionConfig::Sse       ->  {"type": "sse", "name": "...", ...}
ExtensionConfig::InlinePython -> {"type": "inline_python", "code": "...", ...}
```

Key methods on `ExtensionConfig`:

- `name()` -- returns the extension's name string (available on all variants)
- `key()` -- returns a sanitized, lowercased key derived from the name via `name_to_key()`
- `is_tool_available(tool_name)` -- checks if a specific tool should be exposed to the LLM based on the `available_tools` allowlist
- `resolve(config)` -- resolves env_keys to actual values from the keyring, substitutes variables in URIs and headers, returns a fully resolved config

### Envs Type

The `Envs` type wraps a `HashMap<String, String>` of environment variables with built-in safety checks. On construction via `Envs::new()`, it silently drops any keys that match a blocklist of 31 dangerous environment variables including `PATH`, `LD_PRELOAD`, `DYLD_INSERT_LIBRARIES`, `PYTHONPATH`, `NODE_OPTIONS`, and similar vectors for process hijacking.

The `validate()` method provides a strict check that returns an error if any disallowed key is present. The comparison is case-insensitive.

### Environment Variable Resolution

The `resolve()` method on `ExtensionConfig` handles the two-phase environment resolution:

1. **Direct envs** are used as-is.
2. **env_keys** are looked up from the Goose config/keyring. If a key is already present in `envs`, the keychain lookup is skipped. If the keyring returns null or a non-string value, it is skipped with a warning.

After resolution, the `env_keys` field is cleared (set to empty vec) to indicate resolution is complete.

### Variable Substitution

The `substitute_env_vars()` function handles `$VAR` and `${VAR}` substitution in string values. It processes `${VAR}` patterns first (allowing optional whitespace inside braces), then `$VAR` patterns, while preventing recursive expansion -- a substituted value containing `$OTHER_VAR` is not re-expanded. This is achieved by scanning the original input for `$VAR` patterns rather than the post-substitution result.


## 4. ExtensionManager Lifecycle

`ExtensionManager` is the central coordinator for all extensions, defined in `crates/goose/src/agents/extension_manager.rs`.

### Construction

```rust
ExtensionManager::new(provider, session_manager, client_name, capabilities)
```

Parameters:
- `provider` -- a `SharedProvider` (Arc<Mutex<Option<Provider>>>) used for sampling requests
- `session_manager` -- an `Arc<SessionManager>` for session access
- `client_name` -- identifies the client in MCP initialization (e.g., "goose-desktop", "goose-cli")
- `capabilities` -- `ExtensionManagerCapabilities` struct with flags like `mcpui`

Internal state:
- `extensions` -- a `Mutex<HashMap<String, Extension>>` mapping sanitized names to active extensions
- `tools_cache` -- a `Mutex<Option<Arc<Vec<Tool>>>>` for caching the aggregated tool list
- `tools_cache_version` -- an `AtomicU64` for cache invalidation coordination
- `context` -- a `PlatformExtensionContext` providing access to the session manager and extension manager itself

### Adding Extensions

`add_extension()` is the primary method for adding extensions. It:

1. Computes the sanitized name via `config.key()`.
2. Resolves the config by calling `config.resolve(Config::global())` to substitute secrets.
3. Checks if an extension with the same name already exists. If the config and resolved config are identical, returns early (no-op). If the config changed, the existing extension is replaced.
4. Determines the effective working directory from the parameter, the `GOOSE_WORKING_DIR` env var, or the current directory.
5. Creates the appropriate MCP client based on the extension type (see Section 2).
6. Stores the extension in the internal map.
7. Invalidates the tools cache.

The `add_client()` method provides an alternative entry point for externally created clients (used by frontend extensions).

### Removing Extensions

`remove_extension()` removes an extension by name and invalidates the tools cache.

### Tools Cache

The tools cache avoids re-fetching tool lists from all extensions on every request. It uses a version counter to coordinate concurrent access:

- `fetch_all_tools()` checks if the cache is populated; if so, returns the cached `Arc<Vec<Tool>>`.
- `invalidate_tools_cache_and_bump_version()` increments the version counter and clears the cache.
- The cache is invalidated whenever an extension is added, removed, or its client is replaced.

### MOIM (Minute-Order Information Message)

`collect_moim()` gathers real-time context from platform extensions to inject into the conversation. This includes the current timestamp (at minute granularity), working directory, context window usage, and any `MOIM` content contributed by platform extensions (e.g., the "Top of Mind" extension injects custom context).

MOIM collection is skipped for models with context windows smaller than 32,000 tokens.

### Resource Management

The ExtensionManager provides methods for reading and listing resources from extensions:

- `read_resource()` -- reads a resource by URI from a specific extension
- `read_resource_tool()` -- reads a resource, with optional fallback search across all extensions that support resources
- `list_resources()` -- lists resources from a single extension or all resource-capable extensions
- `get_ui_resources()` -- lists resources with `ui://` URIs (for MCP Apps support)

### Prompt Management

- `list_prompts()` -- lists prompts from all extensions
- `list_prompts_from_extension()` -- lists prompts from a specific extension
- `get_prompt()` -- retrieves a specific prompt with arguments from an extension


## 5. MCP Client Implementation

### McpClientTrait

`McpClientTrait` is the async trait that defines the MCP client interface, declared in `crates/goose/src/agents/mcp_client.rs`. Methods:

- `list_tools(session_id, cursor, cancel_token)` -- list available tools (paginated)
- `call_tool(ctx, name, arguments, cancel_token)` -- invoke a tool
- `get_info()` -- get server initialization info
- `list_resources(session_id, cursor, cancel_token)` -- list server resources
- `read_resource(session_id, uri, cancel_token)` -- read a resource
- `list_prompts(session_id, cursor, cancel_token)` -- list prompts
- `get_prompt(session_id, name, arguments, cancel_token)` -- get a specific prompt
- `subscribe()` -- subscribe to server notifications
- `get_moim(session_id)` -- get MOIM context
- `update_working_dir(new_dir)` -- update the working directory

Default implementations for optional capabilities (resources, prompts, MOIM) return errors indicating the capability is not supported.

### McpClient

`McpClient` is the primary implementation of `McpClientTrait`. It wraps a `RunningService<RoleClient, GooseClient>` from the `rmcp` crate.

Construction:
```rust
McpClient::connect(transport, timeout, provider, client_name, capabilities, working_dir)
```

The connect method:
1. Creates a `GooseClient` handler with notification subscribers, provider reference, and working directory.
2. Calls `client.serve(transport)` to start the MCP service.
3. Stores the server info from the handshake.

### GooseClient

`GooseClient` implements the `rmcp` `ClientHandler` trait, handling server-to-client requests:

- **list_roots** -- returns the current working directory as a file:// URI root
- **on_progress** -- forwards progress notifications to all subscribers
- **on_logging_message** -- forwards logging notifications to all subscribers
- **create_message** -- fulfills sampling requests by calling the configured LLM provider. Converts MCP messages to Goose messages, calls `provider.complete()`, and returns the response.
- **create_elicitation** -- handles elicitation requests by forwarding them to the `ActionRequiredManager` which presents a form to the user and waits for a response (with a 300-second timeout).

### Session Context Injection

Every MCP request is enriched with session context via `inject_session_context_into_request()`. This injects two fields into the request's `Extensions._meta`:

- `Goose-Session-Id` -- the current session ID
- `agent-working-dir` -- the current working directory

These are injected case-insensitively and replace any existing values with the same key. The session ID is resolved from the MCP metadata first, falling back to the client's stored session ID.


## 6. Tool Discovery and Registration

### Fetching Tools

`fetch_all_tools()` in the `ExtensionManager` performs parallel tool discovery across all extensions:

1. Collects `(name, config, client)` tuples from all extensions.
2. Creates a future for each extension that calls `client.list_tools()`.
3. Runs all futures concurrently via `future::join_all()`.
4. For each tool returned by each extension:
   - Checks if the tool is in the extension's `available_tools` allowlist (empty allowlist = all tools allowed).
   - Applies prefixing: tools from unprefixed extensions keep their original name; others get `{extension_name}__{tool_name}`.
   - Injects the `goose_extension` metadata key to track tool ownership.
5. Deduplicates tools by name (first occurrence wins, duplicates are logged as warnings).
6. Supports pagination via `next_cursor` for extensions that return many tools.

### Tool Caching

The aggregated tool list is cached in `tools_cache` as an `Arc<Vec<Tool>>`. The cache is validated using a version counter:

```
version_before = tools_cache_version
fetch tools
if version_after == version_before && cache is empty:
    store cache
```

This prevents stale writes when cache invalidation occurs during a fetch.

### Tool Filtering

The `filter_tools()` method supports:
- Filtering by extension name (returns only tools from the named extension)
- Excluding by extension name (returns all tools except those from the named extension)
- The `get_prefixed_tools_excluding()` method is used during code execution mode to exclude code-mode extensions from the tool list.


## 7. Tool Name Prefixing

Goose uses a `__` (double underscore) separator to namespace tools by their owning extension. This prevents name collisions when multiple extensions provide tools with the same name.

### Prefixing Rules

- **Standard extensions**: tool names are prefixed as `{extension_name}__{original_tool_name}`. For example, a tool `search` from extension `googledrive` becomes `googledrive__search`.
- **Unprefixed extensions**: platform extensions marked with `unprefixed_tools: true` keep their original tool names without any prefix. These are "first-class" extensions whose tools are fundamental to Goose's operation.

First-class (unprefixed) extensions include:
- `developer` -- file editing and shell commands
- `analyze` -- code structure analysis
- `summon` -- subagent delegation
- `skills` -- skill discovery

### Tool Resolution

When the LLM outputs a tool call, `resolve_tool()` determines which extension handles it:

1. If the tool name contains `__`, split on the first occurrence. The prefix is treated as the extension name, and the suffix as the actual tool name. Look up the extension by that name.
2. If no `__` is present (unprefixed tool), search all cached tools for a match. If found, extract the owner from the `goose_extension` metadata key.
3. If no match is found, return `RESOURCE_NOT_FOUND`.

The `name_to_key()` function normalizes extension names for lookup: it lowercases the name and replaces non-alphanumeric characters (except `_` and `-`) with underscores, removing whitespace.

### Metadata Tracking

Every tool registered with the ExtensionManager has a `goose_extension` metadata key injected into its `meta` field. This stores the owning extension's name and is used for tool resolution, filtering, and display purposes.


## 8. Extension Validation and Malware Checking

### Bundled Extension Validation

The `validate_bundled_extensions()` function in `crates/goose/src/agents/validate_extensions.rs` validates the bundled extensions JSON file. It:

1. Reads and parses the JSON file as an array of objects.
2. For each entry, attempts to deserialize a `BundledExtensionEntry` to extract `id`, `name`, and `type`.
3. Performs targeted checks for common configuration errors:
   - `streamable_http` extensions must use `uri` (not `url`).
   - `stdio` extensions must have a `cmd` field.
4. Attempts full deserialization into `ExtensionConfig` to catch any remaining schema errors.
5. Collects all errors and either reports success or returns a detailed error listing all problems.

### Malware Checking via OSV

The `extension_malware_check` module in `crates/goose/src/agents/extension_malware_check.rs` queries the Open Source Vulnerabilities (OSV) database to detect known malicious packages before launching stdio extensions.

The `deny_if_malicious_cmd_args()` function:

1. Infers the package ecosystem from the command:
   - Commands ending in `uvx` are treated as PyPI packages.
   - Commands ending in `npx` are treated as npm packages.
   - Other commands are skipped (fail open).
2. Parses the first non-flag argument to extract the package name and optional version:
   - npm: `@scope/pkg@1.2.3` or `pkg@latest`
   - PyPI: `package==1.2.3` or `package`
3. Queries the OSV API at `https://api.osv.dev/v1/query` with the package name, ecosystem, and optional version.
4. Filters results for advisories starting with `MAL-` (the OSV convention for malicious package advisories).
5. Supports pagination via `next_page_token` to check all pages.
6. If any `MAL-*` advisory is found, blocks the extension with a detailed error message.
7. On HTTP errors, JSON parse errors, or API failures, the check **fails open** (allows the extension) to avoid blocking legitimate use.

The OSV checker can be configured via the `OSV_ENDPOINT` environment variable to use a custom API endpoint.


## 9. Extension Persistence Across Sessions

### ExtensionData

The `ExtensionData` type in `crates/goose/src/session/extension_data.rs` provides a versioned key-value store for extension state, persisted as part of the session.

Keys follow the format `{extension_name}.{version}` (e.g., `"todo.v0"`, `"enabled_extensions.v0"`). This versioning scheme allows extensions to evolve their state format without breaking existing session data.

### ExtensionState Trait

The `ExtensionState` trait provides a typed interface for extension state:

```rust
pub trait ExtensionState: Sized + Serialize + for<'de> Deserialize<'de> {
    const EXTENSION_NAME: &'static str;
    const VERSION: &'static str;

    fn from_extension_data(data: &ExtensionData) -> Option<Self>;
    fn to_extension_data(&self, data: &mut ExtensionData) -> Result<()>;
}
```

Extensions implement this trait with their name and version constants, gaining automatic serialization to and from the `ExtensionData` store.

### EnabledExtensionsState

The `EnabledExtensionsState` implementation tracks which extensions are active in a session. It:

- Stores a `Vec<ExtensionConfig>` of active extensions.
- Filters out unavailable platform extensions when loading from session data.
- Provides `extensions_or_default()` which returns session-specific extensions if available, falling back to the global config's enabled extensions.

### Session Resolution

When a new session starts, `resolve_extensions_for_new_session()` determines the extension list from three sources (in priority order):

1. **Recipe extensions** -- if the session was started from a recipe, use the recipe's extension list.
2. **Override extensions** -- if explicitly provided (e.g., from CLI arguments or API calls), use those.
3. **Global config** -- use all extensions marked as enabled in the user's config.

In all cases, unavailable platform extensions are filtered out.

### Session Continuation

When resuming an existing session, `EnabledExtensionsState::for_session()` loads the previously active extensions from the session's extension data. This ensures that a resumed session uses the same extensions that were active when the session was last used, even if the global config has changed.


## 10. Built-in Extensions

Built-in extensions are MCP servers compiled into the `goose-mcp` crate and registered in `crates/goose-mcp/src/lib.rs`.

### Registration

The `BUILTIN_EXTENSIONS` static map registers each built-in server:

```rust
pub static BUILTIN_EXTENSIONS: Lazy<HashMap<&'static str, SpawnServerFn>> = Lazy::new(|| {
    HashMap::from([
        builtin!(autovisualiser, AutoVisualiserRouter),
        builtin!(computercontroller, ComputerControllerServer),
        builtin!(memory, MemoryServer),
        builtin!(tutorial, TutorialServer),
    ])
});
```

The `builtin!` macro generates a spawn function that creates the server instance and calls `server.serve(transport)` in a spawned tokio task.

### Available Built-in Servers

| Server | Description |
|--------|-------------|
| `autovisualiser` | Data visualization and UI generation tools |
| `computercontroller` | Computer control tools (mouse, keyboard, screenshots) with platform-specific implementations for macOS, Linux, and Windows. Includes PDF, DOCX, and XLSX handling. |
| `memory` | Categorized memory storage with tagging. Stores to `.goose/memory/` (local) or `~/.config/goose/memory/` (global). Provides remember, retrieve, and remove operations. |
| `tutorial` | Interactive tutorials and guides |

### Standalone MCP Server Mode

The `mcp_server_runner` module provides a CLI entry point for running built-in servers as standalone stdio MCP servers via `goose mcp <name>`. This is used when running built-in extensions inside Docker containers, where the extension is launched as a child process via `docker exec goose mcp <name>`.

### Memory Server

The memory server implements four tools:
- `remember_memory` -- stores a memory with category, data, tags, and scope
- `retrieve_memories` -- retrieves memories by category (use `"*"` for all)
- `remove_memory_category` -- clears all memories in a category
- `remove_specific_memory` -- removes a specific memory entry

Memory files are stored as plain text files in `{base_dir}/{category}.txt`. Tags are written as `# tag1 tag2` headers. Global memories are loaded into the server instructions on startup.

### Builtin Extension Registry

The `builtin_extension` module in `crates/goose/src/builtin_extension.rs` provides a global registry (`BUILTIN_REGISTRY`) that maps extension names to spawn functions. This registry is populated at startup and queried by the `ExtensionManager` when adding built-in extensions.

The registry uses `RwLock<HashMap>` for thread-safe access, with `register_builtin_extension()` for single registration and `register_builtin_extensions()` for batch registration.


## 11. Platform Extensions

Platform extensions run directly in the agent process with access to the agent context. They are registered in `crates/goose/src/agents/platform_extensions/mod.rs`.

### PlatformExtensionDef

Each platform extension is defined by a `PlatformExtensionDef`:

```rust
pub struct PlatformExtensionDef {
    pub name: &'static str,
    pub display_name: &'static str,
    pub description: &'static str,
    pub default_enabled: bool,
    pub unprefixed_tools: bool,
    pub hidden: bool,
    pub client_factory: fn(PlatformExtensionContext) -> Box<dyn McpClientTrait>,
}
```

The `client_factory` receives a `PlatformExtensionContext` containing:
- `extension_manager` -- a `Weak<ExtensionManager>` reference for accessing other extensions
- `session_manager` -- for session persistence operations
- `session` -- the current session, if available

### Registered Platform Extensions

| Extension | Display Name | Default | Unprefixed | Hidden | Purpose |
|-----------|-------------|---------|------------|--------|---------|
| `analyze` | Analyze | enabled | yes | no | Code structure analysis with tree-sitter |
| `todo` | Todo | enabled | no | no | Task list tracking |
| `apps` | Apps | enabled | no | no | Custom HTML/CSS/JS app creation and management |
| `chatrecall` | Chat Recall | disabled | no | no | Search past conversations |
| `extensionmanager` | Extension Manager | enabled | no | no | Discover, enable, and disable extensions |
| `summon` | Summon | enabled | yes | no | Subagent delegation and knowledge loading |
| `summarize` | Summarize | disabled | no | no | File/directory summarization |
| `code_execution` | Code Mode | disabled | yes | no | Execute extension calls via code (saves tokens) |
| `developer` | Developer | enabled | yes | no | File editing and shell command execution |
| `orchestrator` | Orchestrator | disabled | no | yes | Manage agent sessions |
| `tom` | Top of Mind | enabled | no | no | Inject custom context via env vars |
| `skills` | Skills | enabled | yes | no | Discover and provide skill instructions |

### Platform Notifications

Platform extensions can emit structured notifications via `PlatformExtensionContext::result_with_platform_notification()`. This wraps a `CallToolResult` with a `platform_notification` metadata object containing:
- `extension` -- the emitting extension's name
- `event_type` -- the type of event
- Additional parameters specific to the event

These notifications are consumed by the Goose desktop UI for rendering real-time updates.


## 12. Frontend Extensions

Frontend extensions allow the Goose desktop application to register tools that execute in the browser/UI layer. This is essential for capabilities that require native UI interaction.

### Registration

Frontend extensions are registered by the desktop application at runtime via `add_client()`:

```rust
extension_manager.add_client(
    name,
    config,  // ExtensionConfig::Frontend { name, tools, instructions, ... }
    client,  // McpClientBox implementing McpClientTrait
    info,    // Optional ServerInfo
    temp_dir // Optional TempDir
);
```

The client implementation is provided by the frontend and handles tool execution by dispatching to the UI layer.

### Characteristics

- Frontend extensions cannot be added via the standard `add_extension()` method -- attempting to do so returns an error.
- They are not persisted in the config file; they are ephemeral and exist only for the lifetime of the application session.
- The `tools` field in the config contains the full `rmcp::model::Tool` definitions, including JSON Schema input schemas.
- The `instructions` field provides guidance to the LLM on how and when to use the tools.


## 13. Unix Domain Socket Transport

Goose supports HTTP-over-Unix-domain-socket transport for StreamableHttp extensions. This allows MCP communication with servers that listen on Unix sockets instead of TCP ports.

### Configuration

The `socket` field in `StreamableHttp` config specifies the socket path:

```yaml
type: streamable_http
name: my-extension
uri: http://localhost:8080/mcp
socket: /tmp/my-extension.sock
```

Linux abstract sockets are supported via the `@` prefix (e.g., `@egress.sock`).

### Implementation

On Unix platforms, when a socket path is provided:

1. `create_unix_socket_http_client()` is called instead of the standard HTTP client.
2. An `rmcp::transport::UnixSocketHttpClient` is created with the socket path and URI.
3. The URI is used for the Host header and request path, while the socket provides the actual transport.
4. Custom headers (including User-Agent) are applied to the transport config.
5. The standard `StreamableHttpClientTransport` is used with the Unix socket client as the HTTP backend.

On non-Unix platforms, specifying a socket path returns a configuration error.

### OAuth Limitation

OAuth fallback is not supported for Unix domain socket connections. If a 401 response is received over UDS, a warning is logged but no OAuth flow is initiated.


## 14. Extension Configuration in config.yaml

Extensions are stored in the Goose config file under the `extensions` key. Each extension is a YAML mapping keyed by its sanitized name.

### ExtensionEntry Structure

```yaml
extensions:
  developer:
    enabled: true
    type: builtin
    name: developer
    display_name: Developer
    description: General development tools
    timeout: 300
    bundled: true
    available_tools: []
  googledrive:
    enabled: false
    type: stdio
    name: Google Drive
    cmd: uvx
    args:
      - mcp_gdrive@latest
    env_keys:
      - GOOGLE_DRIVE_TOKEN
    timeout: 300
  asana:
    enabled: false
    type: streamable_http
    name: Asana
    uri: https://mcp.asana.com/mcp
    env_keys:
      - ASANA_TOKEN
    timeout: 300
```

The `ExtensionEntry` struct in `crates/goose/src/config/extensions.rs` wraps an `ExtensionConfig` with an `enabled` flag. The `#[serde(flatten)]` attribute on the `config` field merges the variant fields into the same YAML mapping.

### Config Operations

- `get_all_extensions()` -- returns all configured extensions
- `get_enabled_extensions()` -- returns only enabled extensions
- `set_extension(entry)` -- adds or updates an extension
- `remove_extension(key)` -- removes an extension by key
- `set_extension_enabled(key, enabled)` -- toggles an extension's enabled state
- `is_extension_enabled(key)` -- checks if a specific extension is enabled
- `get_extension_by_name(name)` -- looks up an extension by its name field

All operations use `IndexMap` to preserve insertion order.

### SSE Deprecation Warnings

The `get_warnings()` function scans the config for SSE extensions and returns deprecation warning messages advising migration to `streamable_http`.

### Bundled Extensions File

The `bundled-extensions.json` file in the desktop UI (`ui/desktop/src/components/settings/extensions/bundled-extensions.json`) defines the default set of extensions shown in the settings UI. This file is validated by `validate_bundled_extensions()` to catch configuration errors before shipping.


## 15. Extension Directory Structure

### Source Code Organization

```
crates/goose/
  src/
    agents/
      extension.rs              # ExtensionConfig enum, Envs, ExtensionError, ToolInfo
      extension_manager.rs      # ExtensionManager: lifecycle, tool dispatch, resources
      mcp_client.rs             # McpClient, GooseClient, McpClientTrait
      validate_extensions.rs    # Bundled extension config validation
      extension_malware_check.rs # OSV malicious package checking
      platform_extensions/
        mod.rs                  # PlatformExtensionDef, PLATFORM_EXTENSIONS registry
        developer/              # Developer extension (file editing, shell)
        analyze/                # Code analysis extension
        todo/                   # Todo list extension
        apps/                   # App creation extension
        chatrecall/             # Past conversation search
        ext_manager/            # Extension management tools
        orchestrator/           # Agent session management
        summarize/              # Summarization extension
        summon/                 # Subagent delegation
        skills/                 # Skill discovery
        tom/                    # Top of Mind context injection
        code_execution/         # Code execution mode
    config/
      extensions.rs             # Config persistence, ExtensionEntry, CRUD operations
    session/
      extension_data.rs         # ExtensionData, ExtensionState trait
    builtin_extension.rs        # BUILTIN_REGISTRY for in-process servers

crates/goose-mcp/
  src/
    lib.rs                      # BUILTIN_EXTENSIONS map, macro, module exports
    mcp_server_runner.rs        # CLI entry point for standalone MCP servers
    memory/                     # Memory server implementation
    computercontroller/         # Computer controller with platform-specific backends
    autovisualiser/             # Auto visualizer
    tutorial/                   # Tutorial server
    peekaboo/                   # macOS-specific screenshot tool
    subprocess.rs               # Login shell PATH resolution

ui/desktop/src/components/settings/extensions/
  bundled-extensions.json       # Default extension definitions for desktop UI
```

### Data Directory

Extension data is stored in the Goose data directory:

- `~/.config/goose/` (or platform equivalent via etcetera)
  - `config.yaml` -- extension configuration
  - `secrets.yaml` -- encrypted secrets referenced by `env_keys`
  - `memory/` -- global memory files
- `.goose/` (project-local)
  - `memory/` -- local memory files


## 16. Extension Enabled State Management

### Three-Layer State

Extension enabled state exists at three levels:

1. **Config file** -- the `enabled` field in `ExtensionEntry` within `config.yaml`. This is the persistent, user-facing state.
2. **ExtensionManager** -- the presence of an extension in the `extensions` HashMap. An extension is "active" when it has a loaded client in the manager.
3. **Session data** -- the `EnabledExtensionsState` stored in `ExtensionData`. This records which extensions were active during the session.

### State Transitions

**New session:**
1. `resolve_extensions_for_new_session()` checks recipe, override, then global config.
2. Each enabled extension from the resolved list is added to the `ExtensionManager` via `add_extension()`.
3. The resolved list is saved to `EnabledExtensionsState` in the session data.

**Resumed session:**
1. `EnabledExtensionsState::for_session()` loads the extension list from session data.
2. Each extension is added to the `ExtensionManager`.
3. If a previously enabled extension is no longer available (removed from config or platform), it is filtered out.

**During session (extension toggle):**
1. User enables/disables an extension via UI or tool call.
2. `set_extension_enabled()` updates the config file.
3. The Extension Manager tool calls `add_extension()` or `remove_extension()` to update the runtime state.
4. The tools cache is invalidated.

### Platform Extension Availability

Platform extensions are checked for availability during config loading via `is_extension_available()`. This ensures that platform extensions not registered in the current build (e.g., `code_execution` without the `code-mode` feature) are silently filtered out of the extension list.

### Hidden Extensions

Extensions marked with `hidden: true` in their `PlatformExtensionDef` are:
- Excluded from `search_available_extensions()` results
- Not shown in the UI extension list
- Still functional and can be enabled via config file or API


## 17. Design Analysis

### Strengths

**Transport abstraction.** The `ExtensionConfig` tagged enum cleanly separates configuration from transport mechanics. Adding a new transport type requires only a new enum variant and a match arm in `add_extension()`.

**Security layers.** The system has multiple security mechanisms:
- `Envs` blocks dangerous environment variables at construction time.
- `deny_if_malicious_cmd_args()` checks OSV for known malicious packages before launching stdio processes.
- Secret resolution keeps credentials in the keyring, substituting them at runtime.

**Cache design.** The tools cache with version-based invalidation avoids thundering-herd problems when multiple concurrent tool list requests occur while the cache is being populated.

**Graceful degradation.** The malware checker and OSV integration fail open on network errors, ensuring extensions remain usable during API outages. SSE entries in config files produce warnings instead of errors.

**Session continuity.** The `ExtensionData` / `ExtensionState` system preserves extension state across session pauses and resumes, with versioned keys allowing format evolution.

### Tensions and Constraints

**Dual registry.** Built-in servers are registered in two places: `BUILTIN_EXTENSIONS` (in `goose-mcp`) and `BUILTIN_REGISTRY` (in `goose`). Platform extensions are registered in `PLATFORM_EXTENSIONS`. This split exists because built-in MCP servers use in-process pipes while platform extensions bypass MCP entirely and implement `McpClientTrait` directly. The `ExtensionManager::add_extension()` method must check both registries, first `PLATFORM_EXTENSIONS` (which takes priority) and then `BUILTIN_REGISTRY`.

**Config-as-YAML with tagged enums.** The `#[serde(tag = "type")]` approach requires all extension types to share the same YAML structure but with different fields. The `url` vs `uri` validation in `validate_extensions.rs` exists because this mistake is easy to make and serde's error messages are not always helpful for tagged enum deserialization failures.

**Environment variable substitution scope.** The `substitute_env_vars()` function is used for URIs, headers, and socket paths but not for command arguments in stdio extensions. This is intentional -- arbitrary substitution in command arguments could lead to injection vulnerabilities beyond what the OSV check covers.

**Cache invalidation timing.** The tools cache is invalidated after adding/removing extensions, but the actual cache population happens lazily on the next `get_prefixed_tools()` call. This means there is a window where the cache is empty and must be repopulated, which involves concurrent network calls to all extensions. If an extension is slow to respond, tool list retrieval is delayed.

**Hidden extensions.** The `hidden` flag on platform extensions controls UI visibility but does not prevent programmatic access. This is a design choice: hidden extensions like `orchestrator` are meant to be system-level capabilities that are always available when their conditions are met, but not exposed for casual toggling.

### Data Flow Summary

```
config.yaml
    |
    v
get_enabled_extensions() --> resolve_extensions_for_new_session()
    |                              |
    v                              v
ExtensionConfig::resolve()    add_extension() for each
    |                              |
    v                              v
Secret substitution         Client creation per type:
    |                        - Stdio -> child_process_client()
    |                        - StreamableHttp -> create_streamable_http_client()
    |                        - Builtin -> in-process duplex pipe
    |                        - Platform -> client_factory()
    v                              |
ExtensionManager.extensions HashMap
    |
    v
fetch_all_tools() --> tools_cache --> get_prefixed_tools()
    |                                        |
    v                                        v
Tool prefixing & metadata              dispatch_tool_call()
    |                                        |
    v                                        v
LLM receives tool definitions          resolve_tool() -> client.call_tool()
    |                                        |
    v                                        v
LLM outputs tool call               Tool execution & response
```
