# Finance Tools

This document covers all of Dexter's financial data tools in depth. By the end of this document you'll understand what data each tool provides, how the data is fetched, and what the raw responses look like.

---

## Overview

Dexter ships with three tools that are visible to the LLM, each of which internally uses a set of specialised sub-tools. All financial data comes from the [Financial Datasets API](https://financialdatasets.ai).

| Tool Name | LLM-Visible | What It's For | When to Use It |
|---|---|---|---|
| `financial_search` | ✓ | Natural-language routing to any finance data | General financial questions |
| `financial_metrics` | ✓ | Snapshot of key metrics for one ticker | "Give me AAPL's key ratios" |
| `read_filings` | ✓ | Read specific sections of SEC filings | "Summarize the risk factors in MSFT's 10-K" |

### What Is the Financial Datasets API?

The Financial Datasets API (`https://api.financialdatasets.ai`) is a paid service that provides:
- Historical income statements, balance sheets, and cash flow statements
- Real-time stock prices (via Yahoo Finance)
- SEC filing content (10-K, 10-Q, 8-K, proxy statements)
- Insider trading data
- Analyst estimates
- Company news

**Free tickers**: AAPL, NVDA, and MSFT are available without an API key, which is great for testing. All other tickers require a paid subscription.

---

## `financial_search` — The Meta-Tool

**File**: `src/tools/finance/financial-search.ts`

### What Is a Meta-Tool?

A meta-tool is a tool that internally uses other tools. You give it a natural-language question, and it figures out which specific API call to make. This approach has several advantages:

1. **Simplicity for the LLM**: Instead of needing to know about 12 different financial sub-tools, the LLM only needs to know about `financial_search`. Less cognitive load means fewer mistakes.
2. **Flexible routing**: The routing logic can be improved independently of the LLM prompt.
3. **Parallel calls**: The router can call multiple sub-tools simultaneously when needed.

### How It Works

```
You ask: "Apple annual revenue last 3 years"
        │
        ▼
financial_search receives the query
        │
        ▼
Router LLM (fast model: e.g., gpt-4.1 or claude-haiku)
  - Reads the query
  - Decides: "I need get_income_statements(ticker='AAPL', period='annual', limit=3)"
  - Calls that sub-tool
        │
        ▼
Result comes back and is returned to the main agent
```

The router LLM is intentionally a **cheaper, faster model** than the user's primary model (e.g., GPT-4.1 or Claude Haiku instead of GPT-5 or Claude Sonnet). This keeps routing costs low while the primary model focuses on reasoning.

**Progress events**: The router sends status messages through `ProgressChannel` as it works, so you see real-time updates like "Calling income statement API…" in the terminal.

### Sub-Tools the Router Can Use

| Sub-Tool | What It Returns |
|---|---|
| `get_stock_price` | Real-time price, market cap, % change, volume |
| `get_crypto_price_snapshot` | Current cryptocurrency price |
| `get_crypto_prices` | Historical cryptocurrency prices |
| `get_income_statements` | Revenue, gross profit, net income, EPS by period |
| `get_balance_sheets` | Assets, liabilities, equity, cash, debt |
| `get_cash_flow_statements` | Operating CF, CapEx, free cash flow, dividends |
| `get_all_financial_statements` | All three statements in one call (income + balance + cash flow) |
| `get_key_ratios` | P/E, PEG, P/B, P/S, EV/EBITDA, debt/equity, ROE, dividend yield |
| `get_analyst_estimates` | Forward EPS estimates, revenue estimates, price targets |
| `get_company_news` | Recent news headlines, summaries, and URLs |
| `get_insider_trades` | Insider buy/sell transactions with dates and values |
| `get_segmented_revenues` | Revenue breakdown by product line or geography |

---

## `financial_metrics` — Direct Metric Snapshot

**File**: `src/tools/finance/financial-metrics.ts`

This tool provides a quick snapshot of key financial metrics for a ticker without the routing overhead of `financial_search`. Useful when the LLM wants specific metrics and already knows exactly what it needs.

```typescript
schema: z.object({
  ticker: z.string(),                   // e.g., 'AAPL', 'MSFT', 'NVDA'
  metrics: z.array(z.string()).optional(), // Optional filter to specific metrics
})
```

**Available metrics** (returned when `metrics` is omitted — returns all):

| Metric | Description |
|---|---|
| `market_cap` | Total market capitalisation |
| `enterprise_value` | Market cap + debt − cash |
| `price_to_earnings` | P/E ratio (current price / trailing EPS) |
| `price_to_earnings_forward` | Forward P/E (price / next-year estimated EPS) |
| `price_to_earnings_growth` | PEG ratio (P/E / growth rate) |
| `price_to_book` | Price / book value per share |
| `price_to_sales` | Price / annual revenue per share |
| `ev_to_ebitda` | Enterprise value / EBITDA |
| `gross_margin` | Gross profit / revenue |
| `operating_margin` | Operating income / revenue |
| `net_margin` | Net income / revenue |
| `return_on_equity` | Net income / shareholder equity |
| `return_on_assets` | Net income / total assets |
| `return_on_invested_capital` | ROIC — how efficiently capital is deployed |
| `current_ratio` | Current assets / current liabilities |
| `debt_to_equity` | Total debt / total equity |
| `dividend_yield` | Annual dividend / stock price |
| `free_cash_flow` | Operating cash flow − capital expenditures |
| `revenue_growth` | Year-over-year revenue growth rate |
| `earnings_per_share` | Diluted EPS |
| `beta` | Volatility relative to the market (1.0 = same as market) |

**Example**: Filtering to just what you need:
```json
{ "ticker": "AAPL", "metrics": ["price_to_earnings", "return_on_equity", "gross_margin"] }
```

---

## `read_filings` — SEC Filing Reader

**File**: `src/tools/finance/read-filings.ts`

This tool retrieves content directly from SEC (Securities and Exchange Commission) filings. SEC filings are official documents that public companies are required to submit, and they contain detailed information that isn't available through financial APIs.

```typescript
schema: z.object({
  ticker: z.string(),
  form_type: z.enum(['10-K', '10-Q', '8-K', 'DEF 14A', ...]),
  section: z.string().optional(),   // Specific section to retrieve
  limit: z.number().optional(),     // Number of filings to return
})
```

### Common Form Types

| Form | What It Is | When Filed |
|---|---|---|
| `10-K` | Annual report — comprehensive yearly financial data | Once per year, within 60-90 days of fiscal year end |
| `10-Q` | Quarterly report — financial data for one quarter | Three times per year (Q1, Q2, Q3) |
| `8-K` | Current report — significant events that shareholders need to know | Within 4 days of the event |
| `DEF 14A` | Proxy statement — executive compensation, board elections | Before the annual shareholder meeting |

### Common Sections (for 10-K and 10-Q)

| Section Key | What It Contains |
|---|---|
| `mda` | Management's Discussion & Analysis — the CEO/CFO's narrative explanation of the business |
| `risk_factors` | Every significant risk the company faces (often 20-40 pages in a 10-K) |
| `financials` | The actual financial statements (income statement, balance sheet, cash flow) |
| `business` | Overview of what the company does, its products, and competitive position |

**Example use case**: Asking Dexter "What are the main risks Apple disclosed in its latest 10-K?" would cause it to call:
```json
{
  "ticker": "AAPL",
  "form_type": "10-K",
  "section": "risk_factors",
  "limit": 1
}
```

---

## Individual Sub-Tools (Used by `financial_search`)

These sub-tools are not directly visible to the main LLM but are called by the `financial_search` router.

### `get_stock_price` (`src/tools/finance/stock-price.ts`)

```typescript
schema: { ticker: string }

returns: {
  ticker: string,
  provider: string,               // Data source (e.g., "Yahoo Finance")
  regular_market_price: number,   // Current price in USD
  regular_market_change: number,  // Change from previous close
  regular_market_change_percent: number,  // % change from previous close
  market_cap: number,             // Total market capitalisation
  shares_outstanding: number,     // Total shares issued
  currency: string,               // Trading currency (usually 'USD')
  market_state: string,           // 'REGULAR', 'PRE', 'POST', 'CLOSED'
  regular_market_time: string,    // Timestamp of last price update
  regular_market_volume: number,  // Shares traded today
}
```

**Data source**: Yahoo Finance via the Financial Datasets API. Falls back to `web_search` if the API returns no data for a given ticker.

### Financial Statements (`get_income_statements`, `get_balance_sheets`, `get_cash_flow_statements`)

All three share the same schema pattern:

```typescript
schema: {
  ticker: string,
  period: 'annual' | 'quarterly' | 'ttm',  // ttm = trailing twelve months
  limit: number,                            // How many periods to return
  // Optional date range filters:
  report_period_gt?: string,    // Greater than (exclusive), e.g., '2022-12-31'
  report_period_gte?: string,   // Greater than or equal to
  report_period_lt?: string,    // Less than
  report_period_lte?: string,   // Less than or equal to
}
```

Returns an array of statement objects, most-recent first. A `limit` of 5 with `period: 'annual'` gives you the last 5 annual reports.

### `get_all_financial_statements`

Calls income statement, balance sheet, and cash flow APIs **simultaneously** and returns all three. Used when the router determines multiple statement types are needed (e.g., for a DCF valuation that needs FCF from cash flows AND revenue from income statements).

### `get_key_ratios`

```typescript
schema: { ticker: string, limit: number }

returns: [{
  period: string,           // e.g., '2024-09-28'
  p_e_ratio: number,
  peg_ratio: number,
  price_to_book: number,
  price_to_sales: number,
  ev_to_ebitda: number,
  debt_to_equity: number,
  return_on_equity: number,
  return_on_assets: number,
  dividend_yield: number,
  earnings_per_share: number,
  // ... more ratios
}]
```

### `get_analyst_estimates`

```typescript
schema: { ticker: string, limit: number }

returns: [{
  fiscal_year: number,              // e.g., 2025
  estimated_revenue: number,        // Consensus revenue estimate
  estimated_eps: number,            // Consensus EPS estimate
  price_target_high: number,        // Most bullish analyst target
  price_target_low: number,         // Most bearish analyst target
  price_target_mean: number,        // Average analyst target
  consensus_rating: string,         // e.g., 'Buy', 'Hold', 'Sell'
  number_of_analysts: number,       // How many analysts cover the stock
}]
```

### `get_company_news`

```typescript
schema: { ticker: string, limit: number }

returns: [{
  title: string,          // Headline
  published_at: string,   // ISO 8601 timestamp
  source: string,         // Publication name (e.g., "Reuters")
  url: string,            // Link to the full article
  summary: string,        // AI-generated summary of the article
}]
```

**Note**: News is **not cached** because it changes constantly. Every call fetches fresh data.

### `get_insider_trades` (`src/tools/finance/insider_trades.ts`)

```typescript
schema: { ticker: string, limit: number }

returns: [{
  filed_at: string,               // When the trade was reported to the SEC (Form 4)
  trade_date: string,             // When the actual transaction occurred
  name: string,                   // Insider's name (e.g., "Tim Cook")
  title: string,                  // Their role (e.g., "CEO", "Director")
  transaction_type: string,       // 'buy', 'sell', 'gift', 'exercise' (option exercise)
  shares: number,                 // Number of shares transacted
  price_per_share: number,        // Price at which shares were transacted
  value: number,                  // Total transaction value (shares × price)
  shares_owned_after: number,     // How many shares they hold after the transaction
}]
```

Insider trades are publicly disclosed via SEC Form 4 filings, which must be submitted within 2 business days of a transaction.

### `get_segmented_revenues` (`src/tools/finance/segments.ts`)

```typescript
schema: { ticker: string, period: 'annual' | 'quarterly', limit: number }
```

Returns revenue broken down by product line or geography. For Apple, this shows how much revenue comes from iPhone vs Mac vs Services vs Wearables. For a multinational, it shows Americas vs Europe vs Asia-Pacific.

### Cryptocurrency Tools (`src/tools/finance/crypto.ts`)

Same pattern as stock tools:
- `get_crypto_price_snapshot` — current price for a crypto symbol (e.g., `BTC-USD`)
- `get_crypto_prices` — historical prices

---

## Financial Datasets API Client (`src/tools/finance/api.ts`)

All sub-tools call through a single function: `callApi()`. You rarely need to interact with this directly, but understanding it helps explain why requests work the way they do.

```typescript
async function callApi(
  endpoint: string,
  params: Record<string, string | number | string[] | undefined>,
  options?: { cacheable?: boolean }
): Promise<{ data: Record<string, unknown>; url: string }>
```

**What it does**:
1. Builds the full URL: `https://api.financialdatasets.ai{endpoint}?{params}`
2. Adds the `x-api-key` authentication header
3. Checks the local disk cache for an existing response (if `cacheable: true`)
4. Makes the HTTP request if no cache hit
5. Strips redundant fields before returning (saves tokens)
6. Writes the response to cache

**Authentication**: The `x-api-key` header uses `FINANCIAL_DATASETS_API_KEY` from your `.env` file.

### Field Stripping

Before returning data to the LLM, several redundant fields are removed to save on token costs:
- `accession_number` — the SEC's internal ID for a filing (not useful for analysis)
- `currency` — almost always USD; the LLM doesn't need to see it on every line
- `period` — already known from the request parameters

This can reduce response size by **20–30%** for large statement datasets, which adds up across many tool calls.

---

## Real Data Examples

Here is what the actual data looks like when the tools return it.

### Income Statement

```json
{
  "ticker": "AAPL",
  "report_period": "2024-09-28",
  "period": "annual",
  "revenue": 391035000000,
  "cost_of_revenue": 210352000000,
  "gross_profit": 180683000000,
  "gross_profit_margin": 0.462,
  "operating_income": 123216000000,
  "operating_income_margin": 0.315,
  "net_income": 93736000000,
  "net_income_margin": 0.240,
  "eps_diluted": 6.11,
  "shares_outstanding_diluted": 15343783000,
  "ebitda": 134661000000
}
```

### Balance Sheet

```json
{
  "ticker": "AAPL",
  "report_period": "2024-09-28",
  "total_assets": 364980000000,
  "total_liabilities": 308030000000,
  "total_equity": 56950000000,
  "cash_and_equivalents": 29943000000,
  "short_term_investments": 35228000000,
  "total_debt": 101304000000,
  "net_debt": 36133000000
}
```

### Cash Flow Statement

```json
{
  "ticker": "AAPL",
  "report_period": "2024-09-28",
  "net_cash_flow_from_operations": 118254000000,
  "capital_expenditure": -9447000000,
  "free_cash_flow": 108807000000,
  "dividends_paid": -15234000000,
  "stock_repurchases": -94949000000,
  "net_change_in_cash": -5753000000
}
```

---

## Data Freshness and Caching

Not all data is treated the same way:

| Data Type | Cached? | Why |
|---|---|---|
| Annual/quarterly financial statements | ✓ Yes, forever | Historical data — numbers never change once published |
| Key ratios | ✓ Yes | Derived from historical statements |
| Analyst estimates | ✓ Yes | Change infrequently |
| Stock prices | ✗ No | Change every second during market hours |
| Company news | ✗ No | New articles published constantly |

For more on the caching implementation, see [caching-tokens.md](./caching-tokens.md).
