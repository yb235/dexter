# LLM Providers

Dexter supports eight LLM providers through a unified abstraction. The correct provider is inferred from the model name — no separate provider parameter is required.

---

## Provider Registry (`src/providers.ts`)

The canonical list of all providers lives in a single array `PROVIDERS`:

```typescript
interface ProviderDef {
  id: string;           // slug: 'openai', 'anthropic', 'google', …
  displayName: string;  // human name for logs/UI
  modelPrefix: string;  // prefix used for routing; '' means default (OpenAI)
  apiKeyEnvVar?: string;// env var name; omitted for local providers (Ollama)
  fastModel?: string;   // lightweight variant for routing/summarisation tasks
}
```

| id | displayName | modelPrefix | apiKeyEnvVar | fastModel |
|---|---|---|---|---|
| `openai` | OpenAI | `` (default) | `OPENAI_API_KEY` | `gpt-4.1` |
| `anthropic` | Anthropic | `claude-` | `ANTHROPIC_API_KEY` | `claude-haiku-4-5` |
| `google` | Google | `gemini-` | `GOOGLE_API_KEY` | `gemini-3-flash-preview` |
| `xai` | xAI | `grok-` | `XAI_API_KEY` | `grok-4-1-fast-reasoning` |
| `moonshot` | Moonshot | `kimi-` | `MOONSHOT_API_KEY` | `kimi-k2-5` |
| `deepseek` | DeepSeek | `deepseek-` | `DEEPSEEK_API_KEY` | `deepseek-chat` |
| `openrouter` | OpenRouter | `openrouter:` | `OPENROUTER_API_KEY` | `openrouter:openai/gpt-4o-mini` |
| `ollama` | Ollama | `ollama:` | *(none — local)* | *(none)* |

### Routing logic

```typescript
// resolveProvider('claude-sonnet-4-20250514') → Anthropic
// resolveProvider('gpt-5.2')                 → OpenAI (no prefix → default)
// resolveProvider('gemini-3-flash')          → Google
// resolveProvider('openrouter:openai/gpt-4o')→ OpenRouter
export function resolveProvider(modelName: string): ProviderDef {
  return PROVIDERS.find(p => p.modelPrefix && modelName.startsWith(p.modelPrefix))
    ?? defaultProvider; // OpenAI is the default
}
```

The **empty prefix** for OpenAI means it catches anything that doesn't match a more specific prefix, including the default model `gpt-5.2`.

---

## Chat Model Factory (`src/model/llm.ts`)

`getChatModel(modelName, streaming)` instantiates the correct LangChain chat model:

```typescript
const MODEL_FACTORIES: Record<string, ModelFactory> = {
  anthropic: (name, opts) => new ChatAnthropic({ model: name, ...opts }),
  google:    (name, opts) => new ChatGoogleGenerativeAI({ model: name, ...opts }),
  xai:       (name, opts) => new ChatOpenAI({ model: name, baseURL: 'https://api.x.ai/v1', ...opts }),
  openrouter:(name, opts) => new ChatOpenAI({ model: name.replace(/^openrouter:/, ''), baseURL: 'https://openrouter.ai/api/v1', ...opts }),
  moonshot:  (name, opts) => new ChatOpenAI({ model: name, baseURL: 'https://api.moonshot.cn/v1', ...opts }),
  deepseek:  (name, opts) => new ChatOpenAI({ model: name, baseURL: 'https://api.deepseek.com', ...opts }),
  ollama:    (name, opts) => new ChatOllama({ model: name.replace(/^ollama:/, ''), baseUrl: process.env.OLLAMA_BASE_URL }),
};

// Default: OpenAI (gpt-* models)
const DEFAULT_FACTORY: ModelFactory = (name, opts) => new ChatOpenAI({ model: name, ...opts });
```

Note that xAI, OpenRouter, Moonshot, and DeepSeek all use `ChatOpenAI` pointed at their respective base URLs — these providers expose OpenAI-compatible APIs.

---

## `callLlm` (`src/model/llm.ts`)

The single function all LLM calls flow through:

```typescript
export async function callLlm(
  prompt: string,
  options: {
    model?: string;
    systemPrompt?: string;
    outputSchema?: z.ZodType<unknown>;  // structured output
    tools?: StructuredToolInterface[];  // tool binding
    signal?: AbortSignal;
  }
): Promise<LlmResult>
```

**Step 1 — Build runnable**

```
getChatModel(model, false)
  ├─ if outputSchema → llm.withStructuredOutput(schema)
  ├─ if tools        → llm.bindTools(tools)
  └─ else            → raw llm
```

**Step 2 — Build messages (provider-specific)**

For **Anthropic**, explicit messages with `cache_control`:
```typescript
[
  new SystemMessage({
    content: [{ type: 'text', text: systemPrompt, cache_control: { type: 'ephemeral' } }]
  }),
  new HumanMessage(userPrompt)
]
```
The `ephemeral` cache control tells Anthropic's API to cache this prompt prefix, saving ~90% of input token costs on subsequent calls in the same session (Anthropic charges only for the first occurrence).

For **all other providers**, a `ChatPromptTemplate`:
```typescript
ChatPromptTemplate.fromMessages([
  ['system', systemPrompt],
  ['user', '{prompt}']
]).pipe(runnable)
```
OpenAI and Google have their own automatic prompt caching mechanisms that work transparently.

**Step 3 — Invoke with retry**

```typescript
await withRetry(() => runnable.invoke(messages, { signal }), provider.displayName)
```

Retry policy (`withRetry`):
- Maximum 3 attempts
- Exponential backoff: 500 ms → 1 s → 2 s
- **Non-retryable errors** (auth failures, invalid model names) throw immediately
- `classifyError(message)` categorises errors for logging

**Step 4 — Extract token usage**

```typescript
function extractUsage(result): TokenUsage | undefined
```

Normalises across providers:
- `result.usage_metadata.{input_tokens, output_tokens, total_tokens}` — LangChain standard
- `result.response_metadata.usage.{prompt_tokens, completion_tokens, total_tokens}` — OpenAI legacy

---

## Fast Models

Many internal operations (e.g., the `financial_search` router) use a lightweight "fast" model rather than the user's primary model. `getFastModel(providerSlug, fallbackModel)` looks up the `fastModel` from the provider's `ProviderDef`.

```typescript
getFastModel('anthropic', 'claude-sonnet-4') → 'claude-haiku-4-5'
getFastModel('openai',    'gpt-5.2')         → 'gpt-4.1'
getFastModel('ollama',    'ollama:llama3')   → 'ollama:llama3'  // no fast model → fallback
```

This allows complex tools to route sub-calls through cheaper models without touching user settings.

---

## Default Model

```typescript
export const DEFAULT_MODEL = 'gpt-5.2';
export const DEFAULT_PROVIDER = 'openai';
```

Users can change the model interactively with the `/model` command. The selection is persisted to `.dexter/settings.json`.

---

## Adding a New Provider

1. Add a single entry to the `PROVIDERS` array in `src/providers.ts`.
2. Add a factory function to `MODEL_FACTORIES` in `src/model/llm.ts` (or re-use `ChatOpenAI` if the provider has an OpenAI-compatible API).
3. Add the `apiKeyEnvVar` to `src/utils/env.ts` if it needs interactive setup support.

No other files need to change.
