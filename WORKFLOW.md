# Meta-Skill Workflow

The meta-skill walks a user from a blank slate to a functioning stack through a sequence of stages. Each stage produces a concrete artifact the user can walk through, edit, or reject before the next stage begins. The flow is organized around a single principle: **produce artifacts early and add resolution in layered passes**, rather than interviewing exhaustively before writing anything.

This document describes the stages at the invocation level — what the user runs, what questions get asked, what gets written to disk, and where the boundaries between commands are. Ethos discovery itself is specified in `ETHOS-DISCOVERY-TREE.md`; the post-ethos questions that feed into these stages are specified in `POST-ETHOS-QUESTIONS.md`. This document is the harness that sequences them.

---

## Organizing principles

- **Artifact per stage.** Every stage ends with something the user can inspect. No stage defers writing until later.
- **Scoped questions.** A stage only asks what it needs to produce its own artifact. Questions that affect downstream artifacts get asked in the stage that owns them.
- **Separate invocations at natural boundaries.** Where a user might plausibly want to stop, review, and come back, the boundary becomes a different command. State persists between them.
- **Resumable long stages.** The populate stage can take hours or days. It must be interruptible and resumable with no loss of progress.
- **Defaults from ethos.** Every question has a default derived from the ethos keys. The express path is "accept all defaults."
- **Neutral references.** The meta-skill itself never names the collections it studied. Concepts are described in neutral language.

---

## Stages at a glance

1. **Orientation** — explain what's about to happen, detect prior state.
2. **Ethos discovery** — Q1–Q6 plus synthesis, plus an optional voice question.
3. **Skeleton questions** — four questions to scaffold the directory.
4. **Skeleton emit** *(invocation ends)* — write the scaffolded directory, exit.
5. **Populate loop** *(separate invocation, resumable)* — fill each skill stub.
6. **Pipeline wiring** *(separate invocation)* — compose the orchestrator.
7. **Optional layers** *(each its own invocation)* — environment, integrations, voice.
8. **Finalize and deliver** *(separate invocation)* — README, install, commit.

Stages 1–3 happen together in one command. Stages 4, 5, 6, each layer in 7, and 8 are separate invocations. State carries across them via a single file on disk.

---

## Stage 1 — Orientation

User invokes the meta-skill for the first time in a directory. It explains in three sentences what it's about to do, surfaces two paths (guided / express), and detects whether the current directory already contains a partial stack. If it does, it tells the user "update mode is not yet available — pick a different directory or remove the existing stack to start fresh" and exits.

No questions yet. Just setting expectation.

---

## Stage 2 — Ethos discovery

Runs Q1 pivot → conditional Q2 → universal Q3–Q6 → synthesis, per `ETHOS-DISCOVERY-TREE.md`. At the end of synthesis, an optional **voice question** offers four skip-by-default choices:

- Terse, warm, teacher-tone, or "write like \[person or publication]" (free text).
- Default is skip.

Voice is structural — it influences every generated skill — but users who don't care can skip and add voice later via the voice extension in Stage 7. Answering it now means every skill emitted from Stage 4 onward inherits the voice; skipping and adding later means the voice extension patches existing skills to reference a shared style guide.

Output: an ethos sentence the user approves or edits, canonical keys that seed every downstream default, and an optional voice key. Held in state. Written to disk with the skeleton in Stage 4 so ETHOS.md lands in context.

---

## Stage 3 — Skeleton questions

Four questions, each defaulted by ethos keys. On the express path this is one screen — "here are your defaults, accept or edit."

- **S1 — Pipeline template.** Minimal / Lean / Standard / Rigorous / Loop-based / Design-first / Custom. Produces the ordered phase list. Custom walks the user through naming and ordering phases.
- **S2 — Granularity per phase.** One skill or several? Shown as a toggle per phase. Defaulted by ethos: role-simulation and verification-heavy default to several, plan-heavy and craft-opinionated default to one rich skill, minimal and lean default to one.
- **S3 — Identity.** Stack name (ethos-suggested) and skill prefix (none / match name / short custom).
- **S4 — Distribution target.** Just me / team / public / plugin marketplace. This decides which top-level files get stubbed in Stage 4.

---

## Stage 4 — Skeleton emit

**Command shape:** something like `stackbuilder init`. Invocation ends here.

Writes the scaffolded directory:

- Top-level: README stub, ETHOS.md (from Stage 2 synthesis), PIPELINE.md (the ordered phase list as a stub), and LICENSE / CHANGELOG / CONTRIBUTING stubs if distribution ≥ team.
- One directory per phase, each with SKILL.md stub(s): frontmatter with name, description, trigger, plus a placeholder body. Granularity from S2 determines stub count per phase.
- A state file (likely `.stackbuilder/state.yaml`) holding the full profile collected so far — ethos keys, voice, pipeline shape, identity, distribution — gitignored by default for `just me` stacks, committed for team and public.

Shows the user the tree. **Exits.** The user reviews on disk — editing, renaming, deleting — at their own pace. Nothing continues automatically. This is the first reviewable output; the user should feel free to push back on it before any more questions land.

---

## Stage 5 — Populate loop

**Command shape:** something like `stackbuilder populate`. Separate invocation. Resumable.

Reads the state file from Stage 4 and the current skeleton on disk, reconciling differences (user-renamed phases, user-added stubs, user-deleted stubs). Walks skill stubs in pipeline order, asking for each one a tight set of scoped questions:

