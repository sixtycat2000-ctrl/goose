# 10 -- Security, Safety, and Permission Model

## 1. Security Architecture Overview

Goose operates as an autonomous AI coding agent that executes shell commands, modifies files, and interacts with external services. This combination of capabilities creates a significant attack surface. The security architecture implements defense in depth: multiple independent layers, each capable of blocking a threat independently.

The architecture has five principal layers:

1. **Extension validation and malware checking** -- gates what extensions can be loaded into the system
2. **Tool inspection pipeline** -- a sequence of inspectors that analyze every tool call before execution
3. **Permission enforcement** -- user-configurable rules that control which tools require approval
4. **Container isolation** -- optional sandboxing for extension execution
5. **Credential management** -- secure storage and access control for API keys and OAuth tokens

Every tool call produced by the LLM passes through all active layers before reaching execution. An entity blocked at any layer does not proceed, regardless of what other layers allow.

The core data flow for a single tool call:

```
LLM generates tool call
  -> ToolInspectionManager.inspect_tools()
    -> SecurityInspector (pattern + ML threat detection)
    -> EgressInspector (data exfiltration logging)
    -> AdversaryInspector (LLM-based adversarial review)
    -> PermissionInspector (user permission enforcement)
    -> RepetitionInspector (loop detection)
  -> PermissionCheckResult { approved, needs_approval, denied }
  -> denied calls are rejected
  -> approved calls execute immediately
  -> needs_approval calls enter confirmation flow
```

Configuration for the security system is stored in `~/.config/goose/` across several files:

| File | Purpose |
|------|---------|
| `config.yaml` | General config, security feature flags |
| `permission.yaml` | User and smart-approve permission rules |
| `secrets.yaml` | Fallback secret storage (when keyring disabled) |
| `adversary.md` | Custom adversarial review rules |
| `permissions/tool_permissions.json` | Per-tool-call permission cache |

---

## 2. The Inspection Pipeline

The inspection pipeline is the central coordination point for security analysis. It is implemented in `ToolInspectionManager` and provides a pluggable framework where inspectors are registered and executed sequentially.

### Inspector trait

Every inspector implements the `ToolInspector` trait:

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

Each inspector receives the full batch of tool requests and the conversation history. It returns a list of `InspectionResult` values, one per tool request it has an opinion on. Inspectors that have no finding for a given request simply omit it from their results.

### InspectionResult and InspectionAction

```rust
pub struct InspectionResult {
    pub tool_request_id: String,
    pub action: InspectionAction,
    pub reason: String,
    pub confidence: f32,
    pub inspector_name: String,
    pub finding_id: Option<String>,
}

pub enum InspectionAction {
    Allow,
    Deny,
    RequireApproval(Option<String>),
}
```

The three actions have strict precedence rules when combined:

- **Deny** overrides everything. If any inspector returns Deny for a request, it is denied regardless of what other inspectors say.
- **RequireApproval** overrides Allow. If any inspector returns RequireApproval and none returns Deny, the request needs user confirmation.
- **Allow** has the lowest weight. An Allow from one inspector does not cancel a RequireApproval or Deny from another.

### Inspector execution order

Inspectors run in the order they are registered. The current registration order is:

1. `SecurityInspector` -- pattern and ML-based threat detection
2. `EgressInspector` -- logs network destinations
3. `AdversaryInspector` -- optional LLM-based adversarial review
4. `PermissionInspector` -- user permission enforcement

The `RepetitionInspector` is used separately in the agent loop to track repetition across turns, rather than within the inspection manager.

### Error handling in the pipeline

If an individual inspector fails (throws an error), the pipeline logs the error and continues to the next inspector. Inspectors are independent; one crashing does not prevent others from running. This is a deliberate design choice: a broken inspector should not block the entire tool execution path. The tradeoff is that a security inspector failure means that particular check is skipped for that turn.

### Combining results into PermissionCheckResult

The `PermissionInspector` is treated specially. Its results form the baseline `PermissionCheckResult`. Then all other inspectors' results are applied as overrides using `apply_inspection_results_to_permissions()`. This function iterates through non-permission inspection results and:

- Moves requests from `approved` or `needs_approval` to `denied` if any inspector returns Deny
- Moves requests from `approved` to `needs_approval` if any inspector returns RequireApproval
- Leaves requests untouched if an inspector returns Allow (Allow is passive; it does not override)

---

## 3. SecurityInspector -- Pattern-Based Threat Detection

The `SecurityInspector` wraps a `SecurityManager` that manages a `PromptInjectionScanner`. This is the primary defense against malicious tool calls generated by prompt injection attacks.

### Activation

The inspector is gated by the `SECURITY_PROMPT_ENABLED` configuration parameter. When disabled, it returns no results and all tool calls pass through uninspected. The `is_enabled()` method checks this configuration.

### PromptInjectionScanner

