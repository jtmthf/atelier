---
name: write-plan
description: Use when the user wants a bite-sized execution plan with verification per step. Produces a checkable plan file.
phase: plan
artifact: docs/plans/<slug>.md
skippable: no
loopback: back to think on scope change
ethos_affinity:
  - plan_depth=lightweight
  - autonomy=feature
  - pain=verification
inputs:
  - PRD or clear problem statement
outputs:
  - numbered plan with per-step actions and verification commands
depends_on: []
blocks:
  - execute-plan
  - subagent-build
version: 0.1
---

# Write Plan

**Purpose.** Produce a plan the agent can execute unattended — bite-sized steps (2–5 minutes each), each with an exact action and an exact verification command.

**When to use.** Scope is fixed (PRD, reframed idea, or filed ticket) and the user wants executable steps, not a design doc.

**When NOT to use.** The scope is still moving — bounce to `grill-me` or `to-prd`. Or the work is large enough that a single plan is untenable — split first into sub-PRDs or issues (`to-issues`).

## Inputs

- A PRD or equivalent scope artifact.
- Optional: ubiquitous-language file, prior ADRs, runbooks.

## Outputs

- `docs/plans/<slug>.md` — numbered steps. Each step has: **action** (1 sentence, imperative), **files touched** (paths), **verification** (exact command), **rollback** (what to undo if verification fails).

## Steps

1. Read the scope artifact. List every change implied by the acceptance criteria.
2. Group changes into bite-sized steps. A step should take 2–5 minutes of agent work and produce one verifiable thing.
3. For each step, write the exact command to verify it (test name, lint command, curl, screenshot diff). "Run the tests" is insufficient — name the test.
4. Order steps so that earlier steps do not depend on later ones. If you must forward-reference, mark the dependency explicitly.
5. Add a final step: "run the full verification suite end-to-end." This is the `verify-done` handoff.

## Verification

- Every step has a named verification command.
- No step exceeds ~5 minutes of agent work (if it does, split it).
- The plan ends with a whole-artifact verification.

## Notes

- The plan is the contract between plan phase and build phase. `execute-plan` and `subagent-build` both read this format.
- Ethos variant: `autonomy=step` stacks pause after each step; `autonomy=batch` pause only at the end.
