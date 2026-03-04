# Caching and Token Management

Dexter uses two forms of caching to reduce costs and improve performance: **disk caching for financial API responses** (avoid making the same API call twice) and **Anthropic prompt caching** (avoid paying for the same system prompt twice per session). It also does careful **token management** to prevent hitting AI context limits.

---

## Why Caching Matters

Every time Dexter calls the Financial Datasets API, it costs money (API call cost) and takes time (network round-trip). For historical financial data — like Apple's annual income statement from 2022 — the numbers never change. Once that data has been fetched once, there's no reason to fetch it again.

Dexter aggressively caches this type of data. Over multiple sessions asking questions about the same companies, the vast majority of financial data will come from the local cache rather than the API. This makes subsequent queries faster and cheaper.

---

## Local File Cache (`src/utils/cache.ts`)

### Where Files Are Stored

```
.dexter/cache/
├── prices/
│   ├── AAPL_a1b2c3d4e5f6.json   ← Apple stock price (NOT cached — refreshed live)
│   └── MSFT_b2c3d4e5f6a1.json
├── financials_income_statements/
│   ├── AAPL_c3d4e5f6a1b2.json   ← Apple annual income statements (cached forever)
│   └── NVDA_d4e5f6a1b2c3.json
├── financials_balance_sheets/
│   └── AAPL_d4e5f6a1b2c3.json
└── financials_cash_flow_statements/
    └── AAPL_e5f6a1b2c3d4.json
```

Each file corresponds to one unique API call. The filename is `{ticker}_{hash}.json` where the hash is derived from the exact endpoint and parameters used.

### Cache Entry Format

Each cache file is a single JSON object:

```typescript
interface CacheEntry {
  endpoint: string;                  // e.g., '/financials/income-statements/'
  params:   Record<string, unknown>; // e.g., { ticker: 'AAPL', period: 'annual', limit: 5 }
  data:     Record<string, unknown>; // The full API response payload
  url:      string;                  // The full URL that was fetched
  cachedAt: string;                  // ISO 8601 timestamp of when this was cached
}
```

### Cache Key Generation

The cache key — which determines the filename — is built from the endpoint and parameters:

```typescript
buildCacheKey(endpoint, params): string
```

**Step-by-step example:**
```
Input:  endpoint = '/financials/income-statements/'
        params   = { ticker: 'AAPL', period: 'annual', limit: 5 }

Step 1: Remove undefined/null params
        → { ticker: 'AAPL', period: 'annual', limit: 5 }

Step 2: Sort params alphabetically
        → { limit: 5, period: 'annual', ticker: 'AAPL' }
        (Sorting ensures the same query always produces the same key,
         regardless of what order the code passes the parameters)

Step 3: Build canonical string
        → '/financials/income-statements/?limit=5&period=annual&ticker=AAPL'

Step 4: MD5 hash the string, take first 12 hex characters
        → 'c3d4e5f6a1b2'

Step 5: Clean the endpoint (strip slashes, replace special chars)
        → 'financials_income_statements'

Step 6: Prefix with ticker for human readability
        → 'AAPL_c3d4e5f6a1b2'

Final file: .dexter/cache/financials_income_statements/AAPL_c3d4e5f6a1b2.json
```

**Why MD5?** Not for security — MD5 was chosen for its determinism (same input always produces same output), its short output (12 chars is plenty for uniqueness), and because it's fast. The hash is purely a filename-shortening mechanism.

### Cache API

```typescript
readCache(endpoint, params): { data, url } | null
```

What `readCache` does:
1. Builds the cache key (see above)
2. Checks if the file exists
3. If yes, reads and parses the JSON
4. Validates the entry structure (`isValidCacheEntry`) — corrupted files return null
5. If valid, returns `{ data, url }`
6. If invalid, **deletes the corrupt file** and returns null
7. **Never throws** — a cache read failure is not a fatal error

