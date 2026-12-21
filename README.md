# FTEC5660 Homework 5: A Self-Improving Analyst

An equity research desk answers questions about company annual reports in its
own **house style**. For example, it may always answer "the change in revenue"
as a percentage, or "growth over three years" as an average per year. The
house style is **not written down anywhere**. New analysts learn it by being
corrected.

In this homework your LLM analyst learns the house style the same way. You
build a **self-improving loop** (Pattern 16, Learning and Adaptation; Tutorial
11, Part 3):

```
   instructions ──► answer last quarter's questions ──► compare with the desk
        ▲                                                       │
        │ keep the new version only if it scores better         ▼
   new instructions ◄────────── an optimizer LLM reads the mistakes
```

**We grade your loop, not your instructions.** Task 1 runs your `improve()`
on a different desk (also a research desk, with the same kinds of questions)
whose house style is different. Rules you copy by hand from this desk's
answers will not help there: only a loop that really learns will.

## The data

`public_desk/` is the Harbour Equity Research desk:

| File | Questions | What it is for |
| --- | --- | --- |
| `learn.json` | 80 | last quarter's questions **with the desk's answers**: find the mistakes here |
| `check.json` | 100 | more answered questions: test a new version here before you keep it |
| `test.json` | 100 | new questions, used only at the end to print your score |

Each question is about a **real** table and its notes from a company's annual
report (from the TAT-QA dataset, see below). One item looks like this (shortened):

```json
{
  "id": "L000",
  "report": "TABLE\n | 2019 | 2018\nPackaging | 110 | 102\n...\n\nTEXT\n[1] ...",
  "question": "What was the average Packaging over 2018 and 2019?",
  "answer": 106.0
}
```

`answer` is always a number: an amount in the units of the table, or a
percentage written as a number (12.5 means 12.5%). An answer is **correct** if
it is within 0.5% of the desk's number (or within 0.01). So **do not round**:
3.0 for 3.0221 is wrong. Watch for optimizer rules like "round to one decimal".

## Setup

You need **Python 3.10 or newer** (on a Mac, the built-in `python3` may be 3.9:
install a newer Python, e.g. from python.org, and use `python3.12 -m venv .venv`).

```bash
git clone <your fork's url>
cd FTEC5660-HW5
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
echo "DEEPSEEK_API_KEY=your_key_here" > .env
python3 hw5.py --desk public_desk
```

The command learns the public desk's conventions, prints the final score on
`test.json`, and writes:

- `best_instructions.txt`: the instructions your loop kept,
- `history.csv`: one row per round of your loop,
- `results.csv`: every test question with your answer and the desk's answer.

A full run with a working loop takes about 5-15 minutes and about US$0.30-0.50
of DeepSeek credit.

## What you write

In `hw5.py`:

| Part | Must you change it? | What it is |
| --- | --- | --- |
| `improve(llm, llm_creative, learn, check, max_rounds)` | **yes** (`### YOUR CODE HERE`) | your self-improving loop; returns `(best_instructions, history)` |
| `INITIAL_INSTRUCTIONS` | optional | where the loop starts (do **not** write this desk's house style here) |
| `answer(llm, instructions, item)` | optional | how the analyst answers one question; e.g. ask for a formula and compute it with `calc()` |

`llm` (temperature 0) answers the questions. `llm_creative` (temperature 0.8)
is for your optimizer, which writes new instructions. Useful helpers, all
provided:

| Helper | What it does |
| --- | --- |
| `score(llm, instructions, items)` | answers every item, returns `(accuracy %, rows)`; each row has `id`, `question`, `report`, `model_answer`, `correct_answer`, `correct` |
| `mistake_text(row)` | one wrong row as text, ready for your optimizer prompt |
| `ask(llm, system, user)` | one model call, returns the reply text |
| `parse_json(text)`, `to_float(x)` | read the model's JSON reply / a number |
| `calc(formula)` | a safe calculator: `calc("(169.8 - 157.5) / 157.5 * 100")` |

Limits (set in `hw5.py`, the same when we grade): at most **5 rounds** and
**1,500 model calls** in `improve()`. After 1,500 calls the model returns empty
replies, so stop before that. One `score()` on `check.json` is 100 calls.

## Data source

The tables and their notes come from TAT-QA (Zhu et al., "TAT-QA: A Question
Answering Benchmark on a Hybrid of Tabular and Textual Content in Finance",
ACL 2021, <https://github.com/NExTplusplus/TAT-QA>), licence CC BY 4.0. The
questions and the desks' answers were written for this course.

## Homework 5 solution

```mermaid
flowchart TD
    A["Score initial instructions on check"] --> B["Get errors for current prompt"]
    B --> C["Sample errors across question stems"]
    C --> D["Infer and rewrite desk conventions"]
    D --> E["Score candidate on check"]
    E --> F{"Higher check accuracy?"}
    F -- Yes --> G["Keep candidate"]
    F -- No --> H["Keep current instructions"]
    G --> I{"Stop condition met?"}
    H --> I
    I -- No --> B
    I -- Yes --> J["Score best instructions on test"]
```

After scoring the initial instructions on the check set, the loop evaluates the current prompt on the learn set. The optimizer sees up to 18 errors sampled across question stems, with deterministic reshuffling each round. It uses the labeled examples to reconstruct the desk's calculations and proposes general formulas, retaining existing rules where the errors supply insufficient evidence. The analyst makes one model call per question and evaluates the returned expression with the supplied calculator. It accepts a finite numeric answer as a fallback. A candidate is accepted only when it improves check accuracy. The learn set is scored again only when the accepted prompt changes. The loop stops after at most five rounds, upon reaching full check accuracy, when there are no learn errors, or when the estimated time for a round or a pending check pass reaches the 20-minute improvement budget.

### Public-desk results

The Colab run with the submitted code kept both candidate prompts. Check
accuracy rose from 67.0% in round 1 to 100.0% in round 2. The loop stopped at
full check accuracy. The final prompt answered all 100 public test questions
correctly. See [history.csv](history.csv) and [results.csv](results.csv).

![Public-desk check accuracy by round](check_scores.svg)

### Learned desk conventions

The first candidate learned to express ordinary change as a signed percentage
and to compound growth over multiple years. The second made the directional
amount rule explicit and added a percentage-point rule for changes in shares.
The complete final prompt is in [best_instructions.txt](best_instructions.txt).

| Question wording | Learned calculation |
| --- | --- |
| Change in a line item | Divide the signed change by the starting value and multiply by 100. |
| Growth over multiple years | Raise the end-to-start ratio to the reciprocal of the elapsed years, subtract one, and multiply by 100. |
| Change in one item's share of another | Compute each year's percentage share from the requested rows, then subtract the starting share from the ending share. |
| By how much did an item decrease? | Subtract the ending amount from the starting amount and keep the table units. |

On T076, inventories fell from 1,857 to 1,836. The saved prediction was
−1.130856%, consistent with dividing the decline by 1,857. On T005, the
prediction for two-year growth in operating activities was 27.064365% per year.
On T003, the model gave the decrease in interest income as 89 in the table's
units. The prompt keeps full precision through arithmetic. Its annualization
rule still leaves a zero starting value or a negative end-to-start ratio with
a fractional exponent to the analyst's judgment when the formula is undefined.

### Remaining error analysis

The submitted Colab run produced zero incorrect test answers. T035 illustrates
a plausible error using an actual test question. Purchased electricity as a
share of emissions was `109715.64 / 113501.50` in 2019 and
`100277.43 / 102831.74` in 2018. The model returned −0.851545 percentage
points, which matches the expected −0.8515. Dividing the difference by the
starting share would give approximately −0.8732%, which falls outside the
grading tolerance. The final prompt's separate rule for a change in shares
addresses this distinction.

### Task 3 reflection

When I work with an AI analyst, I would keep ownership of three decisions: what counts as correct, what evidence is enough to revise a rule, and when a result is ready to use. In this assignment, asking another model to write a better prompt is easy. The harder part is deciding whether a proposed rule actually explains the labeled numbers. I would reconstruct a few answers from the original table before trusting the rule.

I would give the model enough room to propose interpretations and require a result that I can inspect. A percentage and a currency amount can both be plausible answers to a question about a change. When an analyst shows the source values and the expression, I can see exactly where that interpretation enters the calculation. I would use a calculator for the arithmetic and reserve my attention for the choice of denominator, time period, and units.

I would also decide how to evaluate changes before seeing the outcomes. A rewrite that fixes the examples shown to the optimizer may introduce errors elsewhere. A separate check set gives me a reason to accept or reject the revision, and a final test set gives me a fresh measure of the result. Even then, I would read some individual errors. If an error traces back to the source data or an ambiguous question, a higher average score does not resolve it.

Building this agent gives me a habit I can use in research work: whenever I delegate a calculation or interpretation, I should be able to reconstruct how it was produced and explain why I would rely on it. That gives me more time to challenge assumptions while keeping the final judgment my own.
