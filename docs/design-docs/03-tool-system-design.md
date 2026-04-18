# Tool System Design

## 1. Tool Architecture Overview

The Goose tool system is a multi-layered execution and authorization framework that bridges the LLM's decision-making with concrete actions. Every tool call passes through a pipeline that resolves tool names, inspects calls for security and policy compliance, applies permission decisions, dispatches to the correct execution backend, processes results, and feeds responses back to the conversation.

The architecture has four primary layers:

1. **Tool Resolution Layer** -- maps tool names to their owning extension and dispatches calls to the appropriate MCP client.
2. **Inspection Layer** -- a pipeline of inspectors (security, egress, adversary, permission, repetition) that examine tool calls before execution and produce allow/deny/require-approval decisions.
3. **Execution Layer** -- the ExtensionManager and individual extension clients that run tool calls through MCP, subprocess, HTTP, or in-process platform extensions.
4. **Response Processing Layer** -- handles large responses, tool-pair summarization, and notification streaming.

The core data structures are:

- `ToolCallContext` -- carries session ID, working directory, and request ID through the dispatch chain.
- `ToolCallResult` -- pairs a future producing the tool result with an optional notification stream.
- `InspectionResult` -- the output of each inspector, containing an action (Allow/Deny/RequireApproval), a reason, confidence score, inspector name, and optional finding ID.
- `PermissionCheckResult` -- the final triage of tool requests into approved, needs_approval, and denied buckets.

All tool execution is asynchronous. The agent uses Tokio channels (`mpsc`, `oneshot`) for inter-component communication, and `CancellationToken` for cooperative cancellation.

## 2. Built-in Platform Extensions

Platform extensions run in-process with direct access to the agent's state. They implement the `McpClientTrait` interface but skip network serialization entirely. The `PLATFORM_EXTENSIONS` static map registers all platform extensions with their metadata.

Each platform extension defines:
- `name` -- unique identifier string
- `display_name` -- human-readable name shown in UI
- `description` -- short purpose description
- `default_enabled` -- whether the extension activates on fresh sessions
- `unprefixed_tools` -- if true, tools are exposed without the `extension__` prefix, making them first-class
- `hidden` -- if true, the extension is excluded from search and UI listings
- `client_factory` -- a function that constructs the `McpClientTrait` implementation given a `PlatformExtensionContext`

### 2.1 Developer Tools

The `developer` extension provides file system and shell operations. It exposes three sub-tools:

- **shell** -- executes shell commands via the system shell with configurable timeout and working directory.
- **write** -- creates or overwrites files with given content.
- **edit** -- performs search-and-replace edits on existing files.
- **tree** -- generates directory tree views for understanding project structure.

The developer extension has `unprefixed_tools: true`, so its tools appear as `shell`, `write`, `edit`, `tree` rather than `developer__shell`, etc. This makes the most frequently used tools immediately recognizable to the LLM.

The developer extension includes detailed instructions about efficient tool usage: reading context first, minimizing iterations, using `rg` for search on Unix and `findstr`/`Select-String` on Windows, and always reading before editing.

### 2.2 Analyze

The `analyze` extension provides code structure analysis using tree-sitter AST parsing. It auto-selects between three modes based on input:

- Directory path produces a structure overview with file tree and function/class counts.
- File path produces semantic details including functions, classes, imports, and call counts.
- Any path with a `focus` parameter produces a symbol call graph tracing incoming and outgoing chains.

Parameters include `max_depth` (directory recursion depth, default 3), `follow_depth` (call graph traversal depth, default 2), and `force` (suppress size warnings for large outputs). The extension uses `rayon` for parallel parsing of directory entries and respects `.gitignore` via the `ignore` crate.

Analyze has `unprefixed_tools: true`, exposing its `analyze` tool without prefix.

### 2.3 Orchestrator

The `orchestrator` extension manages agent sessions: listing, viewing, starting, sending messages to, interrupting, and stopping sub-agents. It is hidden by default (`hidden: true`, `default_enabled: false`) and intended for multi-agent coordination scenarios.

The orchestrator uses `CancelTokenGuard` to ensure cleanup of cancellation tokens when operations complete or are dropped. It provides session filtering by type (user, sub_agent, scheduled, hidden, terminal, gateway) and supports viewing sessions in "first_last" mode (first and last message) or "summarize" mode (LLM-generated summary).

### 2.4 Summarize

The `summarize` extension loads files and directories and produces LLM summaries in a single call. It is disabled by default. Parameters include `paths` (files or directories to include), `question` (what to focus on), and `extensions` (optional file extension filter).

