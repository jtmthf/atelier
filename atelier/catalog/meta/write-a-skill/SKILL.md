---
name: write-a-skill
description: Use when the user wants to author a new skill from scratch. Produces a well-structured SKILL.md in the right phase folder.
phase: meta
artifact: catalog/<phase>/<slug>/SKILL.md (or the stack's skill directory)
skippable: yes
loopback: no
ethos_affinity:
  - distribution=public
  - distribution=marketplace
inputs:
  - the user's description of the skill they want
  - existing catalog / stack layout for placement
outputs:
  - a SKILL.md that matches the template shape and trigger conventions
depends_on: []
blocks: []
version: 0.1
---

# Write a Skill

**Purpose.** Walk the user through authoring a new skill — trigger, inputs, outputs, steps, verification — producing a SKILL.md that fits the stack's template and trigger conventions.

**When to use.** The user has a new skill in mind that the catalog doesn't cover. Also the entry point for the "write my own" path where the user declines the default catalog entirely.

**When NOT to use.** A catalog entry already covers the need — route there instead. Or the user wants to modify an existing skill — use the update flow, not the authoring flow.

## Inputs

- Plain-language description of what the skill should do and when it should trigger.
- The stack's catalog shape (so placement and prefix match).

## Outputs

- A new SKILL.md at `catalog/<phase>/<slug>/SKILL.md` (or the equivalent per the stack) with: frontmatter (name, description, phase, artifact, skippable, loopback, ethos_affinity, inputs, outputs), a body with purpose / when to use / when not to use / inputs / outputs / steps / verification / notes.

## Steps

1. Ask: **what problem is this skill for?** Get a one-sentence answer. This becomes the purpose.
2. Ask: **when should it trigger?** Get the "Use when…" phrase. This becomes the description and the primary trigger.
3. Ask: **when should it not trigger?** Surface adjacent skills that compete. This becomes the "When NOT to use" section and prevents mis-routing.
4. Walk inputs and outputs. Be concrete — name files and formats, not categories.
5. Draft the steps. Keep each step imperative and bounded.
6. Draft the verification. If the skill has no verification, ask whether it should — most should.
7. Pick a phase. If none fits, either extend the pipeline or mark the skill `phase=meta`.
8. Write the file. Read it back to the user for accept / edit.

## Verification

- Frontmatter passes schema validation (required fields present, enums in range).
- The "When to use" trigger is *specific* — not "use for X-adjacent work" but "use when X happens."
- At least one other skill is named in "When NOT to use" (forces the author to think about routing).

## Notes

- A skill with no verification step and no adjacent-skill disambiguation is a smell. Push back on both.
- Ethos variant: this skill is always available. It's the safety net for "the catalog doesn't cover what I need."
