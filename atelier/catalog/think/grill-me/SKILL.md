---
name: grill-me
description: Use when the user wants every decision branch resolved before coding starts. Produces a resolved decision tree.
phase: think
artifact: docs/ideas/<slug>-decisions.md
skippable: conditional
skippable_condition: change is under 50 lines or a typo fix
loopback: no
ethos_affinity:
  - plan_depth=socratic
  - pain=plan
  - autonomy=step
inputs:
  - a plan, PRD, design sketch, or rough idea
outputs:
  - a resolved decision tree with every branch answered
depends_on: []
blocks:
  - write-plan
  - specify
version: 0.1
---

# Grill Me

**Purpose.** Interview the user relentlessly until every decision branch in their plan has an answer. Stop silent assumptions from being carried forward into implementation.

**When to use.** The user has a plan or design that *feels* thin — lots of hand-waving around tradeoffs, unresolved "we'll figure it out later" moments. This skill resolves each one before code starts.

**When NOT to use.** The change is mechanical (rename, typo, trivial refactor) or the user explicitly wants fast execution. Use `write-plan` or `execute-plan` instead.

## Inputs

- The current plan, PRD, or design — whatever the user wants grilled.
- The user's appetite for depth ("surface-level", "every branch").

## Outputs

- `docs/ideas/<slug>-decisions.md` — a numbered list of decision points with: question, options considered, choice made, rationale, and a flag for decisions the user deferred.

## Steps

1. Read the input plan. Enumerate every decision point that is unresolved, underspecified, or assumed.
2. Order them by blast radius — decisions that constrain later ones come first.
3. For each, present the options side-by-side (including "do nothing") with honest tradeoffs.
4. Ask the user to pick. Do not accept "whatever you think" — surface your default and ask for confirmation or override.
5. Record each resolved decision and surface unresolved ones as explicit open questions the user owns.
6. End with a summary: total decisions, resolved count, deferred count, blast radius of the deferred ones.

## Verification

- Every decision point in the output has a named owner (user, agent, or "deferred").
- No decision is marked resolved without a recorded rationale.

## Notes

- Deferred decisions are not failures — they're a contract. The next skill (plan or spec) should refuse to proceed if a deferred decision would constrain the work it's about to do.
- Ethos variant: for `plan_depth=spec`, pair this skill with `specify` — grill produces the open questions, spec closes them.
