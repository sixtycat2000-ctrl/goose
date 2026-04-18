# 07 - Session Management and Configuration

## 1. Session Architecture Overview

Goose persists every conversation as a **session** -- a first-class entity tracked from creation through archival. Sessions live in a SQLite database (`sessions.db`) under the data directory (`~/.local/share/goose/sessions/` on Linux, the equivalent platform path elsewhere). The session subsystem handles:

- CRUD lifecycle for sessions and their messages
- Thread-level grouping of related sessions
- Chat history search across sessions
- Legacy import from the pre-SQLite JSONL format
- Incremental schema migrations (currently at version 10)
- Diagnostic export (ZIP archives bundling session, config, and logs)

Every session belongs to exactly one **session type** (`User`, `Scheduled`, `SubAgent`, `Hidden`, `Terminal`, `Gateway`, `Acp`), carries its own `working_dir`, tracks per-session and accumulated token counts, and optionally references a recipe or a schedule.

The surrounding configuration system governs provider selection, model parameters, extension enablement, permission levels, and goose modes. It layers environment variables over a YAML config file, with an optional bundled defaults layer and a secrets subsystem that can use either the OS keyring or a file-based fallback.

Key source locations:

- `crates/goose/src/session/` -- SessionManager, SessionStorage, ThreadManager, chat history search, diagnostics, legacy import
- `crates/goose/src/config/` -- Config singleton, extensions, goose modes, permissions, migrations, paths
- `crates/goose/src/conversation/` -- Conversation struct, Message, MessageContent variants, message validation and repair
- `crates/goose/src/context_mgmt/` -- Compaction, tool-pair summarization
- `crates/goose/src/token_counter.rs` -- Token counting with caching
- `crates/goose/src/hints/` -- Goosehints loading and subdirectory tracking
- `crates/goose/src/recipe/` -- YAML-based recipe definition, validation, templating


## 2. SessionManager -- Singleton Pattern, CRUD Operations

`SessionManager` is a thin facade over `SessionStorage`. It exposes the public API that the rest of the codebase calls for session operations:

```rust
pub struct SessionManager {
    storage: Arc<SessionStorage>,
}
```

### Instance methods

| Method | Purpose |
|---|---|
| `instance()` | Returns a manager backed by the global `SESSION_STORAGE` lazy static |
| `new(data_dir)` | Creates a manager with a custom storage path (used in tests) |
| `create_session(working_dir, name, session_type, goose_mode)` | Inserts a new session row and returns the full `Session` struct |
| `get_session(id, include_messages)` | Retrieves session metadata; optionally loads messages into `conversation` |
| `update(id)` | Returns a `SessionUpdateBuilder` for partial updates |
| `add_message(id, message)` | Appends a single message to the session |
| `replace_conversation(id, conversation)` | Deletes all existing messages and inserts the provided set atomically |
| `list_sessions()` | Returns `User` and `Scheduled` sessions ordered by `updated_at DESC` |
| `list_sessions_by_types(types)` | Returns sessions matching the supplied type filter |
| `list_all_sessions()` | Returns every session regardless of type |
| `delete_session(id)` | Removes the session and its messages in a transaction |
| `get_insights()` | Aggregates total session count and total tokens for `User` and `Scheduled` types |
| `export_session(id)` | Serializes the full session (with messages) to pretty-printed JSON |
| `import_session(json, type_override)` | Creates a new session from exported JSON, preserving metadata |
| `copy_session(id, new_name)` | Deep-copies a session and its messages under a new name |
| `truncate_conversation(session_id, timestamp)` | Deletes messages at or after a given timestamp |
| `maybe_update_name(id, provider)` | Uses the LLM to generate a session name if the user has not set one |
| `search_chat_history(query, ...)` | Full-text search across session messages |
| `update_message_metadata(id, msg_id, f)` | Applies a closure to update a specific message's metadata |

The global singleton avoids repeated pool creation:

```rust
static SESSION_STORAGE: LazyLock<Arc<SessionStorage>> =
    LazyLock::new(|| Arc::new(SessionStorage::new(Paths::data_dir())));
```

`SessionManager::instance()` calls `Arc::clone(&SESSION_STORAGE)` so every caller shares the same connection pool.


## 3. Session Storage -- SQLite Backend

### Pool configuration

`SessionStorage` creates a lazy SQLite pool on construction:

```rust
fn create_pool(path: &Path) -> Pool<Sqlite> {
    let options = SqliteConnectOptions::new()
        .filename(path)
        .create_if_missing(true)
        .busy_timeout(Duration::from_secs(30))
        .journal_mode(SqliteJournalMode::Wal);
    SqlitePoolOptions::new().connect_lazy_with(options)
}
```

WAL mode enables concurrent readers. A 30-second busy timeout prevents immediate failures under write contention.

### Lazy initialization

The pool is not initialized until the first query. `SessionStorage::pool()` uses a `tokio::sync::OnceCell` to run one-time setup:

1. Check if the `schema_version` table exists.
2. If it does, run pending migrations from the recorded version to `CURRENT_SCHEMA_VERSION` (currently 10).
3. If it does not, create the full schema from scratch and attempt to import legacy JSONL sessions.

### Transaction strategy

