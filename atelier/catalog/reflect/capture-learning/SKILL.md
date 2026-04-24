---
name: capture-learning
description: Use when a non-obvious problem just got solved. Produces a searchable learning entry so it doesn't need to be relearned.
phase: reflect
artifact: docs/learnings/<slug>.md (or a structured JSONL row)
skippable: yes
loopback: no
ethos_affinity:
  - pain=memory
  - memory=solved_problems
inputs:
  - the problem + the fix + the diff (if applicable)
outputs:
  - learning entry with tags, context, fix, and prevention hint
depends_on: []
blocks: []
version: 0.1
---

# Capture Learning

**Purpose.** When a non-obvious problem gets solved, the solution becomes searchable precedent. Future you (or a future agent) queries this store and recovers the fix instead of relearning it.

**When to use.** Any time the fix took more than ~30 minutes of investigation, was counter-intuitive, or touched an area the team forgets easily (timezone math, auth edge cases, migration ordering).

**When NOT to use.** Trivial fixes, cosmetic tweaks, or fixes that are already documented in the code as comments or in the ADR archive.

## Inputs

- The problem as it was first observed (symptom, repro).
- The fix that worked.
- Optional: diff, stack trace, related tickets.

## Outputs

- `docs/learnings/<slug>.md` — or a row in a structured store — with: tags, context, symptom, root cause, fix, prevention hint, date.

## Steps

1. Write the symptom as the user / observer would see it, in plain language. Future-you will search by symptom.
2. Write the root cause once, precisely.
3. Write the fix — not the diff, the *reasoning*. The diff is in git; the reasoning isn't.
4. Add a prevention hint: "next time you see X, remember Y." This is what makes the entry valuable on recall.
5. Tag with domain + surface + category (e.g. `auth`, `token-refresh`, `race-condition`). Tags are how future queries find this.
6. Commit the file (or append to the store).

## Verification

- Every required field is present.
- At least two tags; at least one symptom-phrased sentence (so search by symptom works).

## Notes

- Learnings are write-once. If a later fix supersedes this one, add a new learning and link it from here; don't overwrite.
- Ethos variant: `memory=decision_ledger` stacks should pair this skill with `decision-ledger` — learnings capture *solved problems*; the ledger captures *decisions made*. They're complementary, not duplicates.
