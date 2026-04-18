# Testing, CI, and Build System

## 1. Build System Architecture

The Goose project uses a multi-language build system. The core agent and CLI are written in Rust and built with Cargo. The desktop application uses Electron (ui/desktop) with a secondary Tauri-based variant (ui/goose2). The UI packages share a pnpm workspace rooted at ui/.

Build artifacts fall into two categories: the `goose` CLI binary and the `goosed` server binary (both Rust), plus the desktop app bundles (Electron or Tauri). The CLI is distributed as standalone binaries via GitHub Releases and npm. The desktop app is distributed as platform-native packages (.app, .deb, .rpm, .flatpak, .zip).

Hermit manages toolchain versions (Rust, Node, pnpm) across the project. The `bin/activate-hermit` script is sourced before builds to ensure consistent toolchain versions in CI and local development.

Build entry points:
- `cargo build --release` for production Rust binaries
- `pnpm run bundle:default` for macOS Electron packaging
- `pnpm run make --platform=linux` for Linux packaging
- `pnpm run make --platform=win32` for Windows packaging
- The `justfile` orchestrates multi-step builds that span Rust compilation, binary copying, and Electron bundling.

## 2. Cargo Workspace Configuration

The root `Cargo.toml` defines a Cargo workspace with `resolver = "2"`. All crates live under `crates/*`. The vendored v8 crate is included as a workspace member for cargo-machete compatibility. The Tauri v2 crate at `ui/goose2/src-tauri` is explicitly excluded from the main workspace because it has its own separate Cargo.lock and build pipeline.

Workspace-level metadata is centralized:
- `workspace.package` defines shared version (1.31.0), edition (2021), authors, license (Apache-2.0), and repository URL.
- `workspace.dependencies` centralizes version pins for approximately 70 dependencies, including tokio, serde, reqwest, rmcp, tracing, tree-sitter parsers, and OpenTelemetry crates.
- `workspace.lints.clippy` configures workspace-wide Clippy rules (`uninlined_format_args = "allow"`, `string_slice = "warn"`).

Patch overrides in `[patch.crates-io]`:
- v8 is patched to a local vendor path.
- sacp and sacp-derive are pinned to a specific GitHub revision.
- OpenTelemetry crates (opentelemetry, opentelemetry_sdk, opentelemetry-appender-tracing, opentelemetry-otlp, opentelemetry-stdout) are pinned to a pre-release Git revision pending a 0.32.0 crates.io release.

Feature flags are defined per-crate. The main `goose` crate exposes features: `default` (includes code-mode, local-inference, aws-providers, telemetry, otel, rustls-tls), `cuda`, `native-tls` as an alternative TLS backend, and individual toggle features for telemetry subsystems. The `goose-server` crate mirrors these features and propagates them to `goose` and `goose-mcp`.

Platform-specific dependencies use Cargo's `[target.'cfg(...)'.dependencies]`:
- macOS: candle-core/candle-nn with Metal features, keyring with apple-native backend.
- Linux: keyring with sync-secret-service backend, libc.
- Windows: winapi with wincred features, keyring with windows-native backend.

## 3. Justfile Commands and Task Runner

The project uses `just` as a task runner. The root justfile provides approximately 40 commands covering builds, testing, packaging, and release management.

### Build Commands

- `release-binary`: Builds Rust release binaries and copies them to `ui/desktop/src/bin/`. Also generates OpenAPI schema.
- `release-windows`: Cross-compiles Windows binaries using Docker with the `rust:latest` image, the `x86_64-pc-windows-gnu` target, and MinGW toolchain.
- `release-intel`: Builds for macOS Intel (`x86_64-apple-darwin`).
- `copy-binary BUILD_MODE`: Copies `goosed` and `goose` binaries from the Cargo target directory to `ui/desktop/src/bin/`.
- `build-test-tools`: Builds the `goose-test` crate, which provides the `capture` binary used for MCP record/playback testing.

### UI Commands

- `run-ui`: Full build-then-run cycle for the desktop app.
- `run-ui-playwright`: Runs UI with Playwright debugging in an isolated directory.
- `debug-ui`: Starts the frontend with an external backend mode (GOOSE_EXTERNAL_BACKEND=true).
- `package-ui`: Builds and packages the macOS app with ad-hoc code signing using entitlements for microphone access.

### Schema Generation Commands

- `check-openapi-schema`: Regenerates OpenAPI schema and verifies it matches the committed version.
- `generate-openapi`: Runs the `generate_schema` binary and generates frontend API types via `@hey-api/openapi-ts`.
- `check-acp-schema`: Regenerates ACP schema and TypeScript types, then verifies they match committed files.
- `generate-acp-types`: Generates ACP JSON schema from Rust types and produces TypeScript type definitions.

### Release Commands

- `prepare-release version`: Bumps version in Cargo.toml, package.json, and Cargo.lock. Rebuilds canonical models. Commits all changed files.
- `bump-version version`: Updates version numbers in all manifests and runs `cargo update --workspace`.
- `tag`: Creates a git tag from the current version (requires a release branch).
- `tag-push`: Creates and pushes the tag, which triggers the release CI.
- `release-notes old`: Generates release notes from git commits between a prior tag and the current version.

### Version Management

- `validate version`: Validates semver format and ensures the version differs from the current version.
- `get-tag-version`: Extracts the current version from Cargo.toml using `toml-cli`.
- `get-next-minor-version` / `get-next-patch-version`: Computes the next version number.
- `get-prior-version version`: Derives the prior release tag for release notes generation.

