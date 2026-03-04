# Tools

This document explains what tools are, how Dexter's tool registry works, how the tool executor handles approvals and safety limits, and how to add a new tool.

---

## What Are Tools?

In the context of AI agents, a **tool** is a function that the AI can call to interact with the outside world. Without tools, an AI model can only work with the text in its context window — it can reason about information but can't fetch new data or take actions.

With tools, the AI can:
- **Fetch real-time stock prices** (instead of guessing from training data)
- **Read SEC filings** (instead of hallucinating details)
- **Search the web** (for news and current events)
- **Open a web page** and read its content
- **Write a file** to disk
- **Run a complex valuation workflow**

Each tool has a **name**, a **description** (which tells the LLM when to use it), and a **schema** (which defines what arguments it accepts). The LLM sees these descriptions in its system prompt and decides which tools to call based on what it needs.

---

## Tool Registry (`src/tools/registry.ts`)

The tool registry is the central list of all tools available to the agent. It is built once at agent startup in `getToolRegistry(model)`.

### Data Structure

```typescript
interface RegisteredTool {
  name: string;         // The name the LLM uses to call the tool (e.g., 'financial_search')
  tool: StructuredToolInterface;  // The LangChain tool object that executes the call
  description: string;  // Multi-paragraph guidance injected into the system prompt
                        // This is NOT the tool schema — it's rich human-readable guidance
}
```

### Always-Included Tools

These tools are always available regardless of configuration:

| Tool Name | Source File | What It Does |
|---|---|---|
| `financial_search` | `finance/financial-search.ts` | Natural-language meta-tool for all financial data |
| `financial_metrics` | `finance/financial-metrics.ts` | Direct metric snapshot for a ticker |
| `read_filings` | `finance/read-filings.ts` | Fetch sections from SEC filings |
| `web_fetch` | `fetch/web-fetch.ts` | Lightweight HTTP page fetcher (no JS) |
| `browser` | `browser/browser.ts` | Full Playwright browser for JS-rendered pages |
| `read_file` | `filesystem/read-file.ts` | Read a local file's contents |
| `write_file` | `filesystem/write-file.ts` | Write to a local file (requires user approval) |
| `edit_file` | `filesystem/edit-file.ts` | Replace text in a local file (requires user approval) |

### Conditionally-Included Tools

These tools are only registered if the appropriate configuration exists:

| Tool Name | Included If | Why Conditional |
|---|---|---|
| `web_search` (Exa) | `EXASEARCH_API_KEY` is set | Requires paid API key |
| `web_search` (Perplexity) | `PERPLEXITY_API_KEY` is set AND Exa is not | Fallback to Perplexity |
| `web_search` (Tavily) | `TAVILY_API_KEY` is set AND neither Exa nor Perplexity is | Last-resort fallback |
| `skill` | At least one `SKILL.md` file is discoverable | Only useful if skills exist |

**Important**: All three web search providers register under the same tool name — `web_search`. The LLM never knows which provider is backing it. This means you can switch from Tavily to Exa just by changing your API keys, with no prompting changes needed.

### Tool Descriptions in the System Prompt

```typescript
buildToolDescriptions(model): string
// Returns: "### financial_search\n\n{richDescription}\n\n### browser\n\n…"
```

Each tool's description is a multi-paragraph block that tells the LLM:
- **WHEN to use this tool**: "Use `financial_search` for all financial data needs"
- **WHEN NOT to use it**: "Don't use `browser` when `web_fetch` would suffice"
- **How to interpret results**: "Stock prices are in USD unless otherwise noted"
- **Important caveats**: "Income statement data is historical; real-time prices are separate"

These descriptions live in `src/tools/descriptions/` or as exported constants in the tool files (e.g., `FINANCIAL_SEARCH_DESCRIPTION`). They are carefully written to guide the LLM toward using tools correctly and efficiently.

---

## Financial Tools

Detailed documentation for each financial tool is in [finance-tools.md](./finance-tools.md). Brief summary:

| Tool | Purpose | Example Use |
|---|---|---|
| `financial_search` | Natural-language router to any finance data | "Apple's revenue last 5 years" |
| `financial_metrics` | Direct metric snapshot for a ticker | "AAPL's P/E, ROE, and gross margin" |
| `read_filings` | Retrieve SEC filing sections | "MSFT's risk factors from the latest 10-K" |

