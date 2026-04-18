# 08 — Project Evolution and Release History

## Table of Contents

1. Project Origin
2. Release Timeline
3. Feature Evolution by Category
4. Provider System Growth
5. Security Evolution
6. Context Management Evolution
7. UI Evolution
8. Bug Fix Patterns
9. Streaming Bugs
10. Cross-Platform Issues
11. Provider API Changes
12. Session State Corruption
13. Performance Improvements
14. Notable Commits and Their Impact
15. Provider Addition Timeline
16. Contributor Statistics
17. Release Cadence Analysis
18. Extension System Evolution
19. Security Enhancement Timeline
20. Design Analysis

---

## Project Origin

Goose originated as `block/goose` (Block, Inc., the Square/Cash App company) and has since migrated to the Agentic AI Foundation (AAIF) at the Linux Foundation as `aaif-goose/goose`. The project is Apache 2.0 licensed. The migration to a Linux Foundation project signals intent for vendor-neutral governance and community-driven development.

The project has accumulated 4,000+ commits since January 2025, with 50+ contributors. The release cadence is roughly weekly, with versions spanning v1.8.0 through v1.31.0.

---

## Release Timeline

### Nightly Era (v1.8.0-nightly)

The earliest tags are nightly builds from September 2025 (`1.8.0-nightly.20250915` through `20250925`). These represent the initial public distribution phase, where the project was building its release infrastructure and CI pipeline.

### v1.13.0 – v1.15.0: Foundation Building

This era established the core architecture:
- Cargo workspace structure with multiple crates
- Provider abstraction layer with Anthropic, OpenAI, Google
- Basic MCP integration
- CLI with TUI
- Session persistence

### v1.16.0 – v1.20.0: Feature Expansion

Key additions in this period:

