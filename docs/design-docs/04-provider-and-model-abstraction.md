# Provider and Model Abstraction Layer

This document describes how Goose abstracts multiple LLM providers behind a unified trait-based architecture, how models are configured and discovered, and how the system handles the significant variation in provider APIs, authentication flows, error handling, and streaming protocols.

## 1. Provider Trait Architecture

The central abstraction is the `Provider` trait, defined in `crates/goose/src/providers/base.rs`. Every LLM backend -- Anthropic, OpenAI, Google, Ollama, OpenRouter, Azure, Bedrock, Databricks, and many others -- implements this trait.

The trait is `async_trait`-based and requires `Send + Sync`. Its primary method is `stream`, which returns a `MessageStream`:

```rust
#[async_trait]
pub trait Provider: Send + Sync {
    fn get_name(&self) -> &str;
    async fn stream(
        &self,
        model_config: &ModelConfig,
        session_id: &str,
        system: &str,
        messages: &[Message],
        tools: &[Tool],
    ) -> Result<MessageStream, ProviderError>;
    fn get_model_config(&self) -> ModelConfig;
    // ... default methods follow
}
```

`MessageStream` is a type alias for a pinned, boxed stream:

```rust
pub type MessageStream = Pin<
    Box<dyn Stream<Item = Result<(Option<Message>, Option<ProviderUsage>), ProviderError>> + Send>,
>;
```

Each stream item yields an optional partial `Message` and an optional `ProviderUsage`. Text content arrives incrementally (word by word). Tool calls arrive only once fully assembled. Usage data typically arrives in the final chunk.

### Key Default Methods

The `Provider` trait provides several default implementations that all providers inherit:

- `complete` -- calls `stream` and collects all chunks into a single `(Message, ProviderUsage)` pair via `collect_stream`.
- `complete_fast` -- attempts the fast model first, falls back to the primary model on failure.
- `fetch_supported_models` -- returns an empty vec by default; providers override to call their model-listing APIs.
- `fetch_recommended_models` -- filters the full model list through the canonical registry, keeping only text-capable models with tool calling support, sorted by release date.
- `generate_session_name` -- extracts the first three user messages, feeds them through the fast model with a session-naming prompt, and strips XML tags from the result.
- `configure_oauth` -- returns an error by default; providers with OAuth support override this.
- `refresh_credentials` -- returns `NotImplemented` by default; used by retry logic for auth errors.
- `retry_config` -- returns `RetryConfig::default()`; providers like Ollama override with custom retry parameters.
- `permission_routing` -- returns `PermissionRouting::Noop` by default; certain providers override to `ActionRequired`.
- `skip_canonical_filtering` -- returns `false`; providers with non-standard model naming schemes set this to `true`.

### collect_stream

The `collect_stream` function assembles the final message by coalescing consecutive text blocks. When two adjacent `Text` content items arrive, they are merged by appending the second to the first. Non-text content (images, tool requests) breaks coalescing.

### stream_from_single_message

For non-streaming providers, `stream_from_single_message` wraps a single `(Message, ProviderUsage)` into a one-shot stream so the caller always works with `MessageStream`.

## 2. ProviderDef Trait and Registration

Alongside `Provider`, a companion trait `ProviderDef` handles static metadata and construction:

```rust
pub trait ProviderDef: Send + Sync {
    type Provider: Provider + 'static;
    fn metadata() -> ProviderMetadata where Self: Sized;
    fn from_env(
        model: ModelConfig,
        extensions: Vec<ExtensionConfig>,
    ) -> BoxFuture<'static, Result<Self::Provider>> where Self: Sized;
}
```

`ProviderDef` decouples two concerns:

1. **Metadata discovery** -- `metadata()` is a static method that returns `ProviderMetadata` without instantiating the provider. This is called during registry initialization to populate UI listings and configuration screens.
2. **Construction** -- `from_env()` reads secrets and configuration from the environment and returns a fully initialized provider instance.

This separation means the system can enumerate all available providers and display their configuration requirements without triggering network calls or reading API keys.

### ProviderMetadata

`ProviderMetadata` carries the information needed to display, configure, and reason about a provider:

```rust
pub struct ProviderMetadata {
    pub name: String,              // unique identifier, e.g. "anthropic"
    pub display_name: String,      // UI label, e.g. "Anthropic"
    pub description: String,
    pub default_model: String,     // e.g. "claude-sonnet-4-5"
    pub known_models: Vec<ModelInfo>,
    pub model_doc_link: String,
    pub config_keys: Vec<ConfigKey>,
    pub setup_steps: Vec<String>,
}
```

`known_models` provides a curated list of models with their context limits. The context limit values in `ProviderMetadata::new` are populated by creating a `ModelConfig` for each model name and calling `with_canonical_limits`, which means the canonical registry supplies the actual limits.

### ConfigKey

`ConfigKey` describes a single configuration requirement:

```rust
pub struct ConfigKey {
    pub name: String,           // env var / config key name
    pub required: bool,
    pub secret: bool,
    pub default: Option<String>,
    pub oauth_flow: bool,
    pub device_code_flow: bool,
    pub primary: bool,          // show prominently in UI
}
```

