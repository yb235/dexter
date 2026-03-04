# Evals (Evaluation System)

The evaluation system measures how accurately Dexter answers real financial questions. This document explains what evals are, why they exist, how to run them, and how the scoring works.

---

## What Are Evals and Why Do They Matter?

An "eval" (evaluation) is a systematic test that measures an AI system's quality on real-world tasks. Unlike unit tests (which check that code behaves correctly), evals check that the **AI gives correct answers** to questions.

### Why Unit Tests Aren't Enough

Unit tests can verify that:
- The cache correctly reads and writes files
- The config file loads without errors
- The token estimator returns a number

But unit tests **cannot** verify that:
- Dexter correctly calculates Apple's DCF valuation
- Dexter accurately reports Microsoft's FY2024 revenue
- Dexter synthesizes financial data into a coherent investment thesis

For those questions, you need to ask the agent the question and compare its answer to a known-correct answer. That's what evals do.

### What Evals Tell You

- **Baseline accuracy**: "Dexter answers 85% of financial questions correctly"
- **Regression detection**: "A code change dropped accuracy from 85% to 70% — let's investigate"
- **Model comparison**: "Claude scores 88% on these questions vs GPT's 84%"
- **Prompt improvement**: "Adding this guidance to the system prompt improved accuracy by 5%"

---

## Running Evals

```bash
# Run on ALL questions in the dataset (takes ~30-60 minutes)
bun run src/evals/run.ts

# Run on a random SAMPLE of 10 questions (takes ~5-10 minutes, good for quick testing)
bun run src/evals/run.ts --sample 10
```

### Prerequisites

You need these environment variables set in your `.env`:
- `OPENAI_API_KEY` — for both the agent under test and the judge model
- `FINANCIAL_DATASETS_API_KEY` — to fetch the actual financial data
- `LANGSMITH_API_KEY` + `LANGSMITH_TRACING=true` — for run tracking (optional but recommended)

---

## Dataset (`src/evals/dataset/finance_agent.csv`)

The test dataset is a CSV file with two columns: `question` and `answer`.

```csv
question,answer
"What is Apple's current P/E ratio?","Apple's P/E ratio is approximately 28×"
"What was Microsoft's revenue in FY2024?","Microsoft's FY2024 revenue was $245.1B"
"What is NVIDIA's gross margin?","NVIDIA's gross margin is approximately 75%"
"Who is Apple's CEO?","Tim Cook is Apple's CEO"
...
```

**CSV format details**:
- Multi-line fields are supported (RFC 4180 compliant)
- Fields with commas must be quoted
- The `answer` column contains the expected/correct answer — not necessarily word-for-word what Dexter should say, but the key facts that a correct answer must contain

The CSV parser is implemented inline in the eval runner (no external dependency needed for this format).

---

## Architecture

### The Agent Under Test — `target()`

```typescript
async function target(inputs: { question: string }): Promise<{ answer: string }> {
  // Create a fresh agent for each question
  const agent = await Agent.create({ model: 'gpt-5.2', maxIterations: 10 });

  let answer = '';

  // Run the agent and wait for the done event
  for await (const event of agent.run(inputs.question)) {
    if (event.type === 'done') {
      answer = event.answer;
    }
  }

  return { answer };
}
```

Key design decisions:
- **Fresh agent per question**: Each question gets an independent `Agent` instance with no conversation history. This ensures questions don't influence each other.
- **No special eval mode**: The same `Agent` class used in production is used in evals. This guarantees the eval measures real-world performance, not a special "easy mode."
- **Fixed model**: Evals use `gpt-5.2` as a stable baseline. To evaluate a different model, change this line.

### The Correctness Evaluator — LLM-as-Judge

After the agent produces an answer, a separate LLM ("the judge") compares it to the expected answer and scores it:

```typescript
// The expected output schema for the judge's response
const EvaluatorOutputSchema = z.object({
  score:   z.number().min(0).max(1),  // 0 = wrong, 1 = correct
  comment: z.string(),                // Explanation of the score
});

// Judge model: gpt-5.2 with structured output (forces JSON response)
const structuredLlm = llm.withStructuredOutput(EvaluatorOutputSchema);
```

**Judge prompt (simplified)**:
```
Given this question and expected answer, evaluate whether the actual answer
is correct.

Question: {question}
Expected answer: {expected_answer}
Actual answer: {actual_answer}

Score 1 if the actual answer conveys the same key information as the expected answer.
Minor wording differences and additional context are acceptable.
Score 0 if the actual answer is missing key facts, has wrong numbers, or is contradictory.
```

**Important nuance**: The judge awards a **1** (correct) if the actual answer contains the key information, even if it has more detail or slightly different phrasing. This prevents penalising Dexter for giving a more thorough answer than the simple expected answer.

```typescript
interface EvaluationResult {
  key:     'correctness';
  score:   0 | 1;      // Binary — correct or incorrect
  comment: string;     // The judge's reasoning (e.g., "Correct — reported $245.1B in revenue")
}
```

### Why LLM-as-Judge?

Traditional evaluation approaches require exact string matching or regex patterns. Financial answers are hard to evaluate this way:

- Expected: `"Apple's P/E ratio is approximately 28×"`
- Actual: `"As of today, Apple (AAPL) trades at a P/E multiple of 28.4×, which is above the S&P 500 average of approximately 21×."`

A string match would call this **wrong** (different text). An LLM judge reads both and says **correct** (both convey the same fact: ~28× P/E ratio).

The LLM judge approach handles:
- Paraphrasing and different sentence structures
- Additional correct context
- Numerical approximations (28× vs 28.4× is still correct)
- Different formatting

---

## LangSmith Integration

Each eval run is logged to LangSmith for tracking and analysis:

```
For each question:
  1. Create (or reuse) a LangSmith dataset named 'dexter-finance-eval'
  2. Run target(question) → get the actual answer
  3. Run correctnessEvaluator(question, expected, actual) → get score + comment
  4. Log the run to LangSmith:
       client.createRun({
         name: question.slice(0, 50),
         inputs: { question },
         outputs: { answer: actualAnswer },
         feedback: { key: 'correctness', score, comment }
       })
```

**Dataset naming convention**:
- Full run: `dexter-finance-eval` — reuses the same dataset across runs so you can track trends over time
- Sampled run: `dexter-finance-eval-sample-{N}-{timestamp}` — creates a new dataset each time (for isolated experiments)

In the LangSmith UI (`LANGSMITH_ENDPOINT`), you can:
- See which questions were answered correctly and which weren't
- Read the judge's comments for each question
- Compare accuracy across multiple runs
- Filter by score to find systematic failures

---

## Eval UI

The eval runner has its own real-time terminal UI built with the same pi-tui framework as the main CLI.

### Progress Events

The eval runner is an async generator that yields progress events:

```typescript
type EvalProgressEvent =
  | { type: 'init';           total: number; datasetName: string }
  | { type: 'question_start'; question: string }
  | { type: 'question_end';   question: string; score: number; comment: string }
  | { type: 'complete';       experimentName: string }
```

### UI Components

| Component | What It Shows |
|---|---|
| `EvalApp` | Root component; manages the state machine (loading → running → complete) |
| `EvalProgress` | Progress bar: `[=========----] 9/20 questions (45%)` |
| `EvalCurrentQuestion` | The currently-running question with an animated spinner |
| `EvalStats` | Live accuracy percentage, average token count, elapsed time |
| `EvalRecentResults` | The last 5 results with ✓ or ✗ and the judge's comment |

**Example terminal output during a run**:
```
Running evaluation: dexter-finance-eval
[=========----] 9/20 questions (45%)

Currently running:
  "What was NVDA's revenue in FY2024?"

Accuracy: 88.9% (8/9 correct)
Avg tokens: 2,847/query
Elapsed: 4m 32s

Recent results:
  ✓ "What is Apple's current P/E ratio?" — Correct, reported 28.4×
  ✓ "Microsoft's revenue in FY2024?" — Correct, $245.1B
  ✗ "Who are Alphabet's largest shareholders?" — Missed institutional holder data
  ✓ "AAPL gross margin?" — Correct, ~46%
  ✓ "NVDA's debt-to-equity?" — Correct, 0.43
```

---

## Sampling

When `--sample N` is used, the dataset is **randomly shuffled** before taking the first N items. This is important for getting a representative sample — without shuffling, you'd always test the same first N rows.

The shuffle uses the **Fisher-Yates algorithm**, which gives each permutation an equal probability:

```typescript
function shuffleArray<T>(array: T[]): T[] {
  const shuffled = [...array];  // Don't mutate the original
  for (let i = shuffled.length - 1; i > 0; i--) {
    // Pick a random index from 0 to i
    const j = Math.floor(Math.random() * (i + 1));
    // Swap elements at i and j
    [shuffled[i], shuffled[j]] = [shuffled[j], shuffled[i]];
  }
  return shuffled;
}
```

Each `--sample` run produces a different random selection, so you can run multiple samples to build confidence in the results.

---

## Evals vs Unit Tests: When to Use Which

| System | Checks | Command | Speed | Requires API Keys |
|---|---|---|---|---|
| `bun test` | Code correctness (cache, config, utilities) | `bun test` | Seconds | No |
| Evals | Answer quality (financial accuracy) | `bun run src/evals/run.ts` | Minutes-hours | Yes |

**Use `bun test`** during development to check your code changes don't break existing functionality.

**Use evals** when you're making changes that affect answer quality:
- System prompt modifications
- Changing the agent's max iterations
- Adding or modifying financial tools
- Testing a new AI model

---

## Tips for Developing with Evals

1. **Always use `--sample` during development**: Running 20 questions takes 5 minutes; running the full dataset takes much longer. Use samples for quick iteration.

2. **Compare runs**: Run the eval before your change, then after, and compare accuracy. This is the gold standard for measuring whether a change helped or hurt.

3. **Read the judge's comments**: When a question scores 0, the judge's comment explains why. This tells you what the agent got wrong, which guides your improvements.

4. **Expand the dataset**: The eval is only as good as its questions. If you notice Dexter struggling with a particular type of question, add examples of that type to the CSV.