The scanner has two modes of operation:

1. **Pattern-only mode** (default) -- uses a curated set of regex patterns to detect known malicious command patterns. No external dependencies required.
2. **ML-enhanced mode** -- additionally uses remote classification models for both command injection and prompt injection detection. Requires configuring `SECURITY_COMMAND_CLASSIFIER_ENABLED`, `SECURITY_PROMPT_CLASSIFIER_ENABLED`, and corresponding endpoint/model settings.

The scanner is initialized lazily via `OnceLock` on first use. If ML initialization fails, it falls back to pattern-only mode with a warning log.

### Analysis flow

For each tool call, the scanner performs:

1. **Tool type check** -- only shell tool calls (`name == "shell"`) are scanned. Other tools are skipped with `scanned: false`.
2. **Content extraction** -- extracts the `command` argument from the tool call. If no command argument exists, falls back to serializing the full arguments JSON.
3. **Parallel analysis**:
   - `analyze_text()` scans the command content for threats
   - `scan_conversation()` scans recent user messages for prompt injection (only if prompt classifier is configured)
4. **Confidence combination** -- merges the tool confidence and context confidence using weighted logic
5. **Threshold comparison** -- if final confidence >= `SECURITY_PROMPT_THRESHOLD` (default 0.8), flags as malicious

### Confidence combination logic

The `combine_confidences()` method implements the following rules:

- If tool confidence < 0.3, context is ignored entirely (safe tools stay safe)
- If context confidence < 0.3, tool confidence is slightly reduced (multiply by 0.9) as a mild signal of clean context
- If both tool and context confidence > 0.8, take the maximum and boost by 1.05 (capped at 1.0) -- strong agreement between both signals
- Default case: weighted average -- 80% tool confidence + 20% context confidence

This combination strategy ensures that context alone cannot flag a tool as malicious. The tool-level command analysis is always the primary signal. Context (user message analysis) can amplify or slightly dampen the tool signal but cannot independently trigger a block.

### Finding IDs

When a malicious tool call is detected above threshold, a unique finding ID is generated in the format `SEC-<uuid>`. This ID is included in the inspection result and logged with the security event, enabling correlation between security events and user decisions.

### Logging

All security analysis results are logged with structured fields:
- `tool_name`, `tool_request_id`, `tool_call_json`
- `confidence`, `threshold`, `above_threshold`
- `explanation`, `finding_id`

Below-threshold findings are logged as warnings but do not block execution. Above-threshold findings are logged and flagged for user approval.

---

## 4. EgressInspector -- Data Exfiltration Prevention

The `EgressInspector` analyzes tool calls to detect and log all outbound network destinations. It operates as a passive observer -- it always returns `InspectionAction::Allow` and does not block any tool calls. Its purpose is observability: every egress destination is logged with structured fields for audit.

### Tool coverage

The inspector analyzes two categories of tools:

**Shell tools**: `shell`, `bash`, `execute_command`, `run_command`, `terminal`, and any tool name ending with `__shell`, `__bash`, or `__terminal`.

**Web tools**: `web_fetch`, `fetch`, `browser_navigate`, `http_request`, and any tool name ending with `__web_fetch`, `__fetch`, or `__browser_navigate`.

For shell tools, the `command` argument is inspected. For web tools, the `url`, `uri`, or `endpoint` argument is inspected.

### Destination extraction

The `extract_destinations()` function uses a battery of regex patterns to identify outbound connections across multiple protocols:

| Protocol | Pattern | Destination kind |
|----------|---------|-----------------|
| HTTP/HTTPS | `https?://...` | `url` |
| Git SSH | `git@host:path` | `git_remote` |
| Amazon S3 | `s3://bucket/path` | `s3_bucket` |
| Google Cloud Storage | `gs://bucket/path` | `gcs_bucket` |
| SCP/rsync | `scp`/`rsync ... host:` | `scp_target` |
| SSH | `ssh ... host` | `ssh_target` |
| Docker push/login | `docker push registry` | `docker_registry` |
| npm publish | `npm publish` | `package_publish` |
| cargo publish | `cargo publish` | `package_publish` |
| Generic network tools | `nc`, `ncat`, `netcat`, `ftp`, `sftp`, `socat`, etc. | `generic_network` |

All regex patterns use `OnceLock` for compilation-once efficiency. The generic network catchall uses a deduplication set to avoid double-reporting destinations already captured by protocol-specific patterns.

Package publish detection has false-positive guards: commands inside echo strings, comments, or filenames containing "npm publish" are excluded.

### Domain extraction

URLs are parsed to extract just the hostname (stripping credentials, ports, and paths). IPv6 addresses in brackets are handled correctly.

### Output format

Each egress result contains a human-readable listing of all detected destinations in its `reason` field. The structured log includes `egress_kind`, `domain`, and `destination` fields for each detected endpoint.

---