### Windows Support

The justfile includes Windows-specific commands using `windows-shell := ["powershell.exe", "-NoLogo", "-Command"]`:
- `win-bld`, `win-bld-dbg`, `win-bld-rls`: Windows build variants.
- `win-copy-win`, `win-copy-oth`: OS-dependent binary copy logic.
- `win-app-run`: Copies binaries, installs pnpm deps, and starts the GUI.

### MCP Test Recording

- `record-mcp-tests`: Builds test tools and records MCP interactions by running `cargo test --package goose --test mcp_integration_test` with `GOOSE_RECORD_MCP=1`. Recorded replays are committed to `crates/goose/tests/mcp_replays/`.

### Goose 2 (Tauri)

- `bundle-goose2`: Builds the goose CLI for the host platform and delegates to `just goose2::bundle` for Tauri packaging. The module is defined in `ui/goose2/justfile`.

## 4. CI Pipeline (GitHub Actions Workflows)

The project has approximately 40 GitHub Actions workflows. These are organized into CI gates, release pipelines, automation, and security.

### ci.yml -- Main CI Gate

Triggered on push to main, pull requests to main, merge groups, and manual dispatch. The `changes` job uses `dorny/paths-filter` to detect whether changes are documentation-only.

Jobs:
- `rust-format`: Runs `cargo fmt --check` on ubuntu-latest.
- `rust-build-and-test`: Installs system dependencies (libdbus-1-dev, gnome-keyring, libxcb1-dev), starts gnome-keyring-daemon for keyring tests, and runs `cargo test` with scenario tests separated (parallel for most tests, single-threaded for `scenario_tests::scenarios::tests`). Sets `RUST_MIN_STACK=8388608` (8MB) and `CARGO_INCREMENTAL=0`.
- `rust-build-windows`: Builds on Windows (x86_64-pc-windows-msvc) only on push to main.
- `rust-lint`: Runs `cargo clippy --workspace --all-targets --exclude v8 -- -D warnings`. Uses Hermit but uninstalls its rustup to avoid conflicts with the rust-cache action.
- `schema-check`: Validates that generated OpenAPI and ACP schemas are up to date by regenerating them and comparing.
- `desktop-lint`: Runs on macOS, installs pnpm dependencies, runs `pnpm run lint:check` and `pnpm run test:run` for the Electron desktop app.

### release.yml -- Production Release

Triggered by pushing a `v1.*` tag. Orchestrates a multi-job pipeline:
1. `build-cli`: Reusable workflow from `build-cli.yml`.
2. `install-script`: Uploads `download_cli.sh`.
3. `bundle-desktop`: macOS ARM64 (with Apple code signing and notarization).
4. `bundle-desktop-intel`: macOS x86_64.
5. `bundle-desktop-linux`: Linux x86_64 (.deb, .rpm, .flatpak).
6. `bundle-desktop-windows`: Windows x86_64 (with Azure Trusted Signing).
7. `release`: Downloads all artifacts, attests build provenance using SLSA, creates both a versioned release and updates the `stable` release tag.

### canary.yml -- Canary Release

Identical to `release.yml` except:
- Triggered by push to main.
- Generates a canary version suffix: `{version}-canary+{short-sha}`.
- Builds without code signing.
- Publishes to a `canary` release tag.

### build-cli.yml -- Reusable CLI Builder

Builds the `goose` CLI for five platform/architecture combinations using a matrix strategy:
- Linux x86_64 (cross-compilation on ubuntu-latest)
- Linux aarch64 (cross-compilation on ubuntu-latest)
- macOS x86_64 (cross-compilation on macos-latest)
- macOS aarch64 (cross-compilation on macos-latest)
- Windows x86_64 (native MSVC build on windows-latest)

Uses `cross` for Linux/macOS cross-compilation. Packages artifacts as `.tar.bz2`, `.tar.gz` (Unix), and `.zip` (Windows).

### pr-smoke-test.yml -- Live Provider Tests

Triggered on pull requests and push to main. Skips fork PRs (no access to secrets).

Jobs:
- `build-binary`: Builds debug `goose` and `goosed` binaries.
- `smoke-tests`: Runs shell scripts (`scripts/test_providers.sh`, `scripts/test_mcp.sh`, `scripts/test_subrecipes.sh`) with real API keys for Anthropic, OpenAI, Google, Databricks, OpenRouter, xAI, and Tetrate.
- `smoke-tests-code-exec`: Runs provider tests in code execution mode.
- `compaction-tests`: Runs compaction tests with Anthropic.
- `goosed-integration-tests`: Runs `pnpm run test:integration:debug` against a real goosed server.

### goose2-ci.yml -- Tauri v2 CI

Triggered on changes to `ui/goose2/**` and `ui/sdk/**`.

Jobs:
- `lint`: pnpm install, build SDK, `pnpm check`, `pnpm typecheck`.
- `test`: pnpm install, build SDK, `pnpm test`.
- `desktop`: Installs GTK/WebKit system dependencies, builds SDK and frontend, runs Tauri cargo check/clippy/fmt, installs Playwright, runs E2E tests.
- `rust-lint`: Dedicated Rust lint job for the Tauri crate.

### Security Workflows

