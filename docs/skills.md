# Skills

Skills are one of Dexter's most powerful features. They allow complex, multi-step analytical workflows — like a full DCF valuation — to be defined in plain Markdown and executed by the agent at runtime. This document explains how skills work, how to use them, and how to create your own.

---

## What Problem Do Skills Solve?

Imagine you want Dexter to always perform a rigorous DCF (Discounted Cash Flow) valuation whenever someone asks "what is this company worth?" A DCF involves many steps:

1. Gather 5 years of free cash flow data
2. Calculate the FCF growth rate (with multiple cross-validation methods)
3. Look up an appropriate WACC for the sector
4. Project FCFs forward 5 years with decay
5. Calculate terminal value
6. Discount everything back to present value
7. Adjust for net debt to get equity value
8. Build a sensitivity analysis table
9. Run validation checks

That's too complex to embed in every system prompt (it would inflate costs for every query, even ones that don't need a valuation). And hard-coding this logic in TypeScript would make it inflexible — every methodology change would require a code deployment.

**Skills solve this with lazy loading**: The instructions are stored in a Markdown file. They're only sent to the LLM when the skill is actually invoked. The LLM reads the instructions as if it's receiving a task brief, then executes the steps using its available tools.

---

## Why Skills Are Better Than Hard-Coded Logic

| Approach | Pros | Cons |
|---|---|---|
| Hard-code in TypeScript | Fast, deterministic | Inflexible; requires developer to change; not readable by non-coders |
| Always in system prompt | Available immediately | Bloats every prompt; expensive for simple queries |
| **Skills (lazy Markdown)** | **Flexible, user-overridable, readable, zero overhead when not used** | **Requires the LLM to follow instructions faithfully** |

---

## SKILL.md Format

Every skill is a single file named `SKILL.md` with YAML frontmatter followed by Markdown:

```markdown
---
name: dcf-valuation
description: Performs discounted cash flow (DCF) valuation analysis to estimate
             intrinsic value per share. Use this skill when the user asks for
             fair value, intrinsic value, DCF analysis, what is this company worth,
             price target, whether a stock is undervalued or overvalued.
---

# DCF Valuation Skill

## Overview
This skill performs a rigorous 8-step DCF valuation...

## Step 1: Gather Financial Data
Call `financial_search` to retrieve:
- 5 years of annual free cash flow statements
- Current financial metrics (market cap, EV, ROIC, D/E ratio)
- Balance sheet (debt, cash, shares outstanding)
...
```

### Frontmatter Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | ✓ | Unique identifier. Must be slug-like: lowercase, hyphens. Used as the `skill` argument when invoking. |
| `description` | string | ✓ | Shown in the system prompt. The LLM reads this to decide whether to invoke the skill. Make it specific about trigger words. |

**Only the `name` and `description`** are loaded at startup (into the system prompt). The full Markdown body is only loaded when the skill is actually invoked — this is the "lazy loading" that keeps costs down.

The Markdown body can use any valid Markdown: headers, bullet lists, numbered steps, tables, code blocks, and links to supporting files.

---

## How Skill Discovery Works

Skills are discovered from three locations, in order of increasing priority:

```
Priority 1 (lowest): Built-in skills
  Location: src/skills/
  What: Shipped with Dexter source code
  Example: src/skills/dcf/SKILL.md

Priority 2: User-global skills
  Location: ~/.dexter/skills/
  What: Your personal skills, available in all projects
  Example: ~/.dexter/skills/peer-comparison/SKILL.md

Priority 3 (highest): Project skills
  Location: ./.dexter/skills/   (current working directory)
  What: Skills specific to this project/company
  Example: .dexter/skills/dcf/SKILL.md  ← overrides the built-in DCF
```

**Override behaviour**: If two skills share the same `name`, the higher-priority source wins. This lets you customise Dexter's DCF methodology for your own investment approach without forking the repository — just create `.dexter/skills/dcf/SKILL.md` with your version.

---

## Skill Loader (`src/skills/loader.ts`)