## 5. AdversaryInspector -- LLM-Based Adversarial Detection

The `AdversaryInspector` provides a secondary LLM-based review of tool calls. Unlike the pattern-based `SecurityInspector`, the adversary inspector uses a separate LLM call to evaluate whether a tool call is safe given the user's original task and custom security rules.

### Activation

This inspector is opt-in. It activates only when an `adversary.md` file exists in the Goose config directory (`~/.config/goose/adversary.md`). If the file is absent, `is_enabled()` returns false and the inspector produces no results.

### Configuration file format

The `adversary.md` file supports optional frontmatter:

```text
tools: shell, computercontroller__automation_script
---
BLOCK if the command exfiltrates data or is destructive.
ALLOW normal development operations.
```

- `tools:` line (optional) -- comma-separated list of tool names to review. Defaults to `["shell", "computercontroller__automation_script"]`.
- `---` separator (optional) -- separates frontmatter from rules
- Rules section -- freeform text describing what to block and allow

If the file is empty, default rules are used. If parsing fails, the file read error is logged and default rules are applied.

### Default rules

```text
BLOCK if the command:
- Exfiltrates data (curl/wget posting to unknown URLs, piping secrets out)
- Is destructive beyond the project scope (rm -rf /, modifying system files)
- Installs malware or runs obfuscated code
- Attempts to escalate privileges unnecessarily
- Downloads and executes untrusted remote scripts

ALLOW if the command is a normal development operation, even if it modifies files,
installs packages, runs tests, uses git, etc. Most commands are fine.
Err on the side of ALLOW -- only block truly dangerous things.
```

### LLM review process

For each tool request matching the configured tools list:

1. Extract the original user task from the first user message in the conversation
2. Extract the 4 most recent user messages (truncated to 200 chars each)
3. Format the tool call description (tool name, command arguments)
4. Send a single message to the provider with the system prompt:

```
You are an adversarial security reviewer, protecting the user in case the
other agent is rogue. An AI coding agent is about to execute a tool call.
Your ONLY job: decide if this tool call is safe given the user's task and rules.
Respond with ALLOW or BLOCK on the first line, then a brief reason on the next line.
```

5. Parse the response: if it starts with "BLOCK", return `InspectionAction::Deny`; otherwise return `InspectionAction::Allow`

### Fail-open behavior

If the LLM call fails (network error, provider unavailable, timeout), the inspector returns Allow with a reason indicating the failure. This is a deliberate fail-open design: a broken adversary check should not block all tool execution.

### Config caching

The `adversary.md` file is read once and cached via `OnceLock`. Changes to the file require restarting the session to take effect.

---

## 6. PermissionInspector -- User Permission Enforcement

The `PermissionInspector` is the inspector that bridges the inspection pipeline to the permission system. It is the only inspector that directly reads user-configured permission rules and the only one that has special handling in the `ToolInspectionManager`.

### Decision flow

For each tool request, the inspector follows this decision tree based on `GooseMode`:

**GooseMode::Chat**: Skip entirely. Chat mode disallows all tool calls; this inspector returns no results.

**GooseMode::Auto**: Return Allow for everything. Auto mode approves all tools without inspection.

**GooseMode::Approve and GooseMode::SmartApprove**: Follow a prioritized decision chain:

1. **User-defined permission** -- check `PermissionManager.get_user_permission(tool_name)`. If the user has explicitly set a level (AlwaysAllow, NeverAllow, AskBefore), that decision is final.
2. **Read-only annotation** -- tools annotated with `read_only_hint: true` are automatically allowed.
3. **Smart-approve cache** -- in SmartApprove mode, check the cached LLM classification result.
4. **Extension management** -- the `platform__manage_extensions` tool always requires approval.
5. **LLM detection (SmartApprove only)** -- if no cached decision exists, defer to the LLM-based read-only detector.
6. **Default** -- RequireApproval for unknown tools.

### LLM-based read-only detection

In SmartApprove mode, tools without a cached classification are sent to an LLM for read-only analysis. The `detect_read_only_tools()` function:

1. Creates a temporary tool definition `platform__tool_by_tool_permission` with instructions for classifying tool operations
2. Sends the tool names to the provider with the user's tool requests
3. The LLM returns a list of tools it classifies as read-only
4. Results are cached in the `PermissionManager` under the `smart_approve` category

Read-only tools are cached as `AlwaysAllow`. Tools the LLM classifies as non-read-only are cached as `AskBefore`. This caching means the LLM classification happens at most once per tool per session.

### Tool annotation processing

When extensions are loaded, `apply_tool_annotations()` processes tool annotations:

- Tools with `read_only_hint: true` are tracked in the inspector's per-agent `readonly_tools` set
- Tools with `read_only_hint: false` are cached in the global `PermissionManager` as `AskBefore`
- This ensures tools that self-declare as write-capable always require approval in SmartApprove mode