All write operations use `BEGIN IMMEDIATE` transactions. This acquires a RESERVED lock at transaction start, preventing the SHARED-to-RESERVED lock upgrade deadlock that `BEGIN DEFERRED` can trigger when two concurrent writers both hold shared locks and try to upgrade simultaneously. The test suite explicitly verifies this behavior with concurrent lock-upgrade scenarios.

### Schema

The core tables are:

**`sessions`**

| Column | Type | Purpose |
|---|---|---|
| `id` | TEXT PK | Auto-generated as `YYYYMMDD_N` where N increments per day |
| `name` | TEXT | Display name (LLM-generated or user-set) |
| `description` | TEXT | Legacy alias for `name` |
| `user_set_name` | BOOLEAN | Whether the user manually set the name |
| `session_type` | TEXT | One of `user`, `scheduled`, `sub_agent`, `hidden`, `terminal`, `gateway`, `acp` |
| `working_dir` | TEXT | Working directory for the session |
| `created_at` | TIMESTAMP | Creation time |
| `updated_at` | TIMESTAMP | Last modification time |
| `extension_data` | TEXT | JSON blob of extension state |
| `total_tokens` | INTEGER | Per-session token count |
| `input_tokens` | INTEGER | Per-session input token count |
| `output_tokens` | INTEGER | Per-session output token count |
| `accumulated_total_tokens` | INTEGER | Accumulated token count across compactions |
| `accumulated_input_tokens` | INTEGER | Accumulated input tokens |
| `accumulated_output_tokens` | INTEGER | Accumulated output tokens |
| `schedule_id` | TEXT | Reference to a schedule, if scheduled |
| `recipe_json` | TEXT | Serialized Recipe struct, if from a recipe |
| `user_recipe_values_json` | TEXT | User-provided recipe parameter values |
| `provider_name` | TEXT | Provider used for this session |
| `model_config_json` | TEXT | Serialized ModelConfig |
| `goose_mode` | TEXT | The goose mode for this session |
| `thread_id` | TEXT | Foreign key to the `threads` table |

**`messages`**

| Column | Type | Purpose |
|---|---|---|
| `id` | INTEGER PK AUTOINCREMENT | Row ID |
| `message_id` | TEXT | Stable message identifier for updates |
| `session_id` | TEXT FK | References `sessions(id)` |
| `role` | TEXT | `user` or `assistant` |
| `content_json` | TEXT | Serialized `Vec<MessageContent>` |
| `created_timestamp` | INTEGER | Unix timestamp of message creation |
| `timestamp` | TIMESTAMP | Database record timestamp |
| `tokens` | INTEGER | Token count for this message |
| `metadata_json` | TEXT | Serialized `MessageMetadata` |

**`threads`**

| Column | Type | Purpose |
|---|---|---|
| `id` | TEXT PK | UUID |
| `name` | TEXT | Display name |
| `user_set_name` | BOOLEAN | Whether the user set the name |
| `working_dir` | TEXT | Working directory |
| `created_at` | TIMESTAMP | Creation time |
| `updated_at` | TIMESTAMP | Last modification time |
| `archived_at` | TIMESTAMP | When archived, if applicable |
| `metadata_json` | TEXT | Serialized `ThreadMetadata` |

**`thread_messages`**

Mirrors the `messages` table structure but scoped to threads for cross-session message continuity.

Indexes cover `messages(session_id)`, `messages(timestamp)`, `messages(message_id)`, `sessions(updated_at DESC)`, `sessions(session_type)`, `sessions(thread_id)`, `thread_messages(thread_id)`, and `thread_messages(message_id)`.


## 4. Session Data Model

The `Session` struct is the in-memory representation of a session row plus optional loaded messages:

```rust
pub struct Session {
    pub id: String,
    pub working_dir: PathBuf,
    pub name: String,
    pub user_set_name: bool,
    pub session_type: SessionType,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
    pub extension_data: ExtensionData,
    pub total_tokens: Option<i32>,
    pub input_tokens: Option<i32>,
    pub output_tokens: Option<i32>,
    pub accumulated_total_tokens: Option<i32>,
    pub accumulated_input_tokens: Option<i32>,
    pub accumulated_output_tokens: Option<i32>,
    pub schedule_id: Option<String>,
    pub recipe: Option<Recipe>,
    pub user_recipe_values: Option<HashMap<String, String>>,
    pub conversation: Option<Conversation>,
    pub message_count: usize,
    pub provider_name: Option<String>,
    pub model_config: Option<ModelConfig>,
    pub goose_mode: GooseMode,
    pub thread_id: Option<String>,
}
```

Key design points:

- `conversation` is `Option<Conversation>` because loading messages is optional. The `get_session(id, include_messages)` flag controls whether the conversation is hydrated.
- `name` is aliased from `description` via `#[serde(alias = "description")]` for backward compatibility with older serialized sessions.
- Token counts have both per-session (`total_tokens`, `input_tokens`, `output_tokens`) and accumulated variants. The accumulated values persist across compaction events where the per-session values reset.
- `recipe` and `user_recipe_values` are stored when a session is created from a recipe, enabling the session to be re-created or continued with the same recipe context.

### SessionUpdateBuilder

Partial updates use the builder pattern:

```rust
let _ = session_manager.update(&session_id)
    .user_provided_name("My Session")
    .total_tokens(Some(1500))
    .goose_mode(GooseMode::SmartApprove)
    .apply()
    .await?;
```

