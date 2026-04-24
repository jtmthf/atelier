# Post-ethos questions — reference for `/atelier:init` (skeleton) and `/atelier:wire` (wiring)

Condensed from `POST-ETHOS-QUESTIONS.md` at the repo root. Each question below lists its canonical-key output and which stage owns it. Every question has a default derived from ethos; the express path is "accept all defaults."

---

## Skeleton questions — asked by `/atelier:init` after ethos synthesis

These four questions fully determine the scaffolded directory.

### S1 — Pipeline template (single-select)

> "Most stacks move through a pipeline. Pick the closest shape; we'll customize."

| Template | Phases | Default for |
|----------|--------|-------------|
| Minimal | describe → build → ship | `autonomy=fire`, greenfield prototypes |
| Lean | brainstorm → plan → build → test → ship | `autonomy=batch` |
| Standard | think → plan → build → review → test → ship → reflect | `pain=plan`, `pain=roles`, most cases |
| Rigorous | research → specify → plan → implement → review → test → qa → ship → monitor → retrospect | `pain=verification`, `pain=safety`, `codebase=data` |
| Loop-based | red → green → refactor | `craft=tdd` |
| Design-first | explore → design → interface → implement → review → ship | `codebase=ui`, `craft=vertical_slice` or `deep_modules` |
| Custom | user names phases manually | "nothing above fits" |

Store `skeleton.pipeline_template`. The template expands into `skeleton.phases[]` with default names — the user can rename, reorder, add, or drop phases in a follow-up edit on disk.

### S2 — Granularity per phase (per-phase toggle: one | several)

> "For each phase, should it be one rich skill or several focused ones?"

Show a compact table, one row per phase, one toggle per row. Defaults:

| Ethos | Default granularity |
|-------|---------------------|
| `pain=roles`, `pain=verification` | `several` on review and test phases |
| `plan_depth=spec`, `plan_depth=multi_role` | `several` on plan |
| `pain=craft`, `autonomy=step` | `one` everywhere (lean is the point) |
| Anything else | `one` |

Store `skeleton.phases[].granularity`. Stage 4 uses this to decide how many SKILL.md stubs to write per phase directory.

### S3 — Identity

> "What's your stack called? Do you want a prefix on every skill?"

- **Stack name** — free text. Suggestion seeded from ethos (e.g., for `pain=craft, craft=tdd` → "redgreen", for `pain=verification` → "rigor", for `pain=safety` → "guardrail"). The name becomes the install slug and the top-level directory name.
- **Prefix** — single-select: `none` / `match stack name` / `custom short string`. Matters when users install multiple stacks side by side. Default: `none` for `distribution=just_me`, `match` for everything else.

Store `skeleton.identity.{stack_name, skill_prefix, prefix_value}`.

### S4 — Distribution target (single-select)

Already chosen in Q6, but re-confirm here because it drives Stage 4's top-level file list:

| Target | Stage 4 writes |
|--------|----------------|
| `just_me` | README stub, ETHOS.md, PIPELINE.md stub |
| `team` | + LICENSE (MIT default), CONTRIBUTING stub |
| `public` | + CHANGELOG stub, issue templates, semantic version file |
| `marketplace` | + plugin manifest, marketplace metadata |

Mirror `ethos.distribution` into `skeleton.distribution_target`.

---

## Migration question — asked by `/atelier:init` before skeleton emit

> "Are you bringing in any existing assets — a CLAUDE.md, prior skills, ADRs, a glossary, a stack you're migrating from?"

Yes/no for each. If yes, user points at a file or directory. Store paths under `existing.*`. Stage 5 reads these during population; Stage 4 doesn't use them directly but writes the paths into state so Stage 5 picks them up.

- `existing.claude_md` — read during population to preserve conventions
- `existing.prior_skills_dir` — Stage 5 offers to import individual skills verbatim
- `existing.ubiquitous_language` — referenced by memory and review skills
- `existing.adrs` — seed for memory-layer skills
- `existing.runbooks` — referenced by ops-adjacent skills
- `existing.migrating_from` — read for convention extraction + alias-skill generation

