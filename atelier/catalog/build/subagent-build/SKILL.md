---
name: subagent-build
description: Use when the user wants plan units executed by fresh subagents with independent verification. Produces code per unit with spec + quality reviews.
phase: build
artifact: (source + commits + per-unit review notes)
skippable: conditional
skippable_condition: work is too small to justify subagent overhead (< 1 unit)
loopback: back to plan on spec-review failure
ethos_affinity:
  - autonomy=batch
  - autonomy=fire
  - pain=verification
inputs:
  - spec manifest from specify, or plan with units from write-plan
outputs:
  - code per unit, spec-compliance review, code-quality review
depends_on:
  - specify
blocks:
  - verify-done
  - code-review
version: 0.1
---

# Subagent Build

**Purpose.** Dispatch each plan unit to a fresh subagent with isolated context, then run two review passes: first spec compliance, then code quality. Designed for multi-hour autonomous runs where a single long-running context would drift.

**When to use.** The plan has independent units, the ethos accepts fire-and-forget or batch autonomy, and the verification posture demands blind review.

**When NOT to use.** Work is sequential and small. Or the user wants to watch every step — use `execute-plan` with `autonomy=step` instead.

## Inputs

- Spec manifest (from `specify`) or unitized plan (from `write-plan`).
- Ethos-selected evaluators for the two review passes.

## Outputs

- Per unit: a branch (or worktree) with commits, a spec-compliance review note, a code-quality review note.
- A final merge proposal listing passing and failing units.

## Steps

1. For each unit in the manifest, dispatch a fresh subagent with only the unit's input artifact. The subagent does not see the rest of the stack's conversation or other units' code.
2. The subagent executes the unit — writes code, runs local tests, commits.
3. Spec-compliance review (fresh subagent, sees scenarios + the unit's code): does this satisfy the scenarios written before implementation?
4. Code-quality review (fresh subagent, sees only the code): is this code understandable, tested, and maintainable?
5. Aggregate. Units passing both reviews are candidates to merge; failing units return to plan phase with the review notes as inputs.

## Verification

- Each merged unit has two passing reviews.
- No unit is merged without its scenarios passing from the blind evaluator.

## Notes

- The blind-evaluation property requires the spec-compliance reviewer to never see the conversation that produced the code. If you short-circuit this, you lose the property.
- Parallelism: units with no shared inputs can execute in parallel. The orchestrator picks the order from the manifest's dependency graph.
- Ethos variant: `pain=safety` stacks usually add a pre-merge human-approval gate even in fire-and-forget mode.