`SessionUpdateBuilder` collects optional field updates and generates a dynamic `UPDATE` statement that only touches the columns being changed. It always sets `updated_at = datetime('now')`. Fields that are `Some(None)` (e.g., `model_config`) represent "set to NULL", while `None` means "leave unchanged".

### Session IDs

Session IDs follow the pattern `YYYYMMDD_N` where `N` is an auto-incrementing counter per day. This is generated atomically in SQL:

```sql
INSERT INTO sessions (id, ...)
VALUES (
    ? || '_' || CAST(COALESCE((
        SELECT MAX(CAST(SUBSTR(id, 10) AS INTEGER))
        FROM sessions WHERE id LIKE ? || '_%'
    ), 0) + 1 AS TEXT),
    ...
)
```

### SessionType

```rust
pub enum SessionType {
    User,       // Default interactive sessions
    Scheduled,  // Sessions triggered by the scheduler
    SubAgent,   // Background agent sessions
    Hidden,     // Not shown in normal listings
    Terminal,   // Terminal-based sessions
    Gateway,    // Gateway/API sessions
    Acp,        // Agent Communication Protocol sessions
}
```

`SessionType` derives `strum::Display` and `strum::EnumString` for seamless string conversion in SQL. The default is `User`.


## 5. Conversation Type and Validation

`Conversation` wraps a `Vec<Message>` and provides validation, filtering, and repair capabilities:

```rust
pub struct Conversation(Vec<Message>);
```

### Construction

- `Conversation::new(messages)` -- validates the message sequence and returns `Result<Conversation, InvalidConversation>`
- `Conversation::new_unvalidated(messages)` -- wraps messages without validation
- `Conversation::empty()` -- creates an empty conversation

### Validation pipeline

`fix_conversation` applies a sequence of processors to prepare messages for sending to an LLM:

1. **merge_text_content_items** -- Merges consecutive `Text` items within assistant messages into a single `Text` item.
2. **trim_assistant_text_whitespace** -- Strips trailing whitespace from assistant text content.
3. **remove_empty_messages** -- Drops messages where all content items are empty text.
4. **fix_empty_tool_results** -- Appends `"(empty result)"` placeholder to tool responses with no content, preventing API rejection by providers like Anthropic.
5. **fix_tool_calling** -- Enforces role-content consistency: removes `ToolRequest` from user messages, removes `ToolResponse` from assistant messages, removes orphaned tool requests/responses (unmatched pairs), and removes `Thinking` content from user messages.
6. **merge_consecutive_messages** -- Merges consecutive messages with the same effective role (where tool responses have effective role "tool").
7. **fix_lead_trail** -- Removes leading and trailing assistant messages, since conversations must begin and end with user messages for LLM APIs.
8. **populate_if_empty** -- Inserts a placeholder `"Hello"` user message if the conversation is empty after all fixes.

The `fix_conversation` function uses a shadow map technique to preserve the positions of non-visible messages while fixing visible ones. This ensures metadata-tracked messages (e.g., compaction summaries) maintain their relative ordering.

### Message push behavior

`Conversation::push` coalesces streaming text chunks. If the incoming message has the same `id` as the last message, it appends text content rather than creating a new entry:

```rust
pub fn push(&mut self, message: Message) {
    if let Some(last) = self.0.last_mut().filter(|m| m.id.is_some() && m.id == message.id) {
        match (last.content.last_mut(), message.content.last()) {
            (Some(MessageContent::Text(ref mut last)), Some(MessageContent::Text(new)))
                if message.content.len() == 1 =>
            {
                last.text.push_str(&new.text);
            }
            (_, _) => {
                last.content.extend(message.content);
            }
        }
    } else {
        self.0.push(message);
    }
}
```


## 6. Message Types and Content Variants

### Message

```rust
pub struct Message {
    pub id: Option<String>,
    pub role: Role,        // User or Assistant
    pub created: i64,      // Unix timestamp
    pub content: Vec<MessageContent>,
    pub metadata: MessageMetadata,
}
```

Messages use a builder pattern for construction: `Message::user().with_text("hello").with_id("msg_123")`.

### MessageContent

`MessageContent` is a tagged enum with 10 variants:

| Variant | Purpose |
|---|---|
| `Text(TextContent)` | Plain text content |
| `Image(ImageContent)` | Base64-encoded image with MIME type |
| `ToolRequest(ToolRequest)` | LLM requesting a tool invocation |
| `ToolResponse(ToolResponse)` | Tool execution result |
| `ToolConfirmationRequest(ToolConfirmationRequest)` | Request for user approval |
| `ActionRequired(ActionRequired)` | UI action requiring user interaction |
| `FrontendToolRequest(FrontendToolRequest)` | Tool request handled client-side |
| `Thinking(ThinkingContent)` | Model's reasoning text with signature |
| `RedactedThinking(RedactedThinkingContent)` | Redacted reasoning data |
| `SystemNotification(SystemNotificationContent)` | System-level notifications |

### ToolRequest and ToolResponse

`ToolRequest` wraps a `ToolResult<CallToolRequestParams>` which is either a success with the tool call parameters or an error. It uses custom serde (`tool_result_serde`) to serialize as `{ "status": "success", "value": {...} }` or `{ "status": "error", "error": "..." }`.

