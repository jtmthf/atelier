---
name: decision-ledger
description: Use when an architectural / product decision is made. Produces a dated ledger entry with rationale and alternatives.
phase: memory
artifact: docs/decisions/<n>-<slug>.md
skippable: yes
loopback: no
ethos_affinity:
  - memory=decision_ledger
  - pain=memory
  - distribution≥team
inputs:
  - the decision + context + alternatives considered
outputs:
  - ADR-style ledger entry, numbered, dated
depends_on: []
blocks: []
version: 0.1
---

# Decision Ledger

**Purpose.** Record architectural and product decisions as they're made, with rationale and rejected alternatives, so future contributors (and agents) don't re-litigate them.

**When to use.** A decision of consequence gets made — choice of technology, API contract, data model, deployment pattern, naming convention at the team level.

**When NOT to use.** Implementation details that can be re-derived from reading the code. Ledgers are for choices that are *not* recoverable from source.

## Inputs

- The decision in one sentence.
- The forces that made it the right choice (constraints, user needs, prior art).
- The alternatives considered and why they lost.

## Outputs

- `docs/decisions/<n>-<slug>.md` numbered ADR-style. Standard sections: **context**, **decision**, **alternatives**, **consequences**, **status** (proposed / accepted / superseded).

## Steps

1. Write the context. What was happening; what was the pressure.
2. Write the decision in one sentence. Crisp. No hedging.
3. List the alternatives. For each, one sentence on why it was rejected.
4. Write the consequences — both positive and negative. The negative consequences are the ones future readers need to see.
5. Status starts as "proposed" until the team confirms.
6. Assign a number (sequential). Commit.

## Verification

- All sections non-empty.
- At least one alternative listed (a decision with no alternative considered is a signal the problem wasn't explored).

## Notes

- Supersession is a link, not a deletion. When a later ADR replaces this one, both files stay; the later one says "supersedes N" and the earlier one says "superseded by M."
- Ethos variant: `distribution=just_me` can use a single flat file instead of numbered ADR files. The pattern matters more than the filesystem shape.
