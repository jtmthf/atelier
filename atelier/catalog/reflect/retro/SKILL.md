---
name: retro
description: Use at the end of a sprint, week, or shipped feature. Produces a retro note with carry-forward items.
phase: reflect
artifact: docs/retros/<date>.md
skippable: yes
loopback: no
ethos_affinity:
  - pain=memory
  - distribution≥team
inputs:
  - recent ship log + commit history + prior retro
outputs:
  - retro note with went-well, went-poorly, changes, carry-forward
depends_on:
  - land-and-deploy
blocks: []
version: 0.1
---

# Retro

**Purpose.** Step back at a natural cadence (weekly, sprint, post-ship) and record what worked, what didn't, and what changes. Feeds the memory layer so patterns compound.

**When to use.** End of a sprint, end of a feature, or on a schedule. Default for any distribution ≥ team.

**When NOT to use.** Solo vibe-coding on throwaway work. The retro-to-value ratio isn't there.

## Inputs

- Ship log since last retro.
- Commit history + merged PR titles.
- Prior retro (for carry-forward items).
- Any filed learnings since last retro.

## Outputs

- `docs/retros/<date>.md` with: what shipped, what went well, what went poorly, concrete changes to try, carry-forward items not yet resolved.

## Steps

1. Read the ship log and commit history since the last retro.
2. Group into themes: shipped features, defects caught late, repeated friction.
3. Answer, honestly: what worked this cycle? What didn't? Why?
4. For each "didn't work," propose one concrete change — something specific, not aspirational.
5. Carry forward open items from the prior retro that still aren't resolved. If an item has carried forward three retros in a row, it's probably the wrong item — say so.

## Verification

- Every "change to try" is specific enough that the next retro can check whether it was tried.
- Carry-forward items from the previous retro are either closed, carried with a note, or explicitly abandoned.

## Notes

- Do not write aspirational retros. "We should communicate better" is not a change. "We should add a `#ship` channel post per deploy" is.
- Ethos variant: `pain=memory` stacks pipe retro findings directly into the decision-ledger or learnings store.
