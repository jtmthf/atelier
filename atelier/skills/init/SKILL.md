---
name: atelier-init
description: Use at the start of building a new skill stack with atelier. Orients the user, runs ethos discovery, asks four skeleton questions, and writes a scaffolded directory to disk. Triggers on "/atelier:init", "start a new stack", "scaffold my stack", or when the user wants to begin designing a custom skill collection from scratch. Produces an ETHOS.md, a PIPELINE.md stub, a SKILL.md stub per phase, and a .atelier/state.yaml so later stages can resume.
---

# `/atelier:init` — Stages 1–4: orient → ethos → skeleton → emit

This skill covers the whole front half of atelier in one invocation: explain what's happening, discover ethos, ask the four skeleton questions, write the scaffolded directory. It **always** stops after writing the skeleton so the user can inspect the tree on disk before continuing. That is the only place atelier doesn't auto-progress.

**State file:** creates `.atelier/state.yaml` at the end. See `../../references/state-schema.md`.

**Shared references used:** `../../references/ethos-tree.md`, `../../references/post-ethos-questions.md`, `../../references/neutrality.md`.

---

## Stage 1 — Orient (3 sentences, then check for existing state)

Before asking anything, say what you're about to do. Keep it to three sentences. Example:

> "Atelier is going to help you design a stack of Claude skills that reflects how you actually like to work. I'll ask a short discovery tree about your current frustrations and working style, then play back a one-sentence ethos for you to approve or edit, then ask four questions that shape the directory. At the end you'll get a scaffolded tree on disk you can read, edit, or reject before we populate it."

Then offer two paths:

> "Guided (answer each question, see defaults) or express (accept all defaults, confirm the ethos sentence at the end)?"

**Check for prior state.** Look for `.atelier/state.yaml` in the current working directory.

- If it exists and any stage has run, tell the user: "I see an existing atelier state file from <last_updated_at>, last stage `<last_stage>`. Update mode isn't available yet. Want me to pick a different directory, or should we remove the existing stack and start over?" Do not destructively remove without explicit confirmation.
- If it doesn't exist, proceed to Stage 2.

---

## Stage 2 — Ethos discovery

Walk the tree in `../../references/ethos-tree.md` — Q1, conditional Q2, universal Q3–Q6, optional voice question, synthesis.

### Rules

- **One question at a time in guided mode.** Don't batch. The user should feel the tree narrowing.
- **Show canonical options as a numbered list.** Also show "answer in your own words" as a final option.
- **Free-text answers get classified.** If the user answers in prose, delegate to a sub-agent (general-purpose) with the raw answer and the canonical-key list for that question. Ask it to return the closest key(s) and show the mapping to the user for confirmation before storing.
- **Express path.** If the user picked express, ask Q1 (dominant pain) and Q6 (distribution) explicitly — those two can't be defaulted. Everything else defaults from Q1. Show the synthesis for confirmation.

### Sub-agent delegation — classifier

When the user answers in prose, delegate like this:

```
Task: Classify a free-text ethos answer into canonical keys.
Question asked: <verbatim question text>
Canonical options: <bulleted list with keys>
User's answer: <raw free text>

Return:
- primary_key: <most likely canonical key>
- confidence: <low|medium|high>
- alternatives: [<other plausible keys>]
- reasoning: <one sentence>
```

Show the primary_key to the user: "I read that as `<key>` — sound right? (or pick a different option)"

### Synthesis

After Q1–Q6, compose the ethos sentence per the templates in `../../references/ethos-tree.md`. Show it with three options:

- Accept as-is
- Edit wording (keep the keys, change the prose)
- Change an answer (return to a specific Q)

Store `ethos.synthesis` with the approved sentence. Do not proceed until accepted.

### Voice (optional, end of Stage 2)

> "Want to tune how your agent talks — terse, warm, teacher-tone, or 'write like [person]'? Default is skip; you can add it later with `/atelier:extend-voice`."

Store under `voice:` top-level key. Skipping leaves `voice: null`.

---

## Stage 3 — Skeleton questions

Four questions per `../../references/post-ethos-questions.md` §Skeleton questions. Use the `AskUserQuestion` tool where the shape fits (≤4 options, no free text) and fall back to prose where it doesn't. Rationale: skeleton questions are mostly fixed enums, which `AskUserQuestion` renders as a proper picker — much less friction than numbered prose lists. Ethos discovery (Stage 2) stays in prose because its tree is conditional and free-text classified.

In express mode, batch S3-prefix + S4 + migration into a single `AskUserQuestion` call with the ethos-derived defaults shown in each option's `description`. Skip S1/S2 prompts entirely and apply defaults; user can edit stubs on disk after Stage 4.

### S1 — Pipeline template *(prose — 7 options exceeds AskUserQuestion's 4-max)*

Show all seven template options with phases listed. Highlight the default (derived from ethos). User picks one; if Custom, walk through naming phases in prose. Store `skeleton.pipeline_template`.

### S2 — Granularity per phase *(AskUserQuestion, batched)*