ConfigKey constructors include `new`, `new_oauth`, `new_oauth_device_code`, and `from_value_type`. The `primary` flag controls visibility in configuration UIs.

## 3. Provider Registry Pattern

The `ProviderRegistry` (`crates/goose/src/providers/provider_registry.rs`) is the central lookup table that maps provider names to their constructors and metadata.

### Registry Structure

```rust
pub struct ProviderRegistry {
    pub(crate) entries: HashMap<String, ProviderEntry>,
}
```

Each entry contains:

```rust
pub struct ProviderEntry {
    metadata: ProviderMetadata,
    constructor: ProviderConstructor,  // Arc<dyn Fn(ModelConfig, Vec<ExtensionConfig>) -> ...>
    cleanup: Option<ProviderCleanup>,  // Arc<dyn Fn() -> ...>
    provider_type: ProviderType,
}
```

### ProviderType

```rust
pub enum ProviderType {
    Preferred,    // shown first in UI (e.g. anthropic, openai, google)
    Builtin,      // compiled-in providers (e.g. azure, bedrock)
    Declarative,  // fixed JSON config files bundled at compile time
    Custom,       // user-created JSON configs in config dir
}
```

### Registration

The `register` method uses the `ProviderDef` trait to wire everything:

```rust
pub fn register<F>(&mut self, preferred: bool)
where
    F: ProviderDef + 'static,
{
    let metadata = F::metadata();
    let name = metadata.name.clone();
    self.entries.insert(name, ProviderEntry {
        metadata,
        constructor: Arc::new(|model, extensions| {
            Box::pin(async move {
                let provider = F::from_env(model, extensions).await?;
                Ok(Arc::new(provider) as Arc<dyn Provider>)
            })
        }),
        cleanup: None,
        provider_type: if preferred { ProviderType::Preferred } else { ProviderType::Builtin },
    });
}
```

### Model Config Normalization

`ProviderEntry::normalize_model_config` applies canonical limits and known-model context limits before construction:

```rust
fn normalize_model_config(&self, mut model: ModelConfig) -> ModelConfig {
    model = model.with_canonical_limits(&self.metadata.name);
    if model.context_limit.is_none() {
        if let Some(info) = self.metadata.known_models.iter()
            .find(|m| m.name == model.model_name && m.context_limit > 0)
        {
            model.context_limit = Some(info.context_limit);
        }
    }
    model
}
```

This ensures that every provider instance receives a `ModelConfig` with proper context limits, regardless of whether the user specified them explicitly.

### Cleanup Functions

Some providers maintain cached state (e.g., GitHub Copilot, Databricks, KimiCode). The registry supports cleanup functions registered via `set_cleanup`. These are invoked during provider shutdown.

### Declarative Registration

`register_with_name` handles declarative and custom providers. It takes a `DeclarativeProviderConfig`, a `ProviderType`, and a closure that constructs the provider from a `ModelConfig`. It merges config keys from the base provider metadata with those from the declarative config, handles `requires_auth` (removing the API key config key when auth is disabled), and appends custom `env_vars`.

## 4. Model Configuration

`ModelConfig` (`crates/goose/src/model.rs`) holds all model-specific parameters:

```rust
pub struct ModelConfig {
    pub model_name: String,
    pub context_limit: Option<usize>,
    pub temperature: Option<f32>,
    pub max_tokens: Option<i32>,
    pub toolshim: bool,
    pub toolshim_model: Option<String>,
    pub fast_model_config: Option<Box<ModelConfig>>,
    pub request_params: Option<HashMap<String, Value>>,
    pub reasoning: Option<bool>,
}
```

### Construction and Environment Variables

`ModelConfig::new` reads several environment variables at construction time:

- `GOOSE_CONTEXT_LIMIT` or a provider-specific env var -- sets the context window size.
- `GOOSE_MAX_TOKENS` -- sets the maximum output tokens.
- `GOOSE_TEMPERATURE` -- sets the sampling temperature.
- `GOOSE_TOOLSHIM` -- enables toolshim mode.
- `GOOSE_TOOLSHIM_OLLAMA_MODEL` -- specifies the interpreter model for toolshim.

These are validated at construction; invalid values produce `ConfigError` variants with specific messages.

### Predefined Models

A `GOOSE_PREDEFINED_MODELS` environment variable can supply JSON with model-specific overrides (context limits, request parameters). This allows runtime configuration without code changes.

### with_canonical_limits

The `with_canonical_limits` method is the bridge between `ModelConfig` and the canonical model registry:

```rust
pub fn with_canonical_limits(mut self, provider_name: &str) -> Self {
    // Check predefined models first
    if let Some(pm) = find_predefined_model(&self.model_name) {
        if self.context_limit.is_none() {
            self.context_limit = pm.context_limit;
        }
    }
    // Then check canonical registry
    if let Some(canonical) = maybe_get_canonical_model(provider_name, &self.model_name) {
        if self.context_limit.is_none() {
            self.context_limit = Some(canonical.limit.context);
        }
        if self.max_tokens.is_none() {
            self.max_tokens = canonical.limit.output.map(|o| o as i32);
        }
        if self.reasoning.is_none() {
            self.reasoning = canonical.reasoning;
        }
    }
    self
}
```

