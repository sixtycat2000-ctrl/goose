# Agent Loop and Conversation Flow

## 1. Overview

The agent loop is the core execution engine of Goose. It receives a user message, streams a response from a language model provider, dispatches any tool calls the model requests, feeds the tool results back, and repeats until the model produces a text-only response or a termination condition triggers. Every user interaction passes through a single entry point -- the `reply()` method on the `Agent` struct -- which delegates to `reply_internal()` for the actual agentic loop.

The loop is designed around streaming: the provider yields chunks incrementally, tool calls are dispatched concurrently, and the caller receives an `AgentEvent` stream that interleaves partial messages, MCP notifications, and history-replacement signals. This document traces the full lifecycle of a user message through the agent, from initial routing to final output, covering every subsystem the loop touches.

---

## 2. The Agent Struct

Defined in `crates/goose/src/agents/agent.rs`, the `Agent` struct holds all mutable state required for an interactive session.

### Fields

```rust
pub struct Agent {
    pub(super) provider: SharedProvider,
    pub config: AgentConfig,
    pub(super) current_goose_mode: Mutex<GooseMode>,
    pub extension_manager: Arc<ExtensionManager>,
    pub(super) final_output_tool: Arc<Mutex<Option<FinalOutputTool>>>,
    pub(super) frontend_tools: Mutex<HashMap<String, FrontendTool>>,
    pub(super) frontend_instructions: Mutex<Option<String>>,
    pub(super) prompt_manager: Mutex<PromptManager>,
    pub tool_confirmation_router: ToolConfirmationRouter,
    pub(super) tool_result_tx: mpsc::Sender<(String, ToolResult<CallToolResult>)>,
    pub(super) tool_result_rx: ToolResultReceiver,
    pub(super) retry_manager: RetryManager,
    pub(super) tool_inspection_manager: ToolInspectionManager,
    container: Mutex<Option<Container>>,
}
```

**Provider** (`SharedProvider`): An `Arc<Mutex<Option<Arc<dyn Provider>>>>`. The indirection through `Option` exists because the provider is set after construction via `update_provider()`. The `Mutex` allows the provider to be swapped at runtime (for example, when a session is resumed with a different model).

**AgentConfig**: Immutable configuration that includes a `SessionManager`, `PermissionManager`, optional scheduler service, the initial `GooseMode`, a session-naming disable flag, and a `GoosePlatform` discriminator (CLI vs Desktop).

**current_goose_mode**: A `Mutex<GooseMode>` that can be changed mid-session. Modes affect tool execution behavior: `Auto` executes everything, `SmartApprove` applies tool annotations to pre-approve safe tools, `Chat` skips all tool calls, and the default mode routes everything through the inspection pipeline.

**extension_manager**: An `Arc<ExtensionManager>` that manages the lifecycle of all MCP extensions. It handles tool discovery, dispatch, and prompt enumeration. Shared across the agent and sub-agents.

**final_output_tool**: Optional. Present only when the agent is executing a recipe with a structured output schema. When set, the agent loop checks it on every iteration and terminates when a final output has been collected.

**frontend_tools**: A map of tool names to `FrontendTool` instances. Frontend tools are dispatched by the UI layer (e.g., a Tauri desktop app), handled by the backend. The agent's role is to route these requests to the UI and wait for the result via `tool_result_rx`.

**prompt_manager**: Manages the system prompt, including extensions info, extras keyed by string, hint files, and an optional override template. The prompt is rebuilt whenever tools change or new subdirectory hints are loaded.

**tool_confirmation_router**: A one-shot channel registry that pairs tool approval requests with user confirmations. When the inspection pipeline determines a tool needs approval, the agent registers a channel, emits an `ActionRequired` message to the UI, and awaits the user's decision.

**tool_result_tx / tool_result_rx**: An mpsc channel pair. Frontend tool results are sent through `tool_result_tx` by the UI layer and received on `tool_result_rx` inside the agent loop. The receiver is wrapped in `Arc<Mutex<>>` (`ToolResultReceiver`) because it must be shared across borrow boundaries.

**retry_manager**: Tracks retry attempt count. In recipe execution, the agent can retry from the initial state if success checks fail.

**tool_inspection_manager**: Holds the ordered pipeline of inspectors (security, egress, adversary, permission, repetition). Each tool call passes through this pipeline before execution.

**container**: An optional Docker container. When set, all stdio-based extensions are launched via `docker exec` inside this container.

### Construction

`Agent::new()` reads global `Config` and delegates to `Agent::with_config()`. The constructor creates the mpsc channel, initializes the `ExtensionManager` with platform-specific capabilities (Desktop gets MCP UI support, CLI does not), and builds the tool inspection pipeline with all five inspectors registered in priority order.

### AgentConfig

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

The `session_manager` handles persistence: saving messages, updating metadata, and generating session names. The `permission_manager` stores user-configured allow/deny rules that the `PermissionInspector` consults. The `scheduler_service` enables scheduled/recurring recipe execution.