- `cargo-deny.yml`: Runs `cargo deny check advisories` daily, on Cargo.toml/Cargo.lock changes, and on manual dispatch. Checks for known vulnerability advisories.
- `cargo-machete.yml`: Runs `cargo-machete` to detect unused dependencies.
- `scorecard.yml`: Runs OpenSSF Scorecard analysis weekly and on push to main. Publishes results to the code-scanning dashboard.

### Release Automation Workflows

- `create-release-branch.yaml`: Triggered when a `version-bump/*` PR is merged to main. Creates a `release/{version}` branch, generates release notes, creates a release PR, and posts a release checklist comment.
- `create-version-bump-pr.yaml`: Creates a version bump PR.
- `check-release-pr.yaml`: Validates release PRs.
- `close-release-pr-on-tag.yaml`: Closes release PRs when the corresponding tag is pushed.
- `minor-release.yaml` / `patch-release.yaml`: Automate minor and patch release flows.

### Other Workflows

- `publish-npm.yml`: Builds and publishes npm packages (@anthropic-ai/goose-sdk, @anthropic-ai/goose-text, platform-specific goose-binary packages).
- `publish-docker.yml`: Publishes Docker images.
- `deploy-docs-and-extensions.yml`: Deploys documentation and extensions.
- `code-review.yml`: Automated code review.
- `goose-issue-solver.yml` / `goose-pr-reviewer.yml`: AI-assisted issue solving and PR review.
- Various `pr-comment-*.yml` workflows for PR build artifacts.
- `quarantine.yml`, `stale.yml`, `autoclose.yml`: Issue and PR management.

## 5. Test Infrastructure (goose-test, goose-test-support Crates)

### goose-test

Located at `crates/goose-test`. A minimal crate providing the `capture` binary for MCP record/playback testing.

The `capture` binary is a CLI tool with two modes:
- `capture stdio record <file> <command> [args...]`: Interposes between stdin/stdout, logging all MCP protocol messages to a file. Messages are tagged as `STDIN:`, `STDOUT:`, or `STDERR:`.
- `capture stdio playback <file>`: Replays recorded MCP interactions. Reads the log file and replays stdout/stderr messages. For stdin entries, it validates that the actual input matches the recorded input and writes mismatches to an errors file.

The record module spawns the target MCP server as a child process with piped stdin/stdout/stderr. Three threads handle the streams: one reads user stdin and forwards to the child, one reads child stdout and forwards to both the log and real stdout, one reads child stderr similarly. A fourth thread writes tagged log entries to the file.

The playback module loads the log file, parses tagged entries, and replays stdout/stderr entries. For stdin entries, it reads actual input and performs JSON-level comparison (value equality, not string equality). Mismatches are written to `{file}.errors.txt` and cause a process exit with code 1.

### goose-test-support

Located at `crates/goose-test-support`. Provides shared test fixtures used across integration tests.

Modules:

**mcp.rs**: Provides `McpFixture` -- a lightweight MCP server for testing. It starts an in-process HTTP server using `rmcp`'s StreamableHttpServer transport on a random port. The server wraps a `McpFixtureServer` that implements two tools:
- `get_code`: Returns a fixed string (`FAKE_CODE = "test-uuid-12345-67890"`).
- `get_image`: Returns a base64-encoded test image.

The server is wrapped in a `ValidatingService` middleware that enforces session ID propagation on all requests (except `Initialize` and `Initialized`). This validates that the session ID header (`agent-session-id`) is correctly passed through to MCP servers.

The `McpFixture` struct holds the server URL and a `JoinHandle`. Dropping the fixture aborts the server task.

**session.rs**: Defines session ID validation infrastructure:
- `ExpectedSessionId` trait: Interface for session ID validation.
- `EnforceSessionId`: Default implementation that captures a session ID via `set()` and validates it against actual values. Accumulates validation errors in a thread-safe `Vec`.
- `IgnoreSessionId`: No-op implementation for agentic providers that handle session management internally.
- `TEST_SESSION_ID` and `TEST_MODEL` constants for test defaults.

**otel.rs**: Provides `clear_otel_env()` for test isolation of OpenTelemetry. Returns an `OtelTestGuard` that:
- Saves the current global tracer and meter providers.
- Clears all OTEL_* environment variables using `env-lock`.
- Restores the original providers on drop.

## 6. Unit Testing Patterns

Unit tests in Goose follow standard Rust conventions with some notable patterns.

### Inline Tests

Most crates use Rust's built-in `#[cfg(test)] mod tests` pattern. Tests are co-located with the code they test. Examples include the `testprovider.rs` tests, compaction tests, and retry logic tests in `agent.rs`.

### Mock Provider Pattern

The most common testing pattern is the mock provider. Tests implement `Provider` and `ProviderDef` traits to return predetermined responses:

```rust
struct MockProvider {
    model_config: ModelConfig,
    response: String,
}

#[async_trait]
impl Provider for MockProvider {
    async fn stream(...) -> Result<MessageStream, ProviderError> {
        let message = Message::assistant().with_text(&self.response);
        Ok(stream_from_single_message(message, usage))
    }
}
```

The `stream_from_single_message` helper (from `goose::providers::base`) converts a single message into a stream, enabling synchronous-style testing of streaming code paths.

### Feature-Gated Tests

Tests that require optional features use `#[cfg(feature = "...")]`:
- AWS provider tests are gated behind `aws-providers`.
- TLS tests use `#[cfg(not(feature = "native-tls"))]` and `#[cfg(feature = "native-tls")]` to verify the correct TLS backend is compiled in.
- Local inference tests require the `local-inference` feature.