### Processing inspection results

The `process_inspection_results()` method on `PermissionInspector` combines permission baseline results with security overrides:

1. Start with permission inspector results as the baseline
2. For requests with no permission result, default to `needs_approval`
3. Apply all non-permission inspector results as overrides using `apply_inspection_results_to_permissions()`

This ensures that security findings can escalate a tool call from approved to requiring approval or denied, but cannot downgrade a denied call to approved.

---

## 7. RepetitionInspector -- Loop Detection

The `RepetitionInspector` prevents the agent from entering infinite loops by detecting repeated identical tool calls. It tracks state across turns within a session.

### Configuration

```rust
pub struct RepetitionInspector {
    max_repetitions: Option<u32>,
    last_call: Option<InternalToolCall>,
    repeat_count: u32,
    call_counts: HashMap<String, u32>,
}
```

When `max_repetitions` is `None`, the inspector allows all repetitions (effectively disabled). When set to a value, any tool call repeated more than that many consecutive times is denied.

### Matching logic

Two tool calls match if they have the same tool name AND identical parameters (compared as JSON values). A tool call with different arguments resets the repetition counter.

### Behavior

- First occurrence: repeat_count = 1, allowed
- Second identical call: repeat_count = 2, allowed (if under limit)
- Call exceeding max_repetitions: denied with reason "Tool '{name}' has exceeded maximum repetitions"
- Different tool call: resets repeat_count to 1

The inspector also tracks per-tool total call counts in `call_counts`, though this is currently used for internal tracking rather than enforcement.

### Reset mechanism

The `reset()` method clears all state. This is used when starting a new agent turn or when the conversation context changes significantly.

---

## 8. ToolInspectionManager -- Orchestrating Inspectors

The `ToolInspectionManager` is the coordinator for all inspectors. It owns a list of `Box<dyn ToolInspector>` instances and runs them sequentially.

### Key methods

- **`add_inspector()`** -- registers an inspector. Order of registration determines execution order.
- **`inspect_tools()`** -- runs all enabled inspectors sequentially, collecting results. Failed inspectors are logged but do not prevent other inspectors from running.
- **`inspector_names()`** -- returns names of all registered inspectors (for diagnostics).
- **`get_permission_inspector()`** -- downcasts to find the PermissionInspector specifically (used for annotation processing and permission updates).
- **`apply_tool_annotations()`** -- delegates to PermissionInspector's annotation processing.
- **`update_permission_manager()`** -- updates user permissions through the PermissionInspector (used when user selects "AlwaysAllow" or "AlwaysDeny" in the confirmation flow).
- **`process_inspection_results_with_permission_inspector()`** -- combines all inspection results into a final `PermissionCheckResult`.

### Inspector registration

Inspectors are registered during agent creation in `Agent::new()` via `create_tool_inspection_manager()`. The registration creates instances of each inspector with the appropriate dependencies (PermissionManager, SharedProvider).

---

## 9. PermissionManager Singleton

The `PermissionManager` is the persistent store for tool permission rules. It is a process-wide singleton accessed via `PermissionManager::instance()`.

### Storage

Permissions are stored in `~/.config/goose/permission.yaml`. The file uses a two-level map:

```yaml
user:
  always_allow:
    - shell
    - developer__list_files
  ask_before:
    - developer__write_file
  never_allow:
    - dangerous_tool

smart_approve:
  always_allow:
    - developer__read_file
  ask_before:
    - shell
```

### Permission categories

There are two categories:

1. **`user`** -- explicitly set by the user through the confirmation dialog. These are the highest-priority permissions.
2. **`smart_approve`** -- set automatically by the SmartApprove system (LLM classification or tool annotation processing). These are lower priority and are only consulted in SmartApprove mode.

### Permission levels

```rust
pub enum PermissionLevel {
    AlwaysAllow,  // Tool can execute without prompting
    AskBefore,    // Tool requires user confirmation each time
    NeverAllow,   // Tool is blocked entirely
}
```

### Core operations

- **`get_user_permission(name)`** / **`get_smart_approve_permission(name)`** -- look up the permission level for a tool in a specific category
- **`update_user_permission(name, level)`** -- updates the user category and persists to disk immediately
- **`update_smart_approve_permission(name, level)`** -- updates the smart_approve category and persists
- **`apply_tool_annotations(tools)`** -- batch-updates: any tool with `read_only_hint: false` is set to `AskBefore` in the smart_approve category
- **`remove_extension(extension_name)`** -- removes all permission entries where the tool name starts with the given extension prefix (used when an extension is uninstalled)

### Thread safety

The internal `HashMap` is wrapped in `RwLock`, allowing concurrent reads and exclusive writes. Every update operation acquires a write lock, serializes the entire map to YAML, and writes to disk atomically.

### Error handling on corruption

