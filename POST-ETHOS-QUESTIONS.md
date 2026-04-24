# What Else to Ask — Building the Stack After Ethos Discovery

Ethos gives the meta-skill the *shape* of the stack — planning ritual, verification posture, memory strategy, safety rails, autonomy level. Before generating any skills, the meta-skill needs to learn the *workflow* the user expects to move through. Everything else — which skills to include, where the gates live, what artifacts are produced — follows from workflow.

Four rounds of questions, in order:

1. **Workflow discovery** — what pipeline the user walks through from idea to shipped.
2. **Skill selection** — which skills fill each phase of that pipeline.
3. **Identity and distribution** — how the stack is named, licensed, and shipped.
4. **Existing assets and migration** — what the user is bringing in.

Two optional rounds — **environment context** and **voice and style** — are skippable by default and can be added later.

Each round has the same conventions as the ethos tree: multiple-choice first, free-text always allowed, answers stored as canonical keys, and the whole round skippable with "use defaults for my ethos."

---

## Round 1 — Workflow discovery

Most stacks describe an ordered sequence of phases the agent walks through: some form of *think → plan → build → review → test → ship → reflect*, sometimes compressed, sometimes expanded, sometimes with loops back to earlier phases. The meta-skill's job here is to learn the user's version of that sequence.

### W1 — Pick a starting pipeline

> "Most stacks move through a pipeline. Pick the one closest to how you like to work — we'll customize it together."

The meta-skill proposes a default pipeline based on ethos. Plan-heavy and role-simulation ethos get the *standard* template. Verification-heavy and safety-heavy get *rigorous*. Autonomy-at-Option-4 gets *lean*. The user can always pick a different template or build one from scratch.

**Minimal** — describe → build → ship. Three phases. No review, no test gate. Best for vibe-coding, prototypes, and throwaway work.

**Lean** — brainstorm → plan → build → test → ship. Five phases. Planning is lightweight. Review collapses into test.

**Standard** — think → plan → build → review → test → ship → reflect. Seven phases. The reference shape most teams converge on.

**Rigorous** — research → specify → plan → implement → review → test → qa → ship → monitor → retrospect. Ten phases. Separates code review from QA, ship from monitor, and adds a research phase before spec.

**Loop-based** — red → green → refactor. Three phases on repeat. For craft-focused ethos where the discipline itself is the pipeline.

**Design-first** — explore → design → interface → implement → review → ship. Six phases. Design and interface are first-class; review happens at the UI level.

**Custom** — the user names their own phases. The meta-skill walks them through W2–W5 for each one.

### W2 — Customize the pipeline

Once a template is picked, the meta-skill shows it visually and lets the user **add, remove, rename, and reorder** phases. The default template is a starting point, not a commitment. A user can take the Standard template and drop "reflect" if they know they'll never do retros. Or rename "plan" to "design-doc." Or insert "research" before "plan."

For each phase, three quick questions:

*W2a. What artifact does this phase produce?* Free text with suggestions keyed to the phase name. "Plan" suggests "a design doc" or "a PRD." "Build" suggests "code + passing tests." "Ship" suggests "merged PR." The artifact is what downstream phases read.

*W2b. Is this phase skippable?* Yes / no / depends. "Depends" prompts for a condition — e.g., "skip for typo fixes," "skip if the change is under 50 lines." The skip condition becomes a guard in the generated skill.

*W2c. Does this phase loop back?* No loop / back to [earlier phase] on failure / retry same phase. "Review loops back to build on failure" is a common pattern. Loops become the control flow in the stack's orchestrator skill.

### W3 — Where are the handoffs?

Between every pair of adjacent phases, the agent either *pauses* (user reviews and approves) or *continues automatically.* This is the single most important question in workflow discovery — it determines where the user stays in the loop.

> "Between each phase, should I pause for your approval, or just move on?"

Shown as a visual chain: `think → [pause?] → plan → [pause?] → build → ...` with a toggle on each arrow. Defaults are set by ethos autonomy level:

- *Autonomy = one small step* → pause between every phase.
- *Autonomy = one feature* → pause after plan (before build) and after review (before ship).
- *Autonomy = batch* → pause only before ship.
- *Autonomy = fire-and-forget* → no pauses; everything continues automatically, but hard verification gates remain.

The user can override any individual pause regardless of the default.

### W4 — What kicks off a new run?

> "What triggers the pipeline to start?"

Single-select, multi-allowed:

1. *A natural-language prompt.* "Build me X." The most common trigger.
2. *An assigned ticket.* A Linear / Jira / GitHub issue assigned to the agent.
3. *An opened PR.* The pipeline runs against a PR someone else authored.
4. *A failing test or alert.* Reactive pipeline — the trigger is a signal.
5. *A schedule.* Nightly, hourly, on a cron.