```typescript
writeCache(endpoint, params, data, url): void
```

What `writeCache` does:
1. Builds the cache key
2. Creates the directory if it doesn't exist (e.g., creates `.dexter/cache/financials_income_statements/` on first use)
3. Writes the JSON file
4. Logs a warning on I/O error but **never throws** — a cache write failure must not interrupt a financial query

### How Caching Is Used in the API Client

In `src/tools/finance/api.ts`, the `callApi` function opts into caching with `{ cacheable: true }`:

```typescript
// In finance/api.ts:
async function callApi(endpoint, params, options) {
  if (options?.cacheable) {
    const cached = readCache(endpoint, params);
    if (cached) {
      return cached;  // ← Cache hit: instant return, no network call
    }
  }

  // Cache miss: make the actual HTTP request
  const response = await fetch(buildUrl(endpoint, params), {
    headers: { 'x-api-key': process.env.FINANCIAL_DATASETS_API_KEY }
  });
  const data = await response.json();

  // Store for future use
  writeCache(endpoint, params, data, url);

  return { data, url };
}
```

### What Is and Isn't Cached

| Data Type | Cached? | Reason |
|---|---|---|
| Annual income statements | ✓ Yes, forever | Historical — numbers never change after publication |
| Quarterly balance sheets | ✓ Yes, forever | Historical data |
| Annual cash flow statements | ✓ Yes, forever | Historical data |
| Key financial ratios | ✓ Yes | Derived from historical data |
| Analyst estimates | ✓ Yes | Change slowly (quarterly revisions) |
| Stock prices | ✗ Never | Change every second during market hours |
| Company news | ✗ Never | New articles published constantly |

### Cache Lifetime

Cache entries have **no expiry**. They persist indefinitely. This is intentional — historical financial data is immutable. Apple's revenue in FY2024 will never change.

To force a fresh fetch (e.g., if the API has updated its historical data), delete the relevant files:
```bash
# Delete all cached data (nuclear option)
rm -rf .dexter/cache/

# Delete just Apple's income statement cache
rm .dexter/cache/financials_income_statements/AAPL_*.json
```

---

## Token Estimation (`src/utils/tokens.ts`)

### What Are Tokens?

AI models don't process text character by character — they use **tokens**, which are roughly the size of a word or subword. "Apple" is 1 token. "antiestablishmentarianism" might be 4 tokens. Numbers are often multiple tokens.

**Why it matters**: Every AI provider charges per token. And every model has a maximum context window (the total number of tokens it can see at once). If you exceed the context window, the API call fails.

Dexter needs to estimate context size before making each LLM call to decide whether to clear old tool results.

### Dexter's Estimation Approach

Rather than using a proper tokenizer (which requires loading a model-specific vocabulary file at startup), Dexter uses a simple heuristic:

```typescript
export function estimateTokens(text: string): number {
  return Math.ceil(text.length / 3.5);
}
```

**Why 3.5 characters per token?**

The typical ratio for English prose is about 4 characters per token. But financial data (JSON) is denser — lots of numbers, colons, and curly braces — which tend to be multiple characters per token. The 3.5 ratio is a slightly conservative (low) estimate: it gives a token count that's slightly higher than reality.

**Why is conservative (high) the right direction?** If we undercount tokens:
- We might think we have 90,000 tokens when we actually have 110,000
- We don't clear old results when we should
- The next API call fails with a context overflow error

If we overcount (which 3.5 might do slightly):
- We clear old results a bit earlier than strictly necessary
- The LLM has slightly less context to work with
- But everything still works fine

Being slightly too aggressive with context management is much better than hitting hard API limits.

### Context Threshold Constants

```typescript
// Threshold at which proactive context clearing is triggered
export const CONTEXT_THRESHOLD = 100_000;  // 100,000 estimated tokens

// Maximum budget for the final answer generation prompt
export const TOKEN_BUDGET = 150_000;       // 150,000 estimated tokens

// Number of most recent tool results to keep after clearing
export const KEEP_TOOL_USES = 5;           // Keep 5 most recent
```