`ToolRequest` includes optional `metadata` (provider-specific key-value pairs) and `tool_meta` (for flags like external dispatch). The `is_externally_dispatched()` method checks the `goose.external_dispatch` key in `tool_meta`.

### ActionRequired

A tagged union with three subtypes:

```rust
pub enum ActionRequiredData {
    ToolConfirmation { id, tool_name, arguments, prompt },
    Elicitation { id, message, requested_schema },
    ElicitationResponse { id, user_data },
}
```

`ToolConfirmation` is used for permission-gated tool calls. `Elicitation` requests structured input from the user with a JSON schema. `ElicitationResponse` carries the user's response back.

### MessageMetadata

Controls visibility of messages to the user and the agent:

```rust
pub struct MessageMetadata {
    pub user_visible: bool,
    pub agent_visible: bool,
}
```

Factory methods provide common visibility configurations:
- `default()` -- both visible
- `agent_only()` -- agent-visible, user-invisible (e.g., compaction summaries)
- `user_only()` -- user-visible, agent-invisible (e.g., system notifications)
- `invisible()` -- neither visible (e.g., archived during compaction)

### Deserialization migration

The custom deserializer `deserialize_sanitized_content` performs two migrations on read:
1. Filters out `conversationCompacted` type messages (pre-v14 format).
2. Converts old `reasoning` type to `thinking` type (with empty signature).
3. Sanitizes Unicode Tags (U+E0000 range) from text content to prevent prompt injection.


## 7. Configuration System

### Config singleton

`Config` is initialized once via `OnceCell`:

```rust
static GLOBAL_CONFIG: OnceCell<Config> = OnceCell::new();

impl Config {
    pub fn global() -> &'static Config {
        GLOBAL_CONFIG.get_or_init(Config::default)
    }
}
```

### Configuration layers

Values are resolved with this precedence:

1. **Environment variables** -- The key is uppercased and looked up in `std::env::var`. Values are parsed intelligently: JSON first, then booleans, then integers, then floats, then strings.
2. **Config file** (`~/.config/goose/config.yaml`) -- Read from disk on every access (no in-memory cache for config values). The file uses YAML format.
3. **Bundled defaults** (`defaults.yaml` next to the executable) -- Missing keys in the config file are filled from defaults. Defaults are merged at read time and are never persisted to the config file.

### Secret storage

Secrets (API keys, tokens) have their own resolution chain:

1. Environment variables (same as config)
2. System keyring (via the `keyring` crate, service name "goose", username "secrets")
3. File-based fallback (`~/.config/goose/secrets.yaml`) -- used automatically when the keyring is unavailable

Keyring availability is detected on first access. If any keyring operation fails with a D-Bus or platform-storage error, the system automatically sets `GOOSE_DISABLE_KEYRING=1` and falls back to the file. Secrets are stored as a single JSON object in the keyring. On file-based storage, secrets use YAML with 0600 permissions on Unix.

### File safety

Config writes use an atomic write pattern:
1. Write to a `.tmp` file.
2. Acquire an exclusive file lock (`fs2::FileExt::lock_exclusive`).
3. Sync to disk.
4. Rename `.tmp` to the target path.

Before every write, a `.bak` copy of the current config is created. On read, if the config file is corrupted (YAML parse failure), the system attempts to restore from the `.bak` file, and as a last resort creates a fresh default config.

Symlinks are followed up to one hop. Multi-hop symlink chains are rejected to prevent cycles.

### config_value! macro

Typed config keys are defined via a macro that generates getter and setter methods:

```rust
config_value!(GOOSE_PROVIDER, String);
config_value!(GOOSE_MODEL, String);
config_value!(GOOSE_MODE, GooseMode);
config_value!(GOOSE_DISABLE_SESSION_NAMING, bool);
config_value!(GOOSE_DEFAULT_EXTENSION_TIMEOUT, u64);
```

This generates `Config::get_goose_provider()` and `Config::set_goose_provider()` methods.

### Config migrations

The `config::migrations` module runs on every config load:

```rust
fn run_migrations(config: &mut Mapping) -> bool {
    let mut changed = false;
    changed |= migrate_platform_extensions(config);
    changed
}
```

`migrate_platform_extensions` ensures all bundled platform extensions have up-to-date descriptions and display names. It preserves existing enabled/disabled state and existing `Builtin` type designations. The migration is idempotent -- running it twice produces no changes.


## 8. Schema Migrations

Database migrations are tracked in the `schema_version` table. Each migration is identified by an integer version number. The current schema version is 10.

Migration history:

| Version | Change |
|---|---|
| 1 | Create `schema_version` table |
| 2 | Add `user_recipe_values_json` column to `sessions` |
| 3 | Add `metadata_json` column to `messages` |
| 4 | Add `name` and `user_set_name` columns to `sessions` |
| 5 | Add `session_type` column to `sessions` with index |
| 6 | Add `provider_name` and `model_config_json` columns to `sessions` |
| 7 | Add `message_id` column to `messages` with index; backfill existing rows |
| 8 | Add `goose_mode` column to `sessions` |
| 9 | Reclassify ACP sessions: update `session_type` from `user` to `acp` for sessions named "ACP Session" with `user_set_name = false` |
| 10 | Add `thread_id` column to `sessions`; create `threads` and `thread_messages` tables with indexes |

