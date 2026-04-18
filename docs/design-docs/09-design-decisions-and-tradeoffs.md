# 09 — Design Decisions and Tradeoffs

## 22. The ACP Protocol Decision

Goose adopted the Agent Client Protocol (ACP) as the standardized communication layer between agent and UI. ACP is implemented via the `sacp` crate (Symposium ACP) and provides:

- Session lifecycle management (create, resume, close, delete)
- Message streaming (SSE-based)
- Tool approval flow (action_required/elicitation)
- Configuration management (set_mode, set_config)
- Thread management (ACP threads for session continuity)

**Why ACP over custom protocol:** ACP is a community-developed standard (under the Symposium project). Using a standard protocol means:
- Other ACP clients can connect to goose
- Goose can connect to other ACP-compatible agents
- The protocol evolves through community input, not project-specific decisions

**Trade-off:** ACP adds a dependency on an external protocol that may evolve in ways goose doesn't control. The `sacp` crate is currently sourced from a git repository (not crates.io), indicating the protocol is still in active development.

---

## 23. Tauri vs Electron for Desktop

The desktop app migrated from Electron to Tauri v2.

**Tauri advantages:**
- Binary size: ~50MB (Tauri) vs ~300MB (Electron)
- Memory usage: System webview vs bundled Chromium
- Startup time: Near-instant vs seconds for Chromium
- Native feel: Uses system webview (WebKit on macOS, WebView2 on Windows)
- Security: Rust backend with no Node.js attack surface

**Tauri trade-offs:**
- Webview differences across platforms (WebKit vs WebView2 vs WebKitGTK)
- Less mature plugin ecosystem than Electron
- Requires Rust knowledge for backend changes

**Why the migration was worth it:** The primary goose use case is a background agent that occasionally shows results. Users run it for hours. The reduced memory footprint and absence of Chromium overhead matter more for long-running sessions than for a typical web app.

---

## 24. ratatui for TUI

The terminal UI uses `ratatui` (formerly `tui-rs`), chosen for:
- Pure Rust, no C dependencies
- Cross-terminal compatibility (handles different terminal capabilities)
- Efficient rendering (only redraws changed areas)
- Rich widget library (paragraphs, lists, tables, charts)

**Trade-off:** ratatui requires manual layout management. Complex UIs (like the extension management screen) require careful layout calculation. The codebase uses a component-based approach where each screen is a struct that implements a `render()` method.

---

## 25. Declarative Providers

The declarative provider system allows adding new LLM providers via YAML configuration instead of Rust code:

```yaml
name: my-provider
type: openai_compatible
base_url: https://api.my-provider.com/v1
api_key_env: MY_PROVIDER_API_KEY
default_model: my-model-v1
models:
  - name: my-model-v1
    context_limit: 128000
```

**Why this works:** Most providers implement the OpenAI-compatible API. The declarative system reuses the `openai_compatible` provider implementation with custom base URLs, model names, and configuration. This eliminates the need to write Rust code for providers that follow the OpenAI API format.

**When you need Rust:** Providers with custom API formats (Anthropic, Google, Bedrock) still require dedicated Rust implementations. The declarative system handles the long tail of OpenAI-compatible providers.

---

## 1. Rust for Agent Infrastructure

Goose is built in Rust for three concrete reasons:

**Memory safety without GC pauses.** An AI agent runs a tight loop: receive LLM response, parse tool calls, execute tools, feed results back. A garbage collection pause during tool execution causes visible latency in the streaming UI. Rust's ownership model eliminates this class of problem entirely.

**Single-binary deployment.** Goose ships as one executable with no runtime dependencies. The CLI is a curl-installable script that downloads a single binary. The desktop app bundles the same binary inside a Tauri app. No Node.js runtime, no Python virtualenv, no JVM. This simplifies installation, reduces support burden, and enables the desktop app to be 50MB instead of the 300MB+ typical of Electron apps.

**Fearless concurrency.** The agent loop runs multiple concurrent operations: streaming the LLM response, executing multiple tool calls in parallel, summarizing old tool pairs in the background, draining elicitation messages. Rust's `Send + Sync` bounds and `tokio` runtime make this safe and efficient.

**Trade-off:** Rust has a higher learning curve than Python or TypeScript for contributors. The project addresses this with comprehensive documentation and a CONTRIBUTING.md guide. The pay-off is a codebase that runs correctly under concurrent load without data races.

