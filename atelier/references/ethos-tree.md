# Ethos discovery tree — reference for `/atelier:init`

This is the condensed, actionable version of the ethos tree. The full design rationale lives in `ETHOS-DISCOVERY-TREE.md` at the repo root; read that if you need context on *why* a branch exists. This file is what the init stage walks through.

Every question supports a free-text "prefer to answer in my own words" escape hatch. If the user answers in prose, delegate a classifier sub-agent (general-purpose) with the raw answer and the canonical-key list for that question, and have it return the closest canonical key(s). Confirm the mapping with the user before proceeding.

---

## Q1 — Root pivot (single-select, multi-allowed; first is dominant)

> "What's the first thing that made you want your own stack? What does your agent do today that frustrates you?"

| Option | Trait key | Branch |
|--------|-----------|--------|
| A — charges into code before understanding | `pain=plan` | Q2-A |
| B — claims done when tests fail or feature is half-built | `pain=verification` | Q2-B |
| C — forgets what we decided last session | `pain=memory` | Q2-C |
| D — breaks things I didn't ask it to touch | `pain=safety` | Q2-D |
| E — I'm one person doing a team's work | `pain=roles` | Q2-E |
| F — I want a specific craft discipline baked in | `pain=craft` | Q2-F |
| G — not sure, show me the landscape | *(show one-paragraph tour of A–F, then re-ask Q1)* |

Store `ethos.pain` = dominant key; `ethos.pain_secondary` = any others selected.

---

## Q2 — Conditional follow-up

### Q2-A (plan-heavy) → "How rigorous should planning be?" (single-select)

| Option | Key |
|--------|-----|
| Lightweight — design doc or napkin spec | `plan_depth=lightweight` |
| Multi-role review before code | `plan_depth=multi_role` |
| Full specification (requirements + tests) | `plan_depth=spec` |
| Socratic interview | `plan_depth=socratic` |
| Interview first, then multi-role review | `plan_depth=combined` |

### Q2-B (verification-heavy) → "How should 'done' get verified?" (multi-select)

| Option | Key |
|--------|-----|
| Test-first (no code without failing test) | `test_first` |
| Cross-model second opinion | `cross_model` |
| Parallel multi-dimensional review | `parallel_review` |
| Blind evaluation (scenarios written before code) | `blind_eval` |
| Real-environment QA (browser, screenshots) | `real_qa` |
| Explicit verification gate (run command, quote output) | `gate` |

Store `ethos.verification` = selected keys (list).

### Q2-C (memory-heavy) → "What kind of memory do you want?" (multi-select)

| Option | Key |
|--------|-----|
| Decision ledger | `decision_ledger` |
| Solved-problem library | `solved_problems` |
| Domain glossary / ubiquitous language | `glossary` |
| Per-project learnings file | `learnings` |
| External knowledge vault | `external_vault` |
| Session history search | `session_search` |

### Q2-D (safety-heavy) → "Which rails do you want?" (multi-select)

| Option | Key |
|--------|-----|
| Block dangerous git operations | `block_git` |
| Warn before destructive shell commands | `warn_shell` |
| Scope lock (restrict edits to one directory) | `scope_lock` |
| Hard gates at design/test/verify | `hard_gates` |
| All of the above composed | `maximum` |

### Q2-E (role-simulation) → "How should the team be modeled?" (single-select)

| Option | Key |
|--------|-----|
| Named human roles (product / eng / design / QA) | `named` |
| Activity-based specialists | `activity` |
| Review dimensions (one writer, many reviewers) | `dimensions` |
| Fresh subagent per task | `fresh_subagent` |
| Industry-style archetypes | `industry` |

### Q2-F (craft-opinionated) → "Which discipline is the north star?" (single-select)

| Option | Key |
|--------|-----|
| TDD | `tdd` |
| DDD | `ddd` |
| Vertical-slice delivery | `vertical_slice` |
| Deep modules (Ousterhout) | `deep_modules` |
| Spec-driven development | `spec_driven` |
| Framework-idiomatic | `framework` |

---

## Q3 — Autonomy (universal, single-select)

> "Between your check-ins, how much should the agent do before stopping?"

| Option | Key |
|--------|-----|
| One small step — edit one file, show diff, wait | `step` |
| One feature — plan → code → review → PR, then stop | `feature` |
| A batch — several features in parallel, review when ready | `batch` |
| Fire-and-forget — wake me when merged | `fire` |

