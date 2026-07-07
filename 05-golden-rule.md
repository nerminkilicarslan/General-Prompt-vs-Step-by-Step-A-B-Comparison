# Lab 4-5: Summarizing A/B Usage Criteria & My Own Rule

## Mission
Synthesize the findings to define exactly when to use "General" vs. "Step-by-Step" prompts in future workflows.

## Discussion Point — Criteria for the "Golden Rule"

**1. Prompt A (General):** Suitable for low-stakes, simple requests, or quick brainstorming where format doesn't matter.
- Example from this lab: if I only needed a rough idea of "roughly how should I split 24 hours," Prompt A's speed would have been fine.

**2. Prompt B (Step-by-Step):** Mandatory for multi-stage logic, math/data accuracy, or professional-grade deliverables.
- Example from this lab: the moment the task involved a *weighted* split, a *dependent* break schedule, and a *hard constraint* on Day 3, only Prompt B produced a plan I could actually trust and hand to a real student.

## Activity — My Execution Rule
> "I will use Prompt A when **the task is low-stakes, exploratory, or doesn't involve numbers/dependent constraints — e.g. brainstorming topic ideas**, and Prompt B when **the task involves calculations, multiple dependent steps, or a hard rule that must not be violated — e.g. proportional scheduling, budgeting, or data-accuracy tasks**, to ensure my AI outcomes are always **correct, auditable, and reproducible**."

## Quick Reference Card

| Signal in the request | Use |
|---|---|
| "Just give me some ideas / a rough draft" | Prompt A |
| No numbers, no dependencies between requirements | Prompt A |
| Any math, ratio, budget, or scheduling calculation | Prompt B |
| One requirement depends on the result of another | Prompt B |
| Output will be used professionally / needs to be checked | Prompt B |
| I need to verify *how* the AI got its answer | Prompt B |
