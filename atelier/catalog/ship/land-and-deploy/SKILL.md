---
name: land-and-deploy
description: Use when a PR is approved and ready to merge + deploy. Produces a merged PR and a triggered deploy.
phase: ship
artifact: (merged commit + deploy artifact + ship log)
skippable: conditional
skippable_condition: pipeline end-condition is "PR opened" or earlier
loopback: back to build on CI failure
ethos_affinity:
  - end_condition=deployed
  - end_condition=monitored
inputs:
  - PR number + base branch + target environment
outputs:
  - merged commit + ship log entry
depends_on:
  - code-review
  - verify-done
blocks:
  - canary-monitor
version: 0.1
---

# Land and Deploy

**Purpose.** Merge an approved PR, wait for CI on the base branch, and trigger the deploy to the target environment. Records what was shipped, when, and by which pipeline run.

**When to use.** The pipeline's end condition is "deployed" or "monitored." Prior gates (`code-review`, `verify-done`) have passed.

**When NOT to use.** End condition is "PR opened" — the pipeline stops one step earlier and this skill is unused.

## Inputs

- Approved PR (number or URL) with all blocking reviews resolved.
- Target environment name.
- Deploy command / workflow / button defined in team config.

## Outputs

- Merged commit on the base branch.
- Deploy artifact (tag, workflow run, deploy ID) recorded in `docs/ship/<date>-<slug>.md`.

## Steps

1. Re-read the PR. Confirm reviews resolved, CI green on the PR, and no new commits since last verification.
2. Merge. Prefer squash or rebase depending on team convention (read from config, don't guess).
3. Wait for base-branch CI to finish. Do not trigger deploy on a red base branch.
4. Trigger the deploy via the configured command. Record the deploy ID.
5. Append a ship-log entry: what was shipped, when, by which pipeline run, link to the PR and deploy.
6. Hand off to `canary-monitor` if the pipeline has one; otherwise mark the pipeline done.

## Verification

- Merge is clean and base-branch CI is green after the merge.
- Deploy artifact ID is captured in the ship log.

## Notes

- The base-branch CI wait is not optional. Deploying off a red base branch is the largest preventable ship-time outage class.
- Ethos variant: `pain=safety` requires explicit user confirmation between merge and deploy even in batch / fire autonomy.
