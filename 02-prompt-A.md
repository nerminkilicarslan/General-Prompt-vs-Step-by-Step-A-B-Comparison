# Lab 4-2: Designing and Executing Prompt A (General Technique)

## Mission
Design and execute a "General Technique" prompt — all instructions in a single, unified block — to test baseline performance.

## Prompt A (as submitted to the AI)

```
Prepare a 3-day study plan for a student with exams in Math (hard), History (medium),
and English (easy). Total study time is 24 hours across the 3 days. Distribute the
hours fairly according to difficulty, add a 10-minute break after every 50 minutes
of studying, and make sure the third day is only used for review. Give me the full
hour-by-hour schedule.
```

## Executed Output (Prompt A result)

```
3-Day Study Plan

Day 1 (8h): Math 3h, History 3h, English 2h
Day 2 (8h): Math 3h, History 3h, English 2h
Day 3 (8h): Review all subjects, plus a quick look at any remaining
            Math topics that weren't covered yet.

Study in focused sessions and remember to take short breaks between sessions
to stay fresh.
```

## Discussion Point
Observe the risks of "Information Overload" in a single instruction.

**1. When you pack multiple requirements into one paragraph, how do you expect the AI to prioritize them?**
It clearly prioritized *producing a finished-looking table fast* over *honoring the math*. The 3/3/2 split is close to even, not proportional to a hard/medium/easy difficulty weighting — the AI pattern-matched to "a plausible-looking plan" rather than doing the underlying calculation.

**2. In a general prompt, the AI gives you the final result immediately. Do you know how it calculated the study hours or breaks?**
No. There's no visible reasoning for *why* Math got only 1 extra hour over English, and the break rule ("10 min after every 50 min") was never actually converted into a schedule — it's just restated as a vague reminder at the end.

**3. Which specific detail from the scenario is most likely to be "forgotten" by the AI in this single-step approach?**
The **Day-3-is-review-only** rule. The output explicitly leaks new Math content back into Day 3 ("a quick look at any remaining Math topics"), directly violating the constraint — even though the same prompt stated the rule clearly.

## Activity — Fill in the blank
> "Prompt A produced a result that felt **superficially complete but unreliable** because the AI **[Missed]** the specific constraint of **keeping Day 3 strictly review-only, and never showed how the difficulty-weighted hours were actually calculated**."