This answer affects only whether hooks are scaffolded into the stack, not which phases run. A schedule-triggered pipeline still walks through the same phases.

### W5 — What counts as "done for real"?

> "When has the pipeline actually finished? What signals the end of the loop?"

Single-select:

1. *Code committed.* Local commit is done.
2. *PR opened.* Ready for human review.
3. *PR merged.* The change is in main.
4. *Deployed to production.* The change is live.
5. *Monitoring stable for N minutes.* Deployed and healthy.
6. *User explicitly closes.* The agent waits for "yes, ship it" or "we're good."

The answer determines where the reflect / retrospect phase runs, and what artifacts the memory layer captures.

### W6 — How much can run in parallel?

> "When the pipeline has independent work, should it fan out?"

Single-select:

1. *Strictly serial.* One phase at a time, one task at a time. Easiest to reason about.
2. *Parallel within a phase.* Multiple reviewers review the same code in parallel, for example, but phases stay in order.
3. *Parallel across phases.* Independent tasks can be on different phases at once. Useful for batch work and sprint-sized scope.

Defaults: strict for autonomy = one small step; within-phase for one feature; across-phase for batch and fire-and-forget.

---

After W1–W6, the meta-skill plays back the workflow as a single-screen summary: the ordered phases, the artifacts each produces, the pause points, the loops, the trigger, and the end-of-run condition. The user accepts, edits any field, or starts over.

That summary is the *pipeline spec.* It drives everything in Round 2.

---

## Round 2 — Skill selection

Each phase in the pipeline gets filled with a starter set of skills drawn from a curated catalog. The ethos keys plus the pipeline shape do the filtering.

> "Here's a starter set for each phase of your pipeline. Check the ones you want, uncheck what you don't."

The meta-skill groups the catalog by phase (not by alphabet), so the user sees "for your *plan* phase, here are four candidate skills; for your *review* phase, here are six." This tightly scopes the decision.

Three controls every user sees:

**2a. "What's missing?"** — Free text to describe a skill the catalog doesn't cover. The meta-skill drafts a new SKILL.md from the description and slots it into the right phase.

**2b. "Simpler / more thorough."** — A per-phase slider. The review phase can be "just run code review" (one skill) or "run six parallel reviewers plus a security audit plus cross-model second opinion" (seven skills).

**2c. "Write my own."** — Empty set with only Atelier's skill-authoring skill included. Coaches the user through writing their own.

Skills with dependencies on other skills are marked so the user understands what pulls in what. If they uncheck a dependency, its dependents get flagged.

---

## Round 3 — Identity and distribution

How the stack is named, licensed, and shipped. Short, mostly multi-choice.

**3a. Stack name.** Free text, with a suggestion generated from the ethos (for a verification-focused TDD stack, suggest something like "tddstack" or "redgreen"). The name becomes the folder and the install slug.

**3b. Skill prefix.** None, match stack name, or a short two- or three-letter prefix. Matters for avoiding collisions when users install multiple stacks side by side.

**3c. Distribution target.** *Single-select.*

- *Just me / private.* Install directly into the local skill directory. No README ceremony. No LICENSE required.
- *Team.* Git repo with README, install script, update instructions.
- *Public / open-source.* Everything above plus LICENSE, CONTRIBUTING, CHANGELOG, issue templates, semantic versioning.
- *Plugin marketplace.* All of the above plus plugin manifest, marketplace metadata, categorization.

**3d. License.** *Only if 3c ≥ team.* MIT, Apache 2.0, BSL, proprietary, decide later. MIT default.

**3e. Version scheme.** *Only if 3c ≥ team.* SemVer, CalVer, unversioned. SemVer default.

**3f. Cross-platform distribution.** *Only if the ethos platform answer was "everywhere."* Author once and compile, or maintain separate files per platform.

**3g. Telemetry.** *Only if 3c ≥ public.* None, local-only, opt-in remote. Most users say none.

---

## Round 4 — Existing assets and migration

Most users aren't starting from nothing. This round captures what they're bringing in. Every answer here is yes/no with a file or repo picker if yes.

**4a. Existing CLAUDE.md / AGENTS.md.** If yes, the meta-skill ingests it and extracts rules that should be reflected in the new stack's skills — preserving existing conventions rather than overwriting them.

**4b. Existing skills to keep.** Point at a directory of existing SKILL.md files; the meta-skill imports them, deduplicates against the starter set, and preserves the user's authored content verbatim.

**4c. Migrating from another stack.** Free text with a file or repo picker. "If you're coming from another stack, point me at it and I'll read through." The meta-skill surveys the source, maps its commands onto the closest equivalents in the new pipeline, and generates alias skills where a clean one-to-one replacement exists so the user's muscle memory keeps working.