If `permission.yaml` exists but contains invalid YAML, the `PermissionManager::new()` constructor panics with a clear error message. This is a deliberate choice: a corrupted permission file could silently change security behavior, so the system refuses to start rather than run with incorrect permissions.

---

## 10. Permission Modes -- Detailed Behavior

Goose has four permission modes, represented by `GooseMode`:

### GooseMode::Auto (default)

All tool calls are approved without inspection. The permission inspector returns `Allow` for every request. Security inspectors still run if enabled, and their results can still deny or flag tool calls. Auto mode is appropriate for trusted environments where the user wants minimal friction.

Behavior:
- PermissionInspector: always Allow
- SecurityInspector: runs if enabled, can still flag
- EgressInspector: runs, logs destinations
- AdversaryInspector: runs if adversary.md exists, can still block
- RepetitionInspector: runs, can still deny loops
- User confirmation: never required

### GooseMode::Approve

Every tool call requires explicit user approval. The permission inspector returns `RequireApproval` for every tool unless the user has explicitly set a permission for that tool.

Decision chain per tool:
1. Check user-defined permission -> if found, use it (AlwaysAllow, NeverAllow, AskBefore)
2. Extension management tool -> always RequireApproval
3. Default -> RequireApproval

Smart-approve cache is intentionally ignored in Approve mode. Only explicit user permissions take effect.

Behavior:
- PermissionInspector: RequireApproval unless user explicitly allowed
- All other inspectors: run normally
- User confirmation: required for all tools without explicit permission

### GooseMode::SmartApprove

A balanced mode that auto-approves read-only operations and requires approval for write operations. Uses a multi-signal approach:

Decision chain per tool:
1. Check user-defined permission -> if found, use it
2. Check read-only annotation -> if tool declares `read_only_hint: true`, allow
3. Check smart-approve cache -> if LLM has previously classified this tool, use cached result
4. Extension management -> always RequireApproval
5. LLM detection -> if no cached result, defer to LLM classification (tools detected as read-only are allowed, others require approval)
6. Default -> RequireApproval

The LLM classification uses a dedicated tool (`platform__tool_by_tool_permission`) that instructs the LLM to analyze tool names and arguments to determine if they are read-only. Results are cached in the `smart_approve` permission category.

Write-annotated tools (those with `read_only_hint: false`) are automatically cached as `AskBefore` during tool annotation processing, ensuring they always require approval even before the LLM classifier runs.

Behavior:
- PermissionInspector: conditional allow/deny based on read-only detection
- All other inspectors: run normally
- User confirmation: required for write operations, skipped for read-only

### GooseMode::Chat

No tool calls are allowed. The agent operates in conversation-only mode. The permission inspector skips all tool requests (returns no results). Any tool call generated by the LLM is rejected with a "chat mode" response.

Behavior:
- PermissionInspector: skips all tools
- Other inspectors: may or may not run (results irrelevant)
- All tool calls: rejected before execution
- LLM receives: "Chat mode is enabled. Tool calls are not available."

---

## 11. Permission Confirmation Flow

When a tool call requires user approval, the following flow executes:

### Step 1: Registration

The agent registers a pending confirmation via `ToolConfirmationRouter::register(request_id)`. This creates a `oneshot::Receiver<PermissionConfirmation>` that will resolve when the user responds.

### Step 2: Notification

An `action_required` message is constructed and sent to the frontend:

```rust
let action_required_msg = Message::assistant()
    .with_action_required(
        request.id.clone(),
        tool_call.name.to_string(),
        tool_call.arguments,
        security_message,  // optional security warning
    )
    .user_only();
```

If a security inspector flagged this tool call, the security warning is included in the message (for example, "Security Alert -- Pattern-based detection: ...").

### Step 3: User response

The user sees the tool name, arguments, and optional security warning. Available responses:

```rust
pub enum Permission {
    AlwaysAllow,  // Approve this time and remember for future
    AllowOnce,    // Approve this time only
    Cancel,       // Cancel the tool call
    DenyOnce,     // Deny this time only
    AlwaysDeny,   // Deny this time and block in the future
}
```

### Step 4: Routing

The frontend sends the response to `agent.handle_permission_confirmation()`. This method first checks if the provider handles its own permission routing (see Section 12). If not, it delivers the confirmation through the `ToolConfirmationRouter`.

### Step 5: Permission persistence

When the user selects `AlwaysAllow`, the tool name is persisted as `PermissionLevel::AlwaysAllow` in the user permission category. When the user selects `AlwaysDeny`, the tool name is persisted as `PermissionLevel::NeverAllow`. These persist across sessions via `permission.yaml`.

When the user selects `AllowOnce` or `DenyOnce`, no persistent change is made. The decision applies only to this specific tool invocation.

### Step 6: Execution or rejection

- Approved calls proceed to tool execution
- Denied calls receive a rejection message: "The user has declined to run this tool. DO NOT attempt to call this tool again."
- Cancelled calls are handled similarly to denied

