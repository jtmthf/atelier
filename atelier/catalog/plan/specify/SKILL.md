---
name: specify
description: Use when the user wants full spec-driven development. Produces requirements, solution, manifest, and test scenarios.
phase: plan
artifact: docs/specs/<slug>/
skippable: no
loopback: back to think on rejected scope
ethos_affinity:
  - plan_depth=spec
  - autonomy=batch
  - autonomy=fire
  - pain=verification
inputs:
  - a problem statement or PRD
outputs:
  - requirements.md, solution.md, manifest.md, units/, scenarios/
depends_on: []
blocks:
  - execute-plan
  - subagent-build
  - code-review
version: 0.1
---

# Specify

**Purpose.** Produce a full, resumable specification for a feature — enough detail that a fresh agent in a new session can resume execution exactly where a prior one died.

**When to use.** The work is large enough to span sessions, the team expects durable artifacts, or the ethos is explicitly spec-driven. Pair with `subagent-build` for parallel execution.

**When NOT to use.** The work is small enough that a one-page plan (`write-plan`) suffices. Overspec is its own cost.

## Inputs

- Problem statement or reframed idea.
- Existing PRD (if present).
- Ubiquitous-language file (if present).

## Outputs

Under `docs/specs/<slug>/`:

- `requirements.md` — problem, users, goals, non-goals, acceptance criteria.
- `solution.md` — architecture, data model, interfaces, tradeoffs, alternatives rejected.
- `manifest.md` — ordered list of units with dependencies and execution order.
- `units/<n>-<slug>.md` — one file per unit of work, sized for a single subagent session.
- `scenarios/<n>-<slug>.md` — testable scenarios written *before* implementation, used by evaluators.

## Steps

1. Write `requirements.md` (same shape as `to-prd` output).
2. Write `solution.md`. Include at least two alternatives considered and explicitly rejected, with rationale.
3. Decompose into units. Each unit should be self-contained (all inputs listed, all outputs declared) and fit inside one subagent session.
4. Write the manifest — unit dependencies, recommended execution order, parallelism opportunities.
5. Write scenarios *before* implementation. Each scenario is an observable pass / fail the evaluator can check without seeing the implementation.
6. Sanity check: every acceptance criterion maps to at least one scenario; every unit maps to at least one acceptance criterion.

## Verification

- All five artifact classes exist and are non-empty.
- The acceptance-criterion ↔ scenario ↔ unit mapping has no orphans.
- Scenarios were authored before any unit was started (enforce by commit timestamp if needed).

## Notes

- The "scenarios before code" rule is load-bearing. If scenarios are written after implementation, the verification phase loses its blind-evaluation property.
- Ethos variant: `pain=verification` with `verification=blind` requires evaluators to score against scenarios without ever seeing code.