### Test Helpers

Common test utilities include:
- `tempfile::TempDir` for isolated filesystem operations.
- `env_lock::lock_env()` for environment variable isolation.
- `CancellationToken` for testing graceful shutdown and cancellation.
- `tokio::sync::Mutex` for thread-safe state sharing in async tests.
- `serial_test` for tests that cannot run in parallel.
- `test_case` for parameterized tests (used in MCP integration tests).
- `ctor` for test cleanup (e.g., `#[ctor::dtor] fn print_test_report()` in providers.rs).
- `lazy_static!` for shared test fixtures like `TestReport` and `ENV_LOCK`.

### Dev-Dependencies

The `goose` crate's `[dev-dependencies]` includes:
- `serial_test`: Mutual exclusion for sensitive tests.
- `mockall`: Mock generation framework.
- `wiremock`: HTTP mock server for testing provider interactions.
- `ctor`: Constructor/destructor attributes for test setup/teardown.
- `test-case`: Parameterized test cases.
- `env-lock`: Environment variable isolation.
- `goose-test-support`: Shared test fixtures.
- `opentelemetry_sdk` with `testing` feature for in-memory log exporters.

## 7. Integration Testing Patterns

Integration tests live in `crates/*/tests/` directories and test cross-cutting concerns that span multiple modules or require external services.

### MCP Integration Tests

`crates/goose/tests/mcp_integration_test.rs` tests real MCP server integrations using a record/playback approach. The test uses `test_case` attribute macros to define parameterized test cases for different MCP servers:
- `@modelcontextprotocol/server-everything` (npm package)
- `github-mcp-server` (requires GITHUB_PERSONAL_ACCESS_TOKEN)
- `mcp-server-fetch` (uvx package)
- FastMCP test server (Python)

Each test case specifies the server command, tool calls to execute, and required environment variables. In record mode (`GOOSE_RECORD_MCP=1`), the test spawns the real MCP server via the `capture` binary and records all interactions. In playback mode (default), the `capture` binary replays recorded interactions and validates that actual messages match.

### Session ID Propagation Tests

`crates/goose/tests/session_id_propagation_test.rs` verifies that session IDs are correctly propagated to LLM API calls. It uses `wiremock` to create a mock HTTP server that captures request headers. Tests verify:
- Session ID propagates to the LLM provider.
- Session ID is always present.
- Session ID matches across multiple calls.
- Different sessions have different IDs.

### Compaction Tests

`crates/goose/tests/compaction.rs` tests conversation compaction with a `MockCompactionProvider` that simulates realistic token counting. The mock provider tracks whether compaction has occurred and simulates context window limits. Tests exercise the full agent loop including compaction triggers and recovery.

### Thread Message Coalescing Tests

`crates/goose/tests/thread_message_coalescing_test.rs` tests the `ThreadManager`'s ability to coalesce consecutive streaming text chunks into a single message. Tests verify:
- Consecutive text chunks are coalesced.
- Role changes prevent coalescing.
- Tool calls prevent coalescing.

### Agent Integration Tests

`crates/goose/tests/agent.rs` tests the full agent loop including:
- Schedule management tool availability and schema validation.
- Retry logic with success check execution and validation.
- Max turns limiting the agent loop.
- Batch tool pair summarization preserving all summaries.
- Extension manager tool availability.
- Streaming text persistence behavior (ensuring individual streaming deltas are coalesced before persistence).

### Adversary Inspector Tests

`crates/goose/tests/adversary_inspector_tests.rs` tests the security adversary inspection system:
- Inspector is disabled without a config file.
- Default tools (shell) are reviewed; non-default tools (write) are skipped.
- Custom tool filters in the config file are respected.

### TLS Tests

`crates/goose-server/tests/tls_test.rs` tests TLS configuration:
- Type-level assertions that `TlsConfig` resolves to the correct backend (Rustls or OpenSSL) based on compile-time features.
- Self-signed certificate generation produces valid SHA-256 fingerprints.
- Self-signed certificates produce a usable TLS server that responds to HTTPS requests.

### ACP Tests

`crates/goose-acp/tests/` contains:
- `server_test.rs`: ACP server integration tests.
- `provider_test.rs`: ACP provider tests.
- `custom_requests_test.rs`: Custom request handling tests.

## 8. Provider Testing

Provider testing is the most comprehensive test infrastructure in Goose, designed to validate integration with every supported LLM provider.

### Provider Test Framework

`crates/goose/tests/providers.rs` defines a `ProviderTestConfig` builder and `ProviderFixture` setup. Each provider test follows this pattern:

1. Check for required environment variables (API keys). Skip if missing.
2. Acquire a global `ENV_LOCK` mutex to serialize provider tests (they share environment state).
3. Create a `ProviderFixture` with:
   - An isolated environment (env-lock clears conflicting variables).
   - An `McpFixture` server for tool testing.
   - A real provider instance (created via `create_with_named_model`).
   - A session and agent with MCP and developer extensions loaded.
4. Run a battery of tests:
   - `test_model_listing`: Verify the provider returns supported models.
   - `test_basic_response`: Send a simple message and verify a text response.
   - `test_tool_usage`: Request the provider to use `get_code` tool, execute the tool, and verify the result.
   - `test_image_content_support`: Test image content handling (uses `get_image` tool).
   - `test_model_switch`: Switch to an alternate model and verify it works.
   - `test_context_length_exceeded_error`: Send a deliberately oversized message and verify the provider returns `ContextLengthExceeded`.
   - `test_permission_allow` / `test_permission_deny`: Test the permission flow (approve/reject tool calls).
   - `test_smart_approve_llm_detect` / `test_smart_approve_readonly`: Test smart approval for read-only tools and LLM-detected safe operations.
   - `test_mode_update`: Test dynamic mode switching (Auto -> Approve) mid-session.