Canonical limits are only applied when the corresponding field is `None`, so explicit user configuration always takes precedence.

### Fast Model Support

`with_fast` creates a nested `ModelConfig` for the fast model variant:

```rust
pub fn with_fast(mut self, fast_model_name: &str, provider_name: &str) -> Result<Self, ConfigError> {
    let fast_config = ModelConfig::new(fast_model_name)?.with_canonical_limits(provider_name);
    self.fast_model_config = Some(Box::new(fast_config));
    Ok(self)
}
```

`use_fast_model` returns the fast config if available, otherwise returns a clone of the primary config.

### is_openai_reasoning_model

This method detects OpenAI reasoning models (o1, o3, o4, gpt-5 families) by checking model name prefixes. It also handles Databricks and Goose name prefixes (`goose-`, `databricks-`).

### get_config_param

`get_config_param` provides a two-tier lookup: first checks `request_params` (per-model overrides), then falls back to the global config. This enables model-specific settings like `thinking_type` and `effort` for Claude models.

## 5. Canonical Model Registry

The canonical model registry (`crates/goose/src/providers/canonical/`) provides cross-provider model mapping. It answers questions like "what is `gpt-4o` called on Databricks?" and "what is the context limit for `claude-sonnet-4-5`?"

### CanonicalModel

`CanonicalModel` is the core data structure:

```rust
pub struct CanonicalModel {
    pub id: String,              // "anthropic/claude-3.5-sonnet"
    pub name: String,            // "Claude Sonnet 3.5 v2"
    pub family: Option<String>,
    pub attachment: Option<bool>,
    pub reasoning: Option<bool>,
    pub tool_call: bool,
    pub temperature: Option<bool>,
    pub knowledge: Option<String>,
    pub release_date: Option<String>,
    pub last_updated: Option<String>,
    pub modalities: Modalities,
    pub open_weights: Option<bool>,
    pub cost: Pricing,
    pub limit: Limit,
}
```

`Limit` contains `context` (maximum input tokens) and optional `output` (maximum output tokens). `Pricing` holds per-million-token costs for input, output, cache reads, and cache writes. `Modalities` lists supported input and output types (Text, Image, Audio, Video, Pdf).

### CanonicalModelRegistry

The registry is a `HashMap<(String, String), CanonicalModel>` keyed by `(provider, model_name)` tuples. It is loaded once from a bundled JSON file at compile time via `include_str!`:

```rust
static BUNDLED_REGISTRY: Lazy<Result<CanonicalModelRegistry>> = Lazy::new(|| {
    const CANONICAL_MODELS_JSON: &str = include_str!("data/canonical_models.json");
    let models: Vec<CanonicalModel> = serde_json::from_str(CANONICAL_MODELS_JSON)?;
    // ... register each model
});
```

The bundled data file `canonical_models.json` is generated by `build_canonical_models.rs`, which fetches from the models.dev API and converts to Goose's canonical format.

### Name Resolution

`map_to_canonical_model` performs multi-strategy name resolution:

1. **Direct lookup** -- for standard providers (anthropic, openai, google), strip version suffixes and look up directly.
2. **GCP Vertex AI special case** -- tries normalized name first, then original, with special handling for non-gemini models.
3. **Claude word-order swapping** -- handles both `claude-3-5-sonnet` and `claude-sonnet-3-5` patterns.
4. **Model name inference** -- for hosting providers (Databricks, Tetrate, Bedrock, Azure), infers the original provider from model name patterns (`claude-*` -> anthropic, `gpt-*` -> openai, `gemini-*` -> google, etc.).
5. **Common prefix stripping** -- strips known prefixes like `goose-`, `databricks-`, `kgoose-`, `headless-goose-` before attempting inference.
6. **Provider prefix extraction** -- handles names like `anthropic-claude-3-5-sonnet`, `openai-gpt-4o`.

`strip_version_suffix` normalizes version numbers (`-3-5` -> `-3.5`) and removes date suffixes (`-20241022`, `@20250514`), `-latest`, `-bedrock`, and `-reasoning` tags.

### Provider Name Mapping

`map_provider_name` translates Goose internal provider names to canonical registry provider names:

```
"xai" -> "x-ai"
"azure_openai" -> "azure"
"aws_bedrock" -> "amazon-bedrock"
"gcp_vertex_ai" -> "google-vertex"
"gemini_oauth" -> "google"
```

## 6. Declarative Provider System

The declarative provider system (`crates/goose/src/config/declarative_providers.rs`) allows defining new providers through JSON configuration files without writing Rust code.

### ProviderEngine

Three engine types are supported:

```rust
pub enum ProviderEngine {
    OpenAI,
    Ollama,
    Anthropic,
}
```