Migrations run inside a `BEGIN IMMEDIATE` transaction. Each migration records its version in `schema_version` before committing. If any migration fails, the entire transaction rolls back, leaving the database at the last successful version.

Migration 10 checks whether `thread_id` already exists (it would in a fresh schema created at version 10) before attempting to add it, preventing `ALTER TABLE` failures.

### Legacy import

When the database is first created (no `schema_version` table exists), the system scans the `sessions/` directory for `.jsonl` files from the pre-SQLite era. Each file is parsed by the `legacy` module:

1. The first line is the session metadata JSON.
2. Subsequent lines are individual message JSON objects.
3. Missing fields (`id`, `created_at`, `updated_at`, `extension_data`, `message_count`, `working_dir`) are filled from file metadata and defaults.
4. Messages with missing `metadata` get default `MessageMetadata`.

The import runs on a best-effort basis -- individual session failures are logged and skipped.


## 9. Extension Configuration

Extensions are stored under the `extensions` key in `config.yaml` as an ordered map (`IndexMap`):

```yaml
extensions:
  developer:
    enabled: true
    type: builtin
    name: developer
    description: Developer tools
    display_name: Developer
  my_custom:
    enabled: true
    type: stdio
    cmd: my-server
    args: ["--port", "8080"]
    timeout: 300
```

### ExtensionEntry

```rust
pub struct ExtensionEntry {
    pub enabled: bool,
    pub config: ExtensionConfig,
}
```

### ExtensionConfig variants

Extensions can be one of several types:

- `Builtin` -- Built-in Rust extensions (e.g., `developer`)
- `Platform` -- Platform-specific extensions bundled with Goose
- `Stdio` -- External process communicating over stdin/stdout
- `Sse` -- Server-Sent Events transport (deprecated, generates warnings)
- `StreamableHttp` -- HTTP-based MCP transport
- `InlinePython` -- Embedded Python code executed in-process
- `Local` -- Local extension with custom configuration

### Filtering

Platform extensions are validated against `PLATFORM_EXTENSIONS` at load time. Extensions referencing unknown platform names are silently filtered out. This prevents errors when config files are shared across platforms.

### Resolution for new sessions

`resolve_extensions_for_new_session` applies this priority:

1. Recipe extensions (if the session is from a recipe)
2. Override extensions (if explicitly provided)
3. Global enabled extensions from config

### Warnings

The `get_warnings()` function checks for deprecated SSE transport extensions and returns warning messages suggesting migration to `streamable_http`.


## 10. Permission Configuration

Permissions are managed by `PermissionManager`, a singleton that reads from and writes to `~/.config/goose/permission.yaml`:

```rust
pub struct PermissionManager {
    config_path: PathBuf,
    permission_map: RwLock<HashMap<String, PermissionConfig>>,
}
```

### Permission levels

```rust
pub enum PermissionLevel {
    AlwaysAllow,   // Tool can always be used without prompt
    AskBefore,     // Tool requires permission to be granted before use
    NeverAllow,    // Tool is never allowed to be used
}
```

### PermissionConfig

```rust
pub struct PermissionConfig {
    pub always_allow: Vec<String>,
    pub ask_before: Vec<String>,
    pub never_allow: Vec<String>,
}
```

### Permission categories

Two categories exist:

- `user` -- Permissions for tools in `Approve` mode
- `smart_approve` -- Permissions for tools in `SmartApprove` mode

### Tool annotation integration

`apply_tool_annotations` inspects tools' `read_only_hint` annotations. Tools annotated with `read_only_hint = false` (write tools) are automatically added to `smart_approve`'s `AskBefore` list. This ensures write-capable tools require explicit permission in `SmartApprove` mode even if the user has not manually configured them.

### Extension removal

When an extension is removed, `remove_extension(name)` strips all permission entries whose tool names start with the extension's prefix (e.g., removing "developer" removes "developer__shell", "developer__read_file", etc.).

### Error handling

If `permission.yaml` exists but contains invalid YAML, `PermissionManager::new()` panics with a clear error message directing the user to fix or remove the file. This fail-fast approach prevents silent operation with incorrect permissions.


## 11. Goose Modes

Goose modes control how tool calls are authorized:

```rust
pub enum GooseMode {
    Auto,          // Automatically approve all tool calls
    Approve,       // Ask before every tool call
    SmartApprove,  // Ask only for sensitive (write) tool calls
    Chat,          // No tool calls allowed
}
```

The default mode is `Auto`. Mode is set at session creation and can be changed per-session via `SessionUpdateBuilder::goose_mode()`.

The mode is persisted in the `sessions.goose_mode` column as a snake_case string. On deserialization, malformed values fall back to the default (`Auto`) via `strum::EnumString`.


## 12. Goosehints System

Goosehints provide project-specific and global context that is injected into the system prompt. The system loads hints from files named `.goosehints` and `AGENTS.md` (configurable via the `CONTEXT_FILE_NAMES` config key).

### File discovery

Hints are loaded from two scopes:

1. **Global hints** -- `~/.config/goose/.goosehints` (or the equivalent `AGENTS.md`)
2. **Project hints** -- Walk from the current working directory up to the git root, loading hints files from each directory level. If there is no git root, only the CWD is checked.