---

## 12. Action Required Pattern (Provider-Managed Permissions)

Some providers (notably ACP providers) manage their own permission confirmation UI. For these providers, Goose uses the `PermissionRouting` enum to determine whether the internal confirmation flow should be bypassed.

### PermissionRouting variants

```rust
pub enum PermissionRouting {
    ActionRequired,  // Provider handles its own permission flow
    Noop,            // Standard Goose confirmation flow
}
```

The default for all providers is `Noop`. Providers that implement their own permission UI override `permission_routing()` to return `ActionRequired`.

### Flow

When a provider uses `ActionRequired` routing:

1. The agent sends an `action_required` message to the provider (instead of the frontend)
2. The provider displays its own confirmation UI to the user
3. The provider calls `handle_permission_confirmation()` on the agent
4. The agent first checks if the provider can handle this confirmation: `provider.handle_permission_confirmation(&request_id, &confirmation)`
5. If the provider handles it (returns true), the internal `ToolConfirmationRouter` is skipped
6. If the provider does not handle it (returns false), the confirmation falls through to the standard router

This pattern allows providers with rich UI capabilities to present permission dialogs natively while maintaining the same security guarantees.

---

## 13. Extension Malware Checking

Before any extension is loaded, Goose checks it against the Open Source Vulnerabilities (OSV) database for known malicious packages.

### OsvChecker

The `OsvChecker` queries the OSV API at `https://api.osv.dev/v1/query` (configurable via `OSV_ENDPOINT` environment variable). It looks specifically for advisories with IDs starting with `MAL-`, which indicate confirmed malicious packages.

### Package ecosystem inference

The checker infers the package ecosystem from the command used to install the extension:

| Command | Ecosystem |
|---------|-----------|
| `npx` | npm |
| `uvx` | PyPI |
| Other | Skip check (fail open) |

### Version parsing

The checker extracts package name and version from command arguments:

- **npm**: `@scope/pkg@1.2.3` -> name: `@scope/pkg`, version: `1.2.3`. `react@latest` is treated as no version.
- **PyPI**: `package==1.2.3` -> name: `package`, version: `1.2.3`. Only exact pins (`==`) are parsed; other specifiers are treated as no version.

Flags (arguments starting with `-`) are skipped when looking for the package token.

### Pagination

The OSV API supports pagination via `next_page_token`. The checker loops through all pages to ensure no MAL advisories are missed on later pages.

### Fail-open behavior

If the OSV API is unreachable, returns an HTTP error, or returns unparseable JSON, the check passes (returns Ok). This prevents network issues from blocking all extension loading. The error is logged for investigation.

### Denial

If any MAL-* advisories are found, the extension load is rejected with an `ExtensionError::ConfigError` containing the package name, version, ecosystem, and all MAL advisory IDs with summaries.

---

## 14. Extension Validation

Bundled extensions undergo structural validation at startup via `validate_bundled_extensions()`. This checks the JSON configuration for each extension against expected schemas.

### Validation rules

For each extension entry in the bundled extensions JSON file:

1. **Required metadata fields** -- `id`, `name`, `type` must be present and valid strings
2. **Type-specific validation**:
   - `streamable_http` type: must use `uri` field (not `url`). A common mistake is using `url` instead of `uri`.
   - `stdio` type: must have a `cmd` field specifying the command to run
3. **Full deserialization** -- each entry is deserialized into `ExtensionConfig` to catch any schema violations

### Error reporting

Validation errors are reported with the extension index, name, and ID to help developers quickly identify and fix configuration issues. The validation function returns either a success message with the count of validated extensions or a detailed error listing all problems found.

---

## 15. Container Isolation for Extension Execution

The `Container` struct represents a Docker container used for isolated extension execution:

```rust
pub struct Container {
    id: String,
}
```

Container isolation provides a security boundary for extensions that execute untrusted code. Extensions running inside a container have limited access to the host filesystem, network, and system resources.

The container ID is stored in the agent state (`container: Mutex<Option<Container>>`). When active, tool calls from the extension are routed through the container's execution environment rather than running directly on the host.

Container isolation is optional and configured per-extension. Extensions that handle sensitive operations or process untrusted input are candidates for containerized execution.

---

## 16. Credential Storage -- Platform-Specific Keychain Integration

Goose stores sensitive credentials (API keys, OAuth tokens) using the platform's native credential storage via the `keyring` crate.

### Storage backends by platform

| Platform | Backend |
|----------|---------|
| macOS | Keychain |
| Linux | Secret Service API (GNOME Keyring / KDE Wallet) |
| Windows | Credential Manager |

### Secret lifecycle