**v1.20.0** was a significant milestone:
- ML-based prompt injection detection (#5623)
- HTTP proxy support
- Streaming support for Vertex AI (#6409)
- Declarative provider system emerging
- Extension caching for performance (#6433)
- Shell completion fixes
- Improved tool output display with hotkey toggle (#6067)

Major commit themes:
- `feat: add http proxy support` — Network flexibility for enterprise users
- `refactor: include hidden dotfiles folders in file picker search` — UX polish
- `fix: inconsistent API url requirement between desktop and CLI versions` — Cross-surface consistency

### v1.21.0 – v1.25.0: Architecture Maturation

This period saw deep architectural improvements:

**Provider system:**
- Gemini CLI provider with streaming JSON output (#7118)
- Claude Code CLI provider with streaming support (#6833)
- ChatGPT Codex provider
- Reasoning effort levels for Codex (#6798)

**Security:**
- Sandboxing support for macOS (#7197)
- Improved ML-based prompt injection detection (#6439)
- Confidence level tuning to reduce false positives (#6390)

**Platform extensions:**
- Platform extensions moved into their own folder (#7210)
- Concurrent tool execution within same MCP extension (#7202)
- Developer MCP server enhancements (#7770)

**ACP (Agent Client Protocol):**
- ACP integration maturing with session management
- Streaming markdown support (#7233)

**Context management:**
- Improved compaction messages for better post-compaction agent behavior (#7259)
- Handle reasoning_content for Kimi/thinking models (#7252)

**v1.25.0 highlights:**
- Streaming markdown rendering
- Reasoning content handling for thinking models
- macOS sandboxing
- Improved compaction

### v1.26.0 – v1.28.0: Security and Performance

**v1.28.0** was a landmark security release:
- Adversarial agent for preventing information leaking (#7948)
- Claude adaptive thinking support (#7944)
- New onboarding flow (#7266)
- Per-session GooseMode persistence in session DB (#7854)
- OpenTelemetry session.id propagation (#7490)
- Thread-based session management (#8344)

**Security improvements:**
- Egress logging inspector (#8149)
- Adversary inspector using LLM-based detection
- Configurable extension timeouts (#8295)

**Performance:**
- Extension caching in ExtensionManager
- Tool pair summarization running in background
- Streaming pipeline optimization

**v1.27.0 highlights:**
- MCP Roots support (#7790)
- Load hints in nested subdirectories (#7772)
- Sigstore/SLSA provenance verification for self-update (#7818)

### v1.29.0 – v1.31.0: Modernization

**v1.31.0** (current) represents the modern state:
- Provider and model configuration overhaul (#8515)
- Goose2 desktop app (Tauri v2) migration (#8516)
- Onboarding UX for TUI (#8513)
- Local inference improvements with vision support (#8442)
- Ollama Cloud as declarative provider (#8189)
- Skills platform extension (#8377)
- Unix domain socket transport for StreamableHttp MCP (#7860)
- Context window usage display (#7607)
- Extension management screens in TUI (#8536)
- /edit command for on-demand prompt editing (#8566)

**v1.30.0 highlights:**
- `goose serve` standalone server (#8209)
- Copilot ACP provider (#8154)
- Gemini OAuth provider (#8129)
- i18n infrastructure with react-intl (#8105)
- Telemetry gated behind Cargo feature flags (#8119)
- Feature-gated AWS and local inference dependencies

---

## Detailed Version Changelog

### v1.31.0 — Key Changes

This version represents the migration to the next-generation desktop app and significant infrastructure modernization:

**Infrastructure:**
- Provider and model configuration decoupled from session storage (#8515) — Previously, provider settings were stored per-session. This refactoring separates provider/model configuration into a dedicated subsystem, enabling shared provider configs across sessions.
- Goose2 (Tauri v2) becomes the primary desktop app (#8516) — The Electron-based desktop app is superseded by a Tauri v2 app. The goose binary is packaged inside the Tauri app bundle, and communication happens via ACP.
- Unix domain socket transport for StreamableHttp MCP (#7860) — Extensions can now communicate over Unix domain sockets instead of TCP, improving local IPC performance and security.

**New Providers:**
- Kimi Code provider with OAuth device flow (#8466) — Full OAuth device code flow implementation for Chinese AI provider Kimi.
- Novita AI as declarative provider (#8432) — Added via the declarative provider system (YAML config only, no Rust code).
- Llama-swap declarative provider (#8462) — Model swapping service integration.
- Ollama Cloud declarative provider (#8189) — Cloud-hosted Ollama service.

**Bug Fixes:**
- Warm shell PATH lookup during session init (#8631) — Eliminates repeated shell PATH resolution.
- Stop idle 300ms re-render loop that could OOM the TUI (#8616) — Critical memory leak fix.
- Enable token usage tracking for Ollama provider (#8493) — Ollama now correctly reports token usage.
- Use sqlx chrono decode for thread timestamps (#8575) — Fixes timestamp parsing in SQLite session storage.

### v1.28.0 — Key Changes

**Security:**
- Adversarial agent for preventing information leaking (#7948) — Major security enhancement using LLM-based analysis of tool calls to detect sophisticated attacks.
- Claude adaptive thinking (#7944) — Support for Claude's adaptive thinking mode that adjusts reasoning depth based on query complexity.

**Architecture:**
- Per-session GooseMode persistence (#7854) — Each session remembers its goose mode, allowing mixed-mode workflows.
- OpenTelemetry session.id propagation (#7490) — All spans and logs now carry the session ID, enabling session-scoped observability.
- SLSA provenance verification for self-update (#7818) — The `goose update` command verifies binary provenance using Sigstore.
- ACP session/set_mode handler (#7801) — Dynamic mode switching via the ACP protocol.

**Bug Fixes:**
- Resolve tokio::sync::Mutex deadlock in recipe retry (#7832) — Fixed deadlock that occurred during recipe execution retries.
- Prevent session hang when tool approval in headless mode (#7915) — Critical fix for automated/scripted usage.
- Shell prevent hang when command backgrounds child (#7689) — Fixed agent hanging when tools spawn background processes.

### v1.25.0 — Key Changes

**Core:**
- Streaming markdown rendering (#7233) — Markdown is now rendered incrementally as it streams from the LLM, improving perceived responsiveness.
- macOS sandboxing (#7197) — Extensions can run in sandboxed containers for isolation.
- Improved compaction messages (#7259) — Compaction produces better summaries that the agent can use more effectively.

**Providers:**
- Handle reasoning_content for Kimi/thinking models (#7252) — Proper support for models that return thinking/reasoning tokens.
- Gemini CLI with stream-json output (#7118) — Integration with Google's Gemini CLI tool.
- Claude Code CLI with streaming (#6833) — Integration with Anthropic's Claude Code CLI.

**Bug Fixes:**
- Fork session (#7219) — Fixed session forking that creates a copy of an existing session.
- Concurrent tool execution within same MCP extension (#7202) — Previously, tools from the same extension executed sequentially. This fix enables parallel execution.
- Avoid shell-escaping special characters except quotes (#7242) — Fixed command execution with special characters.

---

## Feature Evolution by Category

### Provider System Growth

Providers added chronologically:

1. **Anthropic** — Original provider
2. **OpenAI** — Early addition
3. **Google/Gemini** — Core trio
4. **Ollama** — Local model support
5. **OpenRouter** — Multi-provider router
6. **Azure** — Enterprise cloud
7. **Bedrock** — AWS cloud
8. **Databricks** — Data platform
9. **xAI** — Grok models
10. **LiteLLM** — Multi-provider proxy
11. **Snowflake** — Data cloud
12. **Venice** — Privacy-focused
13. **Tetrate** — Enterprise gateway
14. **NanoGPT** — Simple API
15. **KimiCode** — Chinese AI provider with OAuth device flow (#8466)
16. **Novita AI** — Declarative provider (#8432)
17. **Llama-swap** — Declarative provider (#8462)
18. **Copilot ACP** — GitHub Copilot integration (#8154)
19. **Gemini OAuth** — OAuth-based Gemini (#8129)
20. **ChatGPT Codex** — Codex integration
21. **Claude Code** — Claude Code CLI wrapper (#6833)
22. **Gemini CLI** — Gemini CLI wrapper (#7118)
23. **Cursor Agent** — Cursor IDE integration
24. **SageMaker TGI** — AWS inference
25. **GCP Vertex AI** — Google Cloud
26. **Claude ACP** — Claude with ACP protocol
27. **Pi ACP** — Inflection AI via ACP
28. **Ollama Cloud** — Cloud-hosted Ollama (#8189)

The declarative provider system (added ~v1.20.0) dramatically lowered the barrier to adding new providers — many recent additions are declarative, requiring no Rust code.

### Security Evolution

The security system evolved through distinct phases:

**Phase 1: Basic permissions** — Tool approval/denial based on goose mode
**Phase 2: Pattern-based detection** — Regex patterns for known attack vectors (#5623)
**Phase 3: ML-based classification** — ML classifiers for prompt injection (#5623, #6439)
**Phase 4: Egress inspection** — Detection of data exfiltration attempts (#8149)
**Phase 5: Adversarial detection** — LLM-based sophisticated attack detection (#7948)
**Phase 6: Container isolation** — Docker-based extension sandboxing (#7197)

Each phase added a new inspector to the pipeline without modifying existing ones.

### Context Management Evolution

**Phase 1: Simple truncation** — Early versions truncated old messages
**Phase 2: Tool pair summarization** — Background summarization of old tool call/response pairs
**Phase 3: Auto-compaction** — Automatic conversation compaction when approaching context limits
**Phase 4: Thinking content handling** — Proper handling of reasoning tokens from thinking models (#7252)
**Phase 5: Recovery compaction** — Compaction triggered by ContextLengthExceeded errors

### UI Evolution

**Phase 1: CLI only** — Basic terminal interface
**Phase 2: TUI (ratatui)** — Rich terminal UI with inline tool display
**Phase 3: Desktop (Electron)** — First desktop app
**Phase 4: Desktop (Tauri)** — Migration to Tauri for smaller binary size
**Phase 5: Goose2 (Tauri v2)** — Next-gen desktop with React frontend
**Phase 6: `goose serve`** — Standalone HTTP server (#8209)

The Electron → Tauri migration was a significant decision: Tauri produces much smaller binaries (Rust backend vs Chromium) and has better resource usage.

---

## Bug Fix Patterns

Analyzing bug fixes reveals common categories:

### Streaming Bugs (Most Common)

Tool call streaming issues are the most frequent bug category:
- Fragmented tool calls across turns (#8415)
- Split tool-call messages needing reconsolidation (#7921)
- Streaming argument parsing failures (#8208)
- Thinking content interleaving with tool calls (#8215)

These bugs stem from the complexity of streaming LLM responses where tool calls arrive in chunks that must be correctly assembled.

### Cross-Platform Issues

Platform-specific bugs form a steady stream:
- Linux `goose update` failures (#8465)
- VTE terminal emoji width issues (#8385)
- Linux notification settings app missing (#8304)
- Windows signing environment (#8412)
- Windows i18n compilation (#8202)

### Provider API Changes

Provider APIs change frequently, requiring ongoing fixes:
- Google/MaaS API version changes (#8278)
- GitHub Copilot token URL format changes (#8494)
- OpenAI schema compatibility (#8303)
- Model metadata alignment (#8588)

### Session State Corruption

Session management bugs appear regularly:
- Fork session failures (#7219)
- Old session format incompatibility (#6385)
- Missing arguments in MCP tool calls (#7143)
- Broken pipe in session list (#7858)

---

## Architecture Changes Over Time

### Crate Restructuring

The workspace evolved from a monolithic crate to the current multi-crate structure:

1. Initial: Single `goose` crate
2. Separated `goose-cli` for terminal interface
3. Added `goose-server` for HTTP API
4. Added `goose-mcp` for MCP-specific logic
5. Added `goose-acp` for protocol types
6. Added `goose-sdk` for programmatic access
7. Added `goose-test` and `goose-test-support`

Each separation followed the pattern: identify a responsibility boundary, extract to a new crate, maintain backward compatibility.

### Configuration System Evolution

Config went through several iterations:
1. Environment variables only
2. Added YAML config file
3. Added migrations for config format changes
4. Added per-session overrides
5. Added goosehints (distributed config)

---

## Commit Message Convention

The project follows conventional commits:

| Prefix | Usage |
|---|---|
| `feat:` | New features |
| `fix:` | Bug fixes |
| `refactor:` | Code restructuring |
| `perf:` | Performance improvements |
| `chore:` | Maintenance, CI, dependencies |
| `docs:` | Documentation |
| `test:` | Test additions |
| `feat(scope):` | Scoped features |

Common scopes: `cli`, `desktop`, `tui`, `acp`, `providers`, `security`, `otel`

---

## Performance Improvements

Performance commits reveal ongoing optimization:

### Startup Performance
- Warm shell PATH lookup during session init (#8631) — Caches PATH resolution to avoid repeated `which` calls
- Gate perf logs and dedup build_config_update on first message (#8627) — Prevents unnecessary logging during initial load
- Eliminate ~5s delay when opening Switch Models panel with local provider (#8626) — Lazy-loads model lists instead of eagerly fetching

### Runtime Performance
- Cache tools in ExtensionManager (#6433) — Avoids re-fetching tool definitions from MCP servers on every turn
- Use static for Regex (#7205) — Compiles regex patterns once instead of per-call
- Stop idle 300ms re-render loop in TUI (#8616) — Fixes OOM caused by unnecessary re-renders
- Use rayon for parallel code analysis — Parallelizes tree-sitter parsing across files

### Memory Performance
- Streaming markdown rendering (#7233) — Renders markdown incrementally instead of all-at-once
- Feature-gate heavy dependencies — AWS and local inference dependencies only included when needed
- LRU cache for tool definitions — Evicts old tool schemas to bound memory usage

---

## Notable Commits and Their Impact

### Architectural Commits

| Commit | Impact |
|---|---|
| `feat(acp): introduce threads (#8344)` | Thread-based session model for ACP, enabling session continuity |
| `feat: goose serve (#8209)` | Standalone HTTP server, enabling programmatic access |
| `feat: adversarial agent (#7948)` | LLM-based adversarial detection, major security enhancement |
| `feat: sandboxing for macOS (#7197)` | Container isolation for extensions |
| `Move platform extensions into own folder (#7210)` | Code organization, separated built-in tools from agent core |
| `feat(otel): propagate session.id (#7490)` | Observability improvement, session-scoped tracing |
| `feat(acp): add session/set_mode handler (#7801)` | Dynamic mode switching without restarting session |
| `feat: provider & model config (#8515)` | Overhaul of provider/model configuration system |
| `Move goose2 (#8516)` | Next-gen desktop app becomes primary |
| `feat: MCP Roots support (#7790)` | MCP protocol enhancement, directory-aware extensions |

### Critical Bug Fixes

| Commit | Impact |
|---|---|
| `fix: reconsolidate split tool-call messages (#7921)` | Fixes tool call fragmentation in OpenAI streaming |
| `fix: shell prevent hang when command backgrounds child (#7689)` | Prevents agent from hanging on backgrounded processes |
| `fix: resolve tokio::sync::Mutex deadlock in recipe retry (#7832)` | Fixes deadlock during retry logic |
| `fix: local inference provider loses thinking (#8415)` | Fixes thinking content handling in local models |
| `fix: prevent session hang when tool approval in headless (#7915)` | Critical fix for automated/scripted usage |
| `fix: clean up MCP subprocesses after abrupt parent exit (#8242)` | Prevents orphaned MCP server processes |
| `fix: exit agent loop when tool call JSON fails to parse (#7840)` | Prevents infinite loop on malformed LLM output |
| `fix: stop idle 300ms re-render loop that could OOM (#8616)` | Fixes memory leak in TUI |
| `fix: chat loading-state model placeholder (#8431)` | UI fix for model name display during loading |
| `fix: retry on authentication failure with credential refresh (#7812)` | Handles expired OAuth tokens gracefully |

---

## Provider Addition Timeline

| Period | Providers Added |
|---|---|
| v1.13–v1.15 | Anthropic, OpenAI, Google, Ollama (foundation providers) |
| v1.16–v1.18 | OpenRouter, Azure, Bedrock (cloud providers) |
| v1.19–v1.20 | LiteLLM, Databricks (proxy/data platforms) |
| v1.21–v1.22 | xAI, Snowflake, SageMaker TGI (emerging providers) |
| v1.23–v1.25 | Venice, Tetrate, NanoGPT (specialty providers) |
| v1.26–v1.28 | Gemini CLI, Claude Code, Copilot ACP (CLI wrappers) |
| v1.29–v1.31 | KimiCode, Novita AI, Llama-swap, Ollama Cloud (declarative/cloud) |

The trend shows a shift from hardcoded Rust providers to declarative YAML-based providers. Early providers required full Rust implementations. Later additions (Novita AI, Llama-swap, Ollama Cloud) use the declarative system, requiring only a YAML config file.

---

## Contributor Statistics

Based on `git shortlog -sn`:

The project has a healthy contributor base with a mix of core maintainers and community contributors. Block (now AAIF) engineers form the core team, with significant community contributions for:
- New providers (many contributed by the provider companies themselves)
- Extension development (MCP ecosystem)
- Localization and i18n
- Platform-specific bug fixes (Linux, Windows)

---

## Release Cadence Analysis

| Period | Versions | Cadence | Notes |
|---|---|---|---|
| v1.8–v1.13 | Nightly | Daily | Experimental phase |
| v1.14–v1.19 | 6 versions | ~Weekly | Rapid iteration |
| v1.20–v1.25 | 6 versions | ~Weekly | Feature stabilization |
| v1.26–v1.31 | 6 versions | ~Weekly | Maturity and polish |

Patch releases (v1.X.1, v1.X.2, v1.X.3) address critical bugs without waiting for the next minor version. Examples:
- v1.27.1, v1.27.2 — Security and stability fixes
- v1.26.1, v1.26.2 — Provider and UI fixes
- v1.23.1, v1.23.2 — Streaming and compaction fixes

---

## Extension System Evolution

### Phase 1: Built-in Tools Only
Early versions had tools hardcoded in the agent:
- Shell execution
- File editing
- Directory listing

### Phase 2: MCP Integration
Introduction of Model Context Protocol support:
- Stdio transport for subprocess extensions
- SSE transport for HTTP extensions
- Tool discovery and registration

### Phase 3: Extension Marketplace
- Extension library with browse/install UI
- Per-session extension configuration
- Extension state persistence across sessions

### Phase 4: Advanced Extension Features
- MCP Apps (rich UI from extensions)
- MCPUI (extension-provided UI components)
- Unix domain socket transport (#7860)
- Configurable extension timeouts (#8295)
- Extension malware checking
- Container isolation (#7197)

---

## Security Enhancement Timeline

| Version | Security Feature |
|---|---|
| v1.18 | Basic permission modes (Auto/Manual) |
| v1.19 | Pattern-based prompt injection detection |
| v1.20 | ML-based prompt injection detection (#5623) |
| v1.21 | Confidence threshold tuning |
| v1.25 | macOS sandboxing for extensions |
| v1.27 | Egress inspector for data leak detection |
| v1.28 | Adversary inspector (LLM-based) |
| v1.29 | SLSA provenance verification for updates |
| v1.30 | Feature-gated telemetry (privacy) |
| v1.31 | Extension management screens, security awareness |

Each security enhancement added a new layer without replacing existing ones, demonstrating the additive design of the inspection pipeline.

---

## Design Analysis

The weekly release cadence works because the trunk is always stable. Features land behind feature flags or in isolated modules, and the conventional commit structure makes it easy to generate changelogs and understand what changed.

The steady stream of provider additions (25+ providers) validates the trait-based abstraction — adding a new provider requires implementing a single trait, and the declarative provider system further reduces this to a YAML configuration file.

The security system's phased evolution (pattern → ML → egress → adversary → container) demonstrates the inspector pattern's extensibility. Each new security concern became a new inspector without refactoring existing ones.

The most impactful architectural change was the introduction of ACP (Agent Client Protocol) in v1.27–v1.28. This standardized the contract between agent and UI, enabling the TUI, desktop, and server to share the same frontend protocol while implementing their own rendering.

The bug fix patterns reveal that streaming LLM responses is the hardest part of building an AI agent. Tool calls arrive in chunks, get split across streaming frames, and must be correctly assembled. The codebase has accumulated significant defensive logic around this: JSON reconsolidation, thinking content preservation, and tool call validation.

The shift from hardcoded providers to declarative providers (visible in the v1.29–v1.31 provider additions) is a pattern worth studying: initial complexity in the abstraction layer pays off when the tail of similar integrations can be handled by configuration instead of code.

---

## Lessons from the Bug Fix History

The bug fix history reveals several patterns worth learning from:

### Lesson 1: Streaming is the hardest part
The most frequent and complex bugs involve streaming LLM responses. Tool calls arrive in chunks across multiple streaming frames, and reassembling them correctly requires careful state management. The codebase accumulated fixes for:
- Split tool calls needing reconsolidation (#7921)
- Thinking content interleaving with tool calls (#8215)
- Fragmented tool calls across turns (#8415)
- Streaming argument JSON parsing failures (#8208)

### Lesson 2: Platform differences are a long tail
Every platform has quirks: VTE terminals with broken emoji width (#8385), missing Linux notification settings (#8304), Windows signing environment issues (#8412). Each platform fix is small, but the aggregate is significant.

### Lesson 3: Provider APIs are moving targets
LLM providers change their APIs frequently: new model names, changed response formats, updated authentication flows. The codebase must continuously adapt. The canonical model registry and declarative provider system reduce the maintenance burden.

### Lesson 4: Cancellation is hard
Supporting graceful cancellation (Ctrl+C) at every level of the system — streaming, tool execution, MCP calls, file operations — requires threading a `CancellationToken` through every async operation. Several bugs involved cancellation deadlocks (#7832) or orphaned processes (#8242).

### Lesson 5: Session state is fragile
Session data is read and written concurrently by multiple operations. Bugs involving session state corruption (#6385), fork failures (#7219), and broken pipes (#7858) appear regularly. SQLite's locking helps, but the application logic must still handle concurrent access correctly.

---

## What the History Teaches About Good Software Evolution

### Invest Early in Abstraction
The Provider trait was established early and has remained stable through 25+ provider additions. The initial investment in defining a clean trait interface paid dividends as the provider ecosystem grew.

### Let the Architecture Emerge
The inspection pipeline didn't start as a chain-of-responsibility pattern. It evolved from basic permission checks to a multi-inspector system. Each new security concern added a new inspector. The architecture emerged from real needs rather than upfront design.

### Reduce Integration Cost Over Time
The declarative provider system reduced the cost of adding new providers from "write Rust code" to "write YAML config." This pattern — investing in a generic integration layer that handles the long tail — is worth applying to any extensible system.

### Test What Breaks
The most frequent bugs (streaming, cancellation, cross-platform) have the most test coverage in the current codebase. The test suite grew in response to real failures, which means it covers the scenarios that actually break.

### Keep the Trunk Stable
The weekly release cadence works because features land in small increments. Large changes (ACP migration, Tauri migration) happened over multiple weeks with feature flags and gradual rollout. This keeps the trunk deployable at all times.

---

## Notable Architectural Refactors

Several commits represent significant refactoring that reshaped the codebase:

### Platform Extensions Extraction (#7210)
Moved all built-in tools from the agent module into `agents/platform_extensions/`. This separation:
- Reduced `agent.rs` complexity
- Made each tool independently testable
- Established the pattern for future tool additions
- Created a clear boundary between agent logic and tool logic

### ACP Integration (v1.27–v1.28)
Introduced the Agent Client Protocol as the standard UI communication layer:
- Replaced custom IPC with standardized ACP protocol
- Added thread-based session management
- Enabled multiple ACP clients (TUI, desktop, third-party) to connect
- Standardized tool approval flow across all surfaces

### Provider and Model Config Overhaul (#8515)
Decoupled provider configuration from session storage:
- Provider settings became a first-class subsystem
- Model configuration gained canonical limit support
- Session storage simplified (reference provider by name)
- Enabled shared provider configs across sessions

### Goose2 Migration (#8516)
Moved the desktop app from Electron-based (ui/desktop) to Tauri v2 (ui/goose2):
- Binary size reduced from ~300MB to ~50MB
- Memory usage reduced significantly
- Goose binary packaged inside Tauri app
- Communication via ACP over localhost

### Telemetry Feature Gating (#8119)
Moved all telemetry behind Cargo feature flags:
- Default build includes telemetry
- `--no-default-features` builds telemetry-free
- Reduced binary size and dependency count for minimal builds
- Privacy-conscious users can verify no telemetry code exists
