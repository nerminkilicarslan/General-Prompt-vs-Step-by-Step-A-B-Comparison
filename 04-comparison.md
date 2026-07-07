# Lab 4-4: Comparing and Summarizing Results

## Mission
Perform a side-by-side analysis of the outputs from Prompt A and Prompt B to evaluate which technique delivers higher professional accuracy.

## Side-by-Side Table

| Criterion | Prompt A (General) | Prompt B (Step-by-Step) |
|---|---|---|
| Hour split matches difficulty weighting | ✗ Nearly even split (3/3/2), not weighted | ✓ Correct 4:3:1 → 8h/6h/2h split, math shown |
| Break rule actually scheduled | ✗ Mentioned in prose only, no real times | ✓ Concrete Pomodoro block times for every hour |
| Day 3 stays review-only | ✗ Violated — new Math content leaked in | ✓ Enforced, same weight ratio reused for review |
| Reasoning is auditable | ✗ No visible calculation | ✓ Every number traceable to Step 1's math |
| Internal consistency (totals add up) | Unverifiable | ✓ Self-checked (4+3+1=8h/day, ×2 days=16h) |

## Discussion Point
Critically analyze the "Control Gap" between single and sequential instructions.

**1. Which prompt followed the complex constraints without any errors?**
**Prompt B.** It's the only version that correctly weighted the hours, embedded the break rule as an actual schedule, and kept Day 3 free of new material — all three constraints were honored simultaneously.

**2. In which version was it easier to verify if the AI's internal logic was actually correct?**
**Prompt B**, by a wide margin. Because Step 1 exposed the weight ratio and Step 4 reused it without modification, every hour in the final table can be traced back to a specific, checkable calculation. Prompt A gave no way to check *why* it chose 3h/3h/2h.

**3. If you run both prompts again, which one do you expect will produce a more consistent and reliable result?**
**Prompt B.** Its output is pinned to an explicit intermediate calculation, so re-running it should reproduce the same 4:3:1 ratio and the same review-day structure. Prompt A's split isn't anchored to any stated rule, so a re-run could plausibly land on a different (still unjustified) hour split each time.

## Activity — Performance Comparison
> "The biggest difference was **in whether the AI's math was actually shown and reused, versus guessed fresh each time**. While Prompt A felt like a **plausible-looking but unverifiable guess**, Prompt B provided a **fully auditable solution** because it forced the AI to **calculate the weighted hour split once in Step 1 and then reuse — never re-derive — that same ratio in every later step**."