---

## 2. Trait-Based Provider Abstraction

Every LLM provider implements the `Provider` trait with a single mandatory method:

```rust
async fn stream(
    &self,
    model_config: &ModelConfig,
    session_id: &str,
    system: &str,
    messages: &[Message],
    tools: &[Tool],
) -> Result<MessageStream, ProviderError>;
```

This design means adding a new provider requires implementing one trait, registering it, and it works with the entire agent system — no changes to the agent loop, tool system, session management, or UI.

The `ProviderDef` trait extends this with a declarative registration pattern:

```rust
pub trait ProviderDef: Send + Sync {
    type Provider: Provider + 'static;
    fn metadata() -> ProviderMetadata;
    fn from_env(model: ModelConfig, extensions: Vec<ExtensionConfig>) -> BoxFuture<'static, Result<Self::Provider>>;
}
```

**Why this works:** The trait has one mandatory method, so the implementation surface is minimal. Default implementations handle session naming, token usage tracking, and model recommendation. The provider only needs to handle API communication.

**Trade-off:** The trait can't perfectly model every provider's unique features. Some providers have capabilities others lack (thinking content, cache control, embeddings). These are handled through optional methods with default implementations that return "not supported."

---

## 3. Streaming-First Architecture

The `reply()` method returns `BoxStream<'_, Result<AgentEvent>>`. Everything streams: LLM tokens, tool call results, MCP notifications, compaction status.

```rust
pub async fn reply(
    &self,
    user_message: Message,
    session_config: SessionConfig,
    cancel_token: Option<CancellationToken>,
) -> Result<BoxStream<'_, Result<AgentEvent>>>
```

**Why this works:** The UI never blocks. Users see the LLM's response as it generates, see tool calls as they execute, and see results as they arrive. This creates a responsive, interactive experience even when a single turn involves multiple tool calls that each take seconds.

**Implementation detail:** The stream is built with `async_stream::try_stream!` which compiles to a state machine. The `yield` keyword emits events. The stream is `Send` so it can be sent across async tasks.

**Trade-off:** Streaming makes error handling more complex. Errors can occur mid-stream (e.g., a tool call fails after 3 successful ones). The design handles this by yielding error messages as `AgentEvent::Message` and letting the UI display them inline.

---

## 4. ToolShim: Bridging Models Without Tool Support

Some models lack native tool/function calling. ToolShim bridges this gap by:
1. Injecting tool descriptions into the system prompt
2. Parsing tool calls from the model's text output (using XML or JSON markers)
3. Converting parsed tool calls into the standard `CallToolRequestParams` format
4. Converting tool results back into text the model can understand

```rust
// toolshim.rs handles this transformation
pub struct ToolShimProvider {
    inner: Arc<dyn Provider>,
}
```

**Why this works:** ToolShim lets any text-based model function as an agent. Users can run goose with a local Ollama model that has no tool calling support, and ToolShim makes it work by embedding tool semantics in the prompt.

**Trade-off:** ToolShim is slower and less reliable than native tool calling. The model might not format tool calls correctly, requiring retry logic. The system prompt is longer because it includes tool definitions. Native tool calling is always preferred when available.

---

## 5. MCP as Extension Protocol

Goose uses the Model Context Protocol (MCP) as its extension mechanism. Extensions are MCP servers that provide tools, prompts, and resources.

**Why this works:** MCP is an open standard. Any MCP server written in any language works with goose. The ecosystem of 70+ MCP servers is immediately available. Extension developers don't need to learn goose-specific APIs — they implement the MCP protocol.