---

## 3. Reply Method Entry Point

The `reply()` method is the public API that begins every agent interaction. Its signature:

```rust
pub async fn reply(
    &self,
    user_message: Message,
    session_config: SessionConfig,
    cancel_token: Option<CancellationToken>,
) -> Result<BoxStream<'_, Result<AgentEvent>>>
```

It returns a stream of `AgentEvent` values, which the caller consumes to update the UI and track conversation state.

### Step-by-step flow

**1. Handle elicitation responses**

The method first iterates over the message content looking for `ActionRequired` entries with `ElicitationResponse` data. These are user replies to elicitation prompts (e.g., OAuth consent, form inputs). Each response is submitted to the global `ActionRequiredManager` and saved to the session. If submission fails, the method returns a single-message stream with the error.

**2. Track slash command usage**

If the message text starts with `/`, the method checks whether it matches a registered recipe command and emits telemetry. This tracking is anonymous -- the command name is recorded in the session, and only the usage event (not the name) goes to telemetry.

**3. Execute built-in commands**

`execute_command()` handles slash commands like `/compact`, `/clear`, `/clear_history`. These return an `Option<Message>`:
- If a command produces an assistant response, both the user message and response are saved to the session. For commands that modify history (`/compact`, `/clear`), a `HistoryReplaced` event is also yielded so the UI can update its state.
- If a command produces a non-assistant resolved message (a rewritten user message), both are saved.
- If no command matches, only the user message is saved.

**4. Check auto-compaction**

After saving the user message, the method calls `check_if_compaction_needed()` with the current provider and conversation. If the conversation exceeds the threshold (default 80% of the context window), auto-compaction triggers:
1. An `InlineMessage` notification is yielded ("Exceeded auto-compact threshold of X%").
2. A `ThinkingMessage` notification is yielded ("goose is compacting the conversation...").
3. `compact_messages()` summarizes the conversation.
4. `session_manager.replace_conversation()` persists the compacted version.
5. A `HistoryReplaced` event is yielded with the new conversation.
6. An `InlineMessage` notification confirms completion ("Compaction complete").

If compaction fails, an error message is yielded and the stream ends.

**5. Delegate to reply_internal()**

The (possibly compacted) conversation is passed to `reply_internal()`, which implements the core agentic loop.

---

## 4. The Core Agent Loop (reply_internal)

```rust
async fn reply_internal(
    &self,
    conversation: Conversation,
    session_config: SessionConfig,
    session: Session,
    cancel_token: Option<CancellationToken>,
) -> Result<BoxStream<'_, Result<AgentEvent>>>
```

### 4.1 Preparation phase

**prepare_reply_context()** does four things:
1. Calls `fix_conversation()` to repair any structural issues (orphaned tool results, missing responses, role alternation violations).
2. Calls `prepare_tools_and_prompt()` to collect all tools from extensions and frontend registrations, sort them alphabetically (for prompt caching stability), and build the system prompt.
3. Reads the current goose mode and applies tool annotations if in `SmartApprove` mode.
4. Computes the `tool_call_cut_off` -- the threshold for background tool-pair summarization. This is derived from the context limit and compaction threshold, clamped to [10, 500].

**reset_retry_attempts()** zeroes the retry counter and resets the repetition inspector.

**Session naming** is launched as a fire-and-forget `tokio::spawn` task (unless disabled). The `SessionManager.maybe_update_name()` method takes the first three user messages and asks the provider to generate a concise description. This runs concurrently with the main loop and has no effect on the loop's behavior.

**Pre-turn tool count** is recorded to distinguish tool calls from the current reply cycle versus those already in the conversation. This protects the current turn's tool calls from background summarization.

### 4.2 The infinite loop

The loop body is a `loop {}` with the following structure:

```
loop {
    check cancel token
    check final_output_tool (recipe termination)
    increment turns, check max_turns
    inject moim context
    stream response from provider
    start background tool-pair summarization
    process each streaming chunk:
        Ok(response) -> categorize tools, inspect, dispatch, collect results
        Err(ContextLengthExceeded) -> attempt compaction (max 2)
        Err(CreditsExhausted) -> notify with top-up URL
        Err(NetworkError) -> ask user to resend
        Err(other) -> generic retry message
    if tools updated -> re-prepare tools and prompt
    if no tools called -> check retry logic or final output
    append tool pair summaries
    save messages to session
}
```

### 4.3 Cancel token check

At the top of every iteration, the loop checks `is_token_cancelled(&cancel_token)`. If the token is cancelled (user clicked stop), the loop breaks immediately. The tool-pair summarization task is also aborted on cancellation.

### 4.4 Final output check

If `final_output_tool` is set and has collected a final output, the agent yields it as a message and breaks. This is the termination path for recipe execution.

### 4.5 Turn management

`turns_taken` increments at the start of each iteration. When it exceeds `max_turns` (default 1000, configurable via `GOOSE_MAX_TURNS`), the agent yields a message asking the user whether to continue and breaks.