Parses a `SKILL.md` file using [`gray-matter`](https://github.com/jonschlinkert/gray-matter), a library that separates YAML frontmatter from Markdown content:

```typescript
export function parseSkillFile(content: string, path: string, source: SkillSource): Skill {
  const { data, content: instructions } = matter(content);
  // data = { name: 'dcf-valuation', description: '...' }
  // instructions = the Markdown body after the --- separator
  return {
    name: data.name,
    description: data.description,
    path,            // Absolute file path — used for relative link resolution
    source,          // 'builtin', 'user', or 'project'
    instructions,    // The full Markdown body
  };
}
```

---

## Skill Registry (`src/skills/registry.ts`)

`discoverSkills()` scans all three source directories for `SKILL.md` files. It returns `SkillMetadata` objects — just the name and description, **not** the full instructions:

```typescript
interface SkillMetadata {
  name: string;
  description: string;
  source: 'builtin' | 'user' | 'project';
}
```

**Why metadata only?** Loading full skill instructions at startup would:
1. Increase startup time (file I/O for every skill)
2. Bloat the system prompt (potentially thousands of tokens per skill)
3. Cost money on every query, even when the skill isn't needed

`buildSkillMetadataSection()` formats the metadata for the system prompt:

```
## Available Skills

- **dcf-valuation**: Performs discounted cash flow (DCF) valuation analysis to estimate
  intrinsic value per share. Use this skill when the user asks for fair value…
```

This compact listing tells the LLM: "these skills exist — use them when appropriate." The actual instructions are fetched on demand.

---

## How the Skill Tool Works (`src/tools/skill.ts`)

The `skill` tool is what the LLM calls to receive skill instructions:

```typescript
schema: z.object({
  skill: z.string(),            // e.g., 'dcf-valuation'
  args:  z.string().optional(), // optional context, e.g., 'AAPL'
})
```

When the LLM calls `skill({ skill: 'dcf-valuation', args: 'AAPL' })`:

1. **`getSkill('dcf-valuation')`** loads the skill from disk. Full `SKILL.md` instructions are read.

2. **Relative link resolution**: The instructions may reference supporting files:
   ```markdown
   Use the WACC table from [sector-wacc.md](sector-wacc.md)
   ```
   The skill tool resolves this relative path to an absolute path, replacing it with:
   ```markdown
   Use the WACC table from /absolute/path/to/src/skills/dcf/sector-wacc.md
   ```
   This tells the LLM the exact path to pass to `read_file` when it needs that data.

3. **Return value**: `## Skill: dcf-valuation\n\n{full Markdown instructions}`

The LLM reads these instructions on the next iteration and follows them step by step, calling the necessary tools (financial data APIs, calculators, etc.) as directed.

**Deduplication**: Before calling the skill tool, `AgentToolExecutor` checks `scratchpad.hasExecutedSkill(skillName)`. If the skill has already run in this query, the call is silently skipped. Each skill runs **at most once per query** — running it twice would just repeat the same instructions and waste tokens.

---

## System Prompt Integration

When skills are discovered, the system prompt includes two additional sections:

```
## Available Skills

- **dcf-valuation**: Performs discounted cash flow (DCF) valuation analysis to
  estimate intrinsic value per share. Use this skill when the user asks for fair
  value, intrinsic value, DCF, valuation, what is X worth, price target,
  undervalued, overvalued.

## Skill Usage Policy

- Check if any available skills are relevant before proceeding with your own approach
- When a skill is relevant, invoke it IMMEDIATELY as your first action
- Skills provide specialized, vetted workflows for complex tasks
- Do not invoke a skill that has already been invoked for the current query
- Pass the relevant ticker or context as the `args` parameter
```

The "invoke immediately as your first action" instruction ensures the skill's workflow instructions are in the LLM's context **before** it starts gathering data. If the agent gathered data first and then loaded the skill, it might have fetched the wrong data.

---

## Built-in Skill: DCF Valuation

**File**: `src/skills/dcf/SKILL.md`

This is the only skill shipped with Dexter. It defines a rigorous 8-step Discounted Cash Flow valuation process based on the Buffett/Munger value investing framework.

### When It's Invoked

Trigger keywords from the description: *fair value, intrinsic value, DCF, valuation, what is X worth, price target, undervalued, overvalued*.

### The 8-Step Workflow

**Step 1: Gather Financial Data**
- 5 years of annual free cash flow history (`get_cash_flow_statements`)
- Financial metrics snapshot: market cap, enterprise value, FCF growth, ROIC, D/E ratio
- Balance sheet: total debt, cash and equivalents, shares outstanding
- Analyst estimates for forward EPS (used to cross-validate growth assumptions)
- Current stock price (for comparison to intrinsic value)
- Company facts: industry and sector (needed for WACC lookup)

**Step 2: Calculate FCF Growth Rate**
- Compute the 5-year FCF CAGR (Compound Annual Growth Rate)
- Cross-validate with: year-over-year FCF growth, revenue growth, analyst EPS growth
- Apply a 10-20% conservative haircut to the CAGR
- Cap the growth rate at 15% (sustained higher growth is historically rare)

**Step 3: Estimate WACC (Weighted Average Cost of Capital)**
- Look up the sector in `sector-wacc.md` (via `read_file`) for the base WACC range
- Default assumptions: risk-free rate 4%, equity risk premium 5-6%, cost of debt ~4% after-tax
- Apply the company's actual D/E ratio for capital structure weights
- Run a reasonableness check: WACC should be 2-4% below ROIC (good businesses earn more than their cost of capital)

**Step 4: Project 5-Year Free Cash Flow**
- Apply the growth rate to each year, with a 5% annual decay (competitive dynamics erode advantages)
- Calculate terminal value using Gordon Growth Model with 2.5% terminal growth (GDP proxy)

**Step 5: Calculate Present Value**
- Discount all projected FCFs back to today using WACC
- Sum discounted FCFs → Enterprise Value
- Enterprise Value − Net Debt = Equity Value
- Equity Value ÷ Shares Outstanding = **Intrinsic Value Per Share**

**Step 6: Sensitivity Analysis**
- Build a 3×3 matrix: WACC (base ±1%) vs terminal growth (2.0%, 2.5%, 3.0%)
- This produces 9 fair value estimates showing the range of outcomes under different assumptions

**Step 7: Validate the Results**
- Calculated EV should be within 30% of the reported enterprise value (sanity check)
- Terminal value should be 50-80% of total EV (typical DCF proportion)
- FCF/share × 15-25 as a quick per-share sanity check

**Step 8: Present Results**
- Valuation summary: current price vs fair value, upside/downside percentage
- Key inputs table: all assumptions with sources
- 5-year FCF projection table with present values
- 3×3 sensitivity matrix
- Caveats: DCF limitations, model-specific risks, key assumptions

### Supporting File: `sector-wacc.md`

`src/skills/dcf/sector-wacc.md` is a reference table that maps industry sectors to appropriate WACC ranges. The skill uses a relative link:

```markdown
For the WACC base, read the sector-wacc reference: [sector-wacc.md](sector-wacc.md)
```

The skill tool resolves this relative link to an absolute path, so the agent can call:
```typescript
read_file({ path: '/absolute/path/to/src/skills/dcf/sector-wacc.md' })
```

This pattern — skills referencing supporting data files via relative markdown links — is how you add lookup tables, reference data, or decision trees to a skill without embedding them in the instructions themselves.

---

## TypeScript Types (`src/skills/types.ts`)

```typescript
// Where a skill came from
type SkillSource = 'builtin' | 'user' | 'project';

// What's loaded at startup (just enough to put in the system prompt)
interface SkillMetadata {
  name: string;
  description: string;
  source: SkillSource;
}

// What's loaded when a skill is invoked (includes full instructions)
interface Skill extends SkillMetadata {
  path: string;          // Absolute filesystem path to the SKILL.md file
  instructions: string;  // The Markdown body after the YAML frontmatter
}
```

---

## Adding Your Own Skill (Step-by-Step)

### Option A: Add a Built-in Skill (for all users)

1. Create a directory: `src/skills/{slug}/`
2. Create `src/skills/{slug}/SKILL.md` with the YAML frontmatter and Markdown body
3. Optionally add supporting reference files (tables, reference data) in the same directory
4. Restart Dexter — the skill is automatically discovered at startup

### Option B: Add a Personal Skill (just for you)

1. Create the directory: `~/.dexter/skills/{slug}/`
2. Create `~/.dexter/skills/{slug}/SKILL.md`
3. Restart Dexter

### Option C: Override a Built-in Skill (for a specific project)

1. Create `.dexter/skills/{slug}/SKILL.md` in your project directory
2. Use the same `name` as the skill you want to override
3. Restart Dexter — the project skill takes priority

### Writing Good Skill Instructions

Tips for writing effective skill Markdown:

1. **Use numbered steps** — the LLM follows sequential instructions well
2. **Specify exact tool calls** — name the tools and fields explicitly
3. **Add validation checkpoints** — tell the LLM what to check before proceeding
4. **Include the output format** — describe exactly what the final answer should contain
5. **Add caveats and error handling** — what should the LLM do if data is missing?
6. **Reference supporting files** for large tables (WACC tables, coefficient tables, etc.) rather than embedding them in the skill body
