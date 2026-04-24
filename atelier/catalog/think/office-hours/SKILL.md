---
name: office-hours
description: Use when the user has a fuzzy idea that needs first-principles pressure before any planning. Produces a reframed problem statement.
phase: think
artifact: docs/ideas/<slug>-reframed.md
skippable: yes
skippable_condition: user has already produced a PRD or clearly-scoped ticket
loopback: no
ethos_affinity:
  - pain=plan
  - autonomy=step
inputs:
  - conversation context (free-form user description of the idea)
  - optional: links to prior exploration notes
outputs:
  - a single-page reframed problem statement
depends_on: []
blocks:
  - to-prd
  - autoplan
version: 0.1
---

# Office Hours

**Purpose.** Strip a fuzzy idea down to the load-bearing questions before any planning happens. Forces the user to answer "why now?", "why you?", and "what does success look like?" the way a seasoned founder-advisor would.

**When to use.** The user opens with a loose idea ("I want to build X") and expects to jump straight to a plan. This skill pauses that and pressures the idea first.

**When NOT to use.** The problem is already well-framed — a filed ticket, an accepted PRD, or a bug with a clear repro. In those cases, skip to `to-prd` or `write-plan`.

## Inputs

- Free-text description from the user.
- Optional: links to earlier notes, competing products, or user research.

## Outputs

- `docs/ideas/<slug>-reframed.md` — a single page containing: the stated problem, the reframed problem, the test of "done", the first non-obvious risk, and one question the user still cannot answer.

## Steps

1. Ask the user to state the problem in one sentence and the success condition in one sentence.
2. Challenge each noun and verb. "What do you mean by X?" Continue until each term is grounded in a concrete observable.
3. Ask the three founder questions explicitly: *why now?*, *why you?*, *what does success look like?*
4. Surface the most uncomfortable assumption embedded in the problem statement.
5. Write the reframed statement to the output file and read it back to the user for accept / edit.

## Verification

- The output file exists and contains all five required sections.
- The user accepts the reframed statement, or the skill loops from step 2 with the user's edit.

## Notes

- This skill is opinionated about stopping before planning. It will refuse to produce architecture or code suggestions.
- If the user answers "I don't know" to any of the founder questions, that becomes the first risk logged in the output — it's a feature, not a failure.