---

## Web Search Tool (`src/tools/search/`)

Full documentation in [search-browser.md](./search-browser.md).

Provider precedence: **Exa → Perplexity → Tavily**

All three are registered under `web_search` so the LLM always sees the same interface. The underlying provider is transparent to both the LLM and the user.

---

## Browser Tool (`src/tools/browser/`)

Full documentation in [search-browser.md](./search-browser.md).

A Playwright-based tool that gives Dexter full browser control: navigation, interaction (clicking, typing), and content extraction. Used when JavaScript rendering is required or when interactive navigation is needed (e.g., clicking through to a quarterly results PDF).

Supported actions: `open`, `navigate`, `snapshot`, `act`, `read`, `close`

---

## Web Fetch Tool (`src/tools/fetch/web-fetch.ts`)

A lightweight alternative to the browser for simple static pages:

```typescript
schema: z.object({ url: z.string() })
// Performs a simple HTTP GET request
// Extracts text content from the HTML response
// Returns the text, trimmed
// Does NOT execute JavaScript
// MUCH faster and cheaper than launching a full Playwright browser
```

**When to use `web_fetch` vs `browser`:**

| Situation | Use |
|---|---|
| Static HTML page or plain text (news article, Wikipedia) | `web_fetch` |
| JavaScript-rendered page (React/Angular SPA) | `browser` |
| Page that requires clicking or interaction | `browser` |
| PDF or binary content download | `browser` |
| Simple API response (JSON/XML) | `web_fetch` |

---

## Filesystem Tools (`src/tools/filesystem/`)

These tools let Dexter read and write files on your local machine.

| Tool | Schema | Description |
|---|---|---|
| `read_file` | `{ path: string }` | Reads a file and returns its text content |
| `write_file` | `{ path: string, content: string }` | Creates or completely overwrites a file |
| `edit_file` | `{ path: string, old_str: string, new_str: string }` | Replaces one exact string in a file |

`write_file` and `edit_file` both require **user approval** before executing. See the Tool Approval Flow section below.

**Example use case**: You ask Dexter "Run a DCF valuation on AAPL and save the results to analysis.md". Dexter gathers the data, writes the analysis, and before creating the file, asks your permission. You can approve just this one use, or approve all file writes for the current session.

---

## Skill Tool (`src/tools/skill.ts`)

```typescript
schema: z.object({
  skill: z.string(),          // The skill name, e.g. 'dcf-valuation'
  args:  z.string().optional(), // Optional context, e.g. the ticker symbol
})
```

The skill tool is how the LLM loads complex workflow instructions on demand. When invoked:
1. `getSkill(name)` loads the full `SKILL.md` from disk
2. Relative markdown links in the instructions are resolved to absolute paths (so the agent can use `read_file` to load supporting tables)
3. Returns `## Skill: {name}\n\n{instructions}` — the complete workflow

**Deduplication**: The skill tool is skipped if the same skill has already been invoked in the current query. Each skill runs at most once per query — running it twice would just repeat the same instructions without adding value.

For more on skills, see [skills.md](./skills.md).

---

## Tool Executor (`src/agent/tool-executor.ts`)

`AgentToolExecutor.executeAll(aiMessage, ctx)` processes all the tool calls that came back from a single LLM response. Here is exactly what happens for each tool call:

### Step 1: Skill Deduplication

```typescript
if (toolName === 'skill' && ctx.scratchpad.hasExecutedSkill(args.skill)) {
  continue; // Silently skip — no event emitted, no error
}
```

### Step 2: Tool Approval Flow

Sensitive tools (`write_file`, `edit_file`) require explicit user consent to prevent accidental file modifications:

```
Is this tool in the sensitive tools list?
  NO → proceed normally

  YES → Is this tool already session-approved?
          YES → proceed normally (user approved earlier this session)
          NO  →
            Show approval prompt to user:
              "Dexter wants to write: /path/to/file.md"
              "[A] Allow once   [S] Allow for session   [D] Deny"

            User presses A (allow-once):
              Execute the tool this one time
              Approval is NOT remembered for future tool calls

            User presses S (allow-session):
              Execute the tool
              Add this tool to sessionApprovedTools
              Future calls to this tool in this session won't ask again

            User presses D (deny):
              yield ToolDeniedEvent
              ABORT the entire agent run immediately
              (The LLM is not given a chance to try something else)
```

