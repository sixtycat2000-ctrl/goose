# 01 — Goose: Project Overview and Architecture

## What Goose Is

Goose is a general-purpose AI agent that runs locally on your machine. It executes tasks through conversation: you describe what you need, and Goose uses language models combined with tool execution to accomplish it. The project spans three surfaces — a native desktop application (macOS, Linux, Windows), a CLI for terminal workflows, and a Rust API for embedding.

Goose is part of the Agentic AI Foundation (AAIF) at the Linux Foundation, licensed under Apache 2.0.

---

## Repository Layout

```
goose/
├── crates/              # Rust workspace — core engine
│   ├── goose/           # Main crate: agent, providers, tools, sessions
│   ├── goose-cli/       # Terminal interface (TUI built with ratatui)
│   ├── goose-server/    # HTTP server exposing the agent via REST/WebSocket
│   ├── goose-sdk/       # SDK crate for programmatic access
│   ├── goose-mcp/       # MCP-specific utilities
│   ├── goose-acp/       # Agent Client Protocol types
│   ├── goose-acp-macros/# Proc macros for ACP
│   ├── goose-test/      # Integration test utilities
│   └── goose-test-support/ # Test helpers
├── ui/
│   ├── desktop/         # Tauri desktop app (React + Rust)
│   ├── goose2/          # Next-gen desktop UI (Tauri v2)
│   ├── text/            # Terminal UI (TUI) components
│   ├── sdk/             # TypeScript SDK
│   └── goose-binary/    # Binary packaging
├── extensions/          # Built-in extension definitions
├── agent-skills/        # Reusable agent skill definitions
├── vendor/              # Vendored dependencies (v8)
└── docs/                # Documentation
```

The core engine lives entirely in `crates/goose/` — roughly 95,000 lines of Rust across 218 source files.

---

## Workspace Structure

Goose uses a Cargo workspace with `resolver = "2"`. The workspace version is `1.31.0`.

```toml
[workspace]
members = ["crates/*"]
exclude = ["ui/goose2/src-tauri"]
resolver = "2"
```

Key workspace dependencies:
- **rmcp** — Rust MCP (Model Context Protocol) client library, version 1.5.0 with schemars and auth features
- **tokio** — Async runtime with full feature set
- **serde / serde_json** — Serialization framework
- **axum** — HTTP server framework (for goose-server)
- **rmcp::model::Tool** — The tool type used throughout the system
- **tracing** — Structured logging and telemetry
- **tree-sitter** — Code parsing (Go, Java, JavaScript, Kotlin, Python, Ruby, Rust, Swift, TypeScript)

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────┐
│                    User Interfaces                    │
│  ┌──────────┐  ┌──────────┐  ┌───────────────────┐  │
│  │ Desktop   │  │   CLI    │  │  HTTP API / SDK   │  │
│  │ (Tauri)   │  │  (TUI)   │  │  (goose-server)   │  │
│  └─────┬─────┘  └────┬─────┘  └────────┬──────────┘  │
│        │              │                  │             │
│        └──────────────┼──────────────────┘             │
│                       │                                │
│              ┌────────▼────────┐                       │
│              │   Agent Core    │                       │
│              │  (crates/goose) │                       │
│              └────────┬────────┘                       │
└───────────────────────┼───────────────────────────────┘
                        │
        ┌───────────────┼───────────────┐
        │               │               │
  ┌─────▼─────┐  ┌──────▼──────┐  ┌────▼─────┐
  │ Providers  │  │ Extensions  │  │ Sessions  │
  │ (LLM APIs) │  │ (MCP Tools) │  │ (Storage) │
  └────────────┘  └─────────────┘  └───────────┘