The extension respects `.gitignore` at the top level, enforces a per-file size limit of 100 KB and a total size limit of 1 MB, and accesses the provider through the ExtensionManager's shared provider reference.

### 2.5 Todo

The `todo` extension provides a persistent checklist within the session. The agent writes todo content via a `write_todo` tool and the content is stored in session extension data. The extension automatically injects the current todo content into the agent's context each turn.

The todo content has a configurable maximum character count (default 50,000) via the `GOOSE_TODO_MAX_CHARS` environment variable. The extension provides instructions on using a checklist workflow: start with an initial checklist, update during work, and verify completion at the end.

### 2.6 Summon

The `summon` extension loads knowledge and delegates tasks to sub-agents. It discovers sources from filesystem recipes, agents, and built-in skills using frontmatter parsing. Sources have types: Subrecipe, Recipe, Skill, Agent, and BuiltinSkill.

Summon supports both synchronous and asynchronous delegation. Synchronous delegation runs a sub-agent and returns the result. Asynchronous delegation spawns a background task tracked by `BackgroundTask` structs that include a cancellation token, turn counter, and notification buffer.

Parameters include `instructions`, `source` (optional recipe/agent name), `parameters` (key-value pairs for template variables), `extensions` (override enabled extensions), `provider` and `model` (override model selection), `temperature`, `max_turns`, and `async` flag.

### 2.7 Skills

The `skills` extension discovers skill instructions from the filesystem and built-in skills. It walks directories recursively, parsing YAML frontmatter from skill files to extract name and description. The extension skips `.git`, `.hg`, and `.svn` directories and tracks visited directories to avoid symlink cycles.

Skills produce `Source` objects with `SourceKind::Skill` or `SourceKind::BuiltinSkill`. The extension exposes its `list_skills` tool without prefix.

### 2.8 Chat Recall

The `chatrecall` extension provides search across past conversations and loading of session summaries for contextual memory. It operates in two modes:

- **Search mode**: Uses keyword queries with optional date range filtering and configurable result limits.
- **Load mode**: Loads a specific session by ID, returning the first and last three messages.

The extension is disabled by default and uses the SessionManager for data access.

### 2.9 Extension Manager

The `ext_manager` extension provides tools for discovering, enabling, and disabling extensions at runtime. It exposes four tools:

- `manage_extensions` -- enable or disable an extension by name
- `search_available_extensions` -- lists extensions available to enable and disable
- `read_resource` -- reads a resource from a specific extension
- `list_resources` -- lists resources from one or all extensions

The `manage_extensions` tool is always routed to require approval regardless of mode, since enabling or disabling extensions changes the agent's capabilities.

### 2.10 Apps

The `apps` extension creates and manages custom HTML/CSS/JavaScript applications through chat. Apps run in sandboxed windows and are stored as Goose App resources. The extension provides tools for creating apps from a PRD description, iterating on existing apps with feedback, deleting apps, and listing all apps.

Apps also implement MCP resource support, exposing `ui://` resources for the frontend to render in dedicated windows.

### 2.11 Code Execution

The `code_execution` extension (gated behind the `code-mode` feature flag) allows the LLM to invoke other extensions through code execution rather than direct tool calls. This saves tokens by batching multiple operations into a single code block.

The extension uses `pctx-code-mode` for its execution engine and supports a tool graph structure where each node represents a tool call with dependencies expressed as indices. This enables parallel execution of independent operations within a single code execution call.

Code execution is disabled by default and has `unprefixed_tools: true`.

### 2.12 Tom (Top Of Mind)

The `tom` extension injects custom context into every turn via environment variables. It reads from `GOOSE_MOIM_MESSAGE_TEXT` (direct text content) and `GOOSE_MOIM_MESSAGE_FILE` (file path, with tilde expansion). Content is bounded to 65,536 bytes.

Tom has no tools -- it operates entirely through the `get_moim` method, which is called each turn to inject context. It is enabled by default and provides a mechanism for external systems to influence the agent's behavior without modifying prompts directly.

## 3. The ExtensionManager

The `ExtensionManager` is the central registry and dispatcher for all extensions. It maintains a `HashMap<String, Extension>` mapping normalized extension names to their active instances, and coordinates tool discovery, resolution, and dispatch.

### 3.1 Extension Lifecycle

Extensions enter the system through `add_extension`, which accepts an `ExtensionConfig` and optional working directory. The method:

1. Resolves the config by merging environment variables from direct envs and keychain-stored `env_keys`.
2. Checks if an extension with the same normalized name already exists. If both the unresolved and resolved configs match the existing one, the call is a no-op.
3. Creates the appropriate MCP client based on the config type.
4. Stores the extension and invalidates the tools cache.