### Import resolution

Hint files can reference other files using `@filename` syntax:

```
Project-specific instructions
@README.md
@docs/api_spec.md
```

The `read_referenced_files` function:

1. Parses `@path` references using a regex that matches file-like paths (containing dots or directory separators) but excludes email addresses and social handles.
2. Resolves each reference relative to the hint file's directory.
3. Enforces an import boundary (the git root or CWD) -- files outside this boundary are skipped.
4. Tracks visited files to prevent circular references.
5. Limits nesting depth to 3 levels.
6. Respects `.gitignore` patterns.
7. Replaces the `@reference` with a delimited content block.

### Subdirectory hint tracking

`SubdirectoryHintTracker` observes tool invocations and lazily loads hints from directories that tools access:

1. `record_tool_arguments` extracts `path` and `command` arguments from tool calls.
2. When a path points to a subdirectory within the working directory, that directory is queued.
3. `load_new_hints` processes pending directories, loading any hints files found in those directories (and their ancestors up to the working directory).

This allows Goose to automatically discover project conventions when tools navigate to new directories.

### Gitignore integration

The `build_gitignore` function constructs a hierarchical gitignore matcher by loading `.gitignore` files from the git root down to the CWD, matching git's native ignore semantics.


## 13. Context Management

Context management handles the problem of conversations growing beyond the model's context window.

### Compaction

When token usage exceeds a configurable threshold (default 80% of context limit), the system compacts the conversation:

1. `check_if_compaction_needed` compares current token usage against `context_limit * threshold`.
2. `compact_messages` performs the compaction:
   - Preserves the most recent user message (for non-manual compacts).
   - Sends all agent-visible messages to the fast model for summarization using the `compaction.md` prompt template.
   - On `ContextLengthExceeded` errors, progressively removes tool responses (0%, 10%, 20%, 50%, 100%) from the middle of the conversation to reduce context length.
   - Sets original messages to `agent_invisible` (archived).
   - Inserts the summary as an `agent_only` user message followed by a continuation assistant message.

### Tool pair summarization

As a lighter-weight alternative to full compaction, `maybe_summarize_tool_pairs` runs in the background:

1. Computes a cutoff based on `context_limit * compaction_threshold / 20000`, clamped to [10, 500].
2. Identifies tool calls exceeding the cutoff (minus a protection window for the current turn).
3. For each eligible tool call, sends the request/response pair to the fast model for a one-line summary.
4. Returns summaries as background task results that replace the original tool pairs.

This is controlled by `GOOSE_TOOL_PAIR_SUMMARIZATION` (default: true) and is disabled for providers that manage their own context.

### Token estimation for compaction

The compaction check uses two token sources:
1. **Session metadata** (`session.total_tokens`) -- preferred, accurate.
2. **Estimated** via `TokenCounter` -- computed from scratch by counting tokens in each agent-visible message.

### Continuation prompts

Three continuation prompts handle different compaction scenarios:
- `CONVERSATION_CONTINUATION_TEXT` -- Normal compaction, most recent user message preserved.
- `TOOL_LOOP_CONTINUATION_TEXT` -- Compaction during a tool loop.
- `MANUAL_COMPACT_CONTINUATION_TEXT` -- User-initiated compaction.


## 14. Token Counting

