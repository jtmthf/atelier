---
name: execute-plan
description: Use when the user has a written plan and wants the agent to walk it step by step. Produces committed code matching the plan.
phase: build
artifact: (source files + commits + updated plan checkboxes)
skippable: no
loopback: back to plan on failed verification
ethos_affinity:
  - autonomy=feature
  - autonomy=batch
inputs:
  - plan file from write-plan or a spec manifest
outputs:
  - code committed per plan step, with the plan file updated to mark progress
depends_on:
  - write-plan
blocks:
  - verify-done
  - code-review
version: 0.1
---

# Execute Plan

**Purpose.** Walk a plan top-to-bottom, performing each step, verifying each step's named command, and updating the plan file to record progress. The default "build" skill for most pipelines.

**When to use.** A plan or manifest exists and the user wants the agent to do the work. Pair with `write-plan` or `specify` upstream.

**When NOT to use.** No plan exists yet — route back to plan phase. Or the ethos is craft-opinionated and requires `tdd` gating on every behavior — use `tdd` directly.

## Inputs

- `docs/plans/<slug>.md` (from `write-plan`) or `docs/specs/<slug>/manifest.md` (from `specify`).
- Ubiquitous-language file, prior ADRs, runbooks — read-only references.

## Outputs

- One commit per plan step (or per logical grouping if steps are tiny).
- Updated plan file with each step marked done, in-progress, or blocked.

## Steps

1. Read the plan. Confirm every step has a named verification command.
2. For each step in order:
   - Perform the action exactly as described. No improvisation.
   - Run the verification command from a fresh shell. Read the output.
   - If verification passes, update the plan to mark the step complete and commit.
   - If verification fails, halt. Do not proceed to the next step. Either fix in place (one retry) or route back to plan.
3. After the last step, run the whole-artifact verification from the plan's final step.
4. Hand off to the review phase.

## Verification

- Every step is either marked complete with a passing verification, or halted with a recorded failure reason.
- The whole-artifact verification is green.

## Notes

- The halt-on-failure rule is non-negotiable. Plowing through a failing step to "fix it later" is the primary anti-pattern this skill exists to prevent.
- Ethos variant: `autonomy=step` pauses for user approval after each step; `autonomy=batch` or `fire` continues automatically but still halts on verification failure.