### 4.6 Moim injection

`inject_moim()` adds dynamic context from extensions before each LLM call. This is covered in detail in section 12.

### 4.7 Streaming from provider

`stream_response_from_provider()` filters the conversation to agent-visible messages, handles toolshim post-processing if enabled, and returns a `MessageStream`. Each chunk is a `(Option<Message>, Option<ProviderUsage>)` tuple.

### 4.8 Background tool-pair summarization

After the provider stream starts, `maybe_summarize_tool_pairs()` is launched as a `JoinHandle`. This task summarizes older tool call/response pairs in the background, reducing context for future turns. The results are awaited and applied after the inner streaming loop completes. Tool pairs from the current turn are protected from summarization by the `protect_last_n` parameter.

---

## 5. Tool Categorization and Routing

When the provider returns a message containing tool calls, the agent must decide how to handle each one. The `categorize_tool_requests()` method performs this classification.

### 5.1 Coercion

Before categorization, all tool arguments are coerced to match their declared schema. String values are converted to numbers, integers, or booleans when the schema expects those types. This handles LLM providers that return all arguments as strings.

### 5.2 Tool meta merge

Registry tool metadata (from `tool.meta`) is merged into the request's `tool_meta` field. Existing keys take precedence, preserving provider-specific markers like `goose.external_dispatch`.

### 5.3 Categorization

Each `ToolRequest` is placed into one of three buckets:

1. **Frontend requests**: The tool name matches a registered frontend tool. These are handled by the UI layer.
2. **Remaining requests**: Everything else. These go through the inspection pipeline (unless in Chat mode).
3. **Externally dispatched**: Requests with the `goose.external_dispatch` marker. The provider already executed these. They are included in the filtered message for conversation history purposes.

The method returns a `ToolCategorizeResult`:

```rust
pub struct ToolCategorizeResult {
    pub frontend_requests: Vec<ToolRequest>,
    pub remaining_requests: Vec<ToolRequest>,
    pub filtered_response: Message,
}
```

The `filtered_response` is the original message with frontend tool requests removed. It also suppresses replayed thinking content when the turn has already streamed thinking chunks, to avoid duplication in the UI.

### 5.4 Chat mode handling

When `goose_mode` is `GooseMode::Chat`, all remaining tool requests receive a synthetic "skipped" response. The `CHAT_MODE_TOOL_SKIPPED_RESPONSE` constant provides instructions for the model to explain what the tool call would have done, structured as a plan for the user. The model is explicitly told to present this as a plan and to avoid apologizing.

---

## 6. Tool Execution Pipeline

For non-frontend, non-chat-mode tool requests, execution follows this pipeline:

### 6.1 Inspection

`tool_inspection_manager.inspect_tools()` runs all five inspectors in order:

1. **SecurityInspector**: Pattern-matches tool arguments against known attack signatures (prompt injection patterns, suspicious command chains).

2. **EgressInspector**: Analyzes tool outputs and arguments for data exfiltration indicators -- URLs pointing to known data-collection endpoints, large base64-encoded payloads in arguments, etc.

3. **AdversaryInspector**: Uses an LLM call to evaluate whether the tool call appears adversarial. This inspector is enabled by the presence of `~/.config/goose/adversary.md`. It provides the most nuanced detection at the cost of an additional LLM call per tool.

4. **PermissionInspector**: Checks the user's configured permission rules. Tools can be pre-approved based on name patterns, argument patterns, or global settings. The inspector returns one of: `Approved`, `NeedsApproval`, or `Denied`.

5. **RepetitionInspector**: Detects loops where the agent repeatedly calls the same tool with the same or similar arguments. This prevents infinite loops caused by the model getting stuck.

### 6.2 Permission processing

`process_inspection_results_with_permission_inspector()` consolidates the inspection results into a `PermissionCheckResult`:

```rust
pub struct PermissionCheckResult {
    pub approved: Vec<ToolRequest>,
    pub needs_approval: Vec<ToolRequest>,
    pub denied: Vec<ToolRequest>,
}
```

If the method returns `None` (no permission inspector available), all requests default to `needs_approval`.

### 6.3 Approved tool execution

Approved tools are dispatched immediately via `handle_approved_and_denied_tools()`. For each approved request:
1. `dispatch_tool_call()` routes the call to the appropriate handler.
2. The result is wrapped in a `tool_stream()` combining any MCP notifications with the final result.
3. Denied tools receive the `DECLINED_RESPONSE` message, which instructs the model to stop attempting the tool and explain the situation.

### 6.4 Approval-required tool execution

Tools requiring approval go through `handle_approval_tool_requests()`. For each request:
1. The agent registers a one-shot channel via `tool_confirmation_router.register()`.
2. An `ActionRequired` message is emitted to the UI with the tool name, arguments, and any security message from the inspection pipeline.
3. The agent awaits the user's confirmation.
4. If the user allows the tool (`AllowOnce` or `AlwaysAllow`), the tool is dispatched. `AlwaysAllow` also updates the `PermissionManager` to auto-approve future calls to this tool.
5. If the user denies (`DenyOnce` or `AlwaysDeny`), the `DECLINED_RESPONSE` is attached. `AlwaysDeny` updates the `PermissionManager` to block future calls.