One `AskUserQuestion` call per chunk of up to 4 phases. For a 6-phase pipeline that's 2 calls. Each phase becomes one question with two options; put the ethos-derived default into the option's `description` so the user can see which one ethos recommends:

```
{
  question: "Phase `plan` — one rich skill or several focused ones?",
  header: "plan",
  options: [
    { label: "one",     description: "Single skill covers the phase (recommended for your ethos)" },
    { label: "several", description: "2–3 focused skills" }
  ],
  multiSelect: false
}
```

Map `answers["Phase `<name>` — ..."]` → `skeleton.phases[i].granularity`.

### S3 — Identity *(split: prose for name, AskUserQuestion for prefix)*

- **Stack name** — prose. Free text; suggest a seed from ethos.
- **Prefix** — `AskUserQuestion`:

```
{
  question: "Prefix on every skill? Matters if users install multiple stacks side by side.",
  header: "Prefix",
  options: [
    { label: "none",   description: "Skills are `/<stack>:<slug>` — shortest" },
    { label: "match",  description: "Skills are `/<stack>:<stack>-<slug>` — disambiguates" },
    { label: "custom", description: "Pick a short string — you'll type it next" }
  ],
  multiSelect: false
}
```

If the user picks `custom`, follow up in prose to collect the string. Store `skeleton.identity.{stack_name, skill_prefix, prefix_value}`.

### S4 — Distribution target *(AskUserQuestion, confirms Q6)*

```
{
  question: "Confirm distribution target — you said `<q6>` in ethos. This decides which top-level files get written.",
  header: "Distribute",
  options: [
    { label: "just_me",     description: "README + ETHOS + PIPELINE only" },
    { label: "team",        description: "+ LICENSE, CONTRIBUTING" },
    { label: "public",      description: "+ CHANGELOG, issue templates" },
    { label: "marketplace", description: "+ plugin manifest, marketplace metadata" }
  ],
  multiSelect: false
}
```

Mirror into `skeleton.distribution_target`.

### Migration question *(AskUserQuestion, multiSelect)*

```
{
  question: "Bringing in existing assets? Pick all that apply; you'll give paths next.",
  header: "Migrate",
  options: [
    { label: "CLAUDE.md",        description: "Existing project conventions" },
    { label: "prior skills",     description: "A directory of skills to import" },
    { label: "ADRs / glossary",  description: "Architecture decisions, shared vocab" },
    { label: "migrating stack",  description: "Replacing a prior stack wholesale" }
  ],
  multiSelect: true
}
```

Then loop in prose to collect a path per selected category. Store under `existing.*`. Don't read the files here — Stage 5 will.

### Free-text escape hatch

`AskUserQuestion` is multiple-choice only, but the user can still type prose instead of picking. Treat any answer that doesn't match a listed `label` as free text and store it verbatim.

---

## Stage 4 — Skeleton emit

At this point state has: `ethos`, `voice` (or null), `skeleton` (template + phases + granularity + identity + distribution_target), `existing`.

Write the scaffolded directory at `<stack_name>/` in the current working directory.

### Top-level files

Every atelier-generated stack is a Claude Code **plugin wrapped in a local marketplace**, so users install it with `/plugin marketplace add <path>` + `/plugin install <stack>@<stack>`. The outer `<stack_name>/` is the marketplace root; the inner `<stack_name>/<stack_name>/` is the plugin root (holds `plugin.json` and `skills/`). See `../../references/state-schema.md` for the full layout. Phase grouping lives in SKILL.md frontmatter and in PIPELINE.md, not in directory hierarchy.

Path shorthand used below:
- `<marketplace_root>` = `<stack_name>/`
- `<plugin_root>` = `<stack_name>/<stack_name>/`

Always:

- `<marketplace_root>/.claude-plugin/marketplace.json` — marketplace manifest. Required shape:
  ```json
  {
    "name": "<stack_name>",
    "description": "<ethos synthesis sentence>",
    "owner": { "name": "<user-provided name or stack_name>" },
    "plugins": [
      {
        "name": "<stack_name>",
        "description": "<ethos synthesis sentence>",
        "version": "0.1.0",
        "source": "./<stack_name>"
      }
    ]
  }
  ```
  The nested plugin entry uses `source: "./<stack_name>"` (pointing to the inner plugin directory). Omit `owner.email` unless the user gave one.
- `<plugin_root>/.claude-plugin/plugin.json` — plugin manifest. Required fields:
  - `name: <stack_name>` (becomes the slash-command namespace: skills are invoked as `/<stack_name>:<skill-slug>`)
  - `description: <ethos synthesis sentence>`
  - `version: "0.1.0"`
  - `author: { name: <if the user provided one, else omit> }`
  - For `distribution_target >= public`, also populate `license`, `homepage`, `repository`, and `keywords` in both `plugin.json` **and** the mirrored fields in the `marketplace.json` plugin entry. Leave as stubs the user fills in before publishing.
