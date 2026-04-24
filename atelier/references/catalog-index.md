# Catalog index — reference for `/atelier:populate`

A phase-grouped summary of the seeded catalog at `<atelier-install-root>/catalog/<phase>/<slug>/SKILL.md` (sibling of the `atelier/` skill dir, resolved as `../catalog/` from this file). Populate uses this to filter candidates per phase, per ethos profile, and surface them as defaults the user accepts or overrides.

The catalog is versioned separately from this index. If a skill is added to the catalog but not listed here, populate should still discover it by globbing `../catalog/<phase>/*/SKILL.md` and reading the frontmatter. This index exists for fast filtering; the catalog on disk is the source of truth.

## How filtering works

For each skill stub in `skeleton.phases[].skills`, look up the skill's phase. Find all catalog entries whose `phase` matches. Rank them by `ethos_affinity` overlap with the user's ethos profile. Show the top candidates as "checked by default"; show the rest as "available"; the user toggles freely.

If no catalog entries match the phase (e.g., the user added a custom phase), fall through to "write my own" — delegate body drafting to a sub-agent with the ethos + artifact description.

## Seeded entries

### think
- `office-hours` — Socratic founder reframing. Affinity: `pain=plan`, `autonomy=step`.
- `grill-me` — interrogate every decision branch. Affinity: `plan_depth=socratic`, `pain=plan`.
- `brainstorm` — design approval gate before committing. Affinity: `pain=plan`, `plan_depth=lightweight`.

### plan
- `to-prd` — conversation → written PRD. Affinity: `plan_depth=lightweight`.
- `write-plan` — bite-sized plan with per-step verification. Affinity: `plan_depth=lightweight`, `autonomy=feature`.
- `specify` — full spec-driven dev. Affinity: `plan_depth=spec`, `autonomy=batch`, `autonomy=fire`.
- `autoplan` — multi-role plan review + synthesis. Affinity: `plan_depth=multi_role`, `pain=roles`.

### build
- `tdd` — enforced red/green/refactor. Affinity: `craft=tdd`, `pain=verification`.
- `execute-plan` — walks a plan file, checks off steps. Affinity: every pipeline (safe default).
- `subagent-build` — fresh subagent per task + spec-review + quality-review. Affinity: `autonomy=batch`, `autonomy=fire`, `pain=verification`.

### review
- `code-review` — specialist reviewer fan-out (security, perf, correctness, migrations, tests). Affinity: `pain=verification`, `pain=roles`.
- `cross-model-review` — independent second opinion from a different model. Affinity: `verification=cross_model`.
- `design-review` — visual/UX pass (spacing, hierarchy, consistency). Affinity: `codebase=ui`.

### test
- `qa-browser` — real-browser walkthrough; files regressions. Affinity: `codebase=ui`, `pain=verification`.
- `verify-done` — run verification command fresh, quote output. Affinity: `verification=gate`, `autonomy=fire`.

### ship
- `land-and-deploy` — merge PR, wait for CI, deploy. Affinity: `end_condition=deployed`.
- `canary-monitor` — post-deploy monitoring window. Affinity: `end_condition=monitored`.

### reflect
- `retro` — periodic retrospective. Affinity: `pain=memory`, `distribution>=team`.
- `capture-learning` — turn a solved non-obvious problem into precedent. Affinity: `pain=memory`, `memory=solved_problems`.

### memory
- `decision-ledger` — log architectural choices, queryable. Affinity: `memory=decision_ledger`.
- `ubiquitous-language` — extract and maintain a domain glossary. Affinity: `craft=ddd`, `memory=glossary`.

### safety
- `scope-guard` — destructive-command warnings + directory scope lock. Affinity: `pain=safety`.

### meta
- `write-a-skill` — coach the user through authoring a new skill. Affinity: always available; default in the "Write my own" path.

## Gaps (catalog does not yet cover these; populate must delegate to a sub-agent)

- Phases named by the user that don't match any canonical phase (`explore`, `interface`, `research`, `specify`, `implement`, `qa`, `monitor`, `retrospect`). Map them loosely by keyword similarity — `research` → `think`; `specify` → `plan`; `implement` → `build`; `qa` → `test`; `monitor` → `ship`; `retrospect` → `reflect`. Show the mapping to the user and let them override.
- Memory patterns other than decision-ledger and glossary (`solved_problems`, `learnings`, `external_vault`, `session_search`) — no seed yet; delegate to sub-agent with the ethos memory key as context.
- Safety patterns other than `scope-guard` — `block_git`, `warn_shell`, `hard_gates`, `maximum` need custom skills; delegate.

When populate delegates to a sub-agent for a gap, pass (a) the phase, (b) the artifact, (c) the relevant ethos keys, (d) the skippable/loopback answers, (e) the neutrality rule. Ask for a full SKILL.md body including frontmatter per `../catalog/_TEMPLATE.md`.
