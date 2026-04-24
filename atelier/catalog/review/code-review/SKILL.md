---
name: code-review
description: Use when a change is ready for review. Produces a consolidated, confidence-scored review with per-dimension findings.
phase: review
artifact: docs/reviews/<pr-or-slug>.md
skippable: conditional
skippable_condition: change is a doc-only edit or a typo fix
loopback: back to build on any blocking finding
ethos_affinity:
  - pain=verification
  - pain=roles
inputs:
  - diff from the current branch vs. base
outputs:
  - review file with findings grouped by severity and dimension
depends_on:
  - execute-plan
blocks:
  - ship
  - land-and-deploy
version: 0.1
---

# Code Review

**Purpose.** Fan out to specialist reviewers along multiple dimensions in parallel — security, correctness, performance, data-migration, tests, maintainability — then consolidate findings and gate the pipeline on blocking issues.

**When to use.** A change is ready to merge. Default review skill for most pipelines.

**When NOT to use.** The change is doc-only, or the team already has a different review gate (in which case this skill should wrap that gate rather than duplicate it).

## Inputs

- Git diff of the current branch vs. the base branch.
- Ubiquitous-language file, runbooks, prior ADRs for context.
- The acceptance criteria from the PRD / spec.

## Outputs

- `docs/reviews/<slug>.md` with: per-dimension findings, severity (blocking, recommended, nit), confidence score, cited line numbers, and a top-level verdict (ship / fix first / rethink).

## Steps

1. Determine which reviewer dimensions apply. Default set: **security**, **correctness**, **performance**, **maintainability**, **tests**. Add dimensions from ethos: **data-migration** (`codebase=data`), **accessibility** (`codebase=ui`), **api-contract** (public API change).
2. Dispatch reviewers in parallel. Each reviewer sees the diff and returns findings with severity and confidence.
3. Deduplicate findings that multiple reviewers raised (stronger signal, keep one copy with reviewers listed).
4. Rank by severity. Blocking findings halt the pipeline. Recommended findings are fixed if the user accepts. Nits are logged but don't block.
5. Write the consolidated review file and present the top-level verdict.

## Verification

- Every blocking finding has a cited line number and a suggested fix.
- Every finding has a confidence score — low-confidence findings get flagged as such so the user can discount them.

## Notes

- Reviewer dimensions are neutral (by concern, not by person). Never attribute review opinions to real named individuals.
- Ethos variant: `verification=cross_model` pairs this skill with `cross-model-review` — the cross-model pass runs independently and its findings merge into the consolidated review with a clear "other-model" attribution.
