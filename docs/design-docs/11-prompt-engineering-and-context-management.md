# 11 - Prompt Engineering and Context Management

## 1. Prompt Architecture Overview

Goose's prompt architecture is a multi-layered system that constructs, manages, and adapts the context presented to language models. The architecture comprises four primary subsystems:

1. **System Prompt Construction** - The `PromptManager` and `SystemPromptBuilder` assemble the system prompt from templates, extension metadata, hints, and mode configuration.
2. **Hints and Project Context** - The hints system loads project-specific instructions from `.goosehints` and `AGENTS.md` files, with support for file imports and subdirectory tracking.
3. **Context Window Management** - Token counting, compaction, and tool pair summarization keep conversations within provider context limits.
4. **Template and Recipe System** - YAML/JSON recipe files define reusable prompt templates with MiniJinja variable substitution, parameter validation, and structured output schemas.

All prompt templates live in `crates/goose/src/prompts/` as Markdown files with MiniJinja syntax. The template engine is configured with `trim_blocks` and `lstrip_blocks` enabled for clean output formatting.

The system prompt flows through this pipeline:

```
PromptManager.builder()
  -> SystemPromptBuilder collects extensions, hints, frontend instructions, mode
  -> render_template("system.md", context)  or  render_string(override, context)
  -> sanitize_unicode_tags() on all inputs
  -> append system_prompt_extras (hints, chat_mode, subdirectory hints)
  -> final system prompt string
```

The `reply_parts.rs` module handles the provider-facing preparation: sorting tools alphabetically for prompt caching, filtering messages by visibility, applying toolshim transformations for models lacking native tool support, and coercing tool arguments to match declared schemas.

---

## 2. System Prompt Construction (PromptManager)

The `PromptManager` struct in `prompt_manager.rs` is the central coordinator for system prompt assembly. It holds:

- `system_prompt_override: Option<String>` - A custom template that replaces the default `system.md` entirely.
- `system_prompt_extras: IndexMap<String, String>` - Keyed additional instructions appended after the base prompt. Using `IndexMap` preserves insertion order. Keys are unique; inserting with an existing key replaces the value.
- `current_date_timestamp: String` - The current date/time truncated to the hour (`%Y-%m-%d %H:00`). Fixed at construction time to maximize prompt cache hits across multiple turns within the same hour.
- `subdirectory_hint_tracker: SubdirectoryHintTracker` - Tracks tool usage paths to load hints from newly visited subdirectories.

The `SystemPromptBuilder` implements the builder pattern. It collects all prompt components and produces the final string in its `build()` method. The builder accepts:

- Extensions info via `with_extension()` and `with_extensions()`
- Frontend instructions via `with_frontend_instructions()`
- Extension and tool counts via `with_extension_and_tool_counts()`
- Hints via `with_hints(working_dir)` which loads all hint files from the project
- Subagent enablement flag via `with_enable_subagents()`
- Goose mode via `with_goose_mode()`
- Code execution mode via `with_code_execution_mode()`

The `build()` method performs these steps:

1. Collect all extension info, appending frontend instructions as a synthetic extension named "frontend"
2. Sort extensions alphabetically by name for stable prompt caching
3. Sanitize unicode tags from extension instructions to prevent invisible character injection
4. Resolve goose mode from the builder or global config
5. Determine if extension/tool count limits are exceeded (more than 5 extensions or 50 tools)
6. Render the base prompt from the override template or default `system.md`
7. Append system prompt extras (hints, chat mode restrictions)
8. Sanitize unicode tags from all extras
9. Format the final string as `base_prompt\n\n# Additional Instructions:\n\n{extras joined by double newlines}`

The constant limits are `MAX_EXTENSIONS = 5` and `MAX_TOOLS = 50`. When exceeded, the system prompt includes a suggestion to the model asking if the user would like to disable some extensions.

---

## 3. System Prompt Sections and Their Purposes

The main system prompt template (`system.md`) has these sections:

### Identity Line
```
You are a general-purpose AI agent called goose, created by AAIF (Agentic AI Foundation).
```
Establishes the agent's identity. The term "AAIF" (Agentic AI Foundation) appears consistently across all templates.

### Extensions Section (Conditional)
Present when `code_execution_mode` is false. Lists all active extensions with their names, resource support, and instructions. The template iterates over the `extensions` array and renders each as a markdown subsection. When extensions reference tools in the spec, their instructions describe how to use those tools. When extensions are absent, the prompt instructs the agent to tell the user to add extensions.

Each extension block renders as:
```markdown
## extension_name
extension_name supports resources.  (if has_resources is true)
### Instructions
{extension.instructions}
```

### Tool Limit Warning (Conditional)
When the user has more than 5 extensions or 50 tools, the prompt includes a suggestion:
```
The user has X extensions with Y tools enabled, exceeding recommended limits (5 extensions or 50 tools).
Consider asking if they'd like to disable some extensions to improve tool selection accuracy.
```

### Response Guidelines
```
Use Markdown formatting for all responses.
```
A single line establishing the output format convention.

### Additional Instructions (Dynamic)
Appended by `SystemPromptBuilder.build()`, this section contains hints, chat mode restrictions, and subdirectory-specific hints. The section header is `# Additional Instructions:`.

---

## 4. Tool Description Generation

Tool descriptions flow from MCP extension servers to the agent's tool list. The `prepare_tools_and_prompt` method in `reply_parts.rs` orchestrates this:

1. **Tool Collection**: `self.list_tools(session_id, None)` fetches tools from the extension manager. Frontend tools are added from `self.frontend_tools`.

2. **Code Execution Mode Filtering**: When code execution (code-mode) is active with the "Catalog" or "Filesystem" disclosure style, tools from non-first-class extensions are filtered out. With the "Sidecar" disclosure style, output schemas are appended to tool descriptions because many model providers drop the output schema when presenting tools to the model.

3. **Visibility Filtering**: `is_tool_visible_to_model()` checks `_meta.ui.visibility` per the MCP Apps spec. Tools with visibility that does not include `"model"` are removed from the tool list sent to the LLM. The default (absent field) means visible to both model and app.

4. **Stable Ordering**: Tools are sorted alphabetically by name. This is critical for multi-session prompt caching because most providers compute cache keys based on the tool definitions.

5. **Toolshim Handling**: When `model_config.toolshim` is true (for models without native tool support), the system prompt is modified to describe tools in JSON format, messages are converted to text-based tool representations, and the actual tool list is emptied for the provider call. Post-processing reconstructs proper tool calls from the model's text output.

### Token Cost of Tools

The `TokenCounter::count_tokens_for_tools()` method estimates the token cost of tool definitions using a structural formula:

```
FUNC_INIT (7) per tool
  + tokens(name + ":" + description) per tool
  + PROP_INIT (3) per tool with properties
  + PROP_KEY (3) + tokens(key + ":" + type + ":" + description) per property
  + ENUM_INIT (-3) + ENUM_ITEM (3) + tokens(item) per enum value
FUNC_END (12) total
```

This formula approximates the provider-side encoding overhead of tool definitions in the API request.

---

## 5. Goosehints System (Project-Specific Instructions)

The hints system provides project-specific and global instructions to the agent. It resides in `crates/goose/src/hints/`.

### File Names and Discovery

Two default hint filenames are recognized:
- `.goosehints` - The primary hints file
- `AGENTS.md` - An alternative that follows the common agents convention

These are configurable via the `CONTEXT_FILE_NAMES` config parameter.

### Global Hints
Global hints live in the user's config directory (`~/.config/goose/.goosehints`). They apply to all sessions regardless of project.

### Project Hints
Project hints are discovered by walking up the directory tree from the current working directory to the git root (or just the CWD if no git root exists). All `.goosehints` and `AGENTS.md` files found in this walk are loaded and concatenated, ordered from root to CWD (root first).