`CONTEXT_THRESHOLD` (100,000) matches Anthropic's recommendation for when to start managing context. Most modern models support 128k–200k tokens, so 100k gives comfortable headroom.

---

## Token Counting (`src/agent/token-counter.ts`)

While token *estimation* is used for context management decisions (see above), Dexter also collects *actual* token counts from each LLM response. These come from the provider's reported usage, not our heuristic.

```typescript
class TokenCounter {
  // Add usage from one LLM call — accumulates across the whole run
  add(usage?: TokenUsage): void

  // Get the total accumulated usage for the current run
  getUsage(): TokenUsage | undefined

  // Calculate tokens per second (for performance monitoring)
  getTokensPerSecond(elapsedMs: number): number | undefined
}

interface TokenUsage {
  inputTokens: number;    // Tokens you sent to the model (system prompt + user messages + tool results)
  outputTokens: number;   // Tokens the model generated (tool calls + final answer)
  totalTokens: number;    // Sum of both
}
```

The accumulated total is included in `DoneEvent.tokenUsage` and displayed in the debug panel. This is useful for:
- **Cost estimation**: Calculate dollars spent (price per token × tokens used)
- **Performance tuning**: Identify which queries use the most tokens
- **Model comparison**: Compare token efficiency across providers

### How Token Usage Is Extracted

Different providers report tokens in different response fields. `extractUsage()` in `src/model/llm.ts` normalises these:

```typescript
// LangChain standard format (most modern providers):
result.usage_metadata.input_tokens     → inputTokens
result.usage_metadata.output_tokens    → outputTokens
result.usage_metadata.total_tokens     → totalTokens

// OpenAI legacy format (older integrations):
result.response_metadata.usage.prompt_tokens     → inputTokens
result.response_metadata.usage.completion_tokens → outputTokens
result.response_metadata.usage.total_tokens      → totalTokens
```

If neither field exists, `extractUsage` returns `undefined` and the token counter simply doesn't accumulate for that call.

---

## Anthropic Prompt Caching

This is a special cost optimisation specific to Anthropic (Claude) models — not the local disk cache, but caching done on Anthropic's servers.

### The Problem It Solves

Dexter's system prompt is 5–10k tokens long (it includes tool descriptions, skill metadata, SOUL.md, and usage policies). This prompt is sent on **every iteration** of the agent loop — even if only the user message is changing.

For a query with 5 tool calls:
- System prompt sent 5 times × 7,500 tokens = 37,500 input tokens just for the system prompt
- At OpenAI rates (~$0.015/1k tokens), that's ~$0.56 just for the static system prompt

### The Solution

For Anthropic models, the entire system prompt is marked with a special flag:

```typescript
new SystemMessage({
  content: [{
    type: 'text',
    text: systemPrompt,
    cache_control: { type: 'ephemeral' }   // ← This flag tells Anthropic to cache it
  }]
})
```

**How it works:**
1. First call: Anthropic processes the full system prompt (charged at normal rate)
2. Subsequent calls in the same session (with the same system prompt): Anthropic detects the cache and charges only **10% of the normal rate** for the cached portion
3. The cache is "ephemeral" — it lasts for a few minutes (enough for an entire agent run)

**Why only Anthropic?**
- OpenAI has automatic prompt caching that activates when you send identical prompt prefixes (no explicit flags needed — it just works)
- Google's Gemini has explicit caching via "context caching" but requires a different API approach
- Anthropic requires explicit opt-in via `cache_control`, which is what Dexter does

**Cost impact**: On a 5-iteration run with a 7,500-token system prompt, Anthropic prompt caching saves roughly **$0.50–$0.60 per query** depending on model pricing. For heavy users, this compounds significantly over many queries.