### Tested Providers

Approximately 20 providers are tested:
- **LLM providers**: OpenAI, Anthropic, Google, Azure, Databricks, OpenRouter, Snowflake, xAI, LiteLLM, Ollama.
- **AWS providers** (feature-gated): Bedrock (three auth methods: long-term credentials, AWS profile, bearer token), SageMaker TGI.
- **Agentic providers**: Claude Code, Codex, Claude ACP, Codex ACP, Copilot ACP.

### Test Provider (Recording/Replaying)

`crates/goose/src/providers/testprovider.rs` implements a recording/replaying test provider:
- In recording mode, it wraps a real provider, forwards requests, records responses indexed by a SHA-256 hash of the input messages, and saves to a JSON file.
- In replaying mode, it loads recorded responses and returns them for matching inputs (matched by message hash). Returns an error if no matching record exists.
- The hashing strips internal metadata (tool_meta, is_error flags) before hashing to ensure stable matching across minor protocol changes.

### Mock Provider (provider_test.rs)

`crates/goose/src/providers/provider_test.rs` provides a simpler `MockProvider` that always returns a fixed quote. Used in MCP integration tests where the LLM response content is irrelevant.

## 9. Tauri Desktop App Build (Goose 2)

The Goose 2 desktop app uses Tauri v2, located at `ui/goose2/`. It is excluded from the main Cargo workspace and has its own `Cargo.lock`.

### Build Configuration

The Tauri crate (`ui/goose2/src-tauri/`) defines:
- Binary target `goose-tauri` (main.rs).
- Library target `goose2_lib` with crate types `staticlib`, `cdylib`, `rlib`.
- Tauri plugins: app-test-driver (custom), opener, dialog, window-state, log.
- `tauri.conf.json` and `tauri.dev.conf.json` for Tauri configuration.

### CI Pipeline

The `goose2-ci.yml` workflow runs four jobs:
1. **lint**: Installs pnpm, builds SDK, runs `pnpm check` and `pnpm typecheck`.
2. **test**: Runs unit tests with `pnpm test`.
3. **desktop**: Full build pipeline -- installs GTK/WebKit system dependencies, Rust toolchain, builds SDK and frontend, runs Tauri cargo check/clippy/fmt, installs Playwright, and runs E2E tests.
4. **rust-lint**: Dedicated Rust lint for the Tauri crate.

The E2E tests use Playwright with Chromium. A mock goose binary is created (`touch target/release/goose-$(rustc --print host-tuple)`) to satisfy the build without compiling the full Rust backend.

### Bundle Command

The `bundle-goose2` justfile command:
1. Builds the `goose` CLI in release mode.
2. Copies it to `target/release/goose-{host-tuple}` for platform identification.
3. Delegates to `just goose2::bundle` for Tauri packaging.

## 10. Cross-Platform Build (macOS, Linux, Windows)

### macOS

Two architectures are supported: ARM64 (Apple Silicon) and x86_64 (Intel).

ARM64 builds run on `macos-latest` runners. The `bundle-desktop.yml` workflow:
1. Checks out code, optionally updates versions.
2. Caches Rust artifacts.
3. Builds `goosed` in release mode.
4. Copies binaries to `ui/desktop/src/bin/`.
5. Installs pnpm dependencies.
6. Optionally imports Apple signing certificate.
7. Bundles with `pnpm run bundle:default` (with retry logic, max 2 attempts).
8. Uploads `Goose-darwin-arm64/Goose.zip`.
9. Runs a quick launch test: opens the app, waits 5 seconds, checks if the process is running, then kills it.

Intel builds use `bundle-desktop-intel.yml`, building for `x86_64-apple-darwin`.

Code signing uses Apple Developer certificates stored in GitHub secrets. The signing action imports the certificate into a temporary keychain. Notarization uses `APPLE_ID`, `APPLE_ID_PASSWORD`, and `APPLE_TEAM_ID` secrets. The keychain is deleted in an `always()` cleanup step.

`MACOSX_DEPLOYMENT_TARGET` is set to `12.0` for backward compatibility.

### Linux

Linux builds target `x86_64-unknown-linux-gnu` and run on `ubuntu-latest`.

The `bundle-desktop-linux.yml` workflow:
1. Installs system dependencies: build-essential, libnss3-dev, libatk-bridge2.0-dev, libdrm2, libxcomposite1, libxdamage1, libxrandr2, libgbm1, libxss1, libasound2t64, rpm, fakeroot, dpkg-dev, protobuf-compiler, flatpak, flatpak-builder, elfutils.
2. Sets up Flatpak with the Flathub remote.
3. Uses `cross` for Rust cross-compilation.
4. Produces three package formats: .deb, .rpm, .flatpak.

### Windows

Windows builds target `x86_64-pc-windows-msvc` on `windows-latest`.