Extension removal via `remove_extension` deletes the entry and invalidates the cache. The cache invalidation uses an atomic version counter (`tools_cache_version`) to handle concurrent access safely.

### 3.2 Extension Config Types

The `ExtensionConfig` enum defines seven transport types:

- **Stdio** -- launches a subprocess with command, arguments, and environment variables. Supports Docker container execution.
- **StreamableHttp** -- connects to an HTTP endpoint using the MCP Streamable HTTP specification. Supports custom headers, environment variable substitution, and optional Unix domain socket transport.
- **Builtin** -- launches an in-process or Docker-containerized built-in MCP server. Uses in-memory duplex streams for in-process execution.
- **Platform** -- creates in-process platform extensions via the `client_factory` from `PLATFORM_EXTENSIONS`.
- **Frontend** -- tools provided by the frontend that are called through the frontend channel.
- **InlinePython** -- writes Python code to a temporary file and executes it via `uvx` with `mcp` dependency.
- **Sse** -- deprecated, retained only for config file compatibility.

Each config type can specify `available_tools` to restrict which tools from that extension are exposed to the LLM. An empty list means all tools are available.

### 3.3 Tool Discovery and Caching

The ExtensionManager fetches tools from all extensions in parallel using `FuturesUnordered`. For each extension, it calls `list_tools` with pagination support (cursor-based). Tools from non-platform extensions are prefixed with `extension_name__tool_name`. Platform extensions with `unprefixed_tools: true` expose tools without prefix.

Each tool receives a `goose_extension` metadata entry tracking its owning extension. The manager deduplicates tools by name, logging warnings for collisions.

The tools cache uses a version-based invalidation strategy. When any extension is added or removed, the version increments and the cache is cleared. Cache reads check the version to avoid stale data from concurrent modifications.

### 3.4 Tool Name Resolution

The `resolve_tool` method maps a tool name to its owning extension. It first tries splitting on `__` to extract a prefix. If the prefix matches an active extension, it uses that extension directly. Otherwise, it falls back to searching the tools cache for an unprefixed match, extracting the owner from metadata.

This two-stage resolution ensures that both prefixed (`developer__shell`) and unprefixed (`shell`) forms work correctly, while preferring the faster prefix-based lookup.

### 3.5 Environment Variable Handling

The `merge_environments` function combines direct environment variables with secrets fetched from the config store by key name. The `substitute_env_vars` function handles both `${VAR}` and `$VAR` syntax in URIs and headers. It intentionally avoids recursive expansion -- a substituted value containing `$OTHER_VAR` is not re-expanded, preventing injection through variable values.

The `Envs` struct validates environment variable names against a blocklist of 31 sensitive keys (PATH, LD_PRELOAD, DYLD_INSERT_LIBRARIES, PYTHONPATH, NODE_OPTIONS, etc.) that could be used for process hijacking.

## 4. Tool Dispatch Flow

The tool dispatch flow begins when the LLM produces a response containing tool calls and ends when the tool results are added to the conversation. The flow proceeds through these stages:

### Stage 1: Response Categorization

The agent's `categorize_tools` method splits the LLM's tool requests into frontend requests (handled by the frontend) and remaining requests (handled by the backend). This separation allows the desktop app to handle UI-specific tools (like window management) through a separate channel.

### Stage 2: Mode Check

In `Chat` mode, all remaining tool requests are immediately rejected with a `CHAT_MODE_TOOL_SKIPPED_RESPONSE` that explains what the tool would do, structured as a plan for the user. The agent is instructed to present this as an action plan, not an apology.

### Stage 3: Inspection Pipeline

For non-Chat modes, the agent runs the `ToolInspectionManager.inspect_tools` method, which executes all registered inspectors sequentially. Each inspector receives the tool requests, conversation messages, and current goose mode, and returns a list of `InspectionResult`s.

### Stage 4: Permission Check

The `process_inspection_results_with_permission_inspector` method takes the inspection results and produces a `PermissionCheckResult` with three buckets:
- **approved** -- pre-approved tools that execute immediately
- **needs_approval** -- tools requiring user confirmation
- **denied** -- tools blocked by policy

### Stage 5: Execution

Pre-approved tools execute immediately via `handle_approved_and_denied_tools`, which dispatches each tool call through the ExtensionManager. Denied tools receive the `DECLINED_RESPONSE` error message.

Tools requiring approval enter `handle_approval_tool_requests`, which:
1. Emits an `ActionRequired` message to the frontend
2. Registers a oneshot channel with the `ToolConfirmationRouter`
3. Awaits the user's confirmation
4. On approval, dispatches the tool call
5. On denial, records the `DECLINED_RESPONSE`
6. If the user chose `AlwaysAllow` or `AlwaysDeny`, updates the permission store