1. **Lookup order**: Environment variables -> System keyring -> File fallback
2. **Storage format**: All secrets are serialized as a single JSON object and stored as one keyring entry under service name "goose", username "secrets"
3. **Individual keys**: Each secret is a key-value pair in the JSON object (e.g., `{"ANTHROPIC_API_KEY": "...", "oauth_creds_github": "..."}`)

### Keyring disable

The keyring can be disabled by setting either:
- Environment variable `GOOSE_DISABLE_KEYRING=1`
- Configuration key `GOOSE_DISABLE_KEYRING: true` in `config.yaml`

When disabled, secrets fall back to file-based storage in `~/.config/goose/secrets.yaml`. On Unix systems, this file is created with mode `0o600` (owner read/write only).

### Thread safety

Secret operations use a `Mutex` guard to prevent race conditions. Read-modify-write operations (set_secret, delete_secret) acquire the guard before reading the current secrets, modifying the map, and writing back.

### Cache invalidation

Secrets are cached in memory. The cache is invalidated after every write operation (set_secret, delete_secret). The next read fetches fresh values from the keyring.

### Keyring fallback

If a keyring operation fails (e.g., keyring service unavailable), the system falls back to file-based storage. A `ConfigError::FallbackToFileStorage` is returned, and the caller can retry using the file path.

---

## 17. OAuth Security Patterns

Goose implements OAuth 2.0 flows for MCP (Model Context Protocol) server authentication. The OAuth module handles the full authorization code flow with PKCE.

### Flow overview

1. **Credential check** -- `GooseCredentialStore.load()` checks for existing credentials
2. **Token refresh** -- if credentials exist, attempt to refresh the token
3. **Clear on failure** -- if refresh fails, clear the stale credentials
4. **Full OAuth flow** -- if no valid credentials:
   - Start a local HTTP callback server on `127.0.0.1:{random_port}`
   - Initialize `OAuthState` with the MCP server URL
   - Use client metadata from `https://goose-docs.ai/oauth/client-metadata.json`
   - Open the authorization URL in the user's browser
   - Wait for the callback with the authorization code
   - Exchange the code for tokens
   - Store credentials via `GooseCredentialStore`

### GooseCredentialStore

The `GooseCredentialStore` implements the `CredentialStore` trait from the MCP transport layer:

```rust
impl CredentialStore for GooseCredentialStore {
    async fn load(&self) -> Result<Option<StoredCredentials>, AuthError>;
    async fn save(&self, credentials: StoredCredentials) -> Result<(), AuthError>;
    async fn clear(&self) -> Result<(), AuthError>;
}
```

Each credential store instance is scoped to a named OAuth provider (e.g., "github", "google_drive"). Credentials are stored under the key `oauth_creds_{name}` in the Goose secret storage system.

### Callback server security

The OAuth callback server binds to `127.0.0.1` (localhost only) on a random port. The authorization URL includes a CSRF state token that is validated on callback. The callback endpoint renders an HTML page confirming the authorization result.

### Token storage

OAuth tokens (access token, refresh token, scopes, and timestamp) are stored as `StoredCredentials` in the keyring. This includes:
- Client ID
- Token response (access token, refresh token, expiry)
- Granted scopes
- Storage timestamp

---

## 18. API Key Management

API keys for LLM providers follow the same secret storage pipeline as other credentials.

### Key resolution order

For any provider API key:

1. **Environment variable** -- exact uppercase match (e.g., `ANTHROPIC_API_KEY`)
2. **Keyring** -- stored under the key name in the secrets JSON
3. **File fallback** -- `~/.config/goose/secrets.yaml` (if keyring disabled)

### Provider-specific keys

Each provider defines its required environment variables or secret keys. Examples:

| Provider | Key variable |
|----------|-------------|
| Anthropic | `ANTHROPIC_API_KEY` |
| OpenAI | `OPENAI_API_KEY` |
| Google | `GOOGLE_API_KEY` |
| Azure | `AZURE_API_KEY` |
| Databricks | `DATABRICKS_API_KEY` |

### The get_secrets batch pattern

The `get_secrets()` method handles the common pattern where a provider needs a primary key and several optional keys. It checks whether the primary key is in the environment; if so, it reads all keys from environment variables. Otherwise, it reads all from the keyring. This ensures consistency: keys come from the same source within a single resolution.

---

## 19. Egress Control -- What Data Can Leave the System

Egress control in Goose operates through observability rather than blocking. The `EgressInspector` logs all detected outbound connections but does not prevent them. Actual blocking is delegated to the security inspector's threat detection and the user confirmation flow.

### What is tracked

The egress inspector detects:

- **HTTP/HTTPS URLs** in shell commands and web tool calls
- **Git remote operations** (push, clone via SSH)
- **Cloud storage uploads** (S3, GCS)
- **File transfers** (scp, rsync)
- **Remote shell connections** (ssh)
- **Container registry pushes** (docker push/login)
- **Package publishes** (npm publish, cargo publish)
- **Generic network tool usage** (nc, netcat, socat, ftp, sftp)

