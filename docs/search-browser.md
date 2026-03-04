# Search and Browser Tools

This document explains how Dexter searches the web and reads web pages, including why there are multiple search providers, when to use the browser versus a simple fetch, and how the browser automation works in detail.

---

## Why Web Search and Browsing?

Financial data APIs are excellent for structured numerical data (revenue, EPS, stock prices) but they don't cover everything:
- **News and recent events** — a company announcing a new product, executive resignation, or regulatory issue
- **Qualitative context** — industry trends, competitive analysis, news coverage
- **Data not in financial APIs** — niche companies, international stocks, private company data
- **Current web pages** — investor relations pages, press releases, blog posts

For these needs, Dexter uses web search and browser tools.

---

## Web Search (`src/tools/search/`)

Dexter supports three web search providers under a single tool name `web_search`. Only one provider is active at a time, determined by which API keys are present at startup.

### Provider Precedence

```
Does EXASEARCH_API_KEY exist?
  YES → Use Exa (neural search — best quality)

  NO → Does PERPLEXITY_API_KEY exist?
         YES → Use Perplexity (good for current events and news)

         NO → Does TAVILY_API_KEY exist?
                YES → Use Tavily (free tier available — good for general search)

                NO → web_search tool is NOT registered
                     (The LLM won't see it in its tool list at all)
```

This design means:
- **Start for free** with Tavily's free tier for development and testing
- **Upgrade seamlessly** — just add a new API key, no code changes needed
- **The LLM never knows which provider is being used** — the tool name and schema are identical regardless

### Schema (The Same for All Providers)

```typescript
schema: z.object({
  query: z.string()  // Natural language search query
})
// Returns: formatted list of search results with titles, URLs, and excerpts
```

---

## Exa (`src/tools/search/exa.ts`)

**What makes Exa different from Google?**

Traditional search engines (Google, Bing) are keyword-based — they match words in your query to words on web pages. Exa is a **neural search engine** — it understands the *meaning* of your query and finds semantically relevant results even if they don't use the exact words.

For financial research, this matters because:
- Searching "AAPL competitive moat" might return "Apple's durable competitive advantages" — not a keyword match, but semantically identical
- Complex multi-part questions are understood holistically rather than as a bag of words

**Implementation**:
```typescript
// Lazy initialisation — deferred until first call to avoid startup failure
// (Exa client creation fails if the API key is missing; lazy init prevents
//  a missing key from crashing the entire application at startup)
let exaTool: ExaSearchResults | null = null;
function getExaTool(): ExaSearchResults {
  if (!exaTool) exaTool = new ExaSearchResults({ ...options });
  return exaTool;
}
```

Uses the official `langchain-exa` integration (`ExaSearchResults`).

**Returns**: List of results with title, URL, published date, highlights (relevant excerpts), and full content excerpts.