### 6.5 Concurrent tool execution

After approval processing, all tool futures are combined into a single stream via `stream::select_all()`. The inner loop uses `tokio::select!` with a biased priority toward tool results, interleaving:
- Tool result items: Attach the result to the response map. If the tool was an extension management tool and succeeded, mark `tools_updated = true`.
- MCP notification items: Yield as `AgentEvent::McpNotification`.
- A 100ms timeout: Drain any pending elicitation messages from `ActionRequiredManager`.

### 6.6 The dispatch_tool_call method

This method routes individual tool calls:

```rust
pub async fn dispatch_tool_call(
    &self,
    tool_call: CallToolRequestParams,
    request_id: String,
    cancellation_token: Option<CancellationToken>,
    session: &Session,
) -> (String, Result<ToolCallResult, ErrorData>)
```

Routing logic, in order:
1. **Schedule management** (`PLATFORM_MANAGE_SCHEDULE_TOOL_NAME`): Handled inline by `handle_schedule_management()`.
2. **Final output** (`FINAL_OUTPUT_TOOL_NAME`): Delegated to `FinalOutputTool.execute_tool_call()`.
3. **Frontend tools**: Returns an `INTERNAL_ERROR` -- these should have been handled earlier in the categorization phase.
4. **All other tools**: Delegated to `ExtensionManager.dispatch_tool_call()`.

The result passes through `large_response_handler::process_tool_response()` to truncate excessively large tool outputs before they enter the conversation.

---

## 7. Streaming Architecture

### 7.1 AgentEvent

```rust
pub enum AgentEvent {
    Message(Message),
    McpNotification((String, ServerNotification)),
    HistoryReplaced(Conversation),
}
```

- `Message`: The primary event type. Carries user messages, assistant responses, tool request/response messages, action-required prompts, and system notifications.
- `McpNotification`: A (request_id, ServerNotification) pair. Used for progress updates, logging, and other notifications emitted by MCP servers during tool execution.
- `HistoryReplaced`: Emitted when the conversation is compacted or otherwise modified. Carries the full replacement conversation so the UI can synchronize its state.

### 7.2 ToolStream

```rust
pub type ToolStream = Pin<Box<dyn Stream<Item = ToolStreamItem<ToolResult<CallToolResult>>> + Send>>;

pub enum ToolStreamItem<T> {
    Message(ServerNotification),
    Result(T),
}
```

The `tool_stream()` combinator interleaves MCP notifications with the final tool result using `tokio::select!`:

```rust
pub fn tool_stream<S, F>(rx: S, done: F) -> ToolStream
where
    S: Stream<Item = ServerNotification> + Send + Unpin + 'static,
    F: Future<Output = ToolResult<CallToolResult>> + Send + 'static,
{
    Box::pin(async_stream::stream! {
        tokio::pin!(done);
        let mut rx = rx;
        loop {
            tokio::select! {
                Some(msg) = rx.next() => {
                    yield ToolStreamItem::Message(msg);
                }
                r = &mut done => {
                    yield ToolStreamItem::Result(r);
                    break;
                }
            }
        }
    })
}
```

Notifications arrive in real-time while the tool is executing. Once the result future resolves, the final `ToolStreamItem::Result` is yielded and the stream ends. This design ensures that long-running tools (like file searches or shell commands) can provide progress feedback.

### 7.3 ToolCallResult

```rust
pub struct ToolCallResult {
    pub result: Box<dyn Future<Output = ToolResult<CallToolResult>> + Send + Unpin>,
    pub notification_stream: Option<Box<dyn Stream<Item = ServerNotification> + Send + Unpin>>,
}
```

Some MCP implementations (notably stdio-based servers) cannot associate notifications with specific tool calls. The `notification_stream` field captures all notifications emitted during a tool call's execution, providing request-scoped notification delivery.

### 7.4 stream_response_from_provider

This method wraps the provider's `stream()` method with two enhancements:
1. **Error enhancement**: If the provider returns a model-not-found error (HTTP 4xx with "model" in the message), it fetches recommended models from the provider and appends them to the error message.
2. **Toolshim post-processing**: When `toolshim` is enabled in the model config (for models that do not support native tool calling), the method intercepts the response and uses an `OllamaInterpreter` to extract structured tool calls from the text response.

---

## 8. Error Recovery

The agent loop handles provider errors with specific recovery strategies for each error type.

### 8.1 ContextLengthExceeded

When the conversation exceeds the model's context window:
1. `compaction_attempts` increments.
2. If `compaction_attempts >= 2`, the loop terminates with an error message suggesting the user try a shorter message, a larger-context model, or a new session.
3. Otherwise, the agent yields inline/thinking notifications, calls `compact_messages()`, replaces the conversation in the session, emits `HistoryReplaced`, and breaks the inner loop to restart with the compacted conversation.

