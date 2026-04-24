---
name: autoplan
description: Use when the user wants a plan reviewed by multiple specialist personas in parallel. Produces a consolidated plan with persona notes.
phase: plan
artifact: docs/plans/<slug>-reviewed.md
skippable: conditional
skippable_condition: single-person stack with distribution=just_me and no persona preferences
loopback: back to plan on rejected review
ethos_affinity:
  - plan_depth=multi_role
  - pain=roles
  - pain=plan
inputs:
  - draft plan (from write-plan) or spec (from specify)
outputs:
  - consolidated plan with per-persona review notes and a synthesis
depends_on:
  - write-plan
blocks:
  - execute-plan
  - subagent-build
version: 0.1
---

# Autoplan

**Purpose.** Fan out the draft plan to several role-specialist reviewers, collect their notes, deduplicate, and synthesize a consolidated plan. Catches problems that a single perspective misses.

**When to use.** The draft plan is ready but the user wants multi-role sign-off: product framing, engineering feasibility, design coherence, developer-experience. Default for `pain=roles` ethos.

**When NOT to use.** Scope is tiny, solo work, or the user has already walked through the plan with a specific human reviewer. Overkill for a one-liner.

## Inputs

- Draft plan or spec from an earlier plan skill.
- Ethos-selected persona roster (typically: product, engineering, design, devex; adjustable).

## Outputs

- `docs/plans/<slug>-reviewed.md` with sections per reviewer, a deduplicated action list, and a one-paragraph synthesis.

## Steps

1. Dispatch each reviewer persona in parallel. Each reviewer sees the same input and returns: concerns, blocking issues, suggested edits, a thumbs-up / thumbs-down.
2. Collect all reviewer outputs. Deduplicate concerns that multiple reviewers raised (that's a stronger signal, not a redundancy).
3. Flag blocking issues — any reviewer's thumbs-down halts the pipeline until resolved.
4. Synthesize. Write a single consolidated action list ordered by severity.
5. Present to the user: accept, edit, or route back to specific reviewers for deeper dives.

## Verification

- Every reviewer returned an outcome (no silent failures).
- All blocking issues are either resolved, deferred with an explicit owner, or explicitly accepted by the user.

## Notes

- Typical personas: **product lead** (is this the right problem?), **eng manager** (is this feasible in the time allotted?), **designer** (does this cohere with existing patterns?), **devex** (is the resulting dev experience boring in the right way?).
- Additional personas by ethos: **security** (`pain=safety`), **data** (`codebase=data`), **SRE** (`end_condition=monitored`).
- Reviewers are *personas*, not people. The output is neutral; the skill should never attribute views to real individuals.