**Getting an API key**: [https://exa.ai](https://exa.ai) — paid service with a free trial tier.

---

## Perplexity (`src/tools/search/perplexity.ts`)

Perplexity is an AI-powered search engine that is particularly strong for:
- **Current events** — Perplexity's models are frequently updated with recent data
- **News and recent financial developments** — earnings announcements, analyst upgrades, M&A rumors
- **Questions that benefit from AI synthesis** — "What is the current market consensus on NVDA?"

**Implementation**: Uses Perplexity's OpenAI-compatible API endpoint (`https://api.perplexity.ai`) via LangChain's `ChatOpenAI` class.

**Getting an API key**: [https://www.perplexity.ai/settings/api](https://www.perplexity.ai/settings/api) — paid service.

---

## Tavily (`src/tools/search/tavily.ts`)

Tavily is a search API specifically designed for AI agents. It's not as semantically sophisticated as Exa, but it offers a **free tier** that's perfect for getting started.

**Implementation**: Uses the official `@langchain/community` Tavily integration.

**Getting an API key**: [https://tavily.com](https://tavily.com) — free tier available with limited monthly searches.

---

## Search Result Format

All three providers return results in the same `ToolResult` interface:

```typescript
interface ToolResult {
  data: unknown;            // Provider-specific payload (list of results)
  sourceUrls?: string[];    // For citation — links shown in the final answer
}
```

The `sourceUrls` field is used by the CLI to display source citations alongside the answer.

---

## Browser Tool (`src/tools/browser/browser.ts`)

The browser tool gives Dexter a full, real web browser (Chromium, run headlessly — no visible window). This is necessary for:
- **JavaScript-rendered pages** — most modern websites (SPAs) build their content dynamically using JavaScript; a simple HTTP request returns an empty skeleton without the actual content
- **Interactive navigation** — clicking "Load more", following redirects, navigating through pagination
- **Content behind login** (in theory, though Dexter doesn't have credentials by default)

**Powered by**: [Playwright](https://playwright.dev/) — Microsoft's browser automation library.

### Schema

```typescript
schema: z.object({
  action: z.enum(['open', 'navigate', 'snapshot', 'act', 'read', 'close']),
  url:       z.string().optional(),          // For 'open' and 'navigate'
  kind:      z.enum(['click', 'type', 'press', 'scroll']).optional(), // For 'act'
  ref:       z.string().optional(),          // Element reference like 'e22'
  text:      z.string().optional(),          // Text to type, for 'act' with kind='type'
  key:       z.string().optional(),          // Key to press, e.g., 'Enter', 'Tab'
  direction: z.enum(['up', 'down']).optional(), // Scroll direction
})
```

### Actions Explained

| Action | What It Does | Example Arguments | Returns |
|---|---|---|---|
| `open` | Opens a URL in a new browser tab | `{ action: 'open', url: 'https://apple.com' }` | `{ url, title }` |
| `navigate` | Navigates the current tab to a new URL | `{ action: 'navigate', url: 'https://example.com' }` | `{ url, title }` |
| `snapshot` | Takes an "accessibility snapshot" of the current page — a structured tree of all interactive elements and text | `{ action: 'snapshot' }` | Structured tree with `[ref=eN]` identifiers |
| `act` | Interacts with a page element | `{ action: 'act', kind: 'click', ref: 'e22' }` | Confirmation message |
| `read` | Extracts all visible text from the page | `{ action: 'read' }` | Plain text of page content |
| `close` | Closes the browser and frees memory | `{ action: 'close' }` | Confirmation message |

### Typical Workflow

A typical Dexter browser session looks like this:

```
Step 1: Navigate to the page
  browser({ action: 'navigate', url: 'https://investor.apple.com' })
  → "Navigated to https://investor.apple.com"

Step 2: Take a snapshot to see what's on the page
  browser({ action: 'snapshot' })
  → Returns the accessibility tree:
    page: "Apple Inc. - Investor Relations" [url=...]
      heading: "Quarterly Results" [ref=e1]
      link: "Q4 FY2024 Earnings Press Release" [ref=e22, url=/newsroom/...]
      link: "Q4 FY2024 Form 10-Q" [ref=e23, url=/sec-filings/...]
      button: "Download PDF" [ref=e45]

Step 3: Click a link using its ref identifier
  browser({ action: 'act', kind: 'click', ref: 'e22' })
  → "Clicked element e22"

Step 4: Read the page content
  browser({ action: 'read' })
  → Returns the full text of the press release

Step 5: Close the browser when done
  browser({ action: 'close' })
  → "Browser closed"
```

### Understanding the Accessibility Tree (Snapshot)

The `snapshot` action returns an **accessibility tree** — a structured representation of the page that highlights interactive elements and key content. This is generated by Playwright's `_snapshotForAI()` method, purpose-built for LLM consumption.

```
page: "Apple Inc. - Investor Relations" [url=https://investor.apple.com]
  heading: "Quarterly Results" [ref=e1]
  link: "Q4 FY2024 Press Release" [ref=e22, url=/newsroom/2024/q4-results.pdf]
  link: "Q4 FY2024 10-Q" [ref=e23, url=/sec-filings/10-Q/2024-q4]
  button: "Download PDF" [ref=e45]
  text: "Apple reports fourth quarter results..."
```

Key points:
- **`[ref=eN]`** — unique element identifier used with the `act` action
- Elements are listed in document order (top to bottom)
- Only interactive elements and meaningful text are included (buttons, links, headings, form fields) — decorative elements are filtered out
- This is much more compact than raw HTML, which makes it token-efficient

**Critical rule in Dexter's system prompt**: The agent is explicitly instructed to **never guess URLs**. It must only navigate to URLs that are explicitly visible in a snapshot. This prevents hallucinated URLs that would lead to 404 errors.

### Singleton Browser Instance

The browser is a **singleton** — only one Playwright browser is running at any time. This has important implications:

| Implication | Detail |
|---|---|
| **Fast subsequent actions** | No browser restart overhead after the first `open` or `navigate` |
| **Must call `close` when done** | Otherwise the Chromium process stays running until the CLI exits |
| **No parallel browsing** | The agent can only look at one page at a time |
| **Headless mode** | No visible browser window — runs in the background |

### When to Use `browser` vs `web_fetch`

The system prompt explicitly guides the LLM on this decision:

| Scenario | Recommended Tool | Why |
|---|---|---|
| Static HTML news article | `web_fetch` | Faster, cheaper, no JavaScript needed |
| Wikipedia page | `web_fetch` | Static content, simple HTML |
| React/Angular/Vue SPA | `browser` | JavaScript must execute to render content |
| Investor relations page with dynamic content | `browser` | Usually JavaScript-rendered |
| PDF download via a redirect | `browser` | Follows JavaScript redirects |
| Simple JSON/XML API endpoint | `web_fetch` | No rendering needed |
| Page that requires clicking "Load more" | `browser` | Interaction required |

---

## Web Fetch Tool (`src/tools/fetch/web-fetch.ts`)

A fast, lightweight alternative to the browser for simple static pages.

```typescript
schema: z.object({ url: z.string() })
```

**What it does**:
1. Makes a standard HTTP GET request to the URL using the native `fetch()` function
2. Receives the HTML (or text/JSON) response
3. Strips HTML tags to extract readable text
4. Returns the cleaned text, trimmed

**What it does NOT do**:
- Execute JavaScript (so SPAs will return empty or skeleton HTML)
- Handle cookies or sessions
- Follow JavaScript redirects
- Render visual layouts

**When to use it**: Any time the page content is static HTML or plain text. Much faster (no browser startup) and much cheaper in terms of resource usage than Playwright.