The two-attempt limit prevents an infinite compaction loop. Progressive removal of tool responses (0%, 10%, 20%, 50%, 100%) within `do_compact()` provides additional fallback if the first compaction attempt still exceeds the limit.

### 8.2 CreditsExhausted

The agent yields a `CreditsExhausted` system notification containing the provider's top-up URL (if available). The message text varies based on whether the URL is present. The loop then breaks.

### 8.3 NetworkError

A network error produces a message asking the user to resend. The loop breaks, giving the user an opportunity to retry after their network recovers.

### 8.4 Other errors

Generic provider errors produce a message with the error text and a suggestion to retry if the error seems transient. The loop breaks.

### 8.5 Tool call parse errors

If a tool request's `tool_call` field contains an `Err` (malformed or truncated), the agent yields a message explaining that the tool call could not be parsed and sets `exit_chat = true`. This prevents the model from continuing with incomplete tool definitions.

---

## 9. Context Management in the Loop

### 9.1 Auto-compaction trigger

Before entering `reply_internal()`, the `reply()` method checks whether the conversation exceeds the auto-compaction threshold:

```rust
let needs_auto_compact = check_if_compaction_needed(
    self.provider().await?.as_ref(),
    &conversation,
    None,
    &session,
).await?;
```

The threshold defaults to 0.8 (80% of context window). Token counting uses session metadata (`total_tokens`) when available, falling back to a local token counter. Providers that manage their own context (`manages_own_context()`) skip this check entirely.

### 9.2 Compaction process

`compact_messages()` performs the summarization:
1. Filters agent-visible messages and formats them for the summarization prompt.
2. Calls `do_compact()`, which attempts progressive tool-response removal (0%, 10%, 20%, 50%, 100%) until the summary fits within the context limit.
3. Marks original messages as `agent_invisible` (user-visible only).
4. Appends the summary as a user-visible, agent-visible message.
5. Appends a continuation message instructing the model to continue naturally.
6. Optionally re-appends the most recent user message (for non-manual compacts).

### 9.3 Tool-pair summarization

Running in the background via `maybe_summarize_tool_pairs()`, this task:
1. Identifies tool call IDs eligible for summarization (older than the cutoff, excluding the current turn).
2. Summarizes up to 10 tool pairs per iteration (`TOOLCALL_SUMMARIZATION_BATCH_SIZE`).
3. Returns `(Message, tool_id)` pairs.

After the background task completes, the agent:
1. Locates the original request/response messages for each tool ID.
2. Marks them as `agent_invisible`.
3. Appends the summary message.

This incremental approach keeps the context window manageable without the disruption of full compaction.

### 9.4 Tool call cutoff computation

```rust
pub fn compute_tool_call_cutoff(context_limit: usize, compaction_threshold: f64) -> usize {
    let effective_limit = (context_limit as f64 * threshold) as usize;
    (3 * effective_limit / 20_000).clamp(10, 500)
}
```

This formula scales the cutoff proportionally with the effective context window size. A 128K context at 80% threshold yields a cutoff of 15; a 1M context yields 120.

---

## 10. Session Naming

Session naming runs as a fire-and-forget task spawned at the beginning of `reply_internal()`:

```rust
tokio::spawn(async move {
    if let Err(e) = manager_for_spawn
        .maybe_update_name(&session_id, provider)
        .await
    {
        warn!("Failed to generate session description: {}", e);
    }
});
```

The `maybe_update_name()` method:
1. Checks whether the session already has a non-default name. If so, it returns immediately.
2. Takes the first three user messages from the session.
3. Sends them to the provider with a prompt asking for a concise session description.
4. Updates the session's `name` field with the result.

This is disabled when `AgentConfig.disable_session_naming` is true, which is useful in batch/automated scenarios where naming overhead is unnecessary.

---

## 11. Extension Integration in the Loop

### 11.1 Extension loading

Three loading paths exist:

**add_extension()**: Loads a single extension and immediately persists its state to the session. Used for individual extension additions.

**add_extensions_bulk()**: Loads multiple extensions in parallel using `futures::future::join_all()`. Acquires the container lock once upfront (preventing serialization of the parallel futures) and persists state once at the end. Returns a `Vec<ExtensionLoadResult>` reporting success/failure for each extension.

**load_extensions_from_session()**: Reads extension configs from session metadata and loads each one. Skips already-loaded extensions. Persists state once after all loads complete.

### 11.2 Extension state during the loop

When a tool call enables or disables an extension (via `MANAGE_EXTENSIONS_TOOL_NAME_COMPLETE`), the agent:
1. Tracks the request IDs for extension management calls.
2. After all tool futures resolve, checks whether all extension operations succeeded.
3. If successful, calls `save_extension_state()` to persist the new extension configuration.
4. Sets `tools_updated = true`, triggering a re-prepare of tools and prompt on the next iteration.

### 11.3 Tool re-preparation