The output is structured as:
```
### Global Hints
These are my global goose hints.
{global content}

### Project Hints
These are hints for working on the project in this directory.
{project content}
```

### File Import System (`@` References)

The `import_files.rs` module implements a file reference expansion system. Hint files can reference other files using `@filename` syntax. The system:

1. **Parses References**: A regex finds `@` prefixed paths that look like file references (containing `.` or `/` characters, or matching common filenames like `Makefile`).

2. **Resolves Safely**: References are resolved relative to the including file's directory. Absolute paths are rejected. Path traversal outside the import boundary (git root or CWD) is blocked.

3. **Expands Recursively**: Referenced files are read and their content replaces the `@reference`. Nested references are expanded up to `MAX_DEPTH = 3`. Circular references are prevented via a visited set.

4. **Respects .gitignore**: Files matching gitignore patterns are not expanded.

The expanded output wraps each file's content:
```
--- Content from README.md ---
# Project README
--- End of README.md ---
```

### Subdirectory Hint Tracking

The `SubdirectoryHintTracker` watches tool arguments to detect when the agent accesses new subdirectories. When a tool call includes a `path` argument or a `command` argument containing path-like tokens, the parent directory is recorded. On the next prompt build, hints from newly visited subdirectories are loaded and injected into `system_prompt_extras`.

This enables progressive context enrichment: as the agent navigates deeper into a project, it picks up `.goosehints` from each visited directory.

---

## 6. Dynamic Context Injection (MOIM)

The MOIM (Message-Optimized Injection Mechanism) system in `agents/moim.rs` injects runtime context into the conversation before it reaches the model. This is distinct from system prompt construction -- MOIM modifies the message history.

### How MOIM Works

The `inject_moim` function:
1. Calls `extension_manager.collect_moim(session_id, working_dir)` to gather context from extensions.
2. If context is available, finds the last assistant message position in the conversation.
3. Inserts a new user message containing the MOIM content at that position (before the last assistant message, or at position 0 if no assistant message exists).
4. Runs `fix_conversation` to ensure the modified message sequence is valid (proper role alternation).
5. Validates that the only fixes applied were safe merges (consecutive message merging, placeholder additions). Unexpected fixes cause the injection to be silently skipped.

### Extension-Provided Context

Extensions contribute to MOIM through `collect_moim`. The default `ExtensionManager` (used when no provider is configured) provides basic context including the working directory. Extensions with access to environment information (filesystem paths, environment variables, system state) can inject relevant details at conversation time.

### Conversation Integrity

The MOIM system is careful about conversation integrity. After injection, it validates that only expected fix patterns were applied:
- "Merged consecutive user messages"
- "Merged consecutive assistant messages"
- "Added placeholder to empty tool result"

Any other fix indicates the injection corrupted the conversation structure, and the original (unmodified) conversation is returned instead.

---

## 7. Context Window Management

Context window management ensures conversations stay within the token limits of the active provider model. The system operates at three levels:

### Token Budget Tracking