The `bundle-desktop-windows.yml` workflow has three stages:
1. **build-desktop-windows**: Builds with native MSVC, prepares platform binaries (copies Windows-specific .exe/.dll/.cmd files), runs `pnpm run make --platform=win32 --arch=x64`, creates a flat distribution.
2. **sign-desktop-windows** (conditional): Uses Azure Trusted Signing with OIDC authentication. Signs `Goose.exe` and `goosed.exe`. Verifies signatures with `Get-AuthenticodeSignature`. Creates a zip package.
3. **package-desktop-windows** (no signing): Creates a zip without code signing.

The local Windows build via justfile uses Docker with `rust:latest` and the `x86_64-pc-windows-gnu` target with MinGW-w64, copying required DLLs (libstdc++-6.dll, libgcc_s_seh-1.dll, libwinpthread-1.dll).

## 11. Release Process

The release process is multi-step and partially automated:

### 1. Version Bump PR

A developer or automation creates a version bump PR (branch `version-bump/{version}`):
- `just prepare-release {version}` bumps version in Cargo.toml, package.json, Cargo.lock, and OpenAPI schema.
- Rebuilds canonical model registry.
- Commits with message `chore(release): release version {version}`.

### 2. Release Branch Creation

When the version bump PR is merged to main:
- `create-release-branch.yaml` triggers automatically.
- Creates a `release/{version}` branch from the merge commit.
- Generates release notes from git commits since the prior version.
- Creates a release PR targeting the base branch.
- Posts a release checklist comment.

### 3. Tagging

After the release PR is approved and merged:
- `just tag` creates the `v{version}` tag (requires being on a release branch).
- `just tag-push` pushes the tag to origin, triggering the release workflow.

### 4. Release Build

The `release.yml` workflow triggers on `v1.*` tag push:
1. Builds CLI for all platforms (5 matrix entries).
2. Uploads `download_cli.sh`.
3. Bundles desktop apps for macOS (ARM + Intel), Linux, and Windows.
4. Downloads all artifacts, attests build provenance with SLSA.
5. Creates a versioned GitHub release and updates the `stable` release tag.

### 5. npm Publishing

The `publish-npm.yml` workflow is triggered after the release:
1. Downloads CLI binaries from the release.
2. Builds the SDK and text packages.
3. Publishes to npm with OIDC trusted publishing (no npm token required).
4. Platform-specific binary packages: `@anthropic-ai/goose-binary-darwin-arm64`, `goose-binary-darwin-x64`, `goose-binary-linux-arm64`, `goose-binary-linux-x64`, `goose-binary-win32-x64`.

### Canary Releases

Every push to main triggers a canary release via `canary.yml`:
- Appends `-canary+{short-sha}` to the version.
- Builds all platforms without code signing.
- Updates the `canary` release tag.

## 12. npm Package Publishing

The npm publishing workflow (`publish-npm.yml`) is a reusable workflow that takes a `release-tag` input.

### Build Phase

1. Checks out code and sets up Node.js 24.10.0 with npm registry.
2. Downloads CLI binaries from the specified GitHub release, mapping platform names:
   - `darwin-arm64` -> `aarch64-apple-darwin`
   - `darwin-x64` -> `x86_64-apple-darwin`
   - `linux-arm64` -> `aarch64-unknown-linux-gnu`
   - `linux-x64` -> `x86_64-unknown-linux-gnu`
   - `win32-x64` -> `x86_64-pc-windows-msvc`
3. Extracts binaries and places them in `ui/goose-binary/goose-binary-{platform}/bin/`.
4. Installs pnpm dependencies and builds SDK (`pnpm run build:ts`) and text (`pnpm run build`) packages.

### Publish Phase

Runs in the `npm-production-publishing` GitHub environment. Uses OIDC trusted publishing for npm authentication (no token needed). Publishes each package individually:
- `@anthropic-ai/goose-sdk`
- `@anthropic-ai/goose-text`
- Five `@anthropic-ai/goose-binary-*` platform packages.

If a version is already published (409/403), it is skipped. If a package fails to publish for a reason other than already-existing, the workflow fails.

The UI workspace is defined in `ui/package.json` with workspaces: `acp`, `text`, `desktop`, `goose-binary/*`. It uses pnpm overrides for React 19.2.4+.

## 13. Binary Distribution (curl Installer)

The `download_cli.sh` script provides a curl-based installer for the CLI binary.

### OS Detection

The script performs layered OS detection:
1. Explicit override via `INSTALL_OS` environment variable.
2. Windows detection via `WINDIR`, `windir`, `$OSTYPE` matching `msys`/`cygwin`.
3. WSL detection via `/proc/version` containing "Microsoft" or "WSL".
4. macOS via `$OSTYPE` matching `darwin*`.
5. Fallback to `uname -s`.

For WSL, the script checks whether the current working directory is on a Windows mount (`/mnt/[a-z]/`) to decide between the Linux and Windows builds.

### Architecture Detection

Maps `uname -m` to either `x86_64` or `aarch64` (standardizing `arm64` to `aarch64`).

### Version Selection

Three modes:
- Specific version: `GOOSE_VERSION=v1.2.3` downloads that exact tag.
- Canary: `CANARY=true` downloads from the `canary` release tag.
- Default: Downloads from the `stable` release tag. Falls back to the latest GitHub release if the `stable` tag download fails.

### Binary Extraction

- macOS/Linux: `.tar.bz2` archives extracted with `tar -xjf`.
- Windows: `.zip` archives extracted with `unzip`.
- Windows packages may contain a `goose-package/` subdirectory.

### Installation

Installs to `$HOME/.local/bin` by default (or `$USERPROFILE/goose` on Windows). On Linux, handles the ETXTBSY error when replacing a running binary by renaming the old binary first, then moving the new one, with rollback on failure.

