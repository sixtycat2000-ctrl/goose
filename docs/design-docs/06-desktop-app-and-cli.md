# 06 — Desktop App and CLI Interface

## Architecture Overview

Goose provides three user interface surfaces that all communicate with the same Rust core engine:

1. **Goose Desktop** — A native application built with Tauri v2, React frontend
2. **Goose CLI** — A terminal interface with a full TUI (Text User Interface)
3. **Goose Server** — An HTTP/WebSocket API for programmatic access

Each surface instantiates the same `Agent` struct from `crates/goose/` but configures it for its platform context. The desktop app uses `GoosePlatform::GooseDesktop`, the CLI uses `GoosePlatform::GooseCli`. This distinction controls feature availability (e.g., MCPUI support is desktop-only).

---

## Goose Desktop (goose2)

The next-generation desktop app lives in `ui/goose2/`. It's a Tauri v2 application with a React frontend.

### Tauri Backend

```
ui/goose2/src-tauri/
├── src/
│   ├── commands/      # Tauri IPC command handlers
│   ├── services/      # Background services
│   ├── types/         # Shared type definitions
│   ├── lib.rs         # Library entry point
│   └── main.rs        # Binary entry point
├── Cargo.toml
└── tauri.conf.json
```

The Tauri backend packages the goose binary and runs it as a child process. Communication happens via the Agent Client Protocol (ACP) — a standardized protocol for agent-to-UI communication. The desktop app starts `goose serve` as a subprocess and connects to it via ACP client.

Key integration points:
- The goose binary is packaged inside the Tauri app bundle
- `goose serve` runs as a background process
- The frontend communicates with the server via ACP over localhost
- Self-signed certificates are accepted for external goosed hosts

### React Frontend

```
ui/goose2/src/
├── app/              # Root app component
├── features/
│   ├── agents/       # Agent configuration and management
│   ├── chat/         # Main chat interface
│   ├── extensions/   # Extension browser and management
│   ├── home/         # Home/dashboard screen
│   ├── projects/     # Project management
│   ├── providers/    # Provider configuration
│   ├── sessions/     # Session list and management
│   ├── settings/     # App settings
│   ├── sidebar/      # Navigation sidebar
│   ├── skills/       # Skill management
│   └── status/       # Status bar and indicators
├── shared/
│   ├── api/          # API client layer
│   ├── context/      # React context providers
│   ├── hooks/        # Custom React hooks
│   ├── i18n/         # Internationalization
│   ├── lib/          # Utility libraries
│   ├── styles/       # CSS/style system
│   ├── theme/        # Theme management
│   ├── types/        # TypeScript types
│   └── ui/           # Reusable UI components
├── main.tsx          # Entry point
└── env.d.ts          # Environment types
```

### Feature Architecture

The frontend uses a feature-based directory structure where each feature encapsulates its components, hooks, and logic. This keeps related code together and makes the codebase navigable.

**Chat Feature** — The core interaction surface. Displays conversation messages, tool calls, results, and streaming responses. Handles:
- Message rendering (text, code blocks, images, thinking content)
- Tool call display with expandable results
- Inline system notifications (compaction, errors)
- Real-time streaming updates
- File attachment and image display

**Sidebar** — Navigation between sessions. Shows:
- Session list with search and filtering
- Activity indicators (loading states, error states)
- Session creation and deletion
- Drag-and-drop reordering
- Context window usage display

**Extensions** — Extension management UI:
- Browse available extensions
- Enable/disable extensions per session
- Configure extension settings
- View extension status

**Settings** — Application configuration:
- Provider selection and API key configuration
- Model selection
- Goose mode configuration
- Theme preferences
- Response style settings

### IPC and Communication

The frontend communicates with the Rust backend through:

1. **ACP (Agent Client Protocol)** — Primary channel for agent operations
   - Session management (create, resume, delete)
   - Message sending and receiving
   - Tool approval/denial
   - Extension management

2. **Tauri IPC** — Direct commands for native operations
   - File system access
   - Window management
   - System notifications
   - Deep link handling