**4d. Domain vocabulary / ubiquitous language file.** If yes, it gets incorporated into any skills that handle specs, tickets, or reviews.

**4e. Prior ADRs or design docs.** Becomes seed data for the memory layer — whichever form the ethos chose.

**4f. Team playbooks / runbooks.** Referenced from the relevant skills (incident response, on-call, deploy) rather than rewritten.

The philosophy of this round is *no overwrites.* The meta-skill treats existing assets as authoritative and wraps them rather than replacing them.

---

## Optional — Environment context

Skipped by default. Offered as a single prompt at the end of Round 4:

> "Do you want these skills tailored to a specific codebase, or kept generic?"

1. *Keep them generic.* Skills make no assumptions about language, framework, test runner, or deploy target. They work anywhere. *(Default.)*

2. *Tailor them now.* Walks through a short environment questionnaire — languages, frameworks, test runner, deploy target, CI system, git conventions — and bakes the answers into the generated skills.

3. *Tailor them later.* The meta-skill's update command can re-run with environment context against a repo the user points at. The user ships generic skills now and specializes them when they're ready.

4. *Auto-detect from this repo.* If the meta-skill is running in a project directory, it can scan for lockfiles, framework signatures, and directory layout, show what it found, and ask to confirm.

Three reasons this is optional, not required:

- *Vibe-coding builders don't care about the tech stack.* They want a workflow, not a framework opinion.
- *Many stacks are designed to be generic.* Encoding tech-stack specifics into the skills makes them less reusable.
- *Tech stack can be pointed to later.* If the user already runs in the context of their project, the agent can detect it; if they want to specialize a generic stack after the fact, the update command handles it.

When a user does opt in (Option 2 or 4), the questionnaire is short — language, framework, test runner, data-sensitivity tier, deploy target, CI, git conventions — and answers persist in a `project.yaml` the skills reference rather than hard-code against.

---

## Optional — Integrations

Also skipped by default. Offered once the pipeline is known, because most integrations are phase-specific:

- *Issue tracking* only matters if the pipeline starts from tickets or ends in PRs.
- *Communication* only matters if a phase writes to Slack or Discord.
- *Design source of truth* only matters if the pipeline has a design phase.
- *Error tracking and observability* only matter if the pipeline includes monitor / canary phases.
- *Multi-model council* only matters if review phases include cross-model second opinion.
- *Browser automation* only matters if the pipeline has a real-browser QA phase.

The meta-skill surfaces only the integration questions relevant to the pipeline the user defined in Round 1. Nothing more.

---

## Optional — Voice and style

Skipped by default. Only asked if the user opts in ("I want to tune how my agent talks") or if the ethos implied a strong voice preference.

*Formality* — terse / neutral / warm. *Explanation depth* — "just do it" / "show your work" / "teach me." *Emoji* — never / sparingly / freely. *Voice reference* — free text, "write like [person or publication]."

Answers compile into a short style guide that every generated skill references rather than reinvents.

---

## A reasonable default path

Users who want minimum questions should be able to skip most of this. The recommended default path is:

1. Ethos tree (6 questions, ~2 min).
2. Workflow discovery: pick a template, accept defaults (2 screens, ~1 min).
3. Skill selection: accept-all defaults per phase (1 screen, ~30 sec).
4. Identity: stack name + "just me" distribution (2 fields, ~15 sec).
5. Skip everything else.

Total time under four minutes to a working stack. Environment context, integrations, migration, and voice can all be added later — the meta-skill's own update command supports layering capabilities on incrementally rather than committing up front.

---

## What the meta-skill has after all rounds

A composed profile with keys that map cleanly onto file generation:

```
ethos:        { pain, plan_depth, verification, memory, safety, autonomy, ... }
workflow:     { phases[], artifacts[], pauses[], loops[], trigger, end_condition, parallelism }
skills:       { per_phase[], dependencies[], custom_skills[] }
identity:     { name, prefix, license, version_scheme, distribution, platform_targets }
existing:     { claude_md, prior_skills, ubiquitous_language, adrs, runbooks, migrating_from }
environment:  { languages, frameworks, test_runner, deploy, ci, git }  // optional
integrations: { issues, comms, design, errors, observability, council, browser, docs }  // optional
voice:        { formality, depth, emoji, reference }  // optional
```

From this profile, file generation is a straightforward mapping: each skill's frontmatter, body, allowed-tools, and trigger description draw their defaults from the profile, and the stack's README, ETHOS.md, PIPELINE.md, and install script are templated from the same source. The pipeline becomes both the table of contents for the README and the orchestrator skill that chains everything together. Everything the user said is represented somewhere in the generated stack; nothing asked goes to waste.
