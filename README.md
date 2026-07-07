# Lab 4: General Prompt vs. Step-by-Step Instructions — A/B Comparison Lab

**Course:** Samsung Innovation Campus — Chapter 2, Prompt Engineering Basics (Unit 04)

## Learning Goal
To experience the impact of logical sequencing by comparing a **General Prompt** with **Step-by-Step Instructions** on the same real-world task.

## Task Overview

| Lab | Title | Time | File |
|---|---|---|---|
| 4-1 | Understanding the Task and Scenario | 10 min | [01-scenario.md](01-scenario.md) |
| 4-2 | Designing and Executing Prompt A (General) | 10 min | [02-prompt-A.md](02-prompt-A.md) |
| 4-3 | Designing and Executing Prompt B (Step-by-Step) | 15 min | [03-prompt-B.md](03-prompt-B.md) |
| 4-4 | Comparing and Summarizing Results | 10 min | [04-comparison.md](04-comparison.md) |
| 4-5 | Summarizing A/B Usage Criteria & My Own Rule | 10 min | [05-golden-rule.md](05-golden-rule.md) |

## Scenario in one line
Build a 3‑day, 24‑hour exam study plan across three subjects of different difficulty, with mandatory Pomodoro breaks and a review-only final day — a task with several **dependent, calculation-heavy constraints**, which makes it ideal for exposing the "Control Gap" between single-shot and sequential prompting.

## TL;DR Result
- **Prompt A (General)** guessed at the hour split, buried the break rule in prose, and let new material leak into the review day.
- **Prompt B (Step-by-Step)** forced the model to compute the weighted hour split first, then layer in breaks, then isolate the review day — producing a plan that is both correct and easy to audit.

See [04-comparison.md](04-comparison.md) for the full side-by-side analysis and [05-golden-rule.md](05-golden-rule.md) for the resulting decision rule.
