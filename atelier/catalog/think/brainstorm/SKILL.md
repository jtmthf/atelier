---
name: brainstorm
description: Use when the user wants to explore multiple approaches before committing. Produces an options memo.
phase: think
artifact: docs/ideas/<slug>-options.md
skippable: yes
loopback: no
ethos_affinity:
  - plan_depth=lightweight
  - pain=plan
inputs:
  - a problem statement or reframed idea
outputs:
  - 3–5 distinct approaches with tradeoffs, one recommendation
depends_on: []
blocks:
  - to-prd
  - specify
version: 0.1
---

# Brainstorm

**Purpose.** Generate several genuinely different approaches to the problem, spell out tradeoffs, and recommend one. A divergence gate before convergence.

**When to use.** The user has a problem statement and wants to consider multiple designs before picking. This is the default entry point when planning is "lightweight."

**When NOT to use.** The design space is narrow — the choice is already obvious, or the user has already picked an approach and wants to pressure-test it (use `grill-me` instead).

## Inputs

- Problem statement or reframed idea (from `office-hours` or equivalent).
- Any constraints the user has already committed to.

## Outputs

- `docs/ideas/<slug>-options.md` with: the problem restated, 3–5 approaches (each with a mechanism, a headline tradeoff, and an estimated effort), a recommended option, and an explicit "why not the others" paragraph.

## Steps

1. Generate at least three *meaningfully different* approaches. If two feel like variants of the same idea, replace one.
2. For each approach, sketch: the key mechanism, the core tradeoff, one risk, one hidden benefit.
3. If any approach is obviously dominated, say so and drop it — dominated options are clutter.
4. Pick a recommendation. State why, briefly.
5. Write the memo. End with "change my mind" — the next skill is allowed to override.

## Verification

- At least three approaches listed; no two have the same mechanism.
- The recommendation is justified in plain language.

## Notes

- This skill is deliberately divergent. It should not prematurely converge — if you only see one good option, that's a signal to keep exploring, not to stop.
- Ethos variant: `autonomy=fire` stacks usually pair brainstorm with `specify` so the recommended approach immediately gets a full spec; `autonomy=step` stacks usually pause after brainstorm for user approval.