The ACP protocol uses the `sacp` crate (Symposium ACP), providing a standardized API between agent and UI. This protocol is versioned independently from the goose core.

### State Management

The frontend uses React Context and hooks for state management. Key contexts:

- **Session context** — Current active session, messages, streaming state
- **Agent context** — Agent configuration, provider, model
- **Extension context** — Loaded extensions, available tools
- **Settings context** — User preferences and configuration

---

## Goose CLI

The CLI provides two modes: a full TUI (Text User Interface) and a headless mode for scripting.

### CLI Architecture

```
crates/goose-cli/src/
├── bin/              # Binary entry points
├── commands/         # Subcommand handlers
│   ├── configure.rs  # Provider/model configuration
│   ├── doctor.rs     # Diagnostics and health checks
│   ├── gateway.rs    # API gateway mode
│   ├── info.rs       # System information
│   ├── project.rs    # Project management
│   ├── recipe.rs     # Recipe execution
│   ├── schedule.rs   # Scheduled task management
│   ├── session.rs    # Session management
│   ├── term.rs       # Terminal/TUI mode
│   └── update.rs     # Self-update
├── recipes/          # Recipe handling
├── scenario_tests/   # Scenario test runner
├── session/          # Session management for CLI
├── cli.rs            # CLI definition (clap)
├── logging.rs        # Logging setup
├── main.rs           # Entry point
├── project_tracker.rs # Project tracking
└── signal.rs         # Signal handling
```

### CLI Subcommands

The CLI uses `clap` with derive macros for argument parsing:

| Command | Purpose |
|---|---|
| `goose` (default) | Start TUI session |
| `goose configure` | Set up provider, model, extensions |
| `goose session` | Manage sessions (list, resume, delete) |
| `goose recipe` | Execute a recipe |
| `goose schedule` | Manage scheduled recipes |
| `goose doctor` | Run diagnostics |
| `goose update` | Update goose binary |
| `goose info` | Display system information |
| `goose project` | Project management |

### TUI (Terminal User Interface)

The TUI is built with `ratatui` (formerly `tui-rs`) and runs in the terminal. It provides:

- Full conversation view with syntax highlighting
- Inline tool call display
- Input area with history and editing
- Status bar with model info and token usage
- Extension management screen
- Session switching

The TUI communicates with the agent through the same `Agent` struct, but runs entirely in-process. The event loop:

1. Render current state to terminal
2. Poll for user input (keyboard events)
3. Poll for agent events (messages, tool results)
4. Handle both concurrently using tokio::select!

### Headless Mode

For scripting and automation, goose supports headless execution:
- Pipe input: `echo "explain this code" | goose`
- Recipe execution: `goose recipe my-recipe.yaml`
- Scheduled execution: cron-based recipe runner

In headless mode, tool approval follows the configured goose mode. In `Auto` mode, tools execute without user interaction. The `--max-turns` flag limits autonomous operation.

### Signal Handling

The CLI handles Unix signals gracefully:
- SIGINT (Ctrl+C) — Cancels current operation, preserves session
- SIGTERM — Clean shutdown
- The `signal.rs` module sets up signal handlers using tokio's signal API

The cancellation token pattern (`CancellationToken`) propagates through the agent loop, allowing clean termination at any point in the tool execution pipeline.

---

## Goose Server (HTTP API)

The HTTP server exposes goose via REST and WebSocket endpoints.

### Server Architecture

```
crates/goose-server/src/
├── routes/           # API route handlers
│   ├── agent.rs      # Agent operations
│   ├── reply.rs      # Message/reply streaming
│   ├── session.rs    # Session CRUD
│   ├── session_events.rs # Server-sent events
│   ├── config_management.rs # Configuration API
│   ├── setup.rs      # Provider setup flow
│   ├── features.rs   # Feature flags
│   ├── gateway.rs    # API gateway
│   ├── recipe.rs     # Recipe management
│   ├── schedule.rs   # Schedule management
│   ├── status.rs     # Health/status
│   ├── telemetry.rs  # Telemetry endpoints
│   ├── action_required.rs # Tool approval API
│   ├── prompts.rs    # Prompt management
│   ├── dictation.rs  # Voice dictation
│   ├── sampling.rs   # Token sampling config
│   ├── local_inference.rs # Local model support
│   ├── mcp_app_proxy.rs # MCP app proxy
│   ├── mcp_ui_proxy.rs  # MCP UI proxy
│   ├── tunnel.rs     # Tunnel support
│   └── templates/    # Response templates
├── bin/              # Server binary
├── commands/         # Server commands
├── tunnel/           # Tunnel infrastructure
├── auth.rs           # Authentication
├── configuration.rs  # Server configuration
├── error.rs          # Error types
├── openapi.rs        # OpenAPI spec generation
├── session_event_bus.rs # Event distribution
├── state.rs          # Server state management
└── tls.rs            # TLS configuration
```

