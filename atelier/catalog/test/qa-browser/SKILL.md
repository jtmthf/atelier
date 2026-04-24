---
name: qa-browser
description: Use when the user wants the running app exercised in a real browser. Produces a QA report with regressions filed.
phase: test
artifact: docs/qa/<slug>-report.md (+ filed issues)
skippable: conditional
skippable_condition: no UI surface touched
loopback: back to build on any blocker
ethos_affinity:
  - codebase=ui
  - pain=verification
inputs:
  - running app URL + seed credentials
outputs:
  - QA report + optionally-filed regression issues
depends_on:
  - execute-plan
blocks:
  - ship
  - land-and-deploy
version: 0.1
---

# QA (Browser)

**Purpose.** Drive the running app in a real browser — click flows, enter data, exercise edge cases — and file anything broken. The last line of defense before ship for UI work.

**When to use.** Any pipeline with a real-browser QA phase. Default for `codebase=ui` ethos.

**When NOT to use.** No UI surface. Use API-level QA (scripted cURL / pytest) instead.

## Inputs

- Running app URL (local, staging, or preview).
- Seed credentials or test-account fixtures.
- The PRD's acceptance criteria — these become the happy-path scripts.
- Known-risk areas from prior retro / learnings file.

## Outputs

- `docs/qa/<slug>-report.md` with: flows exercised, findings (with screenshots + repro), severity, filed issue IDs.
- Optional: filed issues in the team's tracker, one per blocker / recommended finding.

## Steps

1. Open the app. Log in as each relevant persona (admin, end-user, read-only, etc.).
2. Walk the happy paths from acceptance criteria. Screenshot at each success state.
3. Walk the sad paths — invalid input, network failure, permissions denied, empty states. These are where regressions hide.
4. Exercise the recently-changed surfaces specifically (from the diff).
5. File findings: blocker (broken flow), recommended (weird behavior), nit (cosmetic).
6. Write the report. Optionally file issues to the tracker.

## Verification

- Every acceptance criterion has been exercised at least once.
- Every filed issue has a repro: URL, steps, expected, actual, screenshot.

## Notes

- "Real browser" matters. Headless DOM snapshots miss rendering bugs; real-browser drivers catch them.
- Ethos variant: `autonomy=fire` runs this skill unattended and files issues automatically; `autonomy=step` shows each finding to the user first.