- `<marketplace_root>/README.md` — stub. Title = stack name. One-line description = ethos synthesis sentence. Placeholder "Install" and "Usage" sections marked `<!-- filled in by /atelier:finalize -->`. Lives at the marketplace root because that's what users see when they clone the repo.
- `<plugin_root>/ETHOS.md` — the ethos synthesis sentence as the opening line, followed by the canonical keys as a YAML block. This grounds every downstream stage.
- `<plugin_root>/PIPELINE.md` — stub. Ordered phase list, with "artifact", "skippable", "loopback" rows marked `<!-- filled in by /atelier:populate -->`. The orchestrator reference is marked `<!-- filled in by /atelier:wire -->`.
- `<plugin_root>/skills/` — empty directory that Stage 4 will fill with one subdirectory per skill.

If `distribution_target >= team`:

- `<marketplace_root>/LICENSE` — MIT by default (the team/public/marketplace default from post-ethos-questions).
- `<marketplace_root>/CONTRIBUTING.md` — stub with placeholder "How to propose changes".

If `distribution_target >= public`:

- `<marketplace_root>/CHANGELOG.md` — stub with "Unreleased" heading.
- `<marketplace_root>/.github/ISSUE_TEMPLATE/` — basic bug and feature-request templates.

If `voice` is non-null (user answered the optional voice question):

- `<plugin_root>/VOICE.md` — short style guide derived from the voice keys. The state file's top-level `voice:` keys are authoritative; VOICE.md is a human-readable render of those keys, regenerated whenever the keys change. The full VOICE.md body format lives in `extend-voice/SKILL.md` §Write VOICE.md — reuse that template here. Also set `extensions.voice: "present"` in state so downstream stages can detect that a style guide exists on disk.

### Skill stubs

All skills live at `<plugin_root>/skills/<skill-slug>/SKILL.md`. Phase is metadata (frontmatter + PIPELINE.md), not directory hierarchy — the plugin spec doesn't allow nested skill directories.

For each phase in `skeleton.phases[]`:

- If `granularity=one`, pick one slug for the phase (defaults to the phase name if nothing better fits, e.g. phase `think` → slug `think`).
- If `granularity=several`, pick 2–3 slugs following a likely pattern — e.g., review with several → `security-review`, `correctness-review`, `performance-review`. The user will edit these freely before Stage 5.
- If `skill_prefix` is `match` or a custom string, prepend it to each slug. Note: skills are already namespaced by the plugin manifest name at invocation time (`/<stack_name>:<slug>`), so `skill_prefix=match` produces doubly-namespaced invocations like `/<stack_name>:<stack_name>-<slug>`. Warn the user once if they picked `match` and offer to change to `none`.
- For each slug, write `<plugin_root>/skills/<slug>/SKILL.md` using the stub shape described below.

Slugs must be unique across the whole stack (not just within a phase) since they share the flat `skills/` directory.

Each SKILL.md stub uses `/catalog/_TEMPLATE.md` as its skeleton, with:

- `name:` filled in (prefix + slug)
- `description:` a real, non-empty placeholder sentence so the stub is a valid loadable skill: `"Stub skill awaiting population. Run /atelier:populate to fill this in, or hand-edit."`
- `phase:` filled in
- `skippable: no`, `loopback: no`
- `artifact: ""`, `ethos_affinity: []`, `inputs: []`, `outputs: []`, `depends_on: []`, `blocks: []`
- `version: 0.1`
- Body: a single placeholder paragraph: `"This skill is a stub. Run /atelier:populate to fill it in, or edit it by hand."`

Also initialize `skeleton.phases[<i>].skills` with the slug list for each phase (one slug for `granularity=one`, N slugs for `granularity=several`). This lets Stage 5 know what to populate.

### State file

Write `.atelier/state.yaml` (at the root of the current working directory, **not** inside `<stack_name>/`). Populate all top-level keys as described in `../../references/state-schema.md`. Leave `populate: {}`, `wiring: null`, `extensions: {...: null}`.

Gitignore per distribution — if `just_me`, append `.atelier/` to `<marketplace_root>/.gitignore` (creating the file if needed). If `team|public|marketplace`, do not gitignore.

### Show the tree and exit

Run `tree <stack_name>` (or equivalent with find/ls if `tree` isn't available — fall back to a custom walker). Show the output.

Then say exactly this (adapting the stack name):

> "Scaffold written to `<stack_name>/`. State lives in `.atelier/state.yaml` **in this directory** (`<cwd>`) — run `/atelier:populate` from here, not from inside `<stack_name>/`, so resumption finds the state file. Read the tree, edit anything you want (rename phases, delete stubs, add new ones). When ready, run `/atelier:populate` to fill in each skill one at a time."

**Stop.** Do not auto-progress. The user needs this review pause.

---

## Failure modes and recovery

- **User bails mid-ethos.** The partially-answered ethos should not write state. If they quit before synthesis, nothing persists and re-invoking restarts cleanly.
- **User bails during skeleton questions.** Same — state only gets written at the end of Stage 4.
- **Name collision.** If `<stack_name>/` already exists in the cwd, pause and ask: "A directory named `<stack_name>` already exists. Pick a different name, overwrite (destructive), or cancel."
- **Free-text classifier low confidence.** If the sub-agent returns `confidence: low`, show the top-2 options to the user and ask them to pick manually instead of confirming one guess.