When `tools_updated` is true (or new subdirectory hints are loaded), the loop calls `prepare_tools_and_prompt()` to rebuild the tool list and system prompt. This ensures the provider sees the correct set of available tools on the next iteration.

---

## 12. The moim Context Injection

The moim (short for "moment-in-time information") system injects dynamic context into the conversation before each LLM call. This context is transient: it is added to the messages sent to the provider but is not persisted to the session.

### 12.1 inject_moim()

```rust
pub async fn inject_moim(
    session_id: &str,
    conversation: Conversation,
    extension_manager: &ExtensionManager,
    working_dir: &Path,
) -> Conversation
```

The function:
1. Calls `extension_manager.collect_moim()` to gather context from all extensions.
2. If context is available, finds the position of the last assistant message.
3. Inserts a user message containing the moim context at that position (just before the last assistant message, so it serves as context for the next assistant turn).
4. Calls `fix_conversation()` on the modified messages to ensure structural validity.
5. Validates that the fix did not produce unexpected issues (issues beyond the expected merges and placeholder additions). If unexpected issues are found, the original conversation is returned unchanged.

### 12.2 Extension-provided context

Extensions can provide moim context via `collect_moim()`. This typically includes:
- Current working directory contents
- Recently modified files
- Extension-specific environmental data (git status, open files, etc.)

The moim context is wrapped in `<info-msg>` tags and includes the working directory path.

### 12.3 Position in the loop

Moim injection happens on every iteration of the agent loop, before the provider call. The injected content is ephemeral: it modifies the conversation sent to the provider but does not affect the stored conversation in the agent's `conversation` variable. The `conversation_with_moim` local variable is used only for the provider call.

---

## 13. Conversation Fix-Up

The `fix_conversation()` function repairs malformed conversations before they are sent to the LLM provider. It operates on agent-visible messages while preserving the position of non-visible messages.

### 13.1 Architecture

```rust
pub fn fix_conversation(conversation: Conversation) -> (Conversation, Vec<String>)
```

The function uses a "shadow map" approach:
1. All messages are classified as `Visible(idx)` or `NonVisible(msg)` in a shadow map.
2. Agent-visible messages are extracted and processed through the fix pipeline.
3. The shadow map is reconstructed, replacing `Visible` slots with their fixed counterparts.

This ensures non-visible messages (metadata, system messages) maintain their relative position even when visible messages are merged or removed.

### 13.2 Fix pipeline

The pipeline applies seven processors in sequence:

**1. merge_text_content_items**: Merges adjacent `Text` content items within assistant messages into a single `Text` item.

**2. trim_assistant_text_whitespace**: Removes trailing whitespace from assistant text content.

**3. remove_empty_messages**: Removes messages whose content consists entirely of empty text.

**4. fix_empty_tool_results**: Adds an "(empty result)" placeholder to tool responses with no extractable content. Some APIs (notably Anthropic) reject tool_result blocks with empty content.

**5. fix_tool_calling**: The most complex processor. Enforces correct tool call/response pairing:
- Removes `ToolRequest` from user messages (tool requests belong in assistant messages).
- Removes `ToolConfirmationRequest` from user messages.
- Removes `Thinking`/`RedactedThinking` from user messages.
- Removes `ToolResponse` from assistant messages (tool responses belong in user messages).
- Removes `FrontendToolRequest` from assistant messages.
- Tracks pending tool requests and removes orphaned tool responses (responses with no matching request).
- After processing all messages, removes orphaned tool requests (requests with no matching response).

**6. merge_consecutive_messages**: Merges consecutive messages with the same effective role. The effective role distinguishes between regular user messages and tool-response messages:
```rust
pub fn effective_role(message: &Message) -> String {
    if message.role == Role::User && has_tool_response(message) {
        "tool"
    } else {
        match message.role {
            Role::User => "user",
            Role::Assistant => "assistant",
        }
    }
}
```
This means a user message followed by a tool response is valid (different effective roles), but two consecutive plain user messages are merged.

**7. fix_lead_trail**: Removes leading or trailing assistant messages. Conversations must start and end with user messages.

**8. populate_if_empty**: If the conversation is empty after all fixes, adds a placeholder "Hello" user message.

### 13.3 When fix_conversation is called

- In `prepare_reply_context()` before building the reply context.
- In `inject_moim()` after inserting the moim context message.
- In `create_recipe()` before sending the conversation to the provider for recipe generation.

---

## 14. Retry Logic

### 14.1 RetryManager

```rust
pub struct RetryManager {
    attempts: Arc<Mutex<u32>>,
    repetition_inspector: Option<Arc<Mutex<Option<RepetitionInspector>>>>,
}
```

The retry manager tracks attempts and optionally resets the repetition inspector on retry. It is used in recipe execution where success checks can validate whether the agent's output meets the expected criteria.

### 14.2 RetryConfig

```rust
pub struct RetryConfig {
    pub max_retries: u32,
    pub checks: Vec<SuccessCheck>,
    pub on_failure: Option<String>,
    pub timeout_seconds: Option<u64>,
    pub on_failure_timeout_seconds: Option<u64>,
}
```