**Cross-cutting effects.** `step` strips long-running skills; `fire` forces verification gates regardless of Q2 selections.

## Q4 — Codebase context (base single-select + multi-select flags)

> "Where will this stack mostly run?"

Base (single-select):

| Option | Key |
|--------|-----|
| Greenfield | `greenfield` |
| Solo internal tool | `solo` |
| Small-team repo (2–5) | `small_team` |
| Large org codebase | `large_org` |

Flags (multi-select, compose with any base):

| Flag | Key |
|------|-----|
| Data-sensitive (finance / medical / analytics) | `data` |
| UI-heavy product | `ui` |

`data` pulls in schema-aware verification skills; `ui` pulls in browser-automation and design-review skills.

## Q5 — Platform target (multi-select)

> "Where do you want these skills to run?"

| Option | Key |
|--------|-----|
| One IDE or agent tool only | `single` |
| One primary plus one secondary | `primary_secondary` |
| Everywhere (cross-platform compile) | `everywhere` |
| A team's custom agent | `team_custom` |

## Q6 — Distribution (single-select)

> "Who's going to use the stack?"

| Option | Key |
|--------|-----|
| Just me | `just_me` |
| My team | `team` |
| Public / open-source | `public` |
| Plugin marketplace | `marketplace` |

Distribution gates whether README / LICENSE / CHANGELOG / CONTRIBUTING stubs get written in Stage 4 and how much install ceremony appears in Stage 8.

---

## Synthesis (S)

After Q1–Q6, compose a one-sentence ethos statement using the template matching the dominant Q1 branch. Show it with three options: **accept**, **edit wording**, or **change an answer**.

### Templates (pick by dominant `ethos.pain`)

- **plan** → `"[plan_depth clause]. [autonomy clause]. [codebase clause if non-default]."`
  - `lightweight` → "A plan before code, kept light."
  - `multi_role` → "Multi-role review before any commit."
  - `spec` → "Measure twice, cut once — no code without a spec."
  - `socratic` → "Interrogate every decision before writing anything."
  - `combined` → "Interrogate first, then review with every lens."

- **verification** → `"Discipline over speed. [verification clause]. [autonomy clause]."`
  - `test_first` present → "No code without a failing test."
  - `gate` present → "Every claim of done is verified fresh."
  - `parallel_review` present → "Every change earns parallel review."
  - (join multiple with semicolons)

- **memory** → `"Speed, but not at the cost of correctness. [memory clause]."`
  - `decision_ledger` → "Decisions are written down and queryable."
  - `solved_problems` → "Every lesson compounds."
  - `glossary` → "The glossary is the contract."

- **safety** → `"Guardrails first. [safety clause]."`
  - `block_git` / `warn_shell` → "Destructive operations are blocked or confirmed."
  - `scope_lock` → "Scope is locked until I unlock it."
  - `maximum` → "Every rail is on by default."

- **roles** → `"One builder, [role metaphor]. [autonomy clause]."`
  - `named` → "a virtual team of named specialists"
  - `activity` → "a rotating bench routed by task"
  - `dimensions` → "a panel of parallel reviewers"

- **craft** → `"[Craft name] is the standard. [craft-specific clause]."`
  - `tdd` → "Red-green-refactor or no commit."
  - `ddd` → "Ubiquitous language is non-negotiable."
  - `vertical_slice` → "Tracer bullets end-to-end; never layer-by-layer."
  - `deep_modules` → "Deep modules, small interfaces."
  - `spec_driven` → "No code without a spec."
  - `framework` → "Framework idioms are the rules."

### Autonomy / codebase clauses (compose in)

- `step` → "shown one diff at a time"
- `feature` → "one feature per pass"
- `batch` → "run a batch, review at the end"
- `fire` → "wake me when it's merged"
- `data` flag → "correctness outranks speed"
- `ui` flag → "the UI is the source of truth"

---

## Optional voice question (end of Stage 2)

> "Want to tune how your agent talks? (Default: skip, add later.)"

| Option | Key |
|--------|-----|
| Terse | `formality=terse` |
| Warm | `formality=warm` |
| Teacher-tone | `depth=teach` |
| "Write like [person/publication]" (free text) | `reference=<string>` |
| Skip | — |

If skipped, `voice` stays null in state; the user can add it later via `/atelier:extend-voice`.
