---
name: cross-model-review
description: Use when the user wants an independent second opinion from a different model. Produces an outside-model review attached to the main review.
phase: review
artifact: docs/reviews/<slug>-second-opinion.md
skippable: yes
skippable_condition: the change is small and in-model confidence is high
loopback: back to build on blocking finding
ethos_affinity:
  - verification=cross_model
  - pain=verification
inputs:
  - diff + context (same inputs as code-review)
outputs:
  - outside-model review with findings and agree/disagree log
depends_on: []
blocks:
  - ship
  - land-and-deploy
version: 0.1
---

# Cross-Model Review

**Purpose.** Run a second, independent review using a different model. The independence matters — if both reviews come from the same model, correlated errors survive.

**When to use.** High-stakes changes, data-sensitive code, or any time the ethos explicitly asks for cross-model verification.

**When NOT to use.** Low-stakes work where the cost (latency, spend) outweighs the risk reduction.

## Inputs

- Same inputs as `code-review` — diff, context, acceptance criteria.
- Config naming the outside-model provider and any rate limits.

## Outputs

- `docs/reviews/<slug>-second-opinion.md` with: the outside model's findings, an agree/disagree log comparing them to `code-review`'s findings, a short synthesis.

## Steps

1. Send the same inputs used by `code-review` to the outside model with the same reviewer brief.
2. Receive the findings. Do not filter — let them stand.
3. Compare to the in-model review: for each finding, mark **agreed** (both flagged it), **in-model-only**, or **outside-only**.
4. The outside-only findings are the value here. Surface them prominently.
5. If the two reviews disagree on severity, the synthesis notes the disagreement but does not resolve it — the user decides.

## Verification

- The outside-model review exists and is attributed correctly in the synthesis.
- No silent substitution — if the outside model failed or timed out, the skill marks itself unavailable rather than silently falling back to the in-model view.

## Notes

- This skill is *not* a tiebreaker. Two reviews is not a vote. The user adjudicates disagreements.
- Ethos variant: `codebase=data` combines this skill with a schema-aware review that also runs independently.