- What artifact does this phase produce? (free text, suggestions keyed to phase name)
- Is it skippable? Yes / no / conditional (with a condition string if conditional).
- Does it loop back? No / back to \[earlier phase] on failure / retry same.
- Which existing asset seeds this skill body — a prior SKILL.md, ADR, runbook, or nothing? File picker; none by default.
- From the catalog filtered by ethos keys, which candidate skill pattern fits? Or "write my own."

Each answered skill gets its body filled in and written to disk immediately. The state file updates after each skill, before the next question is asked.

**Resumability guarantees.**

- Every skill-level answer persists to state before the next question fires. Ctrl-C, terminal close, or going home for the day loses no progress.
- Re-invoking `populate` detects which skills are populated (non-stub body) vs. still stubs and resumes from the next stub.
- A user can edit a populated skill's SKILL.md directly and re-run `populate` to regenerate dependent sections (e.g. the orchestrator reference in Stage 6) without overwriting their edits.

The per-skill orchestration hooks captured here (skippable, loopback) are stored alongside each skill in state and composed into the orchestrator in Stage 6.

---

## Stage 6 — Pipeline wiring

**Command shape:** something like `stackbuilder wire`. Separate invocation.

This is the hybrid stage. Sequencing was fixed in Stages 3–4 (pipeline shape committed to disk early because every downstream stage depends on it). Per-skill orchestration hooks were captured in Stage 5 (scoped to one skill, naturally asked while that skill is the focus). Global wiring happens here, and only questions that are *genuinely global* get asked:

- **Handoff pauses.** A visual chain of phases with a toggle on each arrow. Defaults come from per-skill pause answers in Stage 5; the user can override any arrow. Ethos autonomy level sets a starting pattern — one-small-step pauses between every phase, fire-and-forget pauses nowhere but keeps hard verification gates.
- **Trigger.** What starts a run? Natural-language prompt / assigned ticket / opened PR / failing test or alert / schedule. Multi-select.
- **Done condition.** When is the pipeline done for real? Committed / PR opened / merged / deployed / monitored for N minutes / explicit user close.
- **Parallelism.** Strict serial / parallel within a phase / parallel across phases.

Output: an orchestrator SKILL.md that composes the skills populated in Stage 5 plus a filled-in PIPELINE.md (Stage 4's stub becomes real).

**Why hybrid works here.** Each orchestration question lives in the stage where its artifact is being produced. Sequencing is a skeleton-level fact → Stage 3. Per-skill hooks are per-skill facts → Stage 5. Global wiring is an orchestrator-level fact → Stage 6. No question is asked before its artifact exists, and no question is asked after the artifact that needs it has been emitted.

---

## Stage 7 — Optional layers

Each of these is a discrete pass that reads the existing stack and adds or modifies. Users run whichever, whenever, or not at all. Skipping does not block Stage 8.

- **Environment** (`stackbuilder extend env`). Languages, frameworks, test runner, deploy target, CI system, git conventions. Writes a `project.yaml` that skills reference rather than hard-code against. Has an auto-detect mode for repos already on disk.
- **Integrations** (`stackbuilder extend integrations`). Surfaces only integration questions for phases the pipeline actually includes — issue tracking only if the pipeline starts from tickets, browser automation only if there's a real-browser QA phase, and so on.
- **Voice** (`stackbuilder extend voice`). The same voice question offered in Stage 2, or a re-tune of it. Writes or updates a shared style guide every skill references. Useful if voice was skipped in Stage 2 or has drifted.

---

## Stage 8 — Finalize and deliver

**Command shape:** something like `stackbuilder finalize`. Separate invocation.

Generates install instructions in the README (driven by the distribution answer from Stage 3), commits generated files if inside a repo, tells the user how to install and try their stack. If distribution is public, nudges them to push to a remote and offers to run a validation pass against the stack against its own ethos.

---

## State and resumability

A state file written alongside the stack (`.stackbuilder/state.yaml` by default) holds the full profile accumulated across invocations. Every invocation reads it first, writes it last, and never overwrites user edits to generated files.

Keys held in state:

```
ethos:        { pain, plan_depth, verification, memory, safety, autonomy, codebase, platform, distribution, ... }
voice:        { formality, depth, emoji, reference } or null
skeleton:     { pipeline_template, phases[], granularity_per_phase, identity, distribution_target }
populate:     { [skill_id]: { artifact, skippable, loopback, source_asset, catalog_choice, status: stub|populated|edited } }
wiring:       { pauses[], trigger, end_condition, parallelism } or null
extensions:   { environment, integrations, voice }  # each null until its pass has run
```

Guidance for each stage inspecting state:

- Running a stage out of order fails with a useful message (e.g. `populate` before `init` says "no skeleton found — run init first").
- Running a stage a second time re-prompts only for answers that have changed inputs. Re-running `populate` on a fully populated stack is a no-op unless new stubs have appeared.
- State is gitignored by default for `just me` stacks and committed for `team` / `public` / `marketplace` so teammates can resume each other's work.

---

## Out of scope (v2)

- **Update mode for existing populated stacks** — adding phases after the fact, migrating distribution target, re-running ethos, validating a stack against its declared ethos. For v1, the stages are additive-only: a user who wants to modify a populated skill edits its SKILL.md directly and re-runs `populate` to refresh dependents. A first-class "modify" command is a v2 concern.
- **Cross-stack composition** — importing skills from another stack as dependencies rather than copies. The migration question in Stage 5 imports content but doesn't wire ongoing dependency.
- **Validation / linting** — checking that a populated stack is internally consistent (e.g. every phase in PIPELINE.md has at least one skill, every trigger in the orchestrator resolves to a real skill). Nice to have; not required to ship v1.