```

### Component Breakdown

**Agent Core** (`crates/goose/src/agents/`)
The central orchestrator. The `Agent` struct manages the conversation loop, dispatches tool calls, handles permissions, and coordinates between providers and extensions. Key files:
- `agent.rs` (2,470 lines) — The main agent struct and reply loop
- `extension.rs` (932 lines) — Extension configuration and lifecycle
- `prompt_manager.rs` (460 lines) — System prompt construction
- `reply_parts.rs` (899 lines) — Response streaming and assembly
- `tool_execution.rs` (188 lines) — Tool dispatch infrastructure
- `retry.rs` — Retry logic for failed responses

**Providers** (`crates/goose/src/providers/`)
The abstraction layer over LLM APIs. Each provider implements the `Provider` trait. Goose supports 15+ providers including Anthropic, OpenAI, Google, Ollama, OpenRouter, Azure, Bedrock, Databricks, xAI, Snowflake, Venice, LiteLLM, and more. The provider system handles:
- API communication (streaming and non-streaming)
- Tool call encoding/decoding for each provider's format
- Token counting and usage tracking
- Error classification and retry
- OAuth and API key management

**Extensions** (`crates/goose/src/agents/platform_extensions/`)
Built-in tools that ship with Goose. These are:
- `developer/` — File editing, shell execution, directory tree
- `analyze/` — Code analysis using tree-sitter
- `orchestrator` — Multi-agent task delegation
- `summarize` — Content summarization
- `todo` — Task list management
- `summon` — Sub-agent invocation
- `skills` — Skill loading and management
- `chatrecall` — Chat history search
- `ext_manager` — Extension lifecycle management
- `apps` — Goose Apps integration
- `code_execution` — Safe code execution
- `tom` — Context-aware assistance

**Sessions** (`crates/goose/src/session/`)
Persistent conversation storage. Sessions track:
- Conversation history (messages, tool calls, results)
- Extension state (which extensions are loaded)
- Provider configuration
- Working directory
- Metadata and metrics

**Security** (`crates/goose/src/security/`)
A multi-layered inspection system:
- `SecurityInspector` — Pattern-based threat detection
- `EgressInspector` — Outbound data leak prevention
- `AdversaryInspector` — LLM-based adversarial prompt detection
- `Scanner` — Content classification
- `classification_client` — External classification service integration
- `patterns` — Regex patterns for known attack vectors

---

## Crate Dependency Graph

```
goose-cli ──────► goose ──────► goose-mcp
goose-server ───► goose         goose-acp
goose-sdk ──────► goose         goose-acp-macros
                               (test helpers)
goose-test ─────► goose
goose-test-support ► goose
```

The `goose` crate is the shared core. Everything depends on it, and it has no dependency on CLI, server, or UI crates. This separation allows the core engine to be embedded in any context.

---

## Key Design Principles

### 1. Provider Agnostic

The `Provider` trait abstracts every LLM behind a single interface. Each provider implements `stream()` which returns a `MessageStream`. The agent core never knows which provider it's talking to. This design allows switching between Claude, GPT-4, Gemini, or a local Ollama model without changing any agent logic.

### 2. Tool-First Architecture

Goose's primary interaction model is tool-based. The agent receives a user message, reasons about what tools to call, executes them, and loops until the task is complete or it needs user input. Tools come from two sources:
- Built-in platform extensions (file operations, shell, code analysis)
- MCP extensions (third-party tools loaded via Model Context Protocol)

### 3. Streaming Everything

Both LLM responses and tool results stream to the UI. The `reply()` method returns a `BoxStream<'_, Result<AgentEvent>>`. Events include messages, MCP notifications, and history replacements. This architecture keeps the UI responsive during long-running operations.

### 4. Permission Layered

Every tool call passes through an inspection pipeline before execution:
1. SecurityInspector (pattern matching)
2. EgressInspector (data leak detection)
3. AdversaryInspector (LLM-based review)
4. PermissionInspector (user-configured permissions)
5. RepetitionInspector (loop detection)

Tools can be auto-approved, require user confirmation, or be denied based on mode and configuration.

### 5. Session Persistence

Sessions survive restarts. The `SessionManager` stores conversations in SQLite, tracks extension state, and can resume an interrupted agent session exactly where it left off.

---

## The Agent Lifecycle

