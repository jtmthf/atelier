---
name: atelier-populate
description: Use after /atelier:init, when the scaffolded stack has skill stubs that need their bodies filled in. Triggers on "/atelier:populate", "fill in the skills", "populate my stack", or when the user wants to continue a partially-built atelier stack. Walks each skill stub in pipeline order, asks a tight set of per-skill questions, and writes the skill body to disk immediately. Resumable — losing the terminal loses no progress.
---

# `/atelier:populate` — Stage 5: fill each skill stub, one at a time

This is the longest stage. It can take hours or days of elapsed time because the user might work through it in sittings. Every per-skill answer persists to state before the next question fires. Ctrl-C is safe; re-invoking resumes from the next stub.

**State file:** reads and writes `.atelier/state.yaml`. See `../../references/state-schema.md`.

**Shared references used:** `../../references/post-ethos-questions.md` §Populate questions, `../../references/catalog-index.md`, `../../references/neutrality.md`.

## Resolving the catalog path

The catalog ships inside the atelier plugin at `../../catalog/` relative to this SKILL.md (i.e., `<plugin-root>/catalog/`). Resolve every catalog reference below against that path.

If the catalog directory is not present (e.g., atelier was installed without the catalog bundle), fall back to "write my own" for every skill and tell the user once at the top of the stage: "No catalog found — all skill bodies will be drafted from your ethos instead of matched against seeded patterns."

---

## Precondition check