Each engine corresponds to a base provider implementation that handles the wire protocol. The declarative system reuses `OpenAiProvider::from_custom_config`, `OllamaProvider::from_custom_config`, or `AnthropicProvider::from_custom_config`.

### DeclarativeProviderConfig

```rust
pub struct DeclarativeProviderConfig {
    pub name: String,
    pub engine: ProviderEngine,
    pub display_name: String,
    pub description: Option<String>,
    pub api_key_env: String,
    pub base_url: String,
    pub models: Vec<ModelInfo>,
    pub headers: Option<HashMap<String, String>>,
    pub timeout_seconds: Option<u64>,
    pub supports_streaming: Option<bool>,
    pub requires_auth: bool,
    pub catalog_provider_id: Option<String>,
    pub base_path: Option<String>,
    pub env_vars: Option<Vec<EnvVarConfig>>,
    pub dynamic_models: Option<bool>,
    pub skip_canonical_filtering: bool,
    pub fast_model: Option<String>,
}
```

### Fixed vs Custom Providers

**Fixed providers** are JSON files in `crates/goose/src/providers/declarative/`, bundled at compile time via `include_dir!`. Examples: `tanzu.json`, `groq.json`, `mistral.json`, `llama_swap.json`. These are registered with `ProviderType::Declarative`.

**Custom providers** are JSON files in the user's config directory under `custom_providers/`. These are registered with `ProviderType::Custom` and can be created, updated, and deleted at runtime.

### Environment Variable Expansion

The `expand_env_vars` function resolves `${VAR_NAME}` placeholders in `base_url` using `EnvVarConfig` definitions. Resolution order: Config secret/param lookup, then default value. Required variables that are missing produce errors.

### Registration Flow

`register_declarative_providers` is called during registry initialization:

1. Load fixed providers from the bundled directory.
2. Load custom providers from the user's config directory.
3. For each config, call `register_declarative_provider` with the appropriate engine type and provider type.
4. Each registration creates a closure that clones the config, resolves env vars lazily, and calls the engine's `from_custom_config` method.

`refresh_custom_providers` can be called at runtime to reload custom provider configs. It removes all `custom_*` entries from the registry and re-registers from disk.

## 7. Streaming Architecture

All provider communication uses streaming. The `MessageStream` type unifies the streaming protocol across all providers.

### SSE-Based Streaming

Most providers use Server-Sent Events (SSE). The general pattern:

1. Build a request payload with `"stream": true`.
2. POST to the provider's endpoint.
3. Receive a `reqwest::Response`.
4. Convert the response body to a byte stream via `response.bytes_stream()`.
5. Wrap in `StreamReader` then `FramedRead` with `LinesCodec` to produce line-by-line SSE data.
6. Feed lines into a provider-specific `response_to_streaming_message` function.
7. Use `async_stream::try_stream!` to yield `(Option<Message>, Option<ProviderUsage>)` items.

### Provider-Specific Format Modules

Each provider family has a format module in `crates/goose/src/providers/formats/`:

- `formats/anthropic.rs` -- Anthropic SSE event types (message_start, content_block_start, content_block_delta, content_block_stop, message_delta, message_stop).
- `formats/openai.rs` -- OpenAI chat completions streaming with delta chunks.
- `formats/openai_responses.rs` -- OpenAI Responses API streaming (for gpt-5.x codex models).
- `formats/google.rs` -- Google Gemini streaming with candidates/parts structure.
- `formats/ollama.rs` -- Ollama-specific streaming with XML tool call fallback and line-level timeouts.
- `formats/openrouter.rs` -- OpenRouter-specific request modifications.
- `formats/bedrock.rs` -- AWS Bedrock format adaptations.
- `formats/databricks.rs` -- Databricks-specific format handling.
- `formats/gcpvertexai.rs` -- GCP Vertex AI format.
- `formats/snowflake.rs` -- Snowflake Cortex format.

### Anthropic Streaming

Anthropic uses a rich event protocol. Key events:

- `message_start` -- contains model ID and initial usage.
- `content_block_start` -- signals beginning of text, tool_use, thinking, or redacted_thinking blocks.
- `content_block_delta` -- carries incremental text deltas, JSON argument deltas, thinking deltas, and signature deltas.
- `content_block_stop` -- signals completion of a block; tool calls and thinking blocks are yielded at this point.
- `message_delta` -- carries final usage and stop reason.
- `message_stop` -- terminates the stream.

Tool call arguments accumulate across multiple `input_json_delta` events and are parsed as complete JSON when the content block stops. Thinking state (text + signature) accumulates across delta events and is emitted as a single Thinking content item at content_block_stop.

### OpenAI Streaming

OpenAI uses delta chunks with `choices[0].delta`. Tool calls accumulate by index across chunks. The system reads chunks until `finish_reason` is `Some("tool_calls")` or the stream ends.

The `merge_split_tool_call_messages` function recombines assistant messages that the agent splits into interleaved `assistant(TC)/tool` pairs back into the standard OpenAI format (one assistant with all tool_calls, followed by tool results).