```
1. User sends message
2. Agent saves message to session
3. Agent builds system prompt (PromptManager)
4. Agent collects all tools (built-in + MCP extensions)
5. Agent sends request to provider (LLM API)
6. Provider streams response
7. For each tool call in response:
   a. Route through inspection pipeline
   b. Check permissions
   c. Execute tool (extension_manager.dispatch_tool_call)
   d. Stream result back
   e. Add to conversation
8. If more tools called, loop to step 5
9. If no tools called, check for retry/final output
10. Compact conversation if needed
11. Save updated conversation to session
```

---

## Data Flow Through the System

### Message Types

The system uses `Message` structs with `MessageContent` variants:

```rust
enum MessageContent {
    Text(String),
    Thinking(ThinkingContent),
    RedactedThinking(RedactedThinkingContent),
    ToolRequest(ToolRequest),
    ToolResponse(ToolResponse),
    ActionRequired(ActionRequiredData),
    SystemNotification(SystemNotificationData),
    Image(ImageContent),
}
```

### Conversation

A `Conversation` wraps a `Vec<Message>` with validation and fix-up logic. The `fix_conversation()` function handles malformed conversations (e.g., tool responses without matching requests) by pruning orphaned entries.

### Agent Events

The agent emits `AgentEvent` variants to the UI:
```rust
enum AgentEvent {
    Message(Message),
    McpNotification((String, ServerNotification)),
    HistoryReplaced(Conversation),
}
```

`HistoryReplaced` fires after compaction or slash commands that rewrite history, telling the UI to replace its entire conversation view.

---

## Configuration System

Configuration lives at multiple levels:

1. **Global config** — `~/.config/goose/config.yaml` (provider, model, extensions)
2. **Session config** — Per-session overrides (working dir, mode, extensions)
3. **Environment variables** — `GOOSE_*` prefix (tool cutoff, compaction threshold, max turns)
4. **Goosehints** — `.goosehints` files in project directories (project-specific instructions)
5. **Permission config** — `~/.config/goose/permissions.yaml`

The `Config` type is a singleton accessed via `Config::global()`. It reads from disk on first access and caches in memory.

---

## Extension Architecture

Extensions are the plugin system. They provide tools, prompts, and resources via MCP. The lifecycle:

1. **Discovery** — Extensions configured in config.yaml or enabled per-session
2. **Loading** — `ExtensionManager.add_extension()` starts the MCP server process
3. **Tool Registration** — Tools from the extension are prefixed with the extension name
4. **Execution** — `ExtensionManager.dispatch_tool_call()` routes to the correct MCP client
5. **Cleanup** — Extensions are stopped when the session ends or extension is removed

Extension types:
- `Stdio` — Subprocess communication via stdin/stdout
- `SSE` — Server-Sent Events HTTP transport
- `StreamableHttp` — HTTP-based transport with streaming
- `Frontend` — Tools implemented by the UI (desktop app)
- `Builtin` — Compiled-in platform extensions

---

## The `moim` System

`moim` (inject_moim) is a conversation middleware that injects context into the conversation before sending to the provider. This is how Goose adds dynamic context like:
- Current directory contents
- Recently changed files
- Git status
- Extension-provided context

The moim layer runs before every LLM call, keeping the context fresh without modifying the stored conversation.

---

## Context Management

Goose manages context window limits through:

1. **Tool Pair Summarization** — Old tool call/response pairs are summarized to save tokens
2. **Auto-Compaction** — When the conversation exceeds a threshold (default 80% of context window), the entire conversation is summarized
3. **Tool Call Cutoff** — A calculated threshold that determines how many old tool pairs to summarize per turn

The compaction flow:
1. Check if compaction needed (`check_if_compaction_needed`)
2. Notify UI with "compacting" message
3. Call `compact_messages()` which uses the LLM to summarize
4. Replace conversation in session
5. Emit `HistoryReplaced` event

---

## Error Handling Philosophy

Goose classifies provider errors into actionable categories:

| Error Type | Agent Behavior |
|---|---|
| `ContextLengthExceeded` | Auto-compact, retry once, then give up |
| `CreditsExhausted` | Notify user with top-up URL if available |
| `NetworkError` | Ask user to resend |
| Other errors | Ask user to retry if transient |

Each error type gets a specific telemetry event and user-facing message.

---

## Telemetry and Observability

Goose uses a layered observability stack:

- **tracing** — Core structured logging framework
- **OpenTelemetry** — Distributed tracing and metrics
- **PostHog** — Product analytics (opt-in)
- **Langfuse** — LLM observation (optional)
- **Perf logs** — Performance-specific logging gated behind a flag

The `tracing` module in `crates/goose/src/tracing/` provides:
- `rate_limiter.rs` — Prevents telemetry spam
- `observation_layer.rs` — Custom tracing layer
- `langfuse_layer.rs` — Langfuse integration

---

## Cross-Platform Support

The codebase handles platform differences through conditional compilation and abstraction:

- **macOS** — Keychain integration for secrets, native app bundle
- **Linux** — XDG directory compliance, secret-service integration
- **Windows** — Windows Credential Store, WinAPI integration

Platform-specific code is isolated in `config/paths.rs` (directory locations), `oauth/persist.rs` (credential storage), and build scripts.

---

## Build and Release

The project uses `just` as a task runner. Key commands:
- `just build` — Build all crates
- `just test` — Run test suite
- `just lint` — Clippy and formatting checks
- `just goose2 build` — Build the desktop app
- `just release` — Package release artifacts

Release versions follow semantic versioning. Tags like `v1.31.0` trigger CI to build and publish:
- Desktop installers (dmg, AppImage, exe, msi)
- CLI binaries (curl-installable script)
- npm packages
- Cargo crates

---

## Key Metrics

- **Lines of Rust** — ~95,000 in core crate alone
- **Source files** — 218 Rust files in core
- **Providers** — 15+ LLM providers
- **Extensions** — 70+ via MCP ecosystem
- **Commits since Jan 2025** — 4,000+
- **Release cadence** — Roughly weekly (v1.18.0 through v1.31.0)
- **Contributors** — Active community with 50+ contributors

---

## Relationship to Standards

Goose implements or participates in:

- **MCP (Model Context Protocol)** — Tool, prompt, and resource exchange with external servers
- **ACP (Agent Client Protocol)** — Communication protocol between agent and UI (`sacp` crate)
- **OpenTelemetry** — Observability standard for tracing and metrics
- **OAuth 2.0 / RFC 8628** — Device code flow for provider authentication
- **CIMD (Client ID Metadata Document)** — OAuth client metadata standard

---

## Architecture Strengths

The Rust foundation gives Goose three concrete advantages: memory safety without garbage collection pauses, predictable latency from the lack of a runtime GC, and single-binary deployment with no runtime dependencies. The trait-based provider abstraction means adding a new LLM requires implementing one trait with a single mandatory method (`stream`). The streaming-first design with `BoxStream<AgentEvent>` ensures the UI never blocks on long-running operations. Session persistence in SQLite enables resuming interrupted work without data loss.

The layered inspection pipeline for tool calls — security patterns, egress checks, LLM-based adversary detection, user permissions, repetition detection — executes in priority order, with each layer able to approve, deny, or escalate to the next. This composable approach to safety allows adding new inspection layers without modifying existing ones.

The separation of the core `goose` crate from all UI and interface crates means the same agent engine powers the desktop app, CLI, HTTP API, and SDK with zero code duplication.

---

## Module Dependency Map

The internal module structure of `crates/goose/src/` reveals the dependency flow:

