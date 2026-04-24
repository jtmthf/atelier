---
name: design-review
description: Use when UI changes need visual QA. Produces a design-review memo with cited screenshots.
phase: review
artifact: docs/reviews/<slug>-design.md
skippable: conditional
skippable_condition: change is backend-only with no visible UI surface
loopback: back to build on spacing / hierarchy / a11y blocker
ethos_affinity:
  - codebase=ui
  - pain=verification
inputs:
  - running app + the diff that touched UI files
outputs:
  - review memo with annotated screenshots and severity-ranked findings
depends_on:
  - execute-plan
blocks:
  - ship
  - land-and-deploy
version: 0.1
---

# Design Review

**Purpose.** Walk the running UI, compare against design intent, and file visual / hierarchical / accessibility findings. Catches regressions that unit tests can't see.

**When to use.** Any change that touches rendered UI, even indirectly. Default for `codebase=ui` ethos.

**When NOT to use.** Backend-only change with no UI surface. Then this skill is pure overhead.

## Inputs

- The running app (via a real browser or headless automation).
- The diff (to know which screens to revisit).
- Design references — system tokens, Figma links, style guide — if available.

## Outputs

- `docs/reviews/<slug>-design.md` with annotated screenshots, findings grouped by severity, and a top-level verdict.

## Steps

1. Enumerate the screens / components affected by the diff.
2. For each, capture a screenshot of the current state and the previous state (or the design reference).
3. Check, in this order: **content** (copy is right), **layout** (spacing, alignment), **hierarchy** (primary action is primary), **state coverage** (hover, focus, empty, error, loading), **responsiveness** (at least two widths), **accessibility** (contrast, focus order, screen-reader labels).
4. File findings with cited screenshots. Severity: **blocking** (broken layout, unreadable contrast), **recommended** (hierarchy issue, inconsistent spacing), **nit** (taste-level).
5. Verdict.

## Verification

- Every screen in the diff was visited.
- Every finding has a screenshot or DOM snippet proving it.

## Notes

- Accessibility is not a nit — contrast failures and keyboard-navigation bugs are blocking by default.
- Ethos variant: `pain=craft` + design-first pipelines tend to run this skill earlier (in-phase with build) rather than later.