### Google Streaming

Google uses `candidates[0].content.parts` with SSE. Each chunk can contain text, functionCall, or inline_data parts. The system handles incomplete JSON chunks by buffering and re-attempting parse on subsequent lines.

Google also uses a `thoughtSignature` field on parts for thinking model support, which is tracked across stream events and propagated to tool request metadata.

### Ollama Streaming

Ollama uses the OpenAI-compatible format with additional adaptations:

- `apply_ollama_options` converts `max_completion_tokens`/`max_tokens` to Ollama's `options.num_predict`.
- `resolve_ollama_num_ctx` applies context limits from `GOOSE_INPUT_LIMIT` or the model config.
- `stream_options` for usage tracking is gated behind `OLLAMA_STREAM_USAGE` (default: true).
- A per-chunk timeout (`with_line_timeout`) detects dead connections, with priority: `OLLAMA_STREAM_TIMEOUT` > `GOOSE_STREAM_TIMEOUT` > `OLLAMA_TIMEOUT` > default (120s).
- The Ollama format module (`formats/ollama.rs`) includes buffering for XML tool call detection, preventing duplicate content in the UI.

## 8. Individual Provider Implementations

### AnthropicProvider

File: `crates/goose/src/providers/anthropic.rs`

- Default model: `claude-sonnet-4-5`, fast model: `claude-haiku-4-5`.
- Authentication: API key via `x-api-key` header, with `anthropic-version: 2023-06-01`.
- Supports Claude 4.6, 4.5, and 4.0 model families with context limits of 200,000 tokens.
- Conditional headers for Claude 3.7 Sonnet: `anthropic-beta: token-efficient-tools-2025-02-19` and optionally `output-128k-2025-02-19` for thinking.
- `fetch_supported_models` calls `v1/models` endpoint, falling back to predefined models on 404.
- Supports `from_custom_config` for declarative providers with custom base URLs, headers, and model lists.

### OpenAiProvider

File: `crates/goose/src/providers/openai.rs`

- Default model: `gpt-4o`, fast model: `gpt-4o-mini`.
- Authentication: Bearer token via `Authorization` header, or `NoAuth` for local servers.
- Supports both Chat Completions API and Responses API. `should_use_responses_api` selects based on model name (gpt-5.x codex, gpt-5.2-pro, gpt-5.4) and base path.
- Supports OpenAI organization and project headers.
- Custom headers via `OPENAI_CUSTOM_HEADERS` env var (comma-separated `key=value` pairs).
- `sanitize_request_for_compat` remaps `max_completion_tokens` to `max_tokens` for providers that require the legacy field (cerebras, groq, mistral, deepseek, etc.).
- Supports embeddings via `EmbeddingCapable` trait.
- `from_custom_config` handles declarative provider construction with URL parsing to separate host from base path.

### GoogleProvider

File: `crates/goose/src/providers/google.rs`

- Default model: `gemini-2.5-pro`, fast model: `gemini-2.5-flash`.
- Authentication: API key via `x-goog-api-key` header.
- Endpoint: `v1beta/models/{model}:streamGenerateContent?alt=sse`.
- Supports Gemini 3.0, 2.5, 2.0, and Flash-Lite model families.
- `fetch_supported_models` calls `v1beta/models` and strips the `models/` prefix from names.

### OllamaProvider

File: `crates/goose/src/providers/ollama.rs`

- Default model: `qwen3`, host: `localhost:11434`.
- Authentication: `NoAuth` (local inference).
- Custom retry config: 10 retries, 2s initial interval, 1.5x backoff, 15s max interval, transient-only mode. This accommodates the model loading delay when Ollama pulls large models into memory.
- `fetch_supported_models` calls `api/tags`.
- Context limit handling: `resolve_ollama_num_ctx` prefers `GOOSE_INPUT_LIMIT` over model config.
- Stream usage tracking configurable via `OLLAMA_STREAM_USAGE` env var.

### OpenRouterProvider

File: `crates/goose/src/providers/openrouter.rs`

- Default model: `anthropic/claude-sonnet-4`, fast model: `google/gemini-2.5-flash`.
- Authentication: Bearer token.
- Adds `HTTP-Referer: https://goose-docs.ai` and `X-Title: goose` headers for attribution.
- For Anthropic models, adds `cache_control` markers to the last two user messages, system message, and last tool spec for prompt caching.
- For Gemini models, adds reasoning details via the OpenRouter format module.
- Applies `transforms: ["middle-out"]` to all requests for context compression.
- Model listing: `api/v1/models` returns all available models.

### Other Providers

The `providers/mod.rs` module declares over 30 additional providers:

- **Azure** (`azure.rs`) -- Azure OpenAI Service with Entra ID authentication.
- **Bedrock** (`bedrock.rs`, feature-gated) -- AWS Bedrock with SigV4 signing.
- **Databricks** (`databricks.rs`) -- Databricks Model Serving with OAuth.
- **GCP Vertex AI** (`gcpvertexai.rs`) -- Google Cloud Vertex AI with service account auth.
- **GitHub Copilot** (`githubcopilot.rs`) -- GitHub Copilot API with device code flow.
- **Snowflake** (`snowflake.rs`) -- Snowflake Cortex.
- **xAI** (`xai.rs`) -- xAI Grok models.
- **LiteLLM** (`litellm.rs`) -- LiteLLM proxy.
- **Venice** (`venice.rs`) -- Venice.ai.
- **Tetrate** (`tetrate.rs`) -- Tetrate provider.
- **NanoGPT** (`nanogpt.rs`) -- NanoGPT.
- **KimiCode** (`kimicode.rs`) -- Moonshot's Kimi Code.
- **Local Inference** (`local_inference.rs`, feature-gated) -- Local model inference.
- **ACP Providers** (`amp_acp`, `claude_acp`, `codex_acp`, `copilot_acp`, `pi_acp`) -- Agent Communication Protocol providers for CLI tool integration.
- **Claude Code** (`claude_code.rs`), **Gemini CLI** (`gemini_cli.rs`), **Cursor Agent** (`cursor_agent.rs`) -- CLI tool wrappers.

## 9. ToolShim

File: `crates/goose/src/providers/toolshim.rs`

ToolShim adds tool calling capability to models that lack native tool/function calling support.

### How It Works

