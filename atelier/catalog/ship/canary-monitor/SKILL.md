---
name: canary-monitor
description: Use after a deploy to watch for regressions in a bounded window. Produces a canary report with rollback decision.
phase: ship
artifact: docs/ship/<slug>-canary.md
skippable: conditional
skippable_condition: pipeline end-condition is "deployed" (not "monitored")
loopback: rollback on failing signal
ethos_affinity:
  - end_condition=monitored
  - pain=safety
inputs:
  - deploy artifact ID + monitoring dashboards / error tracking
outputs:
  - canary report + rollback decision (rolled back, held, promoted)
depends_on:
  - land-and-deploy
blocks: []
version: 0.1
---

# Canary Monitor

**Purpose.** Watch the freshly-deployed change for a bounded window. If signals go bad, roll back automatically (or recommend rollback). If signals hold, mark the pipeline fully done.

**When to use.** The pipeline's end condition is "monitored for N minutes." This is the final skill in rigorous pipelines.

**When NOT to use.** End condition is "deployed." This skill is overhead in those stacks.

## Inputs

- Deploy artifact ID from `land-and-deploy`.
- Monitoring dashboard references, error-tracking project key, alerting thresholds.
- Baseline error / latency / traffic profile for comparison.

## Outputs

- `docs/ship/<slug>-canary.md` with: observed signals over the window, deltas vs. baseline, any alerts fired, final decision (rolled back / held / promoted).

## Steps

1. Record baseline metrics at the moment of deploy.
2. At fixed intervals across the window, read current metrics. Compare to baseline.
3. Watch for: error-rate spikes, latency regressions, traffic anomalies, new alert types, user reports in support channels.
4. If any signal crosses threshold: if the ethos permits auto-rollback, roll back; otherwise halt and surface to the user with the evidence and a recommended action.
5. At end of window, if signals are clean, mark the pipeline fully done and append to the ship log.

## Verification

- The window elapsed in full, or a rollback / hold decision is on record before it elapsed.
- Every observed signal is compared against its baseline, not evaluated in isolation.

## Notes

- "Clean signals" can still mean "deployed at low traffic." Note traffic volume in the report so future canaries have a calibrated baseline.
- Ethos variant: `pain=safety` + `autonomy=fire` will auto-rollback; `pain=safety` + `autonomy=step` surfaces and waits.
