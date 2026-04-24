---
name: atelier
description: Use when the user wants to build, design, or scaffold their own opinionated "stack" of Claude skills — a coherent collection that encodes their planning ritual, verification posture, memory strategy, safety rails, and craft discipline. Triggers on "build me a skill stack", "design my agent workflow", "I want my own opinionated setup", "help me make a collection of skills", or any conversation where the user is frustrated with generic agents and wants a custom workflow of their own. Also use when the user mentions atelier, a stack, a skill collection, or resuming a previously-started stack-build.
---

# Atelier — the meta-skill for designing a skill stack

Atelier walks a user from blank slate to a shipped collection of Claude skills that reflects *their* working style — their planning rituals, verification gates, memory strategy, safety rails, craft opinions, and voice. It is a staged workflow: the user answers a short discovery tree, then a skeleton is emitted to disk, then each skill in the skeleton is populated, then the pipeline gets wired into an orchestrator, then optional layers (environment, integrations, voice) get added, then the whole thing is finalized and delivered.

Every stage is a separate slash command. Every stage reads and writes a single state file. Every stage is resumable — the user can walk away, come back hours or days later, and continue exactly where they stopped.

## Core principle

**Produce artifacts early, add resolution in layered passes.** Do not interview the user exhaustively before writing anything. Every stage ends with something concrete the user can read, edit, or reject before the next stage runs. The user's reviewing eye is how we stay on track; long question sequences before any artifact exists lose that signal.

## Neutrality

The meta-skill has been shaped by several existing skill collections, but it never names them in anything the user sees. Refer to concepts neutrally ("a planning ritual," "a verification gate," "a multi-role review pattern"), never by the collection they came from. The user's stack is theirs; it is not a re-skin of anyone else's. See `references/neutrality.md` for the full rule.

## Stages and their slash commands

| Stage | Slash command | What it produces |
|-------|---------------|------------------|
| 1–4 | `/atelier:init` | Ethos sentence + scaffolded directory (skeleton) on disk |
| 5 | `/atelier:populate` | Each skill's body, filled in one at a time, resumable |
| 6 | `/atelier:wire` | Orchestrator SKILL.md + filled-in PIPELINE.md |
| 7a | `/atelier:extend-env` | Optional: `project.yaml` with env/tool context |
| 7b | `/atelier:extend-integrations` | Optional: integration hooks for phases that need them |
| 7c | `/atelier:extend-voice` | Optional: shared voice/style guide |
| 8 | `/atelier:finalize` | README, install instructions, commit, validation |

Stages 7a/b/c are all optional and independent. Stages 1–6 and 8 are the spine.

## How to route

When this skill triggers, check for an existing `.atelier/state.yaml` in the current working directory:

- **No state file** → the user is starting fresh. Run `/atelier:init` (read `init/SKILL.md`).
- **State file exists, `skeleton` key populated, some `populate[*].status` still `stub`** → resume populate. Read `populate/SKILL.md`.
- **State file exists, all skills populated, `wiring` key null** → run wire. Read `wire/SKILL.md`.
- **State file exists, wiring complete, user has not run finalize** → offer extend-* layers and finalize. Read the relevant stage's SKILL.md.
- **State file exists, everything complete** → tell the user their stack is done and offer to add an extend-* layer or re-run a stage to refresh it.

If the user invokes a specific slash command directly (`/atelier:wire`, etc.), route straight to that stage regardless of state. The stage skill itself decides whether the state permits the run and fails loudly with a useful message if not ("no skeleton found — run `/atelier:init` first").

## End-of-stage progression

Every stage ends with a prompt of the form: *"Stage N complete. Run `/atelier:<next-stage>` when ready, or reply 'continue' to run it now."* If the user replies "continue" (or an obvious variant — "go", "next", "yes"), auto-progress. Otherwise stop and let them review the artifact.

The exception is `/atelier:init`, which always stops after writing the skeleton so the user can inspect the tree on disk before committing to population.

## Shared reference files

Stage skills read from these as needed. Don't inline them into the body of each stage skill — point at them. Paths below are relative to each stage's SKILL.md (e.g., `skills/init/SKILL.md` → `../../references/...`).

- `../../references/ethos-tree.md` — Q1–Q6 and synthesis templates. Used by `/atelier:init`.
- `../../references/post-ethos-questions.md` — skeleton / workflow / identity / migration questions. Used by `/atelier:init` and `/atelier:wire`.
- `../../references/catalog-index.md` — summary of the seeded catalog at `../../catalog/`, grouped by phase, with ethos affinity keys. Used by `/atelier:populate`.
- `../../references/state-schema.md` — canonical `.atelier/state.yaml` schema, with examples. Used by every stage.
- `../../references/neutrality.md` — the rule about never naming inspiration collections.

## State file location

`.atelier/state.yaml` at the root of the directory the user invokes atelier in. Gitignored by default for `distribution=just me` stacks; committed for `team`, `public`, `marketplace`. The state-schema reference spells out every key.

## Sub-agent usage

Several stages delegate to sub-agents for parallelism or context isolation. The general-purpose agent is sufficient for most of these. Delegate when:

- A stage needs to produce many similar artifacts in parallel (e.g., populating 8 skill bodies).
- A stage needs to reason over a large reference without polluting the main context (e.g., ethos classification of free-text answers).
- A stage needs a fresh perspective (e.g., a reviewer agent that didn't see the authoring conversation).

Stage skills name their specific delegation points.

## Defaults, always

Every question at every stage has a default derived from ethos keys. The express path through atelier is "accept all defaults." Tell users this up front in `/atelier:init`, and make it trivial at every stage — one keystroke, one "accept all" option.

## What atelier is not

- Not an update tool. v1 is additive only. Users who want to modify a populated skill edit its SKILL.md directly and re-run `/atelier:populate` to refresh dependents. A proper `modify` command is future work.
- Not a cross-stack composition engine. Stage 5 can import existing skill content but doesn't wire ongoing dependencies between separately-built stacks.
- Not a linter. Stage 8 offers a validation pass if distribution is public, but internal consistency checking ("every phase in PIPELINE.md has at least one skill") is optional and non-blocking.