**Transport flexibility:** Goose supports multiple MCP transports:
- `Stdio` — Subprocess via stdin/stdout (most common)
- `SSE` — Server-Sent Events HTTP transport
- `StreamableHttp` — HTTP-based with streaming
- `Unix domain socket` — Local IPC (#7860)

**Trade-off:** MCP adds a process boundary between goose and extensions. Tool calls must cross this boundary via JSON-RPC, adding latency compared to in-process function calls. The trade-off is worth it for the isolation and language-agnostic benefits.

---

## 6. Permission Modes

Goose offers four permission modes as a single dial for user control:

| Mode | Behavior | Use Case |
|---|---|---|
| `Auto` | All tools auto-approved | Trusted environments, automation |
| `SmartApprove` | Read-only auto, write requires approval | Default mode, balances safety and speed |
| `Manual` | All tools require approval | Learning, cautious exploration |
| `Chat` | All tool execution skipped | Pure conversation, research |

**Why this works:** Most users want one setting that controls autonomy. The modes cover the common cases. Power users can layer individual permission rules on top for fine-grained control.

**SmartApprove with tool annotations** is the most nuanced option. Each tool declares its risk level via annotations:
- `readOnly: true` → Auto-approve
- `destructive: true` → Always require approval
- Default → Follow user rules

---

## 7. Context Window Management

Goose uses a three-tier context management strategy:

**Tier 1: Tool pair summarization** — Background process during the agent loop. Old tool call/response pairs are summarized into shorter text. The original messages get `agent_invisible` metadata so the LLM doesn't see them, but the summary is visible.

**Tier 2: Auto-compaction** — When the conversation exceeds a threshold (default 80% of context window), the entire conversation is summarized by the LLM. The old conversation is replaced with the summary.

**Tier 3: Recovery compaction** — When a `ContextLengthExceeded` error occurs, emergency compaction runs. This is a fallback when auto-compaction didn't trigger or the threshold was too high.

**Why this works:** The three tiers handle different scenarios. Tool pair summarization handles gradual growth during a long session. Auto-compaction handles the approaching-limit case proactively. Recovery compaction handles the emergency case.

**Trade-off:** Compaction loses information. The summarized conversation has less detail than the original. The system mitigates this by keeping the original messages in storage (just marking them invisible) and by running compaction only when necessary.

---

## 8. Session Persistence in SQLite

Sessions are stored in SQLite for durability and queryability.

**Why SQLite:** It's a single-file database that requires no server. It handles concurrent reads well. It supports complex queries (session search, message filtering). It's available on every platform.

**Session data model:**
```rust
pub struct Session {
    pub id: String,
    pub working_dir: PathBuf,
    pub conversation: Option<Conversation>,
    pub extension_data: serde_json::Value,
    pub provider_name: Option<String>,
    pub model_config: Option<ModelConfig>,
    pub goose_mode: Option<GooseMode>,
    pub metadata: serde_json::Value,
    // ...
}
```

**Trade-off:** SQLite doesn't scale to distributed deployments. For the single-user desktop/CLI use case, this is fine. If goose ever needs multi-user server deployment, the session layer would need a different backend.

---

## 9. Singleton Pattern for Managers

Three key managers use the singleton pattern: `Config`, `SessionManager`, `PermissionManager`.

```rust
impl Config {
    pub fn global() -> &'static Self { ... }
}
impl SessionManager {
    pub fn instance() -> Arc<Self> { ... }
}
impl PermissionManager {
    pub fn instance() -> Arc<Self> { ... }
}
```

**Why this works:** These managers hold global state (configuration, session storage, permission rules). Having one instance prevents race conditions between multiple instances reading/writing the same configuration files.

**Trade-off:** Singletons make testing harder because tests share global state. The codebase addresses this by providing test utilities that can reset singletons between tests, and by structuring tests to avoid depending on global state.

---

## 10. Chain of Responsibility for Tool Inspection

The tool inspection pipeline uses the chain of responsibility pattern:

```rust
pub struct ToolInspectionManager {
    inspectors: Vec<Box<dyn ToolInspector>>,
}
```

Each inspector returns an `InspectionAction` (Allow, Deny, RequireApproval). The manager aggregates results — the most restrictive action wins.

**Why this works:** New inspectors can be added without modifying existing ones. The order of inspectors matters for priority (security runs first to catch obvious attacks before spending time on LLM-based analysis). Each inspector is independently testable.

**Trade-off:** Each inspector adds latency to tool execution. The adversary inspector is particularly expensive (one LLM call per batch). The system addresses this with the `is_enabled()` method — disabled inspectors return immediately.

---

## 11. Canonical Model Registry

Different providers use different names for the same model. The canonical model registry maps provider-specific names to a canonical identifier:

```
openai::gpt-4o          → openai/gpt-4o
anthropic::claude-sonnet → anthropic/claude-sonnet-4-20250514
```

**Why this works:** When a user switches providers, goose can recommend equivalent models. When tracking usage, the system can aggregate across providers. The registry also stores model capabilities (context limit, tool calling support, modalities) in a single place.

**Trade-off:** The registry must be kept up to date as providers add new models. The codebase bundles a registry at compile time and updates it with new releases.

---

## 12. Feature Flags via Cargo Features

Some functionality is gated behind Cargo feature flags:

```toml
[features]
default = ["telemetry"]
telemetry = ["posthog"]
aws-providers = ["aws-sdk-bedrockruntime"]
local-inference = ["mesh-llm"]
```

**Why this works:** Users who don't need AWS providers get a smaller binary. Users who don't want telemetry can build without it. This also reduces dependency count for minimal builds.

**Trade-off:** Feature flags increase CI matrix complexity — the codebase must compile and pass tests with various feature combinations.

---

## 13. GooseHints as Distributed Configuration

`.goosehints` files provide project-specific instructions. The system loads them from:
1. The project root
2. Nested subdirectories (dynamically as the agent navigates)

This is similar to `.cursorrules` or `CLAUDE.md` but implemented as a file-system-based system that the `PromptManager` reads and injects into the system prompt.

**Why this works:** Project-specific instructions (coding conventions, preferred libraries, testing requirements) live with the project, not in global configuration. Multiple team members share the same hints via version control.

**Trade-off:** Hints are loaded lazily and can change during a session as the agent navigates directories. The system must re-prepare the system prompt when new hints are discovered, which triggers a prompt rebuild.

---

## 14. Container Isolation for Extensions

Extensions can run in Docker containers via the `Container` abstraction:

```rust
pub struct Container {
    // Docker container configuration
}
```

When configured, all stdio extensions run via `docker exec`, isolating extension code from the host system.

**Why this works:** MCP extensions are third-party code running on the user's machine. Container isolation limits the blast radius of a malicious extension. Users can install and run untrusted extensions safely.

**Trade-off:** Docker adds overhead (startup time, resource usage). Container filesystem access requires explicit volume mounts. Not all users have Docker installed.

---

## 15. Sub-Agent Architecture

The `subagent_execution_tool` module enables the agent to spawn sub-agents for complex tasks:

```rust
pub struct SubAgentExecutionTool {
    // Configuration for spawning child agents
}
```

Sub-agents:
- Have their own conversation context
- Can use a different model
- Have configurable `max_turns`
- Report results back to the parent agent

**Why this works:** Complex tasks benefit from decomposition. A sub-agent can focus on a subtask with its own context window, preventing the parent's context from filling up. The orchestrator extension coordinates sub-agents for multi-step workflows.

**Trade-off:** Sub-agents consume additional API calls and tokens. The coordination overhead makes simple tasks slower. The system should only spawn sub-agents for tasks that genuinely benefit from parallelism or isolation.

---

## 16. The Recipe System

Recipes are YAML-defined prompt templates that create reproducible agent workflows:

```yaml
name: code-review
description: Review code changes
prompt: Review the following code changes...
settings:
  temperature: 0.3
  max_turns: 10
```

Recipes can be:
- Shared via deep links (`goose://recipe/...`)
- Scheduled for recurring execution
- Parameterized with template variables

**Why this works:** Recipes capture expert knowledge about how to use goose for specific tasks. A team can create a "code-review" recipe that always uses the same model, temperature, and prompts. This ensures consistency across team members.

---

## 16. The Recipe System

Recipes are YAML-defined prompt templates that create reproducible agent workflows:

```yaml
name: code-review
description: Review code changes
prompt: Review the following code changes...
settings:
  temperature: 0.3
  max_turns: 10
```

Recipes can be:
- Shared via deep links (`goose://recipe/...`)
- Scheduled for recurring execution
- Parameterized with template variables
- Nested (recipes calling sub-recipes via summon)

The recipe system includes:
- Template rendering with variable substitution
- Frontmatter for metadata (author, version, description)
- A recipe extension adapter that makes recipes available as MCP tools
- Local recipe discovery from `.config/goose/recipes/`
- Build recipe support for project-specific recipes

**Why this works:** Recipes capture expert knowledge about how to use goose for specific tasks. A team can create a "code-review" recipe that always uses the same model, temperature, and prompts. This ensures consistency across team members.

---

## 17. Error Classification and Recovery

Provider errors are classified into actionable categories with specific recovery strategies:

| Error Type | Recovery | User Message |
|---|---|---|
| `ContextLengthExceeded` | Auto-compact, retry once | "Context limit reached, compacting..." |
| `CreditsExhausted` | Halt with top-up URL | "Credits exhausted, add credits" |
| `NetworkError` | Halt, suggest resend | "Network error, please resend" |
| `AuthenticationError` | Refresh credentials, retry | "Auth failed, refreshing..." |
| `RateLimitError` | Backoff and retry | (Automatic, transparent) |
| `ExecutionError` | Halt, suggest retry | "Error occurred, please retry" |

The `RetryManager` handles retry logic at the agent level:
- Tracks retry attempts per turn
- Detects empty or unhelpful responses
- Re-prompts the LLM with a "try again" message
- Has configurable max retry attempts

**Why this works:** Error classification lets the system handle most errors automatically (compaction, credential refresh, rate limit backoff) while surfacing only the errors that require user action.

---

## 18. Conversation Fix-Up Logic

The `fix_conversation()` function handles malformed conversations that can arise from:
- Cancelled tool executions (request without response)
- Streaming errors (partial tool call)
- Provider bugs (malformed message format)
- Session corruption (disk write failure)

Fix-up rules:
1. Remove tool responses without matching requests
2. Generate synthetic responses for requests without responses
3. Fix message ordering (tool responses must follow tool requests)
4. Handle duplicate messages from retry logic

**Why this works:** Real-world conversations get messy. Users cancel operations, networks fail, providers return malformed data. The fix-up logic acts as a conversation sanitizer, ensuring the LLM always receives a well-formed conversation even if the stored state is imperfect.

---

## 19. The Tool Call Cutoff Calculation

The tool call cutoff determines how many old tool pairs to summarize:

```rust
fn compute_tool_call_cutoff(context_limit: usize, threshold: f64) -> usize {
    // Calculates based on available context and threshold
}
```

The calculation considers:
- Total context window size
- Current conversation length
- Number of tool pairs in the conversation
- Compaction threshold percentage
- Average tool pair size

**Why this matters:** Aggressive summarization removes useful context. Conservative summarization risks hitting the context limit. The cutoff calculation balances these concerns by starting summarization early enough to prevent emergencies but late enough to preserve useful context.

---

## 20. Extension Bulk Loading

Extensions can be loaded individually or in bulk:

```rust
// Individual: sequential, per-extension persistence
pub async fn add_extension(&self, extension: ExtensionConfig, session_id: &str)

// Bulk: parallel, single persistence at end
pub async fn add_extensions_bulk(self: &Arc<Self>, extensions: Vec<ExtensionConfig>, session_id: &str)
```

Bulk loading:
1. Acquires the container lock once (preventing serialization)
2. Loads all extensions in parallel via `futures::future::join_all`
3. Persists extension state once after all loads complete
4. Returns a `Vec<ExtensionLoadResult>` with success/failure per extension

**Why this matters:** Session resumption often loads 5-10 extensions. Sequential loading takes N times longer than parallel. Bulk loading reduces session startup from O(n) to O(1) for the extension phase.

---

## 21. The Final Output Tool

The `FinalOutputTool` is a mechanism for structured output extraction:

```rust
pub struct FinalOutputTool {
    response: Option<String>,
}
```

When a recipe or workflow needs a specific output format:
1. The system prompt instructs the LLM to use the `final_output` tool
2. The tool's parameter schema defines the expected output structure
3. The LLM calls the tool with the structured output
4. The agent extracts the result and terminates the loop

**Why this works:** Tool-based output extraction is more reliable than parsing free-form text. The LLM fills in a schema rather than generating unstructured output. The agent loop detects tool call completion and stops automatically.

---

## Design Analysis

The most impactful design decision is the trait-based provider abstraction combined with the streaming-first architecture. These two choices created a system where adding a new provider requires implementing one method, and the entire UI automatically streams its output. The 25+ providers and 3 UI surfaces demonstrate that this abstraction holds up at scale.

The chain-of-responsibility inspection pipeline is the second most impactful decision. It transformed security from a monolithic check into a composable set of inspectors. Each new security concern (prompt injection, egress, adversary) became a new inspector, added to the pipeline without touching existing code. This extensibility is critical for a security system that must evolve with new threats.

The singleton pattern for managers is the most controversial decision. It simplifies the common case (any code can access config or sessions) but complicates testing and would block multi-tenant deployment. For the current single-user use case, the trade-off favors simplicity.

The three-tier context management (tool pair summarization, auto-compaction, recovery compaction) demonstrates practical engineering: each tier handles a different failure mode, and together they cover the full range from gradual growth to emergency recovery. The cost is complexity in the agent loop, but the benefit is that long sessions remain functional without user intervention.

The conversation fix-up logic is an underappreciated design choice. Real-world agent conversations are messy — users cancel operations, providers return malformed data, networks fail during streaming. The fix-up function ensures the LLM always receives a well-formed conversation, preventing cascading errors from corrupt state.

---

## 26. The ACP Protocol Design

The Agent Client Protocol (ACP) standardizes communication between the agent and any UI surface. Key design decisions:

**SSE-based streaming:** Server-Sent Events were chosen over WebSocket because:
- SSE is simpler (one-way, text-based)
- SSE works through corporate proxies
- SSE has built-in reconnection support
- The agent-to-UI flow is primarily one-directional (agent emits events)

**Thread abstraction:** ACP uses "threads" to represent conversation continuity. A thread survives across multiple sessions (user closes and reopens the app). This maps well to how users think about conversations.

**ActionRequired pattern:** Tool approval uses a request/response pattern via `ActionRequired` messages. The agent emits a request, the UI displays it, the user responds, and the response flows back as an `ElicitationResponse`. This pattern works across all surfaces (desktop modal, CLI prompt, HTTP POST).

---

## 27. Extension Timeout Configuration

Extensions have configurable timeouts (added in v1.30, #8295):

```yaml
extensions:
  my-extension:
    timeout: 30s
```

**Why this matters:** MCP extensions are external processes that can hang. Without timeouts, a stuck extension blocks the entire agent loop. The timeout is configurable because different extensions have different performance profiles (a file search extension needs more time than a simple lookup).

**Default timeout:** The global default is configurable, and individual extensions can override it via ACP `_meta` fields.

---

## 28. The Doctor Command Design

`goose doctor` runs a diagnostic checklist:

1. Provider configuration check (API key present, reachable)
2. Model availability check (model exists in provider catalog)
3. Extension health check (all configured extensions loadable)
4. File system permissions (working directory accessible)
5. Network connectivity (provider API endpoint reachable)
6. Configuration validity (YAML parses correctly, no conflicts)

**Why this design:** Users report vague issues ("goose doesn't work"). The doctor command narrows down the cause systematically, producing a structured report that can be shared in bug reports. It's the first troubleshooting step for support.

---

## 29. The `/edit` Command

The CLI's `/edit` command (#8566) opens the user's `$EDITOR` with the current prompt for editing:

1. Write current prompt to a temporary file
2. Open the file in `$EDITOR` (vim, nano, code, etc.)
3. Wait for the editor to close
4. Read the edited content
5. Send as the message

**Why this matters:** Complex prompts are hard to type in a terminal. The `/edit` command lets users compose multi-line prompts with proper formatting in their preferred editor, then send them to the agent. This is especially useful for:
- Long code snippets
- Multi-step instructions
- Prompts that require careful wording

---

## 30. OAuth Device Code Flow

Some providers (KimiCode, Gemini OAuth) use OAuth device code flow (RFC 8628) instead of browser redirect:

1. Display a verification URL and code in the terminal
2. User opens URL in browser, enters code
3. CLI polls the token endpoint until the user authorizes
4. Token stored in platform keychain

**Why device code flow:** CLI and headless environments can't open a browser redirect. Device code flow is the standard OAuth mechanism for this scenario. The implementation handles:
- Code expiration and refresh
- Multiple simultaneous OAuth sessions
- Token storage in platform keychain
- Client ID metadata document (CIMD) for OAuth client registration

---

## 31. The Slash Command System

The CLI supports slash commands that modify conversation behavior:

```rust
// slash_commands.rs
pub fn get_recipe_for_command(cmd: &str) -> Option<Recipe>
```

Built-in commands:
- `/compact` — Trigger conversation compaction
- `/clear` — Clear conversation history
- `/edit` — Open editor for prompt composition
- `/mode {auto|smart|manual|chat}` — Switch goose mode
- Custom commands — Mapped to recipes

**Why this design:** Slash commands give users control over the agent's behavior mid-session without restarting. The command system is extensible — custom slash commands can be defined as recipes in the configuration.