```typescript
type ApprovalDecision = 'allow-once' | 'allow-session' | 'deny';
```

Session approval is maintained in a `Set<string>` in the `AgentRunnerController` and passed to `Agent.create()`. It persists across multiple queries in the same session, so you only see the approval prompt once per session for tools you've already approved.

### Step 3: Soft Limit Check

```typescript
const { allowed, warning } = ctx.scratchpad.canCallTool(toolName, queryArg);
if (warning) {
  yield { type: 'tool_limit', tool: toolName, warning, blocked: false };
  // Note: execution continues regardless of the warning
}
```

A warning is emitted if:
- The tool has been called more than 3 times in this query, OR
- The query being passed to the tool is very similar (≥70% Jaccard similarity) to a previous query for the same tool

The warning appears in the terminal as a yellow ⚠ icon. It is also added to the next iteration prompt so the LLM is aware it may be repeating itself.

### Step 4: Execute

```typescript
yield { type: 'tool_start', tool: toolName, args }  // CLI shows a spinner

const startTime = Date.now();
const result = await tool.invoke(args, { signal: ctx.signal })
const duration = Date.now() - startTime

yield { type: 'tool_end', tool: toolName, args, result, duration }  // CLI shows checkmark
```

If an error is thrown:
```typescript
yield { type: 'tool_error', tool: toolName, error: errorMessage }
// The error message is still added to the scratchpad
// The LLM can read it on the next iteration and try a different approach
// Errors are NOT fatal — the agent continues working
```

### Progress Channel

Tools that run internal sub-agents (like `financial_search`, which internally spins up its own LLM call) receive a `ProgressChannel` object they can write status messages to:

```typescript
// Inside financial_search.ts:
progressChannel.send('Calling income statement API...');
progressChannel.send('Calling balance sheet API...');
```

The executor reads from this channel and forwards messages as `ToolProgressEvent`. The CLI displays these as indented sub-messages under the tool's spinner, giving you real-time visibility into what's happening inside complex tools.

---

## Adding a New Tool (Step-by-Step Guide)

Here is how to add a completely new tool to Dexter:

### Step 1: Create the Tool File

Create `src/tools/{category}/my-tool.ts`:

```typescript
import { DynamicStructuredTool } from '@langchain/core/tools';
import { z } from 'zod';

// The description tells the LLM when and how to use this tool
export const MY_TOOL_DESCRIPTION = `
Use this tool when you need to [specific use case].

Do NOT use this tool when [anti-cases].

The tool accepts:
- param1: description of param1

It returns: description of what the tool returns.
`;

export const myTool = new DynamicStructuredTool({
  name: 'my_tool_name',
  description: MY_TOOL_DESCRIPTION,
  schema: z.object({
    param1: z.string().describe('What this parameter means'),
    param2: z.number().optional().describe('An optional number'),
  }),
  func: async ({ param1, param2 }) => {
    // Your tool implementation
    const result = await someApiCall(param1, param2);
    return JSON.stringify(result);
  },
});
```

### Step 2: Add the Description File (Optional)

If the description is long, put it in `src/tools/descriptions/my-tool.ts` instead of inline.

### Step 3: Register the Tool

In `src/tools/registry.ts`, add your tool to `getToolRegistry()`:

```typescript
import { myTool, MY_TOOL_DESCRIPTION } from './my-category/my-tool.js';

// Always-included tool:
{ name: 'my_tool_name', tool: myTool, description: MY_TOOL_DESCRIPTION }

// Or, conditionally included:
if (process.env.MY_API_KEY) {
  registry.push({ name: 'my_tool_name', tool: myTool, description: MY_TOOL_DESCRIPTION });
}
```

### Step 4: Add Configuration (If Needed)

If the tool requires an API key:
1. Add a check in `src/utils/env.ts`
2. Add the variable to `env.example` with a comment
3. Document it in [configuration.md](./configuration.md)