Philosophy: **no overwrites.** Treat existing assets as authoritative; wrap, don't replace.

---

## Populate questions — asked by `/atelier:populate` per skill

These are per-skill, asked while that skill is the focus. One screen per skill, all four questions at once.

### P1 — Artifact

> "What does this skill produce?"

Free text, with suggestions keyed to phase name. Suggestions table:

| Phase | Suggestions |
|-------|-------------|
| think / ideate | "a reframing doc", "a decision tree" |
| plan | "a PRD", "a design doc", "a spec + scenarios" |
| build | "code + passing tests", "a feature branch" |
| review | "a review summary", "a pass/fail verdict" |
| test / qa | "a verification log", "a QA report" |
| ship | "an opened PR", "a merged PR", "a deployed build" |
| reflect | "a retro doc", "a learning entry" |
| memory | "a decision ledger entry", "a glossary update" |
| safety | *(no artifact; this skill is a guard)* |

Store `populate[slug].artifact`.

### P2 — Skippable?

> "Can this skill be skipped? If conditional, when?"

Single-select: `yes` / `no` / `conditional`. If conditional, prompt for a free-text condition ("skip for typo fixes", "skip if change < 50 LOC"). Store `populate[slug].skippable` and `populate[slug].skippable_condition`.

### P3 — Loopback?

> "Does this skill loop back on failure?"

Single-select: `no` / `back to <phase> on failure` / `retry same phase`. If back-to, show the phase list from `skeleton.phases[]` so the user picks. Store `populate[slug].loopback`.

### P4 — Source + catalog

> "Pick a catalog pattern that fits, point at a file to import, or write from scratch."

Three options:

1. **Catalog match.** Show candidates filtered by phase + ethos affinity (from `references/catalog-index.md`). User picks one; its template becomes the starting body.
2. **Import.** If `existing.prior_skills_dir` is set, show a file picker; if user picks one, import its body verbatim and skip the catalog step.
3. **Write my own.** Delegate body drafting to a sub-agent with only the ethos + artifact description as input.

Store `populate[slug].source_asset` (path or null) and `populate[slug].catalog_choice` (slug or `"custom"`).

---

## Wiring questions — asked by `/atelier:wire`

Three global questions. Per-skill hooks (skippable, loopback) were already captured in populate.

### W1 — Handoff pauses

Visual chain: `phase1 → [pause?] → phase2 → [pause?] → phase3 → ...` with a toggle per arrow. Default pauses by autonomy level:

| Autonomy | Default pauses |
|----------|----------------|
| `step` | every phase boundary |
| `feature` | after plan (before build) and after review (before ship) |
| `batch` | only before ship |
| `fire` | no pauses (but verification gates stay) |

Store `wiring.pauses[] = [{from, to, pause}]`.

### W2 — Trigger (multi-select)

> "What starts a run?"

| Option | Key |
|--------|-----|
| A natural-language prompt | `prompt` |
| An assigned ticket | `ticket` |
| An opened PR | `pr` |
| A failing test or alert | `signal` |
| A schedule | `schedule` |

Default: `prompt`. Store `wiring.trigger[]`.

### W3 — End condition (single-select)

> "When has the pipeline actually finished?"

| Option | Key |
|--------|-----|
| Committed | `committed` |
| PR opened | `pr_opened` |
| PR merged | `merged` |
| Deployed | `deployed` |
| Monitored N minutes after deploy | `monitored` |
| Explicit user close | `explicit` |

Default: `pr_opened`. Store `wiring.end_condition`.

### W4 — Parallelism (single-select)

> "When work is independent, should the pipeline fan out?"

| Option | Key | Default for |
|--------|-----|-------------|
| Strictly serial | `serial` | `autonomy=step` |
| Parallel within a phase | `within_phase` | `autonomy=feature`; `pain=roles`, `pain=verification` |
| Parallel across phases | `across_phase` | `autonomy=batch`, `autonomy=fire` |

Store `wiring.parallelism`.
