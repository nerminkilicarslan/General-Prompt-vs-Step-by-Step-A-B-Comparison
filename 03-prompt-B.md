# Lab 4-3: Designing and Executing Prompt B (Advanced / Step-by-Step Technique)

## Mission
Design and execute an "Advanced Technique" prompt using step-by-step instructions to guide the AI's reasoning process.

## Prompt B (as submitted to the AI)

```
Let's solve this step-by-step. Do not skip ahead — finish each step before starting the next.

Step 1: Assign difficulty weights — Math = 4, History = 3, English = 1 (total = 8).
Use these weights to split the 16 hours available on Days 1–2 proportionally.
Show the calculation.

Step 2: Take the hours from Step 1 and break them into Pomodoro blocks:
50 minutes of study followed by a 10-minute break. Produce an hour-by-hour
schedule for Day 1 and Day 2.

Step 3: Day 3 has 8 hours. Using the SAME weight ratio from Step 1, split
Day 3 into pure review blocks only — no new material is allowed. Show the
calculation again.

Step 4: Combine Steps 1–3 into one final 3-day table.
```

## Executed Output (Prompt B result)

```
STEP 1 — Weighted allocation for Days 1–2 (16 hours total)
Weight sum = 4 + 3 + 1 = 8 → 1 weight unit = 16 ÷ 8 = 2 hours
  Math:    4 × 2h = 8h  → 4h per day
  History: 3 × 2h = 6h  → 3h per day
  English: 1 × 2h = 2h  → 1h per day
Check: 4h + 3h + 1h = 8h/day ✓  (8h × 2 days = 16h ✓)

STEP 2 — Pomodoro schedule (Day 1, same pattern for Day 2)
09:00–09:50  Math (block 1)        09:50–10:00  Break
10:00–10:50  Math (block 2)        10:50–11:00  Break
11:00–11:50  Math (block 3)        11:50–12:00  Break
12:00–12:40  Math (block 4, 40m)   -- 4.0h Math complete
13:00–13:50  History (block 1)     13:50–14:00  Break
14:00–14:50  History (block 2)     14:50–15:00  Break
15:00–15:50  History (block 3)     -- 2.83h ≈ 3h History complete
16:00–16:50  English (block 1)     -- 1h English complete
Total scheduled: 8h study + breaks ✓

STEP 3 — Day 3 review (8 hours, same 4:3:1 ratio)
  Math review:    4h
  History review: 3h
  English review: 1h
(No new topics introduced — confirmed against the constraint.)

STEP 4 — Final combined table
| Day | Math | History | English | Notes |
|---|---|---|---|---|
| Day 1 | 4h (new) | 3h (new) | 1h (new) | Pomodoro blocks, breaks included |
| Day 2 | 4h (new) | 3h (new) | 1h (new) | Pomodoro blocks, breaks included |
| Day 3 | 4h (review) | 3h (review) | 1h (review) | Review only, no new material |
```

## Discussion Point
Guide the AI's "Chain of Thought" by breaking the task into logical milestones.

**1. Instead of asking for a "Plan," try asking the AI to go step-by-step.**
Done above — each step was a mandatory checkpoint before the next could begin.

**2. How does forcing the AI to finish "Step 1" before moving to "Step 2" reduce the chance of mathematical errors?**
Because the 4:3:1 ratio and the 2-hour-per-weight-unit value are computed *once*, explicitly, and then simply reused in Steps 2 and 3. There's no room for the model to silently re-guess the split later on — it's anchored to one verified number.

**3. How does seeing the intermediate steps help you verify if the AI's "Reasoning" is actually correct?**
You can manually check the arithmetic at each checkpoint (e.g. "does 4+3+1 really equal 8h/day?", "does 8h × 2 days really equal 16h?") instead of trusting a final answer with no visible work — exactly the verification that was impossible with Prompt A.

## Activity — Fill in the blank
> "By using Step-by-Step instructions, the AI was able to **show its weighted-hour calculation explicitly and keep Day 3 strictly free of new material**, which was missing in the general approach of Prompt A."
