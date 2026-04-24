# Skill Catalog

A curated set of skill patterns the meta-skill can offer users during the **populate** stage (`WORKFLOW.md` → Stage 5). The catalog is grouped by pipeline phase so the populate loop can surface only the options that fit the phases in the user's `PIPELINE.md`.

Each entry is a pattern, not a branded import. Templates live under `catalog/<phase>/<skill>/SKILL.md` and ship with frontmatter, neutral trigger language, and a skeleton body the meta-skill fills in with user-specific details from the state profile (`.stackbuilder/state.yaml`).

Concepts and phase names follow `COLLECTIONS-SUMMARY.md` and `ETHOS-DISCOVERY-TREE.md`. No inspiration-stack names appear in any template — users see canonical patterns only.

---

## How entries are filtered

Every skill has an **ethos affinity** — the canonical keys that would cause it to default to "checked" during Round 2 skill selection. Populate walks the catalog, filters by the user's ethos profile and pipeline phase list, and shows the survivors as defaults. Users can still toggle any skill on or off.

| Key | Typical trigger |
|-----|-----------------|
| `pain=plan` | favors planning rituals and multi-role review |
| `pain=verification` | favors review, test, and verification-gate skills |
| `pain=memory` | favors capture / ledger / glossary skills |
| `pain=safety` | favors guardrails and scope-locks |
| `pain=roles` | favors persona-review and orchestrator skills |
| `pain=craft` | favors discipline-enforcing skills (TDD, DDD) |
| `autonomy=fire` | forces verification gates regardless of pain |
| `codebase=data` | pulls in schema-aware review and verification |
| `codebase=ui` | pulls in design and real-browser QA |
| `distribution≥team` | pulls in release / changelog / docs-update skills |

---

## Phase 1 — THINK / Ideation

| Skill | One-line | Default for |
|-------|----------|-------------|
| [`office-hours`](catalog/think/office-hours/SKILL.md) | Socratic founder reframing — "why now? why you? what does success look like?" | `pain=plan`, `autonomy=step` |
| [`grill-me`](catalog/think/grill-me/SKILL.md) | Interview the user until every decision branch is resolved | `plan_depth=socratic`, `pain=plan` |
| [`brainstorm`](catalog/think/brainstorm/SKILL.md) | Design approval gate — explore options before committing to one | `pain=plan`, `plan_depth=lightweight` |

## Phase 2 — PLAN

| Skill | One-line | Default for |
|-------|----------|-------------|
| [`to-prd`](catalog/plan/to-prd/SKILL.md) | Turn conversation context into a written PRD | `plan_depth=lightweight` |
| [`write-plan`](catalog/plan/write-plan/SKILL.md) | Produce a bite-sized plan with per-step verification | `plan_depth=lightweight`, `autonomy=feature` |
| [`specify`](catalog/plan/specify/SKILL.md) | Full spec-driven dev — requirements, solution, manifest, scenarios | `plan_depth=spec`, `autonomy=batch` or `fire` |
| [`autoplan`](catalog/plan/autoplan/SKILL.md) | Fan out to multi-role plan reviews and synthesize | `plan_depth=multi_role`, `pain=roles` |

## Phase 3 — BUILD

| Skill | One-line | Default for |
|-------|----------|-------------|
| [`tdd`](catalog/build/tdd/SKILL.md) | Red → green → refactor loop, enforced | `craft=tdd`, `pain=verification` |
| [`execute-plan`](catalog/build/execute-plan/SKILL.md) | Plan-driven execution — walks the plan file, checks off steps | Every pipeline |
| [`subagent-build`](catalog/build/subagent-build/SKILL.md) | Fresh subagent per task with isolated context; spec-review then quality-review | `autonomy=batch` or `fire`, `pain=verification` |

## Phase 4 — REVIEW

| Skill | One-line | Default for |
|-------|----------|-------------|
| [`code-review`](catalog/review/code-review/SKILL.md) | Fan out to specialist reviewers (security, perf, correctness, migrations, tests) | `pain=verification`, `pain=roles` |
| [`cross-model-review`](catalog/review/cross-model-review/SKILL.md) | Independent second opinion from a different model | `verification=cross_model` |
| [`design-review`](catalog/review/design-review/SKILL.md) | Visual / UX pass — spacing, hierarchy, consistency | `codebase=ui` |

## Phase 5 — TEST / QA

| Skill | One-line | Default for |
|-------|----------|-------------|
| [`qa-browser`](catalog/test/qa-browser/SKILL.md) | Real-browser walkthrough of the running app; files regressions | `codebase=ui`, `pain=verification` |
| [`verify-done`](catalog/test/verify-done/SKILL.md) | Run verification command fresh, quote output before claiming done | `verification=gate`, `autonomy=fire` |

## Phase 6 — SHIP / DEPLOY

| Skill | One-line | Default for |
|-------|----------|-------------|
| [`land-and-deploy`](catalog/ship/land-and-deploy/SKILL.md) | Merge PR, wait for CI, deploy | `end_condition=deployed` |
| [`canary-monitor`](catalog/ship/canary-monitor/SKILL.md) | Post-deploy monitoring window; watch errors, latency, user traffic | `end_condition=monitored` |

## Phase 7 — REFLECT / LEARN

| Skill | One-line | Default for |
|-------|----------|-------------|
| [`retro`](catalog/reflect/retro/SKILL.md) | Periodic retrospective — what worked, what didn't, what to change | `pain=memory`, `distribution≥team` |
| [`capture-learning`](catalog/reflect/capture-learning/SKILL.md) | Turn a solved non-obvious problem into searchable precedent | `pain=memory`, `memory=solved_problems` |

## Phase 8 — MEMORY

| Skill | One-line | Default for |
|-------|----------|-------------|
| [`decision-ledger`](catalog/memory/decision-ledger/SKILL.md) | Log architectural choices with rationale; queryable on demand | `memory=decision_ledger` |
| [`ubiquitous-language`](catalog/memory/ubiquitous-language/SKILL.md) | Extract and maintain a domain glossary; flag ambiguities | `craft=ddd`, `memory=glossary` |

## Phase 9 — SAFETY

| Skill | One-line | Default for |
|-------|----------|-------------|
| [`scope-guard`](catalog/safety/scope-guard/SKILL.md) | Compose destructive-command warnings and directory-scoped edits | `pain=safety` |

## Phase 10 — META / UTILITY

| Skill | One-line | Default for |
|-------|----------|-------------|
| [`write-a-skill`](catalog/meta/write-a-skill/SKILL.md) | Coach the user through authoring a new skill | Always available; default in "Write my own" path |

---

## Template shape

Every entry follows the same stub format (see `catalog/_TEMPLATE.md` for the empty skeleton):

```
---
name: <slug>
description: Use when <trigger>. Produces <artifact>.
phase: <pipeline-phase>
artifact: <what this skill writes>
skippable: <yes | no | conditional — <condition>>
loops_back: <no | back to <phase> on <condition>>
ethos_affinity: [<canonical keys>]
inputs: [<assets read>]
outputs: [<assets written>]
---

# <Human-readable name>

**Purpose.** <one sentence>

**When to use.** <plain language>

**When NOT to use.** <adjacent skills>

## Inputs / Outputs

## Steps

## Verification

## Notes
```

The populate stage fills in step bodies, inputs/outputs, and verification hooks from the user's answers. Frontmatter affinities drive the Round-2 defaults.