Read `.atelier/state.yaml` from the current working directory. If the file is absent, check one level up (common case: user `cd`'d into `<stack_name>/` after init) and if found there, stop with:

> "Found `.atelier/state.yaml` in the parent directory. Run `/atelier:populate` from `<parent-path>`, not from inside the stack directory — state lives alongside `<stack_name>/`, not inside it."

If no state file is found in cwd or parent, stop with:

> "No `.atelier/state.yaml` found. Run `/atelier:init` first to scaffold the directory."

If state exists but `skeleton` is absent or empty, stop with:

> "State file exists but has no skeleton. Re-run `/atelier:init` — the previous scaffold stage didn't complete."

If `skeleton.phases[].skills[]` is empty (no stubs to populate), stop with:

> "Skeleton has no skills listed. Edit `<stack_name>/` to add SKILL.md stubs, or re-run `/atelier:init` — but first tell me what went wrong."

---

## Reconcile the skeleton with disk

Before starting the loop, check disk against state:

1. For every skill slug in `skeleton.phases[].skills[]`, check that `<plugin_root>/skills/<slug>/SKILL.md` exists on disk.
2. For every `<plugin_root>/skills/<slug>/SKILL.md` on disk, check the slug is in state.
3. Flag differences and show the user. Four possible cases per skill:
   - **In state, on disk, body is stub** → queue for population.
   - **In state, on disk, body is edited** (non-stub) → mark `status: edited` in state; skip it in the loop.
   - **In state, missing from disk** → ask the user: "You deleted `<slug>`. Remove from state, or re-create the stub?"
   - **On disk, missing from state** → add to state (user added a new stub); queue for population.

Always defer to disk as the ground truth for presence. State is a bookkeeping tool, not an authority.

---

## The loop

Walk `skeleton.phases[]` in pipeline order, and within each phase walk `phases[i].skills[]` in order. For each skill with `status: stub`:

1. Show context: phase name, skill slug, existing frontmatter.
2. Ask the four populate questions (P1–P4 in `../../references/post-ethos-questions.md`).
3. Fill in the skill body. Write to disk immediately.
4. Set `status: populated`, `populated_at: <now>`. Write state.
5. Ask: "Continue to next skill, or stop here?" Accept "continue" / "go" / "next" / "stop" / "pause".

### P1 — Artifact

Free text. Show phase-keyed suggestions (see post-ethos-questions). Default to the first suggestion; user accepts or types their own.

### P2 — Skippable

`yes` / `no` / `conditional`. If conditional, prompt for condition. Default by ethos: `pain=safety` or `plan_depth=spec` → `no` by default for plan/review/test phases.

Store `populate[slug].skippable` and `populate[slug].skippable_condition` (the free-text condition if `conditional`, otherwise `null`).

### P3 — Loopback

`no` / `back to <phase>` / `retry same`. Default by phase: review phases default to "back to build on failure"; test phases default to "back to build on failure"; everything else default `no`.

Store `populate[slug].loopback` as the selected value (e.g. `"no"` or `"back to build on failure"`).

### P4 — Source + catalog

Three paths:

**(a) Catalog match** — Read `../../references/catalog-index.md` and glob `../../catalog/<phase>/*/SKILL.md` to find candidates for this phase. Rank by ethos-affinity overlap. Show top 3–5 to the user:

> "For this `<phase>` phase, here are catalog patterns that match your ethos:
>
> 1. `<slug>` — <one-line description> (affinity: <keys>)
> 2. `<slug>` — <one-line description>
> ... 
> Or: (i) import from a file, (w) write my own."

User picks a number, `i`, or `w`.

**(b) Import** — Only offered if `existing.prior_skills_dir` is set in state. Show a file picker (list SKILL.md files in that dir). User picks one; its body is copied verbatim into the new skill file. Preserve their frontmatter fields where they conflict, with a comment noting the rewrite. Apply the neutrality rule — strip any references to the source collection's name from the body.

**(c) Write my own** — Delegate to a sub-agent. See "Sub-agent delegation" below.

Store `populate[slug].source_asset` (import path or null) and `populate[slug].catalog_choice` (slug, `"custom"`, or `"import"`).

### Writing the skill body

Once P1–P4 are answered:

- If **catalog match**: read `../../catalog/<phase>/<slug>/SKILL.md`, substitute per-user details (artifact, skippable condition, loopback target, stack-specific names), apply the voice style by reading the top-level `voice:` keys from state (not by re-reading VOICE.md — state is the authority), apply the neutrality rule (strip any inspiration-collection names). Write to `<plugin_root>/skills/<slug>/SKILL.md`.
- If **import**: copy the body, rewrite frontmatter to match the stack's conventions (prefix, phase field), apply voice + neutrality. Write to the target path.
- If **custom**: use the sub-agent's returned body.

In all three cases, preserve the existing stub's frontmatter where the user already filled in anything manually. Never overwrite user edits.

---

## Sub-agent delegation

### When to delegate

- **Per-skill body drafting** when the user chose "write my own." Use general-purpose agent. Context it needs: phase, artifact, skippable/loopback answers, ethos keys, voice keys, `../../catalog/_TEMPLATE.md` for shape, the neutrality rule.
- **Batched per-phase population** when the user says "populate this whole phase with defaults" and granularity is `several`. Delegate one sub-agent per skill in the phase, in parallel, with the same context plus the skill's specific slug. Collect results, apply to disk in order.
- **Migration ingestion** when `existing.migrating_from` is set. Delegate an agent to read the source collection's skills and return a list of "skills to preserve verbatim" vs "skills with a catalog equivalent" vs "skills to drop." Use that list to pre-populate P4 choices across the loop.

### Per-skill drafting prompt (copy-paste template)

```
Draft a SKILL.md body for a user's custom skill stack.

Phase: <phase-name>
Skill slug: <slug>
Artifact produced: <user's P1 answer>
Skippable: <yes|no|conditional — <condition>>
Loopback: <no | back to <phase> on failure | retry>
Ethos keys: <pain=X, autonomy=Y, ...>
Voice: <terse|warm|teach|null>

Template to follow: <absolute path to the atelier plugin's catalog/_TEMPLATE.md>

Rules:
- Never name any existing skill collection (superpowers, gstack, rstack, etc.). Describe patterns, not provenance. See the plugin's `references/neutrality.md` if unsure.
- Keep SKILL.md under 300 lines.
- Frontmatter description must start with "Use when..." and be under 140 chars.
- Body sections: Purpose, When to use, When NOT to use, Inputs, Outputs, Steps, Verification, Notes.
- If ethos includes pain=verification, include an explicit verification gate in the steps.
- If voice is set, match that tone throughout.

Return the full SKILL.md content as a single markdown document with YAML frontmatter.
```

### Parallelism

When running many sub-agents in parallel (e.g., batched per-phase population), dispatch them all in a single message with multiple Agent tool calls. Collect all results before writing to disk; that keeps the writes atomic per phase.

---

## Resumability

- **Write state after every skill.** Not after every phase, not at stage end. After every single answered skill.
- **Re-invoking** reads state, checks `status` on every skill, skips anything `populated`, `rewritten`, or `edited`, and resumes at the next `stub`.
- **User edits.** If a skill on disk has been hand-edited (non-stub body, different from what populate would have written), set `status: edited` and skip it. Detect this by: (a) file modified since last `populated_at`, or (b) body does not match the stub template.
- **User deletes a skill.** Reconcile handles this at the top of the stage (remove from state or re-create).
- **User adds a new stub.** Reconcile handles this too (add to state, queue for population).

---

## After the loop

When every skill is `populated` or `edited`, emit:

> "All skills populated. Run `/atelier:wire` to compose the orchestrator, or reply 'continue' to run it now."

If the user says "continue", hand off to `/atelier:wire` by reading `wire/SKILL.md` and proceeding.

---

## Failure modes

- **Catalog glob returns nothing for a phase.** The user created a custom phase (e.g., `interface`, `specify`) that doesn't exist in the catalog. Fall back to the keyword mapping in `../../references/catalog-index.md` §Gaps. If that fails too, go straight to "write my own" and delegate.
- **Sub-agent returns a body with named inspiration collections.** Re-prompt the sub-agent with: "Your draft mentions `<name>`. Atelier never names inspiration collections. Rewrite using neutral pattern descriptions." Do this once; if it fails again, apply a simple find/replace and note it for the user.
- **Sub-agent timeout.** Save partial state, tell the user which skill is stuck, let them retry or skip.
- **State file mid-write.** Use atomic writes (temp file + rename) so a crash mid-save doesn't corrupt state.
