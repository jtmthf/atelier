---
name: to-prd
description: Use when the user has enough context to write a PRD. Produces a short, decision-ready product requirements doc.
phase: plan
artifact: docs/prd/<slug>.md
skippable: conditional
skippable_condition: this is bug-fix / maintenance work, or a PRD already exists
loopback: back to think on rejected scope
ethos_affinity:
  - plan_depth=lightweight
  - pain=plan
inputs:
  - reframed idea or options memo
outputs:
  - a PRD with problem, goals, non-goals, acceptance criteria, out-of-scope
depends_on:
  - office-hours
blocks:
  - to-issues
  - write-plan
version: 0.1
---

# To PRD

**Purpose.** Turn a reframed idea into a short, decision-ready product requirements document that the rest of the pipeline can treat as authoritative.

**When to use.** Scope is understood, the user wants a durable artifact that survives session boundaries and is readable by humans who weren't in the brainstorm.

**When NOT to use.** The work is mechanical (refactor, rename, dependency bump) — use `write-plan` instead. Or the team already has a PRD format this skill would overwrite — adapt the skill to reference the existing template, don't duplicate it.

## Inputs

- Reframed problem statement (from `office-hours`).
- Optional: options memo (from `brainstorm`).
- Optional: existing ubiquitous-language file.

## Outputs

- `docs/prd/<slug>.md` with: problem, user, goals, non-goals, acceptance criteria (numbered), out-of-scope, open questions.

## Steps

1. Pull the problem and reframed success condition from inputs.
2. Name the user(s) explicitly. "Everyone" is not a user.
3. Write goals as outcomes, not features. Each goal becomes a numbered acceptance criterion later.
4. Write non-goals and out-of-scope — these prevent scope creep in the build phase.
5. List acceptance criteria. Each must be observable. "Fast" is not observable; "P95 under 200ms" is.
6. List open questions. If any open question would block build, stop and route back to `grill-me`.

## Verification

- Every acceptance criterion is observable (measurable, demoable, or checkable).
- No open question blocks build — or if it does, the skill surfaces it and halts before handoff.

## Notes

- Keep it short. A PRD over two pages is a signal the problem is still under-reframed.
- Ethos variant: `distribution≥team` stacks should include a "stakeholders" section; `just me` stacks can skip it.