### Post-Install

Optionally runs `goose configure` interactively. Provides PATH setup instructions, with the option to automatically add the bin directory to the user's shell rc file.

## 14. Dependency Management

### Workspace Dependencies

Shared dependency versions are centralized in `[workspace.dependencies]` in the root `Cargo.toml`. All crates reference these via `workspace = true`. This ensures version consistency across the workspace.

### Version Pinning

Dependencies are pinned to exact versions (e.g., `= "1.8.12"` for aws-config). Git dependencies use specific revisions rather than branch names (e.g., `rev = "345cd74a"` for OpenTelemetry).

### Unused Dependency Detection

`cargo-machete` runs in CI (`cargo-machete.yml`) to detect unused dependencies. Crates can mark false positives via `[package.metadata.cargo-machete] ignored` (e.g., `winapi` is only used on Windows, `agent-client-protocol-schema` provides trait imports for sacp).

### Vulnerability Advisories

`cargo-deny` runs daily and on dependency changes to check for known security advisories. Configuration is in `deny.toml`.

### Lock File

`Cargo.lock` is committed to the repository. The `just bump-version` command runs `cargo update --workspace` after version changes to update the lock file.

### npm Dependencies

The UI workspace uses pnpm with `--frozen-lockfile` in CI to ensure deterministic installs. pnpm overrides enforce React 19.2.4+ across all packages.

## 15. Vendored Dependencies (v8)

The v8 crate is vendored at `vendor/v8/`. It is included as a workspace member primarily for `cargo-machete` compatibility. The `[patch.crates-io]` section redirects `v8` to the local path:

```toml
[patch.crates-io]
v8 = { path = "vendor/v8" }
```

This ensures the vendored version is used throughout the dependency tree. The v8 crate supports the JavaScript runtime functionality used by the project.

## 16. Build Optimization

### Caching

Multiple caching layers are used in CI:
- **Rust**: `Swatinem/rust-cache` with platform-specific keys (e.g., `macos-deployment-target-12`, `windows-msvc-cli`, `linux`).
- **pnpm**: `actions/cache` with keys based on `ui/pnpm-lock.yaml`.
- **Docker**: Named volumes for Cargo registry (e.g., `goose-windows-cache`).

### Incremental Builds

`CARGO_INCREMENTAL=0` is set in CI to avoid the overhead of incremental compilation in cold-cache environments. Local development uses the Cargo default (incremental enabled).

### Parallel Test Execution

In CI, tests run with `cargo test -- --skip scenario_tests::scenarios::tests` for parallel execution, followed by `cargo test --jobs 1 scenario_tests::scenarios::tests` for tests that require serialization. `RUST_MIN_STACK=8388608` (8MB) is set to prevent stack overflows in deeply recursive test scenarios.

### Disk Space Management

The desktop bundle workflows include explicit disk space cleanup:
- Post-build cleanup removes `target/debug`, `target/release/deps`, `target/release/build`, `target/release/incremental`.
- Final cleanup removes the entire `target/` directory before artifact upload.
- Disk space is checked at multiple points with `df -h`.

### Build Retry Logic

The macOS Electron bundling step retries up to 2 times with 5-second delays between attempts. This handles transient Electron packaging failures.

### Cross-Compilation

The `cross` tool is used for Linux and macOS cross-compilation in CI, avoiding the need for native ARM64 or x86_64 runners. Windows uses native MSVC builds instead of cross-compilation for better compatibility.

## 17. Test Utilities and Helpers

### stream_from_single_message

Located in `goose::providers::base`. Converts a single `Message` and `ProviderUsage` into a `MessageStream` (pinned boxed stream). Used extensively in tests to create providers that return predetermined responses without implementing actual streaming.

### wiremock

Used for HTTP-level mocking. The `session_id_propagation_test.rs` creates a mock server that captures request headers and returns SSE-formatted responses simulating OpenAI's streaming API.

### env-lock

The `env-lock` crate provides scoped environment variable isolation. Tests create an `EnvGuard` that saves and restores environment variables. Used to prevent tests from interfering with each other's API key configurations.

### tempfile

Used throughout for isolated filesystem operations. `TempDir` instances are held for the test duration and cleaned up on drop. Used for session storage, configuration directories, and test file creation.

### TestReport

The provider tests use a thread-safe `TestReport` struct backed by `Arc<Mutex<HashMap<String, TestStatus>>>`. Each provider test records its status (Passed, Skipped, Failed). A `#[ctor::dtor]` function prints the summary at test process exit.

### McpFixture

Creates a temporary in-process MCP server for integration testing. The server binds to `127.0.0.1:0` (random port) and provides predictable tool responses. The fixture automatically cleans up the server task on drop.

## 18. Mocking Patterns

### Provider Mocking

Two levels of provider mocking exist:

**Simple Mock Provider** (in `provider_test.rs`): Returns a fixed text response. Used when the test needs a provider that succeeds but the response content is irrelevant.

**Configurable Mock Providers** (in `agent.rs` tests): More sophisticated mocks that return different responses based on call count, tool presence, or cancellation state. Examples:
- `MockToolProvider`: Always returns a tool call request.
- `SummarizationTestProvider`: Returns different content based on whether tools are provided (distinguishes summarization calls from main agent calls).
- `MultiStepProvider`: Returns different responses across multiple calls (tool call -> text stream -> cancelled stream) using `AtomicUsize` for call counting.