### Stage 6: Response Processing

Each tool call result passes through `large_response_handler::process_tool_response`, which checks if text content exceeds 200,000 characters. If so, the content is written to a temporary file and replaced with a reference message. This prevents the conversation context from being overwhelmed by large tool outputs.

### Stage 7: Tool Pair Summarization

After each provider turn, the agent spawns a background task via `maybe_summarize_tool_pairs` that summarizes completed tool call/response pairs. This compaction runs in batches of 10 and is controlled by the `GOOSE_TOOL_PAIR_SUMMARIZATION` config flag (default: enabled).

## 5. Tool Call Context and Execution

The `ToolCallContext` struct carries execution context through the dispatch chain:

```rust
pub struct ToolCallContext {
    pub session_id: String,
    pub working_dir: Option<PathBuf>,
    pub tool_call_request_id: Option<String>,
}
```

The context is created at the agent level and passed to the ExtensionManager's `dispatch_tool_call`. The manager resolves the tool name, checks tool availability against the extension's `available_tools` filter, then delegates to the owning extension's MCP client.

The `ToolCallResult` struct separates the result future from the notification stream:

```rust
pub struct ToolCallResult {
    pub result: Box<dyn Future<Output = ToolResult<CallToolResult>> + Send + Unpin>,
    pub notification_stream: Option<Box<dyn Stream<Item = ServerNotification> + Send + Unpin>>,
}
```

This separation allows the agent to process notifications (progress updates, logs) while the tool is still executing. The `tool_stream` function merges these two sources using `tokio::select!`, yielding `ToolStreamItem::Message` for notifications and `ToolStreamItem::Result` for the final result.

The agent-level `dispatch_tool_call` method adds frontend tool detection. If a tool name matches a registered frontend tool, it returns an error directing the caller to use the frontend tool channel instead. Otherwise, it delegates to the ExtensionManager.

## 6. The Inspection Pipeline

The `ToolInspectionManager` coordinates a sequence of `ToolInspector` implementations. Each inspector implements:

```rust
#[async_trait]
pub trait ToolInspector: Send + Sync {
    fn name(&self) -> &'static str;
    async fn inspect(
        &self,
        session_id: &str,
        tool_requests: &[ToolRequest],
        messages: &[Message],
        goose_mode: GooseMode,
    ) -> Result<Vec<InspectionResult>>;
    fn is_enabled(&self) -> bool { true }
    fn as_any(&self) -> &dyn std::any::Any;
}
```

Inspectors run in registration order. The default order is:

1. **SecurityInspector** -- pattern-based detection of malicious commands
2. **EgressInspector** -- detection of data exfiltration destinations
3. **AdversaryInspector** -- LLM-based review against user-defined rules
4. **PermissionInspector** -- permission level and mode-based decisions
5. **RepetitionInspector** -- detection of repeated identical tool calls

Each inspector can produce Allow, Deny, or RequireApproval actions. The `apply_inspection_results_to_permissions` function merges results using a most-restrictive-wins strategy: Deny overrides everything, RequireApproval overrides Allow, and Allow does not override existing restrictions.

Inspector failures are logged but do not halt the pipeline -- remaining inspectors continue executing.

### 6.1 Security Inspector

The `SecurityInspector` uses a `SecurityManager` that applies pattern-matching rules to detect malicious tool calls. When a match is found with `should_ask_user` set, it produces a `RequireApproval` action with a security alert message including a finding ID. The finding ID is tracked for analytics about user decisions on security findings.

### 6.2 Egress Inspector

The `EgressInspector` extracts network destinations from tool call arguments using regex patterns for HTTP/HTTPS URLs, Git SSH remotes, and other network targets. It examines shell commands, file operations, and other tools for data exfiltration patterns. Detected destinations are checked against egress policies.

### 6.3 Adversary Inspector

The `AdversaryInspector` provides LLM-based review of tool calls against user-defined rules. It is activated by placing an `adversary.md` file in the Goose config directory (`~/.config/goose/adversary.md`). The file contains optional frontmatter specifying which tools to review (defaulting to `shell`) followed by custom rules.

The default rules block commands that exfiltrate data, are destructive beyond the project scope, install malware, attempt privilege escalation, or download and execute untrusted scripts. The rules explicitly allow normal development operations and err on the side of allowing.

The inspector loads its configuration lazily via `OnceLock` and fails open -- if the LLM review fails, the tool call is allowed.

### 6.4 Repetition Inspector

The `RepetitionInspector` tracks tool call patterns and detects when the same tool is called with identical parameters too many times. It maintains:
- `last_call` -- the most recent tool call for consecutive repetition detection
- `repeat_count` -- how many times the current call has been repeated
- `call_counts` -- total call counts per tool name