```
agents/
  ├── agent.rs           ← Central orchestrator, depends on everything below
  ├── extension.rs       ← Extension configuration types
  ├── extension_manager.rs ← Extension lifecycle, depends on mcp_client
  ├── mcp_client.rs      ← MCP protocol client
  ├── platform_extensions/ ← Built-in tools (developer, analyze, orchestrator...)
  ├── prompt_manager.rs  ← System prompt construction
  ├── reply_parts.rs     ← Streaming response assembly
  ├── retry.rs           ← Retry logic
  ├── tool_execution.rs  ← Tool dispatch
  ├── tool_confirmation_router.rs ← Permission confirmation delivery
  ├── subagent_handler.rs ← Sub-agent spawning
  └── types.rs           ← Shared types (FrontendTool, SessionConfig, etc.)

providers/
  ├── base.rs            ← Provider trait definition
  ├── mod.rs             ← Provider registry and factory
  ├── provider_registry.rs ← Dynamic provider registration
  ├── init.rs            ← Provider initialization from config
  ├── errors.rs          ← ProviderError enum
  ├── retry.rs           ← Provider-level retry logic
  ├── toolshim.rs        ← Tool calling emulation
  ├── canonical/         ← Cross-provider model mapping
  ├── declarative/       ← YAML-based provider definitions
  ├── formats/           ← Provider-specific message formats
  └── {anthropic,openai,google,ollama,...}.rs ← Individual providers

config/
  ├── base.rs            ← Config singleton, parameter access
  ├── extensions.rs      ← Extension configuration
  ├── permission.rs      ← Permission configuration
  ├── goose_mode.rs      ← Mode enum (Auto, SmartApprove, Chat, Manual)
  ├── paths.rs           ← Platform-specific directory paths
  └── migrations.rs      ← Config schema migrations

session/
  ├── session_manager.rs ← Session CRUD, SQLite backend
  ├── extension_data.rs  ← Extension state serialization
  ├── thread_manager.rs  ← Thread/conversation management
  └── chat_history_search.rs ← Full-text search

security/
  ├── security_inspector.rs ← Pattern-based detection
  ├── egress_inspector.rs   ← Data leak detection
  ├── adversary_inspector.rs ← LLM-based adversarial detection
  ├── scanner.rs            ← Prompt injection scanner
  ├── classification_client.rs ← ML classification service client
  └── patterns.rs           ← Regex pattern library

conversation/
  ├── message.rs         ← Message and MessageContent types
  └── mod.rs             ← Conversation type with validation
```

---

## Key Types and Their Relationships

```
Agent
  ├── AgentConfig (session_manager, permission_manager, goose_mode)
  ├── ExtensionManager (manages MCP extensions and their tools)
  ├── PromptManager (constructs system prompts)
  ├── RetryManager (tracks retry state)
  ├── ToolInspectionManager (chains inspectors)
  └── FinalOutputTool (structured output extraction)

Session
  ├── id: String (UUID)
  ├── working_dir: PathBuf
  ├── conversation: Option<Conversation>
  ├── extension_data: serde_json::Value
  ├── provider_name: Option<String>
  ├── model_config: Option<ModelConfig>
  └── goose_mode: Option<GooseMode>

Conversation
  └── messages: Vec<Message>
        └── Message
              ├── role: Role (User/Assistant)
              ├── content: Vec<MessageContent>
              │     ├── Text(String)
              │     ├── Thinking(ThinkingContent)
              │     ├── ToolRequest(ToolRequest)
              │     ├── ToolResponse(ToolResponse)
              │     ├── ActionRequired(ActionRequiredData)
              │     └── SystemNotification(...)
              └── metadata: serde_json::Value

Provider (trait)
  ├── stream() → MessageStream
  ├── complete() → (Message, ProviderUsage)
  ├── get_model_config() → ModelConfig
  └── generate_session_name() → String

ToolInspector (trait)
  ├── inspect() → Vec<InspectionResult>
  └── is_enabled() → bool
```

---

## Configuration Hierarchy

Configuration resolves in this priority order (highest to lowest):

1. **Session overrides** — Per-session settings stored in SQLite
2. **Environment variables** — `GOOSE_*` prefix
3. **User config** — `~/.config/goose/config.yaml`
4. **Defaults** — Hardcoded in source

Key configuration parameters:

| Parameter | Type | Default | Purpose |
|---|---|---|---|
| `GOOSE_PROVIDER` | String | — | Active LLM provider |
| `GOOSE_MODEL` | String | — | Model name |
| `GOOSE_MODE` | String | "auto" | Permission mode |
| `GOOSE_MAX_TURNS` | u32 | 1000 | Max tool call turns per reply |
| `GOOSE_TOOL_CALL_CUTOFF` | usize | auto | Tool pair summarization threshold |
| `GOOSE_AUTO_COMPACT_THRESHOLD` | f64 | 0.8 | Compaction trigger (% of context window) |
| `GOOSE_DISABLE_SESSION_NAMING` | bool | false | Skip async session naming |
| `GOOSE_DISABLE_KEYRING` | bool | false | Use file-based secret storage |
| `GOOSE_SHELL` | String | auto | Preferred shell for tool execution |
| `SECURITY_PROMPT_ENABLED` | bool | false | Enable security scanning |
| `SECURITY_PROMPT_CLASSIFIER_ENABLED` | bool | false | Enable ML classifier |

---

## Platform Paths

Goose uses platform-appropriate directories:

| Path | macOS | Linux | Windows |
|---|---|---|---|
| Config | `~/Library/Application Support/goose/` | `~/.config/goose/` | `%APPDATA%\goose\` |
| Data | `~/Library/Application Support/goose/` | `~/.local/share/goose/` | `%APPDATA%\goose\` |
| Cache | `~/Library/Caches/goose/` | `~/.cache/goose/` | `%LOCALAPPDATA%\goose\` |
| Secrets | Keychain | Secret Service | Credential Store |

The `config/paths.rs` module uses the `etcetera` crate for cross-platform path resolution.

---

## The Goose Apps System

Goose Apps (introduced in v1.24) are a packaging format for distributing agent capabilities:

- An App bundles an MCP server, configuration, and UI resources
- Apps appear in the extension browser with rich descriptions
- Apps can provide custom UI via MCPUI protocol
- The `mcp_app_proxy.rs` and `mcp_ui_proxy.rs` route app-specific traffic

Apps are distributed through the Goose extension marketplace and configured via the desktop app or CLI.

---

## The Sub-Agent System

Goose supports spawning sub-agents for task decomposition. The `subagent_execution_tool` module enables the main agent to delegate work to child agents:

- Each sub-agent has its own conversation context and provider connection
- Sub-agents can use a different model (e.g., a fast model for simple tasks)
- Configurable `max_turns` per sub-agent prevents runaway execution
- Results are reported back to the parent agent as tool call output
- The `orchestrator` platform extension coordinates multi-step workflows using sub-agents

The sub-agent pattern addresses the context window problem: a parent agent's context doesn't fill up with the details of a subtask. The sub-agent handles the subtask in its own context window, and only the result flows back to the parent.

---

## Telemetry and Observability Stack

Goose uses a layered observability approach:

### OpenTelemetry Integration
- Distributed tracing with session-scoped spans
- Metrics via OTLP exporter (configurable)
- Standard OTel environment variables for configuration
- Custom `tracing` layer that bridges Rust's `tracing` crate to OTel

### Performance Logging
- Gated behind a flag to avoid overhead when disabled
- Deduplicated `build_config_update` calls on first message
- Tracks operation durations (tool execution, LLM calls, compaction)

### Product Analytics (Opt-in)
- PostHog for usage analytics, gated behind `telemetry` Cargo feature
- Tracks: session creation, tool usage patterns, error rates, model usage
- Privacy-conscious: command names tracked, content is not

### LLM Observation
- Langfuse integration for detailed LLM call tracing (optional)
- Full request/response logging when `GOOSE_LLM_LOG_DIR` is set
- Useful for debugging prompt construction and tool call issues

---

## The Download Manager

The `download_manager.rs` (594 lines) handles downloading large files needed by the system:
- Local inference models (GGUF files from Hugging Face)
- Extension binaries
- Desktop app updates

Features:
- Progress tracking with ETA calculation
- Resume interrupted downloads
- Checksum verification
- Cancellation support via `CancellationToken`
- Rate limiting to avoid saturating bandwidth