`TokenCounter` uses the `o200k_base` tokenizer (matching GPT-4o/OpenAI's current encoding) with a hash-based cache:

```rust
pub struct TokenCounter {
    tokenizer: Arc<CoreBPE>,
    token_cache: Arc<DashMap<u64, usize>>,
}
```

### Cache behavior

- Text is hashed with `AHasher` and the hash is used as the cache key.
- Cache is bounded to 10,000 entries. When full, the first entry is evicted (FIFO).
- `DashMap` provides concurrent access without global locks.

### Counting methods

- `count_tokens(text)` -- Counts tokens for a single string.
- `count_tokens_for_tools(tools)` -- Estimates tokens for tool definitions using a formula that accounts for function initialization overhead, property names and descriptions, and enum values.
- `count_chat_tokens(system_prompt, messages, tools)` -- Counts the full chat context including per-message overhead (4 tokens each), system prompt, and tools.
- `count_everything(system_prompt, messages, tools, resources)` -- Includes additional resource strings.

### Token estimation formula for tools

The formula uses constants derived from empirical measurement:
- `FUNC_INIT = 7` tokens per function
- `PROP_INIT = 3` tokens for the properties block
- `PROP_KEY = 3` tokens per property key
- `ENUM_INIT = -3` tokens (net savings for enum blocks)
- `ENUM_ITEM = 3` tokens per enum value
- `FUNC_END = 12` tokens closing overhead


## 15. Recipe System

Recipes are YAML (or JSON) documents that define reusable prompt templates with parameterized inputs.

### Recipe struct

```rust
pub struct Recipe {
    pub version: String,                    // File format version (default "1.0.0")
    pub title: String,                      // Short title
    pub description: String,                // Longer description
    pub instructions: Option<String>,       // Model instructions
    pub prompt: Option<String>,             // Initial prompt (can use Jinja2)
    pub extensions: Option<Vec<ExtensionConfig>>,
    pub settings: Option<Settings>,         // Provider/model/temperature overrides
    pub activities: Option<Vec<String>>,    // UI activity indicators
    pub author: Option<Author>,
    pub parameters: Option<Vec<RecipeParameter>>,
    pub response: Option<Response>,         // JSON schema for structured output
    pub sub_recipes: Option<Vec<SubRecipe>>,
    pub retry: Option<RetryConfig>,
}
```

### RecipeParameter

```rust
pub struct RecipeParameter {
    pub key: String,
    pub input_type: RecipeParameterInputType,  // String, Number, Boolean, Date, File, Select
    pub requirement: RecipeParameterRequirement,  // Required, Optional, UserPrompt
    pub description: String,
    pub default: Option<String>,
    pub options: Option<Vec<String>>,  // For Select type
}
```

Optional parameters must have default values. File parameters cannot have defaults (security: prevents auto-importing sensitive files).

### Template rendering

Recipes use Jinja2 templates via the `minijinja` crate. The `template_recipe` module:

1. Extracts template variables from `{{ ... }}` expressions.
2. Identifies complex or unparseable variables and wraps them in `{% raw %}` blocks to prevent errors.
3. Renders the template with user-provided parameter values.
4. Supports template inheritance (`{% extends %}`, `{% include %}`) with a file loader scoped to the recipe's directory.

### Validation

`validate_recipe.rs` enforces:
- At least one of `instructions` or `prompt` must be set.
- Every template variable must have a corresponding parameter definition, and every parameter must be used in the template.
- Optional parameters must have default values.
- File parameters cannot have defaults.
- Retry configuration must be valid.
- JSON schemas in `response.json_schema` must be valid.
- Unicode Tags in instructions, prompt, or activities trigger security warnings.

### Auto-injection

Two automatic extensions are injected:
- `analyze` is added when a recipe uses the `developer` builtin extension.
- `summon` is added when a recipe defines `sub_recipes`.

### Sub-recipes

Recipes can reference other recipe files:

```rust
pub struct SubRecipe {
    pub name: String,
    pub path: String,
    pub values: Option<HashMap<String, String>>,
    pub sequential_when_repeated: bool,
    pub description: Option<String>,
}
```


## 16. Session Naming and Description Generation

Session names serve as human-readable identifiers in the UI. The naming system has two sources:

### User-provided names

Users can set a session name at creation time or via `SessionUpdateBuilder::user_provided_name()`. This sets `user_set_name = true`, preventing the system from overwriting it.

### LLM-generated names

`SessionManager::maybe_update_name` is called after each user message:

1. If `user_set_name` is true, skip.
2. Count user messages. If the count exceeds `MSG_COUNT_FOR_SESSION_NAME_GENERATION`, skip (the name was already generated in a previous turn).
3. Call `provider.generate_session_name(id, &conversation)` which uses the fast model with the `session_name.md` prompt template.
4. Update the session name via `system_generated_name()` (sets `user_set_name = false`).
5. If the session has a thread, also update the thread name (unless the thread name was user-set).

The `GOOSE_DISABLE_SESSION_NAMING` config key can disable automatic naming entirely.

### Name propagation

When a session name is updated, the associated thread name is also updated (if the thread name was not user-set). This ensures ACP clients see the generated name via `session/list` endpoints.


## 17. Thread Management

Threads group related sessions into a conversational context. The `ThreadManager` handles thread-level operations:

```rust
pub struct ThreadManager {
    storage: Arc<SessionStorage>,
}
```

### Thread struct

```rust
pub struct Thread {
    pub id: String,
    pub name: String,
    pub user_set_name: bool,
    pub working_dir: Option<String>,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
    pub archived_at: Option<DateTime<Utc>>,
    pub metadata: ThreadMetadata,
    pub current_session_id: Option<String>,
    pub message_count: i64,
}
```

### ThreadMetadata

```rust
pub struct ThreadMetadata {
    pub persona_id: Option<String>,
    pub project_id: Option<String>,
    pub provider_id: Option<String>,
    pub model_name: Option<String>,
    pub mode: Option<String>,
    pub extra: HashMap<String, serde_json::Value>,
}
```

The `extra` field uses `#[serde(flatten)]` to capture any additional metadata without schema changes.

### Operations

| Method | Purpose |
|---|---|
| `create_thread(name, metadata, working_dir)` | Creates a new thread with a UUID |
| `get_thread(id)` | Retrieves thread with computed `current_session_id` and `message_count` |
| `update_thread(id, name, user_set_name, metadata)` | Partial update |
| `list_threads(include_archived)` | Lists threads ordered by `updated_at DESC` |
| `archive_thread(id)` / `unarchive_thread(id)` | Soft delete via `archived_at` timestamp |
| `delete_thread(id)` | Hard delete: removes thread messages, session messages, sessions, and thread in a transaction |
| `append_message(thread_id, session_id, message)` | Adds a message to the thread, coalescing text-only messages from the same role |
| `fork_thread(source_thread_id)` | Creates a copy of a thread with all messages |
| `list_messages(thread_id)` | Retrieves all messages in insertion order |
| `update_working_dir(id, working_dir)` | Updates the thread's working directory |

### Message coalescing in threads

`append_message` implements streaming-friendly coalescing. If the last stored message has the same role, is text-only, and has matching metadata, the new text is appended to the existing row instead of creating a new row. This avoids storing one row per streaming token while keeping the UI streaming path unchanged.

### Current session resolution

The `current_session_id` is computed via a correlated subquery:

```sql
(SELECT s.id FROM sessions s
 WHERE s.thread_id = t.id
 ORDER BY s.created_at DESC LIMIT 1) as current_session_id
```

### Message count

Thread message counts come from a correlated count on `thread_messages`:

```sql
(SELECT COUNT(*) FROM thread_messages WHERE thread_id = t.id) as message_count
```


## 18. Chat History Search

`ChatHistorySearch` provides keyword-based search across all session messages:

```rust
pub struct ChatHistorySearch<'a> {
    pool: &'a Pool<Sqlite>,
    query: &'a str,
    limit: usize,
    after_date: Option<DateTime<Utc>>,
    before_date: Option<DateTime<Utc>>,
    exclude_session_id: Option<String>,
    session_types: Vec<SessionType>,
}
```

### Search algorithm

1. Parse the query into space-separated keywords.
2. Build a dynamic SQL query that uses `json_each` to iterate over `content_json` array elements and applies `LIKE` matching on text-type items.
3. Join with the `sessions` table to include session metadata (description, working_dir).
4. Apply optional filters: date range, excluded session, session types.
5. Group results by session, extracting text content from the JSON.
6. Fetch total message counts for each matching session.
7. Sort results by `last_activity` descending.

### Result structure

```rust
pub struct ChatRecallResults {
    pub results: Vec<ChatRecallResult>,
    pub total_matches: usize,
}

pub struct ChatRecallResult {
    pub session_id: String,
    pub session_description: String,
    pub session_working_dir: String,
    pub last_activity: DateTime<Utc>,
    pub total_messages_in_session: usize,
    pub messages: Vec<ChatRecallMessage>,
}
```

### Content extraction for search

Text content is extracted directly. Tool requests and tool responses are represented as placeholder strings (`[Tool: name]` and `[Tool Response]`). Thinking content is included as `[Thinking: ...]`.


## 19. Design Analysis

### Concurrency model

The system uses `BEGIN IMMEDIATE` transactions for all writes, which serializes write operations at the SQLite level. The connection pool (via `sqlx`) allows concurrent reads. The `Mutex<()>` guard in `Config` serializes config file reads and writes at the application level. `DashMap` in `TokenCounter` provides lock-free concurrent reads.

### Resilience patterns

- **Config backup and recovery** -- Every config write creates a `.bak` file. Corrupted configs are automatically restored from backup.
- **Atomic writes** -- Config writes go through a temp file and rename, preventing partial writes.
- **Legacy import** -- The system migrates old JSONL sessions to SQLite on first database creation, with per-session error handling.
- **Progressive compaction** -- On `ContextLengthExceeded`, tool responses are progressively removed from the middle outward to reduce context size before giving up.

### Extensibility patterns

- **ExtensionData with versioned keys** -- Extension state uses `name.version` keys (e.g., `todo.v0`), allowing schema evolution without breaking other extensions.
- **ThreadMetadata with flatten** -- The `extra` field captures unknown metadata, forward-compatible with schema additions.
- **SessionUpdateBuilder** -- Partial updates avoid the need to read-modify-write the entire session.
- **Migrations** -- Numbered schema migrations with transactional application support incremental evolution.

### Security considerations

- **Unicode Tag sanitization** -- Text content is sanitized during deserialization to strip invisible Unicode Tags that could be used for prompt injection.
- **Recipe security warnings** -- Recipes are scanned for Unicode Tags in instructions, prompts, and activities.
- **File parameter defaults** -- Recipe file parameters cannot have default values, preventing automatic import of sensitive files.
- **Import boundaries** -- Goosehints file references are confined to the git root or CWD.
- **Path traversal prevention** -- File references in hints reject absolute paths and paths that resolve outside the import boundary.
- **Permission fail-fast** -- Corrupted permission files cause a panic with a clear message rather than silent misconfiguration.

### Performance considerations

- **Lazy initialization** -- The database pool and schema are initialized on first access, not at startup.
- **Optional message loading** -- `get_session(id, false)` skips loading messages, returning only the count. This avoids deserializing large conversation histories when only metadata is needed.
- **Token cache** -- Hash-based token cache avoids re-encoding identical strings. The 10,000-entry limit bounds memory usage.
- **WAL mode** -- Write-Ahead Logging allows concurrent readers during writes.
- **Index coverage** -- All frequently queried columns have indexes: session type, updated_at, message session_id, timestamp, message_id.

### Trade-offs

- **SQLite over PostgreSQL** -- SQLite is embedded and requires no external service. This simplifies deployment but limits horizontal scaling. For Goose's single-user desktop use case, this is the correct trade-off.
- **No config caching** -- Config values are read from disk on every `get_param` call. This ensures consistency but adds I/O overhead. For Goose's read-rarely-write-occasionally pattern, the simplicity outweighs the cost.
- **Full conversation replacement** -- `replace_conversation` deletes and re-inserts all messages rather than computing a diff. This is simpler and correct, though it could be expensive for very large conversations. The atomic transaction ensures consistency.
- **Separate thread messages** -- `thread_messages` duplicates message data across sessions and threads. This denormalization simplifies thread-level queries at the cost of storage and write amplification.
