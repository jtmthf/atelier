---
name: ubiquitous-language
description: Use when the domain vocabulary matters and drifts. Produces and maintains a glossary of canonical terms.
phase: memory
artifact: docs/ubiquitous-language.md
skippable: yes
loopback: no
ethos_affinity:
  - craft=ddd
  - memory=glossary
  - pain=memory
inputs:
  - existing glossary (if any) + recent specs / PRDs / code
outputs:
  - updated glossary with new terms, flagged ambiguities, deprecated aliases
depends_on: []
blocks: []
version: 0.1
---

# Ubiquitous Language

**Purpose.** Keep a living glossary of the domain terms the team uses, so "order" always means the same thing across code, docs, tickets, and conversations. Flag ambiguities early.

**When to use.** Any project with a domain rich enough to have specialized vocabulary — finance, medical, logistics, games, analytics.

**When NOT to use.** Small projects where every term is an English word with its dictionary meaning.

## Inputs

- Existing glossary file (if one exists).
- Recent PRDs, specs, ADRs, and code written since the last update.
- Ticket titles and review comments from the same window.

## Outputs

- `docs/ubiquitous-language.md` with: term, canonical definition, examples of use, deprecated aliases (with the canonical they resolve to), ambiguities flagged for team decision.

## Steps

1. Read the existing glossary.
2. Scan recent writing for: new terms introduced, old terms used in new ways, aliases for existing terms.
3. For each new or drifted term, propose a canonical definition. Surface conflicts — if "customer" and "account" are used interchangeably, that's a flagged ambiguity, not a silent merge.
4. Mark deprecated aliases with the canonical they map to.
5. Write the updated glossary. Present flagged ambiguities to the user for resolution.

## Verification

- Every term has a definition, an example, and a status (canonical / alias / deprecated).
- Ambiguities are flagged, not silently resolved.

## Notes

- The glossary is a contract. Skills that read or write domain artifacts (`to-prd`, `specify`, `code-review`) should reference it.
- Ethos variant: `craft=ddd` stacks treat the glossary as first-class and run this skill on a schedule; other stacks may treat it as on-demand.