### Key API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/sessions` | POST | Create new session |
| `/sessions/{id}` | GET | Get session details |
| `/sessions/{id}/reply` | POST | Send message, get streaming response |
| `/sessions/{id}/extensions` | GET/POST | Manage extensions |
| `/sessions/{id}/tools` | GET | List available tools |
| `/config` | GET/PUT | Read/update configuration |
| `/setup/providers` | GET | List available providers |
| `/extensions` | GET | List available extensions |
| `/status` | GET | Health check |
| `/action-required` | POST | Submit tool approval |

### Streaming Responses

The `/reply` endpoint returns streaming responses using Server-Sent Events (SSE). Each event carries an `AgentEvent`:

```
event: message
data: {"type": "Message", "content": [...]}

event: mcp_notification
data: {"type": "McpNotification", ...}

event: history_replaced
data: {"type": "HistoryReplaced", "messages": [...]}
```

### Session Event Bus

The `SessionEventBus` distributes agent events to connected clients. Multiple clients can subscribe to the same session, enabling scenarios where:
- The desktop app and CLI connect to the same session
- External tools monitor agent activity
- Multiple UI components react to the same events

### Authentication and Security

The server supports:
- Local-only binding (default) — only accessible from localhost
- TLS with self-signed certificate support
- Tunnel support for remote access
- Authentication middleware for production deployments

### OpenAPI Specification

The server auto-generates OpenAPI documentation using `utoipa`. The spec is available at `/openapi.json` and documents all endpoints, request/response types, and error codes.

---

## TypeScript SDK

The SDK lives in `ui/sdk/` and provides a TypeScript/JavaScript API for interacting with goose.

### SDK Architecture

The SDK wraps the HTTP API with a typed client:

```typescript
// Conceptual structure
class GooseClient {
  async createSession(config): Promise<Session>
  async reply(sessionId, message): AsyncIterable<AgentEvent>
  async listExtensions(): Promise<Extension[]>
  async addExtension(sessionId, extension): Promise<void>
  async configureProvider(provider, config): Promise<void>
}
```

The SDK handles:
- Connection management
- Event stream parsing
- Type-safe request/response
- Error handling and retries

---

## Cross-Surface Design Decisions

### Shared Core

All three surfaces (desktop, CLI, server) share the same `Agent` implementation. The `AgentConfig` struct parametrizes the agent for each surface:

```rust
pub struct AgentConfig {
    pub session_manager: Arc<SessionManager>,
    pub permission_manager: Arc<PermissionManager>,
    pub scheduler_service: Option<Arc<dyn SchedulerTrait>>,
    pub goose_mode: GooseMode,
    pub disable_session_naming: bool,
    pub goose_platform: GoosePlatform,
}
```

The `goose_platform` field controls platform-specific behavior:
- `GooseDesktop` — Enables MCPUI tools, uses ActionRequired permissions
- `GooseCli` — Disables MCPUI, uses inline permissions

### Permission Handling

Each surface handles tool permissions differently:

**Desktop** — Shows a modal dialog for tool approval, sends response via ACP
**CLI** — Prompts inline in the terminal
**Server** — Returns tool approval requests via SSE, waits for POST to `/action-required`

The `ToolConfirmationRouter` abstracts this difference. Each surface registers how it handles confirmations, and the router delivers approval/denial responses back to the agent loop.

### Event Distribution

Agent events follow this path in each surface:

**Desktop**: Agent → ACP → Tauri → React state update
**CLI**: Agent → tokio channel → TUI event loop → terminal render
**Server**: Agent → SessionEventBus → SSE → HTTP client

All three paths start from the same `BoxStream<AgentEvent>` returned by `Agent::reply()`.

---

## Extension Management Across Surfaces

### Desktop Extension UI

The desktop app provides a full extension management interface:
- Browse extension library
- Install/uninstall extensions
- Configure extension settings per session
- View extension status and logs
- Extension settings page with context panel widget

### CLI Extension Management

In the CLI, extensions are managed through:
- `goose configure` — Interactive extension setup
- The TUI extension management screen
- Configuration file editing (`~/.config/goose/config.yaml`)

### Server Extension API

The server exposes REST endpoints for extension management:
- `GET /extensions` — List all available extensions
- `POST /sessions/{id}/extensions` — Add extension to session
- `DELETE /sessions/{id}/extensions/{name}` — Remove extension
- `GET /sessions/{id}/extensions` — List session extensions

---

## Session Display

### Chat Messages

Messages are rendered differently based on `MessageContent` type:

| Content Type | Desktop | CLI | Server |
|---|---|---|---|
| Text | Markdown with syntax highlighting | ANSI-formatted text | JSON |
| Thinking | Collapsible thinking block | Hidden by default | JSON |
| ToolRequest | Expandable tool card | Inline with arguments | JSON |
| ToolResponse | Expandable result | Inline with output | JSON |
| SystemNotification | Inline banner | Status line | JSON event |
| Image | Inline image preview | File path | Base64 |
| ActionRequired | Approval modal | Inline prompt | SSE event |

### Context Window Display

Both desktop and CLI show context window usage in the status bar. The metric comes from the `TokenCounter` which tracks token usage across the conversation, including:
- System prompt tokens
- Message tokens
- Tool definition tokens
- Cache token savings

---

## Deep Linking

The desktop app supports deep links for:
- Recipe execution: `goose://recipe/{name}`
- Session resume: `goose://session/{id}`
- Provider setup: `goose://setup/{provider}`

Deep links are handled by the Tauri backend and routed to the appropriate feature module.

---

## The `/edit` Command

The CLI supports an `/edit` command for on-demand prompt editing. This opens the user's `$EDITOR` with the current prompt, allowing complex multi-line input. The edited content is then sent as the message.

---

## The Configure Command

The `goose configure` command handles provider and model setup through an interactive flow:

1. Select a provider from the registry
2. Enter API key or initiate OAuth flow
3. Select a model (fetched from the provider's API or canonical registry)
4. Configure extensions
5. Set goose mode

The configuration is persisted to `~/.config/goose/config.yaml` and the API key to the platform keychain. The command uses `cliclack` for interactive prompts with proper terminal formatting.

For non-interactive environments, configuration can be set via environment variables:
- `GOOSE_PROVIDER` — Provider name
- `GOOSE_MODEL` — Model name
- `GOOSE_API_KEY` — API key (fallback when keychain unavailable)

---

## The Doctor Command

`goose doctor` runs diagnostics to identify setup issues:

1. Check provider configuration (API key present, provider reachable)
2. Check model availability (model exists in provider's catalog)
3. Check extension health (all configured extensions loadable)
4. Check file system permissions (working directory accessible)
5. Check network connectivity (provider API reachable)
6. Report findings with suggested fixes

The doctor command is the first troubleshooting step for user-reported issues. It outputs a structured report that can be shared in bug reports.

---

## The Gateway Command

`goose gateway` starts a local API gateway that proxies requests to the goose server. This enables:
- Custom tool integration via HTTP webhooks
- Third-party application integration
- Development and testing of new UI surfaces

The gateway handles authentication, rate limiting, and request routing.

---

## The Update Command

`goose update` performs a self-update of the goose binary:

1. Check the latest version from GitHub releases
2. Download the new binary for the current platform
3. Verify the binary with Sigstore/SLSA provenance (#7818)
4. Replace the current binary atomically
5. Restart the process with the new version

The update command uses atomic file replacement to avoid corruption if the update is interrupted. On macOS and Linux, it replaces the binary in-place. On Windows, it uses a rename-and-replace strategy.

---

## Project Tracking

The CLI includes a `project_tracker.rs` that monitors the user's working directory:

1. Detects the project type (git repo, language, framework)
2. Tracks recently modified files
3. Provides project context to the agent
4. Notifies the agent when the project state changes

This information feeds into the `moim` system that injects dynamic context before each LLM call.

---

## Recipe Management

Recipes can be managed through the CLI:

```bash
# List available recipes
goose recipe list

# Execute a recipe
goose recipe run my-recipe.yaml

# Execute with parameters
goose recipe run code-review.yaml --param target=src/main.rs

# Create a recipe from the current session
goose recipe save my-recipe --from-session <session-id>
```

The recipe system supports:
- YAML and markdown recipe formats
- Template variables with default values
- Sub-recipes (recipes that call other recipes)
- Scheduled execution via `goose schedule`

---

## Scheduled Recipes

The scheduler (`crates/goose/src/scheduler.rs`, 1,193 lines) enables recurring recipe execution:

```bash
# Schedule a daily code review
goose schedule add "0 9 * * *" code-review.yaml

# List scheduled recipes
goose schedule list

# Remove a schedule
goose schedule remove <schedule-id>
```

The scheduler uses `tokio-cron-scheduler` for cron expression parsing and execution. Scheduled jobs:
- Persist across restarts (stored in `~/.config/goose/schedule.json`)
- Have configurable max turns and timeout
- Create a new session for each execution
- Send results via configured notification channels

---

## Scenario Tests

The CLI includes a scenario testing framework (`scenario_tests/`) for evaluating agent behavior:

1. Define a scenario (input message, expected tool calls, expected outcomes)
2. Run the scenario against the configured provider
3. Compare actual behavior to expectations
4. Report pass/fail results

This framework enables regression testing of agent behavior across provider and model changes.

---

## Signal Handling and Graceful Shutdown

The CLI's `signal.rs` module handles interrupt signals:

```rust
// SIGINT (Ctrl+C) handling:
// 1st press: Cancel current tool execution
// 2nd press: Force stop the agent loop
// 3rd press: Force exit the process
```

The `CancellationToken` from `tokio_util` propagates through the entire agent pipeline:
- The LLM stream stops generating
- Tool execution is cancelled mid-operation
- Partial results are saved to the session
- The UI displays a "cancelled" status

This multi-level cancellation ensures the user always has a way to stop the agent, even during long-running tool operations.

---

## Logging Infrastructure

Both the CLI and server configure structured logging:

```
crates/goose-cli/src/logging.rs
crates/goose-server/src/logging.rs
```

Log output follows the `tracing` framework with structured fields:
- `session.id` — Session identifier
- `gen_ai.request.model` — Model being used
- `tool` — Tool name being executed
- `duration_ms` — Operation duration

Logs are written to:
- `~/.config/goose/logs/` — Application logs
- `~/.config/goose/llm_logs/` — LLM request/response logs (when enabled)

LLM logging captures full request and response payloads for debugging prompt issues. This is disabled by default for privacy.

---

## Design Analysis

The three-surface architecture works because all surfaces share the same Rust core. Adding a new UI requires only implementing the surface-specific layer (IPC, rendering, permissions) while reusing the entire agent engine. The ACP protocol provides a clean contract between agent and UI, making it possible to swap or add surfaces without modifying core logic.

The Tauri v2 choice for the desktop app gives native performance (Rust backend) with web-flexibility (React frontend), while keeping the binary small compared to Electron. The CLI's ratatui-based TUI provides a rich terminal experience without requiring a graphical environment.

The server's SSE-based streaming with `SessionEventBus` supports multiple concurrent clients watching the same session — a capability that enables monitoring, debugging, and multi-tool workflows.

The self-update mechanism with Sigstore/SLSA provenance verification is a security best practice. Users can verify that the binary they downloaded was built by the project's CI pipeline and hasn't been tampered with. This is rare among developer tools and demonstrates the project's commitment to supply chain security.