When a call exceeds `max_repetitions`, it produces a Deny action with the finding ID `REP-001`. The maximum repetitions is configurable; when set to `None`, all calls are allowed.

The inspector's `inspect` method creates temporary clones of its state for checking, avoiding mutation during the inspection phase. State updates happen separately through the `check_tool_call` method.

## 7. Permission Model

The permission model operates at multiple levels: goose mode, user-defined permissions, tool annotations, LLM-based detection, and inspector overrides.

### 7.1 Goose Modes

The `GooseMode` enum defines four operating modes:

- **Chat** -- all tool calls are skipped and presented as plans to the user
- **Auto** -- all tools execute without approval
- **Approve** -- all tools require approval unless explicitly allowed by user configuration
- **SmartApprove** -- read-only tools auto-approve based on annotations and LLM detection; other tools require approval

### 7.2 Permission Decision Chain

The `PermissionInspector` evaluates each tool request through this priority chain:

1. **User-defined permission** -- if the user has set a permission for this tool (`AlwaysAllow`, `NeverAllow`, `AskBefore`), it takes precedence
2. **Read-only annotation** -- tools annotated with `read_only_hint: true` auto-approve in SmartApprove mode
3. **Cached LLM decision** -- if SmartApprove has previously classified this tool via LLM detection, the cached decision is used
4. **Extension management** -- the `manage_extensions` tool always requires approval for security
5. **LLM detection** -- in SmartApprove mode, tools without cached decisions are sent to the LLM for read-only classification
6. **Default** -- tools without any matching rule require approval

### 7.3 LLM-Based Read-Only Detection

The `detect_read_only_tools` function uses the configured provider to analyze tool requests and classify them as read-only or not. It sends the tool names and arguments to the LLM with a structured prompt that defines read-only operations (reading files, SELECT queries, directory listing) versus write operations (INSERT/UPDATE/DELETE, file writing, sending messages).

The LLM returns its classification through a special `platform__tool_by_tool_permission` tool call with a `read_only_tools` array. Results are cached in the `PermissionManager` for future use.

### 7.4 Permission Persistence

The `ToolPermissionStore` persists permission decisions to disk at `~/.config/goose/permissions/tool_permissions.json`. Each record includes:

- `tool_name` -- the tool that was approved or denied
- `allowed` -- whether the call was approved
- `context_hash` -- a BLAKE3 hash of the tool's arguments for context-sensitive decisions
- `readable_context` -- human-readable version of the tool call
- `timestamp` -- when the decision was made
- `expiry` -- optional expiration time

The store uses atomic file writes (write to `.tmp`, then rename) to prevent corruption. Expired entries are cleaned up on load.

### 7.5 Permission Levels and Confirmation

The `Permission` enum defines five user choices:

- `AlwaysAllow` -- approve this tool permanently
- `AllowOnce` -- approve this single call
- `Cancel` -- cancel the operation
- `DenyOnce` -- deny this single call
- `AlwaysDeny` -- permanently deny this tool

When a user selects `AlwaysAllow`, the `PermissionInspector` updates the `PermissionManager` with `PermissionLevel::AlwaysAllow` for that tool name. `AlwaysDeny` maps to `PermissionLevel::NeverAllow`. These persistent decisions take effect on future calls within the same session.

## 8. Tool Confirmation Router

The `ToolConfirmationRouter` mediates between the agent's async tool execution loop and the frontend's user confirmation interface. It uses a `HashMap<String, oneshot::Sender<PermissionConfirmation>>` to track pending confirmations by request ID.

### 8.1 Registration

When a tool requires approval, the agent calls `register(request_id)`, which creates a oneshot channel and stores the sender. The receiver is awaited in the agent's execution loop.

The `register` method also prunes stale entries -- senders whose receivers have been dropped (task cancellation) are removed during each registration call.

### 8.2 Delivery

The frontend calls `deliver(request_id, confirmation)` when the user responds. This removes the sender from the pending map and sends the confirmation through the oneshot channel. If the receiver has been dropped (the awaiting task was cancelled), the delivery returns `false` and logs a warning.

### 8.3 Out-of-Order Delivery

The router supports out-of-order confirmation delivery. Multiple requests can be pending simultaneously, and confirmations can arrive in any order. Each request is identified by its unique ID, so confirmations are routed to the correct awaiting task regardless of arrival sequence.

### 8.4 Concurrency Safety

All state access is protected by a `tokio::sync::Mutex`. The async mutex allows the `register` and `deliver` operations to be called from different async tasks without blocking the Tokio runtime. The pending map is held only for the duration of the insert or remove operation.