1. The model generates a text response containing tool call intent (e.g., JSON-formatted tool calls embedded in prose).
2. `augment_message_with_tool_calls` extracts the text content and sends it to an interpreter model.
3. The interpreter model (default: `mistral-nemo` via Ollama's structured output API) parses the text and returns structured `tool_calls` JSON.
4. The original message is augmented with proper `CallToolRequestParams` tool requests.

### ToolInterpreter Trait

```rust
pub trait ToolInterpreter {
    async fn interpret_to_tool_calls(
        &self,
        content: &str,
        tools: &[Tool],
    ) -> Result<Vec<CallToolRequestParams>, ProviderError>;
}
```

### OllamaInterpreter

The concrete implementation uses Ollama's structured output API with a JSON schema that expects a `{ "tool_calls": [{ "name": "...", "arguments": {...} }] }` structure. A special "noop" tool call is used to signal "no tool call detected."

### System Prompt Modification

`modify_system_prompt_for_tool_json` appends tool information and JSON formatting instructions to the system prompt, directing the model to output tool calls in a specific JSON format.

### Message Conversion

`convert_tool_messages_to_text` converts `ToolRequest`/`ToolResponse` content into plain text. This is needed for providers like Bedrock that validate tool_use/tool_result blocks can only exist when tools are defined -- in toolshim mode, tools are passed as empty.

## 10. Token Counting and Usage Tracking

### Usage Struct

```rust
pub struct Usage {
    pub input_tokens: Option<i32>,
    pub output_tokens: Option<i32>,
    pub total_tokens: Option<i32>,
    pub cache_read_input_tokens: Option<i32>,
    pub cache_write_input_tokens: Option<i32>,
}
```

`Usage` implements `Add` and `AddAssign` for accumulation across multiple requests in a session. `sum_optionals` handles the combinatorics of adding optional values.

`ProviderUsage` pairs a model name with `Usage`:

```rust
pub struct ProviderUsage {
    pub model: String,
    pub usage: Usage,
}
```

`ProviderUsage::combine_with` merges two usage records (e.g., from main model and fast model calls).

### Provider-Specific Usage Extraction

Each format module has a `get_usage` function:

- **Anthropic** -- extracts `input_tokens`, `output_tokens`, `cache_creation_input_tokens`, `cache_read_input_tokens`. Total input includes cache creation and cache read tokens.
- **OpenAI** -- extracts `prompt_tokens`, `completion_tokens`, `total_tokens`. Falls back to Ollama-native fields (`prompt_eval_count`, `eval_count`). Also extracts `cache_read_input_tokens` and `cache_creation_input_tokens`.
- **Google** -- extracts `usageMetadata.promptTokenCount`, `candidatesTokenCount`, `totalTokenCount`.

### Current Model Tracking

A global `CURRENT_MODEL` mutex stores the actual model name reported by the provider (resolving aliases):

```rust
pub static CURRENT_MODEL: Lazy<Mutex<Option<String>>> = Lazy::new(|| Mutex::new(None));
```

## 11. Usage Estimation

File: `crates/goose/src/providers/usage_estimator.rs`

Some providers do not return token counts in their responses. `ensure_usage_tokens` fills in missing values using a local token counter:

```rust
pub async fn ensure_usage_tokens(
    provider_usage: &mut ProviderUsage,
    system_prompt: &str,
    request_messages: &[Message],
    response: &Message,
    tools: &[Tool],
) -> Result<()> {
    if all tokens present: return early
    create token counter
    estimate input tokens from system prompt + messages + tools
    estimate output tokens from response text
    compute total
}
```

This is called via `ProviderUsage::ensure_tokens`, which wraps the estimator with a `ProviderError` conversion.

## 12. Error Classification and Retry Logic

### ProviderError

File: `crates/goose/src/providers/errors.rs`

```rust
pub enum ProviderError {
    Authentication(String),
    ContextLengthExceeded(String),
    RateLimitExceeded { details: String, retry_delay: Option<Duration> },
    ServerError(String),
    NetworkError(String),
    RequestFailed(String),
    ExecutionError(String),
    UsageError(String),
    NotImplemented(String),
    EndpointNotFound(String),
    CreditsExhausted { details: String, top_up_url: Option<String> },
}
```

Each variant has a `telemetry_type` for observability. Error classification determines retry behavior.

### RetryConfig

```rust
pub struct RetryConfig {
    max_retries: usize,                // default: 3
    initial_interval_ms: u64,          // default: 1000
    backoff_multiplier: f64,           // default: 2.0
    max_interval_ms: u64,              // default: 30000
    transient_only: bool,              // default: false
}
```

`delay_for_attempt` computes exponential backoff with jitter (0.8x to 1.2x) to avoid thundering herd.

### Retry Logic

`should_retry` determines which errors are retryable:

- Always retryable: `RateLimitExceeded`, `ServerError`, `NetworkError`.
- `RequestFailed` (4xx): retryable in default mode, skipped in `transient_only` mode.
- Never retried: `Authentication`, `ContextLengthExceeded`, `ExecutionError`, `UsageError`, `NotImplemented`, `EndpointNotFound`, `CreditsExhausted`.

The `ProviderRetry` trait provides `with_retry` and `with_retry_config` methods. The blanket implementation for all `Provider` types includes:

1. Auth retry: on `Authentication` error, calls `refresh_credentials` once (separate from retry count).
2. Standard retry: up to `max_retries` attempts with exponential backoff.
3. Rate limit respect: uses the provider's `retry_delay` if specified in `RateLimitExceeded`.
4. Backoff skip: `GOOSE_PROVIDER_SKIP_BACKOFF=true` disables sleep between retries.

### Ollama Retry Customization

Ollama overrides `retry_config` with transient-only mode (10 retries, 2s initial, 1.5x multiplier). This handles the common case where Ollama returns 500 errors while loading models into memory.

## 13. Provider Initialization Flow

File: `crates/goose/src/providers/init.rs`

### Global Registry

The provider registry is initialized once via `OnceCell`:

```rust
static REGISTRY: OnceCell<RwLock<ProviderRegistry>> = OnceCell::const_new();
```

### Initialization Sequence

`init_registry` builds the registry in a builder pattern:

1. Create a new `ProviderRegistry`.
2. Call `with_providers` to register all built-in providers with their preferred/builtin classification.
3. Register cleanup functions for providers with cached state.
4. Load declarative and custom providers via `register_declarative_providers`.
5. Wrap in `RwLock` for concurrent read access.

### Public API

- `providers()` -- returns all `(ProviderMetadata, ProviderType)` pairs for UI display.
- `get_from_registry(name)` -- looks up a single entry by name.
- `create(name, model, extensions)` -- looks up and instantiates a provider.
- `create_with_default_model(name, extensions)` -- creates using the provider's default model.
- `create_with_named_model(provider_name, model_name, extensions)` -- creates with a specific model name.
- `cleanup_provider(name)` -- invokes the provider's cleanup function.
- `refresh_custom_providers()` -- reloads custom provider JSON files.

## 14. OAuth and Authentication Patterns

### OAuth Module

File: `crates/goose/src/providers/oauth.rs`

The OAuth module implements a full OAuth 2.0 Authorization Code flow with PKCE (Proof Key for Code Exchange) and automatic token refresh.

**Key components:**

- `TokenCache` -- persists tokens to disk keyed by SHA-256 hash of (host + client_id + scopes). Supports refresh tokens and expiration checking.
- `OAuthFlow` -- manages the full PKCE flow: generates state and verifier, opens browser for authorization, runs a localhost redirect server via Axum, exchanges the code for tokens.
- `get_oauth_token_async` -- the main entry point that checks cache, attempts refresh, and falls back to new flow.

**Token lifecycle:**

1. Check `TokenCache` for existing token.
2. If token is expired but has refresh token, attempt refresh via `OAuthFlow::refresh_token`.
3. If refresh fails or no cached token, execute new OAuth flow.
4. Cache the resulting token.

**Security features:**

- PKCE with S256 challenge method.
- State parameter validation.
- Global mutex ensures only one OAuth flow runs at a time.
- Tokens cached with SHA-256 keyed paths.

### Provider-Specific Authentication

Each provider uses `AuthMethod` from the `api_client` module:

- `ApiKey { header_name, key }` -- sends API key in a custom header.
- `BearerToken(key)` -- sends token in `Authorization: Bearer` header.
- `NoAuth` -- for local providers like Ollama.

### ConfigKey OAuth Support

`ConfigKey` supports three authentication modes:

- Standard env var / config key (`oauth_flow: false`).
- OAuth browser flow (`oauth_flow: true, device_code_flow: false`).
- OAuth device code flow (`oauth_flow: true, device_code_flow: true`).

When `oauth_flow` is true, the configuration system calls `Provider::configure_oauth` instead of prompting for manual input.

### Credential Refresh

The retry system integrates with `Provider::refresh_credentials`. On `Authentication` errors, the retry logic calls `refresh_credentials` once before attempting standard retries. This allows providers with expiring tokens (Databricks, GitHub Copilot) to transparently refresh during a session.

## 15. Permission Routing Per Provider

The `PermissionRouting` enum controls how tool call permissions are handled:

```rust
pub enum PermissionRouting {
    ActionRequired,
    Noop,
}
```

Most providers return `Noop`, meaning permissions are handled by Goose's standard permission system. Providers that have their own permission or confirmation mechanisms return `ActionRequired`.

`handle_permission_confirmation` allows providers to process user confirmations for tool calls. The default implementation returns `false`, indicating the provider does not handle permissions.

This design enables provider-specific permission flows while maintaining the default Goose permission system for standard providers.

## 16. Request/Response Format Modules

The `formats/` directory isolates the wire-protocol details from the provider logic. Each format module provides three core functions:

1. `create_request(model_config, system, messages, tools) -> Value` -- builds the provider-specific JSON payload.
2. `response_to_message(response) -> Message` -- parses a complete response into the internal `Message` format.
3. `response_to_streaming_message(stream) -> impl Stream<...>` -- parses SSE events into incremental `Message` updates.

### Anthropic Format

Messages are arrays of content blocks with `role` and `content`. System prompts use a special `system` field. Tools use `input_schema` instead of `parameters`. Cache control markers (`cache_control: { type: "ephemeral" }`) are added to the last two user messages, the system prompt, and the last tool definition.

Thinking support includes three modes:
- `Adaptive` -- for Claude 4.6 models, uses `thinking: { type: "adaptive" }` with `output_config: { effort }`.
- `Enabled` -- for older Claude models, uses `thinking: { type: "enabled", budget_tokens }` and increases `max_tokens` by the budget.
- `Disabled` -- default for all non-Claude models.

### OpenAI Format

Messages use the standard `{ role, content }` format. Tool calls use `{ tool_calls: [{ id, function: { name, arguments } }] }`. System messages for reasoning models (o1, o3, o4) use `"role": "developer"` instead of `"role": "system"`. Reasoning effort is extracted from model names (e.g., `o3-mini-high`).

The `validate_tool_schemas` function ensures all tool schemas have `properties` and `required` fields, filling in defaults where missing.

### Google Format

Messages use `{ role: "user"|"model", parts: [...] }`. Tool calls use `functionCall` and `functionResponse` structures. The `parametersJsonSchema` field is used instead of `parameters` to support full JSON Schema including `$ref`/`$defs`.

Thinking support for Gemini 2.5 uses `thinkingConfig: { thinkingBudget, includeThoughts: true }`. Gemini 3 uses `thinkingConfig: { thinkingLevel: "low"|"high" }`.

## 17. Design Analysis

### Separation of Concerns

The architecture cleanly separates:

- **Trait definition** (`Provider`, `ProviderDef`) from **implementation** (individual provider files).
- **Wire protocol** (`formats/`) from **provider logic** (authentication, model listing, configuration).
- **Static metadata** (`ProviderMetadata`) from **runtime state** (provider instances with API clients).
- **Registration** (compile-time and declarative) from **instantiation** (runtime with model config).

### Extensibility

Adding a new provider requires:

1. Creating a struct that implements `Provider` and `ProviderDef`.
2. Adding a `formats/` module if the wire protocol differs from existing formats.
3. Registering in `init.rs`.
4. Optionally adding a declarative JSON file for simpler providers.

Adding a new declarative provider requires only a JSON file in the declarative directory.

### Canonical Model Registry Trade-offs

The bundled canonical registry trades network calls for correctness. The registry may not perfectly match what a provider API returns at any given moment -- new models may not be listed, deprecated models may still appear. The `TODO` in the code acknowledges this and suggests background reconciliation with live API calls.

### ToolShim Limitations

ToolShim introduces an additional round-trip (model -> interpreter) for every response, adding latency. It also relies on the interpreter model's ability to correctly parse tool call intent from free-form text, which is inherently less reliable than native tool calling support.

### Retry Design

The two-tier retry system (auth retry + standard retry) handles the common patterns of expiring credentials and transient failures. The `transient_only` mode for Ollama is a pragmatic choice that avoids retrying 4xx errors from a local server while still handling model-loading delays.

### Streaming Abstraction

The `MessageStream` type provides a uniform interface, but each provider's streaming protocol differs significantly. The `formats/` modules absorb this complexity. The main trade-off is that fixing a streaming bug requires understanding both the provider-specific format code and the general streaming infrastructure.

### Global State

The `CURRENT_MODEL` global mutex and the `REGISTRY` OnceCell are the primary sources of global mutable state. This is acceptable given Goose's single-session-per-process architecture but would need refactoring for multi-session support.
