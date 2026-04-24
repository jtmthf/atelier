---
name: <slug>                     # e.g. code-review, retro
description: Use when <trigger>. Produces <artifact>.  # ≤ 140 chars, "Use when…" phrased
phase: <think|plan|build|review|test|ship|reflect|memory|safety|meta>
artifact: <what this skill writes to disk>
skippable: <yes | no | conditional>
skippable_condition: <free-text condition or null>
loopback: <no | back to <phase> on <signal>>
ethos_affinity:                  # canonical keys that should default this skill "on"
  - <key>                        # e.g. pain=verification, craft=tdd
inputs:
  - <asset_read>                 # path or phase-artifact reference
outputs:
  - <asset_written>
depends_on:                      # other skills that must run first; [] if none
  - <skill-slug>
blocks:                          # skills that should not run before this one; [] if none
  - <skill-slug>
version: 0.1
---

# <Human-readable name>

**Purpose.** One sentence. What this skill exists to do, why it exists, who it helps.

**When to use.** Plain-language triggers — situations, user phrases, pipeline positions.

**When NOT to use.** Adjacent skills and their scope, so the agent picks the right one.

## Inputs

- List each asset this skill reads, with a note on what it takes from it.

## Outputs

- List each asset this skill writes, with its location and format.

## Steps

Numbered, imperative. Each step should be concrete enough that the agent can execute it without further interpretation.

1. …
2. …

## Verification

How the skill (or the orchestrator) confirms the output is good before handoff. If this skill is a verification gate, spell out what "passing" means.

## Notes

- Ethos variants — if this skill behaves differently for `pain=safety` vs `pain=craft`, describe it here.
- Known failure modes.
- Handoff expectations (what the next phase should receive).
