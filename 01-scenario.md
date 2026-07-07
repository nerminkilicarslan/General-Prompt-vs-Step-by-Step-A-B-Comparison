# Lab 4-1: Understanding the Task and Scenario

## Mission
Analyze a task scenario that requires multiple logical stages to identify why a single instruction might fail.

## The Scenario
> A student has 3 exams in 3 days: **Math (hard)**, **History (medium)**, **English (easy)**.
> They have exactly **24 hours** of total study time to split across the 3 days.
> Requirements:
> 1. Hours per subject must be distributed **proportionally to difficulty**, not evenly.
> 2. Every **50 minutes of study** must be followed by a **10-minute break** (Pomodoro-style).
> 3. **Day 3 must be review-only** — no new material is allowed on the final day.

## Discussion Point
Deconstruct the task into its "Hidden Steps" before prompting.

**1. What are the 3–4 distinct logical steps the AI must take to complete this task successfully?**
- Step 1: Assign a difficulty **weight** to each subject (e.g. Math = 4, History = 3, English = 1) and use it to split the *new-material* hours (Days 1–2 = 16h) proportionally.
- Step 2: Convert each subject's raw hours into a **Pomodoro schedule** (50 min study / 10 min break blocks) with real clock times.
- Step 3: Take Day 3's 8 hours and redistribute them as **pure review**, using the *same* weight ratio, with zero new content.
- Step 4: Assemble everything into one final day-by-day table.

**2. If we give all instructions at once, at which specific step is the AI most likely to make a calculation or reasoning error?**
- **Step 1**, the weighted allocation. Once this ratio is wrong (or skipped in favor of an even split), every later step — the break schedule and the review-day split — inherits the same error.

**3. Does Step 2 of this task depend on the result of Step 1? How does this influence your prompt design?**
- Yes — completely. You can't build a Pomodoro block schedule until you know *how many hours per subject* you're scheduling. This dependency is exactly why a step-by-step prompt should compute Step 1 explicitly and *show the numbers* before moving on, rather than asking for everything "at once."

## Activity — Fill in the blank
> "To solve this task perfectly, the AI must first **calculate the difficulty-weighted hour split for Days 1–2**, then **lay those hours out into 50/10-minute Pomodoro blocks with real times**, and finally **redistribute Day 3 as review-only using the same weight ratio**."