The `TokenCounter` in `token_counter.rs` tracks token usage using the `o200k_base` tokenizer (OpenAI's tokenizer for GPT-4o and later models). This is a singleton (`OnceCell`) shared across the application.

Token counting uses a hash-based cache (`DashMap<u64, usize>`) to avoid re-encoding identical strings. The cache has a maximum size of 10,000 entries with simple eviction (remove the first entry when full).

### Total Token Accounting

The `count_chat_tokens` method computes the total token count for a conversation:

```
system_prompt tokens + 4 per message
  + text tokens per content
  + tool request tokens (id + ":" + name + ":" + arguments)
  + tool response tokens
  + tool definition tokens (via count_tokens_for_tools)
  + 3 (reply primer)
```

Messages with `agent_visible = false` are skipped entirely.

### Resource Token Accounting

The `count_everything` method adds resource content tokens on top of chat tokens, accounting for MCP resources that may be injected alongside the conversation.

### Context Limit Source

Each provider's `ModelConfig` has an optional `context_limit` field specifying the maximum context window in tokens. This value comes from the model configuration and determines when compaction is triggered.

---

## 8. Compaction Strategy

Compaction is the process of summarizing conversation history to free up context space. The full implementation is in `context_mgmt/mod.rs`.

### When Compaction Occurs

The `check_if_compaction_needed` function determines if compaction is necessary:

1. If the provider manages its own context (e.g., models with built-in context management), compaction is skipped.
2. The compaction threshold defaults to 0.8 (80% of context limit), configurable via `GOOSE_AUTO_COMPACT_THRESHOLD`.
3. Thresholds outside (0.0, 1.0] disable auto-compaction.
4. Token count is sourced from session metadata (`total_tokens`) when available, falling back to estimated counting via `TokenCounter`.
5. Compaction triggers when `current_tokens / context_limit > threshold`.

### What Gets Summarized

The `compact_messages` function performs the actual summarization:

1. **Identify preserved messages**: The most recent user message containing only text (no tool calls) is preserved at the end of the compacted conversation so the user's latest instruction is not lost.

2. **Format messages for compaction**: All agent-visible messages are formatted as text with role prefixes (`[user]:`, `[assistant]:`). Tool requests show the tool name and arguments. Tool responses show the text content. Images become `[image: mime/type]`. Thinking content is excluded.

3. **Progressive removal**: The compaction system tries up to 5 attempts with increasing tool response removal:
   - 0% removal (full history)
   - 10% removal (middle-out from tool responses)
   - 20% removal
   - 50% removal
   - 100% removal (all tool responses stripped)

   Tool responses are removed from the middle of the conversation outward, preserving early and recent tool interactions.

4. **Summarization prompt**: The `compaction.md` template instructs the model to generate a detailed summary with these sections:
   - User Intent
   - Technical Concepts
   - Files + Code
   - Errors + Fixes
   - Problem Solving
   - User Messages
   - Pending Tasks
   - Current Work
   - Next Step (only if directly continuing)

5. **Visibility metadata update**: After compaction:
   - Original messages become `user_visible` but `agent_invisible` (archived from agent context)
   - Summary message becomes `agent_visible` but `user_invisible` (visible to the model only)
   - A continuation assistant message follows the summary with instructions to continue naturally

### Compaction Context Usage

Summarization uses the provider's `complete_fast` method, which routes to a fast/cheap model when configured. The summarization usage is tracked separately -- after compaction, the summary's output tokens become the new input token count for the session.

---

## 9. Tool Pair Summarization (Background Process During Agent Loop)

Tool pair summarization is a proactive optimization that replaces verbose tool call/response pairs with concise summaries before compaction is needed. This runs as a background tokio task during the agent loop.

### How It Works

The `maybe_summarize_tool_pairs` function spawns an async task that:

1. Checks if tool pair summarization is enabled (configurable via `GOOSE_TOOL_PAIR_SUMMARIZATION`, defaults to true).
2. Skips if the provider manages its own context.
3. Identifies tool calls eligible for summarization via `tool_ids_to_summarize`.
4. Summarizes each eligible tool call using `summarize_tool_call`.

### Eligibility

A tool call is eligible for summarization when:
- The total number of tool calls exceeds `cutoff + TOOLCALL_SUMMARIZATION_BATCH_SIZE` (10)
- The tool call is not in the last `protect_last_n` calls (the current turn)
- Processing happens in batches of `TOOLCALL_SUMMARIZATION_BATCH_SIZE = 10`

### Summarization Process

For each tool call, `summarize_tool_call`:
1. Finds all messages containing the tool request or response with matching ID.
2. Formats those messages as text.
3. Sends them to the fast model with a system prompt instructing concise summarization.
4. Returns a new user message containing the summary with `MessageMetadata::agent_only()`.

### Cutoff Calculation

The `compute_tool_call_cutoff` function determines how many tool calls to keep unsummarized:

```
cutoff = (3 * effective_limit / 20_000).clamp(10, 500)
```

Where `effective_limit = context_limit * compaction_threshold`. This scales with context window size:
- 128K context: cutoff = 15
- 200K context: cutoff = 24
- 1M context: cutoff = 120

---

## 10. Tool Call Cutoff Calculation

The tool call cutoff determines the target number of unsummarized tool calls to retain. It balances context preservation against proactive summarization.

### Formula

```rust
pub fn compute_tool_call_cutoff(context_limit: usize, compaction_threshold: f64) -> usize {
    let threshold = if compaction_threshold > 0.0 && compaction_threshold <= 1.0 {
        compaction_threshold
    } else {
        DEFAULT_COMPACTION_THRESHOLD  // 0.8
    };
    let effective_limit = (context_limit as f64 * threshold) as usize;
    (3 * effective_limit / 20_000).clamp(10, 500)
}
```

### Scaling Behavior

The formula `3 * effective_limit / 20_000` means:
- Every 20,000 tokens of effective context adds ~3 tool calls to the cutoff
- Minimum cutoff: 10 (even for small context windows)
- Maximum cutoff: 500 (even for very large context windows)

This ensures that small models summarize aggressively while large models preserve more tool history. The 20,000 divisor was calibrated based on the typical token cost of a tool call/response pair.

### Integration with Agent Loop

The cutoff is computed once at the start of the agent loop using the provider's context limit and the configured compaction threshold. It is passed to `maybe_summarize_tool_pairs` along with `protect_last_n` (the number of tool calls in the current turn that must be preserved).

---

## 11. Token Counting (Exact vs Estimated)

### Tokenizer

Goose uses the `o200k_base` tokenizer from the `tiktoken-rs` crate. This tokenizer covers GPT-4o, GPT-4o-mini, and many other models. The tokenizer is initialized once via a `tokio::sync::OnceCell` and shared across all `TokenCounter` instances.

### Token Counter Architecture

```rust
pub struct TokenCounter {
    tokenizer: Arc<CoreBPE>,
    token_cache: Arc<DashMap<u64, usize>>,
}
```

- `tokenizer`: Reference-counted BPE encoder
- `token_cache`: Concurrent hash map from string hash to token count, max 10,000 entries

### Counting Methods

1. **`count_tokens(text: &str) -> usize`** - Encodes text using the BPE tokenizer with special tokens included. Results are cached by string hash.

2. **`count_tokens_for_tools(tools: &[Tool]) -> usize`** - Uses the structural formula described in Section 4 to estimate tool definition token cost.

3. **`count_chat_tokens(system_prompt, messages, tools) -> usize`** - Counts all tokens for a complete API request including system prompt, messages, and tools.

4. **`count_everything(system_prompt, messages, tools, resources) -> usize`** - Adds resource content tokens to the chat token count.

### Exact vs Estimated

The system has two modes:

**Exact (from provider usage)**: When a provider returns actual token usage in its response, the session stores `total_tokens`, `input_tokens`, and `output_tokens`. These are the authoritative counts.

**Estimated (from token counter)**: When provider usage is unavailable (e.g., before the first API call, or for providers that do not report usage), the `TokenCounter` estimates token counts using the `o200k_base` tokenizer. These estimates are used for compaction threshold checks.

### Session-Level Accumulation

Token usage is accumulated across the session:
- `accumulated_total_tokens`: Running total across all API calls
- `accumulated_input_tokens`: Running input total
- `accumulated_output_tokens`: Running output total

After compaction, the summarization output tokens become the new session input tokens, since the summary replaces the original context.

---

## 12. Thinking/Reasoning Content Handling

Models that support extended thinking (e.g., Claude with chain-of-thought) emit `Thinking` and `RedactedThinking` content blocks. The system handles these specially:

### Content Types

In the `MessageContent` enum:
- `Thinking(ThinkingContent)` - Visible reasoning content from the model
- `RedactedThinking(RedactedThinkingContent)` - Reasoning content that the provider redacts

### Streaming Suppression

When `suppress_replayed_thinking` is true (set when the response contains tool calls and thinking was already streamed to the user), thinking content is removed from the filtered message to avoid replaying the full accumulated reasoning after streamed thought chunks.

The logic in `categorize_tool_requests`:
```rust
let should_suppress_replayed_thinking = suppress_replayed_thinking && has_tool_requests;
```

When true, `Thinking` and `RedactedThinking` content blocks are filtered from the message that gets stored in conversation history and displayed to the user.

### Compaction Exclusion

Thinking content is excluded from compaction summaries. The `format_message_for_compacting` function returns `None` for both `Thinking` and `RedactedThinking` content, meaning reasoning blocks are dropped during the summarization process.

### Token Counting

Thinking content is not counted in `count_chat_tokens` because it is not part of the standard message content handling. Only `Text`, `ToolRequest`, and `ToolResponse` content types contribute to token estimates.

---

## 13. Provider-Specific Prompt Adaptation

### Toolshim Mode

Some models (particularly local models via Ollama) do not support native tool calling. The toolshim system adapts prompts for these models:

1. **System Prompt Modification**: `modify_system_prompt_for_tool_json()` appends tool definitions as JSON-formatted text to the system prompt, instructing the model to output tool calls as structured text.

2. **Message Conversion**: `convert_tool_messages_to_text()` transforms tool request/response messages into plain text representations that the model can process.

3. **Post-Processing**: `augment_message_with_tool_calls()` parses the model's text output to reconstruct proper tool call structures. This uses `OllamaInterpreter` to detect tool call patterns.

4. **Argument Coercion**: `coerce_tool_arguments()` attempts to convert string arguments to their declared types (number, boolean) based on the tool's input schema. This handles models that serialize all arguments as strings.

### Tiny Model System Prompt

For models running locally with limited capabilities, the `tiny_model_system.md` template provides a simplified prompt:
- Shell command emulation format (`$ command` syntax)
- Explicit working directory, OS, and shell information
- Direct action instructions without extension descriptions
- Brief response guidelines

### Context Length Error Enhancement

When a 4xx error mentions "model", the system enhances the error message with available model names for the provider. This helps users who specify an invalid model name.

### Model Config Influence on Prompts

The `ModelConfig` struct carries settings that affect prompt construction:
- `toolshim: bool` - Enables tool-to-text conversion
- `toolshim_model: Option<String>` - Model used for tool interpretation
- `context_limit: Option<usize>` - Token limit for context management
- `fast_model_config: Option<ModelConfig>` - Used for compaction summarization

---

## 14. Recipe System (YAML-Based Prompt Templates)

The recipe system in `crates/goose/src/recipe/` provides reusable, parameterized prompt templates.

### Recipe Structure

A `Recipe` contains:
- `version` (default "1.0.0") - File format version
- `title` - Short name
- `description` - Longer description
- `instructions` - Model instructions (at least one of `instructions` or `prompt` required)
- `prompt` - Starting prompt for the session
- `extensions` - Extensions to enable (with auto-injection of `analyze` for `developer` and `summon` for sub-recipes)
- `settings` - Provider, model, temperature, max_turns
- `activities` - Suggested activities shown in the UI
- `parameters` - Template parameters with types and constraints
- `response` - JSON schema for structured output validation
- `sub_recipes` - Nested recipes with parameter passing
- `retry` - Retry configuration for failed executions

### Parameter Types

Parameters support these input types:
- `String` - Free text
- `Number` - Numeric values
- `Boolean` - True/false
- `Date` - Date values
- `File` - File path whose content is imported (cannot have default values for security)
- `Select` - Choice from predefined options

Parameter requirements:
- `Required` - Must be provided
- `Optional` - Has a default value
- `UserPrompt` - Prompted from the user at runtime

### Template Rendering

The `template_recipe.rs` module handles MiniJinja template rendering:

1. **Pre-processing**: Template variables are extracted and categorized. Complex variables (non-alphanumeric) that would break MiniJinja parsing are wrapped in `{% raw %}` blocks.

2. **Rendering**: `render_recipe_content_with_params()` substitutes parameters into the template. The `recipe_dir` parameter is always available and enables template inheritance via file loading.

3. **Inheritance Detection**: Templates using `{% extends %}` or `{% include %}` are fully rendered to resolve inheritance. Templates without inheritance preserve conditionals and variables for runtime evaluation.

4. **YAML Formatting**: `reformat_fields_with_multiline_values()` ensures that `prompt` and `instructions` fields use YAML literal block scalars (`|`) instead of escaped quoted strings, which would break MiniJinja parsing.

### Validation

The `validate_recipe.rs` module enforces:
- At least one of `instructions` or `prompt` must be present
- Template variables must match declared parameters (no missing or extra)
- Optional parameters must have default values
- File parameters cannot have default values (prevents importing sensitive files)
- JSON schemas for response validation must be valid
- Retry configurations must be valid

### Recipe Discovery

Recipes are loaded from multiple directories:
- Current directory (`.`)
- `GOOSE_RECIPE_PATH` environment variable (colon-separated paths)
- Global config directory (`~/.config/goose/recipes/`)
- Local project directory (`.goose/recipes/`)
- `.agents/recipes/` directories

### Security

Recipes are checked for unicode tag injection via `check_for_security_warnings()`. This prevents malicious recipes from injecting invisible characters that could manipulate model behavior.

---

## 15. Final Output Tool (Structured Output Extraction)

The `FinalOutputTool` in `final_output_tool.rs` enables recipes to enforce structured JSON output from the model.

### Purpose

When a recipe defines a `response.json_schema`, the `FinalOutputTool` is registered as a tool the model must call to produce its final output. This ensures:
- Output conforms to a predefined JSON schema
- Validation errors provide specific feedback
- The output is captured as a single-line JSON string for easy extraction

### Construction

The tool panics at construction time if:
- `json_schema` is `None`
- `json_schema` is an empty object `{}`
- The schema fails `jsonschema::meta::validate()`

### Tool Definition

The tool is named `recipe__final_output`. Its description explains the schema and validation behavior. The input schema matches the recipe's `json_schema`.

### Validation Flow

When the model calls `final_output`:
1. The raw arguments are validated against the JSON schema using the `jsonschema` crate.
2. On success, the output is stored as a single-line JSON string in `self.final_output`.
3. On failure, validation errors are returned to the model with specific error messages and the expected format, allowing the model to retry.

### System Prompt Integration

The tool generates a system prompt section instructing the model to use the `final_output` tool:
```
# Final Output Instructions
You MUST use the `final_output` tool to collect the final output for the user...
The final output MUST be a valid JSON object that matches the following schema:
{schema}
```

### Continuation Message

When a recipe has a response schema, the agent sends a continuation message after tool execution:
```
You MUST call the `final_output` tool NOW with the final output for the user.
```
This ensures the model uses the structured output tool rather than free-form text.

---

## 16. Session Name Generation Prompt

Session names are generated using the `session_name.md` template, which instructs the model to produce a title of four words or less describing the conversation topic.

### Template Content

```
Generate a short title (four words or less) that describes the topic of the user's messages.
Reply with only the title, nothing else. Do not show your reasoning.

Examples:
- "how do I reverse a list in python?" -> Python list reversal
- "what's the weather in Tokyo?" -> Tokyo weather
- "explain how transformers work in ML" -> ML transformers explained
```

### Generation Process

The `generate_session_name` method in `Provider`:
1. Extracts initial user messages from the conversation.
2. Renders the `session_name.md` template as the system prompt.
3. Wraps the user messages with begin/end markers and a suffix.
4. Calls `complete_fast` (the provider's fast/cheap model).
5. Strips XML tags from the response.
6. Returns the cleaned title.

The session name is generated after the first exchange and used for session identification in the UI.

---

## 17. Message Visibility (agent_invisible Metadata)

The `MessageMetadata` struct controls dual-visibility of messages:

```rust
pub struct MessageMetadata {
    pub user_visible: bool,   // Show in the UI
    pub agent_visible: bool,  // Include in model context
}
```

### Visibility States

| State | user_visible | agent_visible | Usage |
|-------|-------------|---------------|-------|
| Default | true | true | Normal messages |
| agent_only | false | true | Summaries, MOIM context |
| user_only | true | false | Archived after compaction |
| invisible | false | false | Fully hidden (replaced messages) |

### Compaction Visibility Transitions

During compaction, visibility metadata transitions:
1. **Original messages**: `with_agent_invisible()` - User can still see them in the UI scrollback, but they are excluded from the model's context.
2. **Summary message**: `agent_only()` - Only the model sees the summary; it does not appear in the UI as a visible message.
3. **Continuation message**: `agent_only()` - Instructions to continue naturally, hidden from the user.
4. **Preserved user message**: Fresh copy with default visibility (both true) - The user's most recent message is re-sent to the model.

### Tool Pair Summarization Visibility

Summarized tool pairs produce `agent_only()` messages. The original tool call/response messages retain their original visibility but are typically excluded from agent context after the summary replaces them.

### Filtering in Provider Calls

In `stream_response_from_provider`, messages are filtered before sending to the model:
```rust
let filtered_messages: Vec<Message> = messages
    .iter()
    .filter(|m| m.is_agent_visible())
    .map(|m| m.agent_visible_content())
    .collect();
```

This ensures `agent_invisible` messages (archived originals from compaction) are never sent to the model.

### Thinking Content Visibility

Thinking/reasoning content has special visibility handling. When `suppress_replayed_thinking` is true, thinking blocks are removed from the filtered message. This prevents the model from seeing its own accumulated reasoning repeated after streaming.

---

## 18. Design Analysis

### Prompt Caching Strategy

The architecture prioritizes prompt cache hit rates through several mechanisms:
- Timestamp truncated to hourly granularity
- Alphabetical tool sorting for stable definitions
- `IndexMap` for deterministic extra ordering
- Fixed system prompt structure

These choices mean that across multiple turns in the same session, the system prompt prefix remains identical, enabling providers with prefix caching to reuse the cached prefix.

### Security Layers

The system applies multiple security layers:
1. **Unicode tag sanitization**: All user-controlled content (extensions, hints, extras, overrides) passes through `sanitize_unicode_tags()` which removes Unicode tag characters (U+E0000-U+E007F range) that could be used for invisible prompt injection.
2. **Import boundary enforcement**: Hint file references are constrained to the git root or CWD, preventing path traversal.
3. **Gitignore respect**: Referenced files matching gitignore patterns are excluded.
4. **Recipe security checks**: Recipes are scanned for unicode tags in instructions, prompts, and activities.
5. **File parameter restrictions**: File-type recipe parameters cannot have default values, preventing automatic import of sensitive user files.

### Compaction Resilience

The progressive removal strategy (0% -> 10% -> 20% -> 50% -> 100% tool response removal) ensures compaction succeeds even with very large conversations. The middle-out removal pattern preserves both early context (initial instructions and setup) and recent context (current task progress).

### Scalability Considerations

The tool pair summarization system runs as a background tokio task, processing tool calls in batches of 10. This prevents summarization from blocking the main agent loop. The cutoff formula scales with context window size, so larger models preserve more history.

### Template Extensibility

The template registry in `prompt_template.rs` lists all recognized templates. Users can override any registered template by placing a file with the same name in `~/.config/goose/prompts/`. This enables deep customization without modifying source code. The `save_template`, `reset_template`, and `list_templates` functions provide a management API for template customization.

### Context Budget Allocation

The context window is implicitly divided:
- System prompt (identity, extensions, hints, extras)
- Tool definitions (structural formula estimation)
- Conversation history (messages with tool calls and responses)
- Reply space (remaining capacity for model output)

The 80% compaction threshold leaves 20% of the context window for the model's response. The tool call cutoff calculation scales the summarization target based on effective context size, ensuring summarization begins early enough to prevent hitting the hard context limit.