## 9. MCP Tool Integration

Goose implements the Model Context Protocol (MCP) for tool integration. Extensions communicate through MCP clients that abstract over different transport mechanisms.

### 9.1 Transport Types

The ExtensionManager supports four transport mechanisms for MCP communication:

**Stdio Transport**: Launches a subprocess and communicates over stdin/stdout using the MCP protocol. The subprocess is configured with environment variables, working directory, and optional Docker container execution. The `child_process_client` function attaches stderr capture for error diagnostics and applies a configurable timeout.

**Streamable HTTP Transport**: Connects to HTTP endpoints using the MCP Streamable HTTP specification. Supports custom headers, environment variable substitution in URIs and headers, and optional Unix domain socket transport for local communication. The transport includes OAuth fallback -- when a server returns a 401 challenge, the client attempts OAuth authentication before failing.

**In-Memory Transport**: Platform extensions and built-in servers communicate through in-memory duplex streams created by `tokio::io::duplex(65536)`. This eliminates network overhead and serialization costs for extensions that run in the same process.

**Docker Container Transport**: Both stdio and built-in extensions support execution inside Docker containers. The ExtensionManager wraps commands with `docker exec -i` and passes environment variables via `-e` flags.

### 9.2 Client Capabilities

The `GooseMcpClientCapabilities` struct communicates client capabilities during MCP initialization. Currently the only capability is `mcpui`, which indicates support for MCP UI resources (enabled for the desktop app, disabled for CLI).

### 9.3 Malware Check

Before launching stdio extensions, the ExtensionManager runs `extension_malware_check::deny_if_malicious_cmd_args` to detect known malicious packages. This check examines the command and arguments for patterns associated with supply chain attacks.

### 9.4 OAuth Flow

For Streamable HTTP extensions, the `should_attempt_oauth_fallback` function detects authentication challenges (typed `AuthRequired` errors or bare HTTP 401 responses) and attempts OAuth authentication via the `oauth_flow` module. On Unix, the function also checks for auth challenges over Unix domain socket connections, though OAuth is not supported for UDS.

## 10. Frontend Tools

Frontend tools are provided by the desktop application and executed on the frontend side, outside the agent's process. The `ExtensionConfig::Frontend` variant stores the tools and optional instructions.

### 10.1 Registration and Detection

Frontend tools are registered through the `frontend_tools` HashMap on the Agent. The `is_frontend_tool` method checks whether a tool name belongs to a registered frontend extension.

### 10.2 Execution Flow

When a tool request targets a frontend tool:

1. The agent categorizes it as a frontend request during `categorize_tools`
2. It emits a `FrontendToolRequest` message to the frontend
3. The frontend executes the tool and sends the result back through the `tool_result_rx` channel
4. The agent receives the result and adds it to the conversation

This flow uses a dedicated `mpsc` channel (`tool_result_tx`/`tool_result_rx`) with a buffer size of 32. The channel carries `(String, ToolResult<CallToolResult>)` tuples mapping request IDs to their results.

### 10.3 Extension Config Handling

The `add_extension` method rejects `ExtensionConfig::Frontend` with a `ConfigError`, since frontend extensions must be added through the `add_client` method that accepts a pre-constructed client. This prevents accidental creation of frontend extensions through the normal extension loading path.

## 11. Tool Annotations and Smart Approve

MCP tools can include `ToolAnnotations` that describe their behavior characteristics:

```rust
pub struct ToolAnnotations {
    pub title: Option<String>,
    pub read_only_hint: Option<bool>,
    pub destructive_hint: Option<bool>,
    pub idempotent_hint: Option<bool>,
    pub open_world_hint: Option<bool>,
}
```

### 11.1 Read-Only Detection

The `PermissionInspector.apply_tool_annotations` method scans all tools and collects those with `read_only_hint: true` into a `HashSet`. In SmartApprove mode, these tools auto-approve without user interaction.

The permission inspector distinguishes between two sources of read-only classification:
- **Annotation-based**: tools that self-report as read-only via MCP annotations (stored in `readonly_tools`)
- **LLM-detected**: tools classified as read-only by the LLM judge (cached in `PermissionManager`)

Annotation-based classification is deterministic and immediate. LLM detection is cached after the first classification and reused for subsequent calls.

### 11.2 Smart Approve Flow

In SmartApprove mode, the permission decision follows this optimized path:

1. Check user-defined permissions (highest priority)
2. Check annotation-based read-only status
3. Check cached LLM decision
4. Defer to LLM detection if no cached decision exists
5. Default to requiring approval

The LLM detection runs asynchronously and does not block the current tool call. Instead, it produces a `RequireApproval` result for the current call while caching the classification for future use.