- `checks`: Shell commands that must all succeed for the recipe to be considered successful.
- `on_failure`: A shell command to run on each failed attempt (cleanup, state reset, etc.).
- `timeout_seconds`: Timeout for success check commands (defaults via `GOOSE_RECIPE_RETRY_TIMEOUT_SECONDS` environment variable, then to `DEFAULT_RETRY_TIMEOUT_SECONDS`).
- `on_failure_timeout_seconds`: Separate timeout for on-failure commands.

### 14.3 Retry flow in the loop

When `no_tools_called` is true and there is no `final_output_tool`, the agent calls `handle_retry_logic()`:

1. If no `retry_config` is present, returns `RetryResult::Skipped` and the loop exits.
2. Executes all success checks. If all pass, returns `SuccessChecksPassed`.
3. Checks whether `max_retries` has been reached. If so, returns `MaxAttemptsReached` with a message about exceeding the limit.
4. If an `on_failure` command is configured, executes it.
5. Calls `reset_status_for_retry()`, which:
   - Resets the conversation to the initial messages.
   - Clears the `final_output_tool`'s collected output.
6. Increments the attempt counter and returns `Retried`.

When `Retried`, the agent clears `messages_to_add`, replaces the conversation in the session, emits `HistoryReplaced`, and continues the loop from the initial state.

### 14.4 SuccessCheck

```rust
pub enum SuccessCheck {
    Shell { command: String },
}
```

Currently only shell command checks are supported. Each command runs with `GOOSE_TERMINAL=1` and `AGENT=goose` environment variables, with platform-appropriate invocation (`sh -c` on Unix, `cmd /C` on Windows). Commands are killed on drop to prevent orphan processes.

---

## 15. Turn Management and Limits

### 15.1 Turn counting

The `turns_taken` counter increments at the start of each loop iteration, before the provider call. A "turn" is one complete cycle of: provider call -> response processing -> tool dispatch -> result collection.

### 15.2 Max turns

```rust
let max_turns = session_config.max_turns.unwrap_or_else(|| {
    Config::global()
        .get_param::<u32>("GOOSE_MAX_TURNS")
        .unwrap_or(DEFAULT_MAX_TURNS)  // 1000
});
```

Max turns is configurable at three levels:
1. `session_config.max_turns` (per-request)
2. `GOOSE_MAX_TURNS` environment variable
3. `DEFAULT_MAX_TURNS` (1000)

When exceeded, the agent yields a message: "I've reached the maximum number of actions I can do without user input. Would you like me to continue?" and breaks.

### 15.3 Exit conditions

The loop exits when any of these conditions are met:
- Cancel token is cancelled (user stopped the agent).
- `final_output_tool` has collected a final output (recipe completion).
- `max_turns` is exceeded.
- A provider error occurs (context length, credits, network, generic).
- `exit_chat` is set (tool call parse error, retry logic decides to exit, or the agent produced a text-only response with no retry needed).
- A tool call could not be parsed.

---

## 16. Frontend Tool Handling

### 16.1 Registration

Frontend tools are registered via `add_extension_inner()` with an `ExtensionConfig::Frontend` variant:

```rust
ExtensionConfig::Frontend {
    name: "frontend".to_string(),
    description: "desc".to_string(),
    tools: vec![...],
    instructions: Some("..."),
    bundled: None,
    available_tools: vec![],
}
```

Each tool in the `tools` vector is stored in the `frontend_tools` HashMap keyed by name. Instructions are stored in `frontend_instructions`.

### 16.2 Dispatch flow

When a frontend tool call is categorized:
1. The agent emits a `FrontendToolRequest` message to the UI.
2. The agent waits on `tool_result_rx` for the UI to send back a result.
3. The result is attached to the response message and added to the conversation.

This synchronous wait is why frontend tool handling is separated from the main tool dispatch: the agent blocks on each frontend tool individually rather than batching them.

### 16.3 Confirmation routing

The `handle_confirmation()` method routes user confirmations:
1. If the provider uses `ActionRequired` permission routing and handles the confirmation, it returns true and no further routing is needed.
2. Otherwise, the confirmation is delivered to the `tool_confirmation_router`, which resolves the one-shot channel for the corresponding tool request.

---

## 17. Final Output and Recipes

### 17.1 FinalOutputTool

```rust
pub struct FinalOutputTool {
    pub response: Response,
    pub final_output: Option<String>,
}
```

The tool is created when a recipe specifies a structured output schema. Its `tool()` method returns an MCP `Tool` definition with the name `recipe__final_output`, and its `system_prompt()` method returns instructions requiring the model to call this tool instead of responding directly.

### 17.2 Validation

When the model calls `recipe__final_output`:
1. The arguments are validated against the JSON schema using `jsonschema`.
2. On success, the output is stored in `final_output` as a single-line JSON string (for easy script extraction).
3. On failure, specific validation errors are returned, giving the model an opportunity to correct its output.