### Scheduler Mocking

The agent tests in `agent.rs` define a `MockScheduler` that implements `SchedulerTrait` using `tokio::sync::Mutex<Vec<ScheduledJob>>`. All operations manipulate the in-memory job list, enabling testing of schedule management without a real scheduler.

### Inspector Mocking

The adversary inspector tests use `Arc<Mutex<Option<Arc<dyn Provider>>>>` (provider set to `None`) to test the inspector in a fail-open mode where it allows all requests when no LLM provider is available.

### HTTP Mocking

`wiremock` is used for HTTP-level mocking in `session_id_propagation_test.rs`. Mock servers are configured with `Mock::given(method("POST")).and(path("/v1/chat/completions")).respond_with(...)` to simulate provider API endpoints.

### Environment Mocking

`env-lock` provides environment variable isolation. Tests define a list of variables to clear, and the guard restores them on drop. This is critical for provider tests that need isolated API key configurations.

## 19. Performance Testing

### Local Inference Performance

`crates/goose/tests/local_inference_perf.rs` tests performance of local model inference. These tests are gated behind the `local-inference` feature and require specific hardware (GPU/Metal).

### Smoke Test Performance

The `pr-smoke-test.yml` workflow includes timing-sensitive tests that run against real providers. These tests verify end-to-end latency including:
- Provider API call latency.
- MCP tool execution latency.
- Agent loop performance.

### Compaction Performance

The compaction tests verify that conversation compaction correctly reduces token counts without losing information. The `MockCompactionProvider` simulates realistic token counting based on message content length.

### Streaming Performance

The `streaming_persistence_tests` in `agent.rs` verify that streaming text deltas are coalesced before persistence, preventing a proliferation of small messages in the database. This is both a correctness and performance test.

### Build Performance

Build performance is managed through:
- Cargo caching in CI (Rust artifacts cached between runs).
- `CARGO_INCREMENTAL=0` in CI for clean builds.
- Separating Windows builds to only run on push to main (not on every PR).
- Path-based filtering to skip CI for documentation-only changes.
- `fail-fast: false` in matrix strategies to avoid canceling parallel builds when one fails.

## 20. Design Analysis

### Architecture Strengths

The record/playback testing system for MCP integrations is well-designed. By recording real MCP server interactions and replaying them in CI, the project achieves high confidence in MCP compatibility without requiring live MCP servers in CI. The `capture` binary acts as a transparent proxy that logs all stdio communication.

The provider test framework is comprehensive. The `ProviderTestConfig` builder pattern allows declarative test configuration per provider, with sensible defaults and the ability to disable specific sub-tests. The `TestReport` provides a clear pass/skip/fail summary across all providers.

The separation of `goose-test` (tooling) from `goose-test-support` (fixtures) keeps concerns clean. Test tooling (the `capture` binary) can be built independently of test fixtures.

The reusable workflow pattern (build-cli.yml, bundle-desktop.yml, etc.) avoids duplication between release and canary pipelines. Each workflow declares inputs and outputs explicitly.

### Architecture Trade-offs

The OpenTelemetry dependency patching introduces fragility. Four crates are pinned to a pre-release Git revision, and upgrading requires coordinated changes across the patch section. The TODO comments indicate this is temporary until the 0.32.0 release.

The dual desktop app strategy (Electron + Tauri) doubles the CI surface area. The `goose2-ci.yml` workflow adds four jobs that run in parallel with the main CI, but the Tauri build requires GTK/WebKit system dependencies that add installation time.

The provider tests rely on API keys stored as GitHub secrets, meaning fork PRs cannot run full provider tests. The `check-fork` job in `pr-smoke-test.yml` explicitly skips the workflow for fork PRs and dependabot PRs.

### Testing Gaps

The MCP replay tests depend on pre-recorded files in `crates/goose/tests/mcp_replays/`. When MCP server behavior changes, these replays must be manually updated by running `just record-mcp-tests` with `GOOSE_RECORD_MCP=1`.

Provider tests are inherently non-deterministic since they call real LLM APIs. Tests verify response structure (presence of text content, tool call format) but cannot verify exact response content.

The Windows CI only builds on push to main, meaning Windows-specific regressions are caught later in the development cycle than macOS or Linux regressions.

### Build System Observations

The Hermit toolchain management provides consistent builds across local development and CI, but it introduces a bootstrapping dependency. The CI works around Hermit/rust-cache conflicts by uninstalling Hermit's rustup after activation.

The build produces two Rust binaries (`goose` and `goosed`) that must be co-located in `ui/desktop/src/bin/` for the Electron app to function. The `copy-binary` justfile command enforces this, but the coupling is implicit rather than enforced by the build system.

Cross-compilation uses different strategies per platform: `cross` for Linux/macOS, Docker + MinGW for local Windows builds, and native MSVC for CI Windows builds. This heterogeneity increases maintenance burden but is necessary due to platform-specific build requirements.

### Security Considerations

Code signing uses platform-appropriate mechanisms: Apple Developer certificates with notarization for macOS, Azure Trusted Signing for Windows, and no signing for Linux packages.

SLSA build provenance attestation is applied to all release artifacts, providing verifiable evidence of the build process. The OpenSSF Scorecard runs weekly to assess supply chain security.

Secret management follows the principle of least privilege: fork PRs cannot access API keys, signing requires the `signing` environment, and npm publishing requires the `npm-production-publishing` environment.