## 12. Large Response Handling

The `large_response_handler` module prevents tool responses from overwhelming the conversation context. It processes tool results through `process_tool_response`, which:

1. Checks each content item for text content
2. Counts characters in text items
3. If a text item exceeds 200,000 characters (`LARGE_TEXT_THRESHOLD`), writes it to a temporary file in `{$TEMP}/goose_mcp_responses/`
4. Replaces the content with a message indicating the file location and character count
5. Non-text content (images, etc.) passes through unchanged
6. Error responses pass through unchanged

The file naming uses timestamps with microsecond precision (`mcp_response_YYYYMMDD_HHMMSSffffff.txt`) to avoid collisions. The module also includes fallback behavior -- if file writing fails, the original content is included with a warning prefix.

This mechanism is critical for tools like `shell` that might produce voluminous output. By redirecting large responses to files, the agent can reference them using other tools (like `analyze`) without consuming the entire context window.

## 13. Tool Pair Summarization

Tool pair summarization is a context management optimization that compresses completed tool call/response pairs into summaries. This reduces token consumption in long-running sessions.

### 13.1 Triggering

The `maybe_summarize_tool_pairs` function is called after each provider turn. It checks whether summarization is enabled (via `GOOSE_TOOL_PAIR_SUMMARIZATION`, default true) and skips providers that manage their own context.

### 13.2 Selection

The function identifies tool call/response pairs that occurred before a cutoff point (established at the start of the turn) and excludes the most recent N pairs (controlled by `protect_last_n` / `current_turn_tool_count`). This preserves recent context while compressing older interactions.

### 13.3 Execution

Summarization runs in a background Tokio task. It processes tool pairs in batches of 10, calling `summarize_tool_call` for each pair. Failures are logged but do not stop the batch. The summaries replace the original tool call and response messages in the conversation, reducing the total token count.

### 13.4 Compaction Integration

Tool pair summarization works alongside the broader message compaction system. When the conversation approaches the context limit (default 80% threshold), the compaction system produces a full conversation summary. Tool pair summarization runs proactively to delay the need for full compaction, preserving more granular context.

## 14. Repetition Detection

The `RepetitionInspector` prevents the agent from entering infinite loops of identical tool calls. It tracks two dimensions of repetition:

### 14.1 Consecutive Repetition

The inspector tracks the last tool call and counts consecutive identical calls (same name and same parameters). When the count exceeds `max_repetitions`, the call is denied.

### 14.2 Total Call Count

The `call_counts` HashMap tracks the total number of calls per tool name across the session. This data is available for future use in detecting excessive tool usage patterns.

### 14.3 Configuration

The `max_repetitions` parameter is set to `None` by default in the agent's `create_tool_inspection_manager`, meaning repetition detection is effectively disabled unless configured. When set to a numeric value, identical consecutive calls beyond that limit are blocked.

### 14.4 State Management

The inspector maintains mutable state but uses a clone-and-check pattern during inspection. The `inspect` method creates a temporary clone with copied state to evaluate the tool request without modifying the inspector's actual state. This ensures that inspection is a read-only operation from the pipeline's perspective.

The `reset` method clears all state, useful at the start of new agent turns or sessions.

## 15. Design Analysis

### 15.1 Separation of Concerns

The tool system separates four distinct responsibilities into independent components:

- **Resolution** (ExtensionManager) maps tool names to execution targets
- **Inspection** (ToolInspector implementations) evaluates calls against policies
- **Authorization** (PermissionInspector, ToolConfirmationRouter) enforces user decisions
- **Execution** (McpClientTrait implementations) performs the actual tool operations

This separation allows each layer to evolve independently. New inspectors can be added without modifying the execution layer. New transport types can be added without touching the inspection pipeline.

### 15.2 Inspector Pipeline Pattern

The inspector pipeline uses a sequential, ordered execution model where each inspector can produce Allow, Deny, or RequireApproval decisions. The `apply_inspection_results_to_permissions` function merges these using a most-restrictive-wins strategy.

This design has several properties:

- **Defense in depth**: Multiple inspectors examine each call from different angles (pattern matching, egress analysis, LLM review, permission policy, repetition detection).
- **Fail-open for individual inspectors**: If one inspector errors, the pipeline continues with the remaining inspectors.
- **Ordered priority**: Inspectors run in a defined order, with security-critical ones (security, egress, adversary) executing before permission and repetition checks.
- **Composability**: Adding a new inspector requires only implementing the `ToolInspector` trait and registering it in `create_tool_inspection_manager`.

### 15.3 Platform Extension Architecture

Platform extensions that run in-process have several advantages over subprocess-based extensions:

- **Zero serialization overhead**: Tool calls go directly through Rust function calls.
- **Direct state access**: Platform extensions can access the ExtensionManager, SessionManager, and provider through `PlatformExtensionContext`.
- **Lower latency**: No subprocess startup, MCP handshake, or network communication.
- **Resource efficiency**: No additional processes to manage.

The trade-off is tighter coupling -- platform extensions must be compiled into the Goose binary and have access to internal state. The `McpClientTrait` abstraction maintains a uniform interface regardless of whether the extension runs in-process or out-of-process.

### 15.4 Async Confirmation Pattern

The `ToolConfirmationRouter` uses a oneshot channel pattern that cleanly separates the agent's async execution loop from the frontend's event-driven confirmation UI. The agent registers interest in a confirmation and awaits the result. The frontend delivers the confirmation when the user responds.

This pattern avoids polling, supports multiple simultaneous pending confirmations, and handles cancellation gracefully through channel closure. Stale entries are pruned during registration to prevent memory leaks from abandoned confirmations.

### 15.5 Tool Name Resolution Strategy

The two-stage resolution strategy (prefix-based fast path, cache-based fallback) handles the complexity of both prefixed and unprefixed tool names efficiently. The fast path uses a simple string split and HashMap lookup, while the fallback searches the cached tool list with metadata.

This design supports a smooth user experience where first-class tools (developer, analyze, summon, skills) have clean names, while third-party extensions use namespaced names to avoid collisions.

### 15.6 Caching and Invalidation

The tools cache uses a version-counter invalidation strategy. The `tools_cache_version` atomic counter increments on any mutation (extension add/remove), and cache reads verify the version before returning cached data. This avoids race conditions where concurrent extension modifications could produce inconsistent tool lists.

The cache itself stores an `Arc<Vec<Tool>>`, allowing cheap cloning for concurrent reads. Cache misses trigger a full fetch from all extensions in parallel, with results stored for subsequent reads until the next invalidation.

### 15.7 Large Response Strategy

The large response handler addresses a fundamental challenge in agent systems: tool outputs can be arbitrarily large, but the LLM's context window is finite. By redirecting responses above 200,000 characters to files, the system preserves the information while keeping the conversation manageable.

The agent can then use its other tools (file reading, searching, analysis) to selectively access the large output. This creates a natural information-retrieval pattern where the agent reads what it needs rather than consuming everything at once.

### 15.8 Environment Security

The `Envs` struct's blocklist of 31 sensitive environment variables prevents extension configurations from hijacking the process through path manipulation (`PATH`, `LD_LIBRARY_PATH`), dynamic linker injection (`LD_PRELOAD`, `DYLD_INSERT_LIBRARIES`), or interpreter manipulation (`PYTHONPATH`, `NODE_OPTIONS`). The comparison is case-insensitive to handle platform variations.

Combined with the malware check on stdio extension commands, this provides a multi-layered defense against supply chain attacks through extension configurations.

### 15.9 Context Management Integration

Tool pair summarization and large response handling work together to manage context consumption. Summarization proactively compresses old tool interactions, while large response handling prevents individual tool outputs from consuming too much context. Together, they extend the effective session length before full conversation compaction is needed.

The summarization runs as a background task, overlapping with the next provider turn to minimize latency impact. Results are applied to the conversation before the next compaction check.

### 15.10 Transport Flexibility

The ExtensionManager supports five distinct transport mechanisms (stdio, streamable HTTP, in-memory, Docker, inline Python) through a uniform `McpClientTrait` interface. This allows extensions to use the most appropriate transport for their use case:

- Local development tools use stdio for process isolation
- Remote services use streamable HTTP for network connectivity
- Built-in capabilities use in-memory transport for performance
- Platform extensions use direct function calls for zero overhead
- Custom scripts use inline Python for rapid prototyping

The `add_extension` method handles all transport creation logic, environment setup, and error handling, abstracting the complexity away from callers.

### 15.11 Platform Notification System

The `PlatformExtensionContext.result_with_platform_notification` method allows platform extensions to emit structured events that the frontend can react to. These notifications include an extension name and event type, plus arbitrary additional parameters. This enables extensions to trigger UI updates, open windows, or perform other frontend-side actions in response to tool execution.

### 15.12 Config Deduplication

The `add_extension` method compares both the raw config and the resolved config (with secrets substituted) against the existing extension. If both match, the call is a no-op. This prevents unnecessary restarts when the configuration has not changed, including cases where secrets have not rotated.

When configs differ, the old extension is replaced with a new client created from the updated configuration. If the new client creation fails, the old extension is preserved, ensuring the session is not left in a broken state.