### 17.3 Loop integration

The final output tool affects the agent loop in three ways:

**Before the provider call**: If `final_output` is `Some(output)`, the agent yields the output and breaks.

**After a text-only response** (`no_tools_called == true`): If `final_output` is `Some(None)` (tool exists but has not been called), the agent injects the `FINAL_OUTPUT_CONTINUATION_MESSAGE`: "You MUST call the `final_output` tool NOW with the final output for the user." This forces the model to use the structured output path.

**After the continuation message**: On the next iteration, the model either calls the final output tool (triggering the pre-call check) or produces another text response (triggering the continuation again).

### 17.4 Recipe creation

The `create_recipe()` method generates a recipe from a conversation:
1. Collects extension info and tools.
2. Appends a recipe-generation prompt to the conversation.
3. Calls the provider's `complete()` method (non-streaming).
4. Parses the response for title, description, instructions, and activities.
5. Builds a `Recipe` struct with the current extension and model settings.

---

## 18. Design Analysis

### 18.1 Single entry point

All user interactions flow through `reply()`. This centralizes concern handling (elicitation, commands, compaction) before the loop begins. The separation between `reply()` and `reply_internal()` keeps pre-processing distinct from the agentic loop.

### 18.2 Streaming-first architecture

Every output from the agent is a stream. This design choice pervades the codebase: tool results are streams, provider responses are streams, and the final output is itself a stream of `AgentEvent` values. The `async_stream::try_stream!` macro is used extensively to construct these streams without manual `Stream` implementation.

### 18.3 Inspection pipeline as middleware

The five-inspector pipeline acts as middleware between the model's intent and actual execution. Each inspector is independently configurable and composable. The pipeline can short-circuit (deny), pass through (approve), or escalate (needs approval) without the agent loop needing to know the specifics.

### 18.4 Conversation as the source of truth

The `Conversation` struct is the primary state carrier. It flows through fix-up, moim injection, and the provider call. Messages are appended incrementally via `messages_to_add` and flushed to the session at the end of each iteration. The `extend()` method handles message deduplication by ID.

### 18.5 Dual visibility model

Messages carry `MessageMetadata` with `agent_visible` and `user_visible` flags. This allows the agent to maintain messages that are visible to the user (for UI display) but excluded from the provider's context (compacted summaries, metadata), and vice versa (system notifications, continuation prompts).

### 18.6 Background summarization

Tool-pair summarization runs concurrently with the provider call via `tokio::spawn`. The results are applied after the iteration completes, reducing context without blocking the main loop. The `protect_last_n` mechanism ensures the current turn's tool calls are never summarized mid-execution.

### 18.7 Resilience through progressive fallback

The compaction system uses progressive fallback at two levels:
1. **Within compaction**: Tool responses are progressively removed (0%, 10%, 20%, 50%, 100%) to fit within the context limit.
2. **Within the loop**: The agent attempts compaction up to twice on `ContextLengthExceeded` before giving up.

This layered approach maximizes the chance of recovery without manual intervention.

### 18.8 Extension lifecycle isolation

Extensions are loaded, unloaded, and reconfigured during the loop. The `tools_updated` flag ensures the provider sees a consistent tool set within each iteration. State persistence is batched: bulk loading persists once, and runtime changes persist after all tool futures resolve.

### 18.9 ToolConfirmationRouter

The router uses one-shot channels rather than a shared queue. This design ensures each tool approval request is paired with exactly one confirmation. Stale entries (from cancelled requests) are pruned on each registration, preventing memory leaks in long-running sessions.

### 18.10 Prompt caching stability

Several design choices support prompt caching:
- Tools are sorted alphabetically before being sent to the provider.
- The system prompt timestamp is rounded to the hour.
- Extension info is sorted by name.
- Tool arguments and prompt extras are sanitized to remove Unicode tag characters.

These measures increase the likelihood of cache hits across multiple requests within the same session.

### 18.11 Toolshim compatibility

The toolshim system extends model compatibility to providers that lack native tool calling. It works by:
1. Converting the tool definitions to JSON text in the system prompt.
2. Converting tool call/response messages to plain text in the conversation.
3. Post-processing the model's text response to extract structured tool calls.

This is transparent to the rest of the agent loop, which processes the post-processed response identically regardless of whether native tool calling was used.

### 18.12 Thread safety model

The `Agent` struct uses `Mutex` (tokio's async mutex) for most mutable state. Key synchronization points:
- `provider`: Locked when reading or swapping the provider.
- `current_goose_mode`: Locked when reading or updating the mode.
- `final_output_tool`: Locked when checking for collected output.
- `frontend_tools`: Locked when adding or querying frontend tools.
- `prompt_manager`: Locked when building prompts or recording tool arguments.
- `tool_result_rx`: Locked when receiving frontend tool results.

The code is careful to drop mutex guards before branching into operations that might also acquire locks, avoiding deadlocks with tokio's non-reentrant `Mutex`.
