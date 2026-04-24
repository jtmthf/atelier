---
name: atelier-wire
description: Use after /atelier:populate, when all skills in the stack have bodies and it's time to compose them into a pipeline orchestrator. Triggers on "/atelier:wire", "wire up my stack", "create the orchestrator", or when the user has populated skills and needs the control flow connecting them. Produces an orchestrator SKILL.md and fills in PIPELINE.md with pause points, triggers, end conditions, and parallelism.
---

# `/atelier:wire` — Stage 6: compose the orchestrator

Sequencing was fixed in `/atelier:init`. Per-skill hooks were captured in `/atelier:populate`. This stage asks only the questions that are *genuinely global* — where the pipeline pauses for user approval, what starts a run, what ends it, how much runs in parallel — and then writes the orchestrator skill and finalizes PIPELINE.md.

**State file:** reads and writes `.atelier/state.yaml`. See `../../references/state-schema.md`.

**Shared references used:** `../../references/post-ethos-questions.md` §Wiring questions, `../../references/neutrality.md`.

---

## Precondition check

Read `.atelier/state.yaml`. Require:

- `skeleton` populated (else: "Run `/atelier:init` first.").
- All `populate[*].status` in {`populated`, `edited`}. If any are `stub`: "You have `<N>` skills still unpopulated. Run `/atelier:populate` first, or reply 'proceed' to wire a partial pipeline (those skills will be skipped in the orchestrator)."

If the user proceeds with stubs, exclude those skills from the orchestrator's phase-chain but keep them in PIPELINE.md marked as "(unpopulated — fill in later)".

---

## The four wiring questions

Show a compact "here's the default wiring, edit what you want" screen first. Defaults come from ethos per `../../references/post-ethos-questions.md`.

### W1 — Handoff pauses

Render a visual chain using phase slugs:

```
think → [pause? N] → plan → [pause? Y] → build → [pause? N] → review → [pause? Y] → ship
```

Defaults by autonomy:

- `step` → pause at every boundary.
- `feature` → pause after plan and after review.
- `batch` → pause only before ship.
- `fire` → no pauses anywhere.

User can flip any individual toggle. Store `wiring.pauses` as a list of `{from, to, pause}`.

### W2 — Trigger (multi-select)

What starts a run? `prompt` / `ticket` / `pr` / `signal` / `schedule`. Default `[prompt]`. Store `wiring.trigger[]`.

### W3 — End condition (single-select)

What counts as done-for-real? `committed` / `pr_opened` / `merged` / `deployed` / `monitored` / `explicit`. Default `pr_opened`. Store `wiring.end_condition`.

### W4 — Parallelism (single-select)

`serial` / `within_phase` / `across_phase`. Default by autonomy (see post-ethos-questions). Store `wiring.parallelism`.

---

## Emit the orchestrator

Write the orchestrator as a skill at `<plugin_root>/skills/orchestrator/SKILL.md` (or `<plugin_root>/skills/<prefix>-orchestrator/SKILL.md` if a prefix is set). Also write `<plugin_root>/ORCHESTRATOR.md` as a human-readable pipeline summary that links to the orchestrator skill. Structure for the skill:

```markdown
---
name: <prefix>orchestrator
description: Use to run the <stack_name> pipeline end-to-end from <trigger>. Triggers on <stack-specific trigger phrases>. Runs <ethos synthesis sentence>.
---

# <Stack name> — Orchestrator

<Ethos synthesis sentence as the opening paragraph.>

## Trigger

This pipeline starts when:
<bulleted list of wiring.trigger keys rendered in prose>

## Phases

<Ordered phase list with, for each:
  - Phase name
  - Skills it runs (from skeleton.phases[i].skills, excluding status=stub if user proceeded without all populated)
  - Artifact produced (from populate[*].artifact)
  - Loopback if any
  - "Pause for approval" marker if the preceding boundary has pause=true>

## Parallelism

<Describe wiring.parallelism in prose>:
  - serial → "Runs one phase at a time, one task at a time."
  - within_phase → "Within any phase, independent skills run in parallel."
  - across_phase → "Independent work can progress across phases simultaneously."

## Done condition

<Describe wiring.end_condition in prose>.

## How to invoke

A user says: `<example prompt>` — or creates a matching trigger — and the orchestrator walks the phases above. When it reaches a pause marker, it surfaces the current artifact and waits for approval before continuing.
```

**Neutrality check.** The orchestrator body must not name any inspiration collection. If you catch yourself referencing "superpowers-style" or similar, stop — describe the pattern neutrally.

## Fill in PIPELINE.md

Update `<plugin_root>/PIPELINE.md` — the stub `/atelier:init` wrote. Replace all `<!-- filled in by /atelier:wire -->` markers with real content:

- Orchestrator reference: link to the ORCHESTRATOR.md / orchestrator SKILL.md path.
- Phase table: one row per phase with columns `phase | skills | artifact | skippable | loopback | pause-before`. Pull values from `populate[]` and `wiring.pauses[]`.
- Trigger and done-condition sections rendered in prose.
- Parallelism section rendered in prose.

Everything `/atelier:populate` already filled should be preserved.

---

## Sub-agent delegation (optional)

For larger stacks (say, 12+ populated skills across 8+ phases), composing the orchestrator body is a lot of prose. Option to delegate:

```
Task: Compose an orchestrator SKILL.md body from a wired state.
Input: <JSON blob of wiring + skeleton.phases + populate[]>
Rules:
- Never name any existing skill collection.
- Match the voice described at voice=<keys>.
- Keep the body tight — under 200 lines.
- Follow the structure described in atelier/wire/SKILL.md §Emit the orchestrator.
Return: full orchestrator SKILL.md as markdown.
```

Small stacks (≤ 6 phases) don't need delegation — compose inline.

---

## End-of-stage prompt

Once ORCHESTRATOR.md and PIPELINE.md are written:

> "Pipeline wired. What's next?
>  - `/atelier:extend-env` — tailor skills to a specific language/framework.
>  - `/atelier:extend-integrations` — add hooks for issue tracking, Slack, observability, etc.
>  - `/atelier:extend-voice` — set a shared voice style (if you haven't already).
>  - `/atelier:finalize` — write README, install instructions, commit, and deliver.
>
> Or reply 'finalize' to skip the extensions and ship it."

If the user says `finalize` or `skip`, hand off to `finalize/SKILL.md`. If they name an extend-*, hand off to that stage. Otherwise stop.

---

## Failure modes

- **Pipeline has zero pauses and `autonomy != fire`.** Warn the user: "You have no approval pauses and an autonomy level that normally includes them. Are you sure?" Accept their answer.
- **End condition implies a phase that isn't in the pipeline.** E.g., `end_condition=deployed` but no ship phase. Warn and ask whether to add a ship phase (back to `/atelier:init` custom-phase path) or lower the end condition.
- **Trigger includes `ticket` or `pr` but no integration configured.** Note: "This trigger needs an integration configured. Run `/atelier:extend-integrations` after wiring, or leave the trigger as 'when user invokes this by hand'."