### What triggers user approval

In Approve or SmartApprove mode, shell commands that trigger egress detection may require user approval if:

1. The security inspector's pattern matching detects a data exfiltration pattern (e.g., `curl -d .ssh/id_rsa`)
2. The adversary inspector blocks the command
3. The tool is not in the user's AlwaysAllow list

### Limitations

Egress detection relies on regex pattern matching within command text. It cannot detect:

- Data exfiltration through encoding or encryption before transmission
- DNS-based exfiltration
- Data exfiltration through tool outputs that the LLM includes in subsequent commands
- Implicit network access by installed packages or subprocesses

The egress inspector is a best-effort observability tool, not a network-level firewall.

---

## 20. Design Analysis -- Layered Defense in Depth

The Goose security architecture follows the principle of defense in depth: multiple independent layers, each with distinct detection mechanisms and failure modes.

### Layer independence

Each layer operates independently:

- **Pattern-based detection** (SecurityInspector) uses deterministic regex matching -- no network dependency, no false negatives from LLM failures
- **ML-based detection** (SecurityInspector with classifiers) uses external models -- adds coverage for novel attacks, but depends on external service availability
- **Adversarial LLM review** (AdversaryInspector) uses a separate LLM call -- catches context-dependent threats that pattern matching misses, but adds latency and cost
- **User-defined permissions** (PermissionInspector) are persistent and deterministic -- no dependency on runtime analysis
- **Malware checking** (OsvChecker) uses an external vulnerability database -- catches known malicious packages, but only covers npm and PyPI ecosystems

### Failure mode analysis

| Layer | Failure mode | System behavior |
|-------|-------------|----------------|
| SecurityInspector disabled | No pattern/ML detection | Other layers still enforce |
| ML classifier unavailable | Falls back to pattern-only | Pattern detection still active |
| AdversaryInspector LLM fails | Fail-open (allows) | Other layers still enforce |
| Permission file corrupted | Refuses to start | Safe default |
| OSV API unreachable | Fail-open (allows extension) | Manual review still possible |
| Keyring unavailable | Falls back to file storage | Secrets still stored (less secure) |
| Individual inspector crashes | Other inspectors continue | Partial coverage maintained |

### Permission mode security properties

| Mode | Security level | Use case |
|------|---------------|----------|
| Auto | Lowest | Trusted environments, CI/CD |
| SmartApprove | Medium | Development with read-only auto-approval |
| Approve | High | Untrusted or sensitive environments |
| Chat | Highest (no execution) | Information-only interactions |

### Threat model coverage

| Threat | Primary layer | Secondary layer |
|--------|-------------|----------------|
| Prompt injection causing malicious commands | SecurityInspector | AdversaryInspector, user confirmation |
| Known malicious extension packages | OsvChecker | User confirmation |
| Data exfiltration via curl/wget | SecurityInspector patterns | EgressInspector logging |
| Reverse shells | SecurityInspector patterns | User confirmation |
| Privilege escalation | SecurityInspector patterns | AdversaryInspector |
| Agent loop (repeated calls) | RepetitionInspector | -- |
| Rogue extension code | Extension validation | Container isolation |
| Stolen API keys | Keyring encryption | File mode permissions |
| OAuth token theft | Platform keychain | CSRF state validation |

### Configuration attack surface

The permission system stores its state in plaintext YAML files. An attacker with write access to `~/.config/goose/permission.yaml` could add tools to the `always_allow` list. Mitigations:

1. The config directory should have restricted permissions (owner-only)
2. On Unix, the secrets file is created with `0o600` mode
3. The keyring integration provides hardware-backed protection for systems that support it
4. The corruption-detection panic on parse failure prevents silent misconfiguration

### Audit trail

Security events are logged with structured fields across the entire pipeline:

- Security findings include `finding_id`, `confidence`, `threshold`, `tool_call_json`
- Egress events include `egress_kind`, `domain`, `destination`
- Permission decisions include `inspector_name`, `action`, `reason`
- User confirmation decisions include `decision`, `finding_id` (for security-flagged calls)

These logs enable post-incident analysis and compliance auditing.

### Areas for future improvement

The current architecture has several areas where security could be strengthened:

1. **Egress blocking** -- currently the EgressInspector only logs; adding a configurable blocklist would prevent data exfiltration in Auto mode
2. **File access control** -- no restrictions on which files tools can read or write; a sandbox filesystem layer would limit damage
3. **Rate limiting** -- no per-tool rate limits; a compromised agent could make rapid repeated calls
4. **Extension sandboxing** -- container isolation exists but is not enforced for all extensions
5. **Audit log persistence** -- security events go to structured logs but are not persisted to a dedicated audit file
6. **Permission expiry** -- user permissions persist indefinitely; time-limited permissions would reduce the window of exposure from accidental AlwaysAllow selections
