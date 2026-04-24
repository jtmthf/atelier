# Ethos Discovery — Question Tree for the Meta-Skill

A decision tree the Atelier meta-skill uses to infer a user's ethos. Every question ships with multiple-choice options (selectable, multi-select where noted) and a "prefer to answer in my own words" escape hatch that the skill can parse and normalize.

The tree has three layers: **one pivot question** (Q1) that chooses the branch; **one conditional question** (Q2) whose options depend on Q1; and **four universal questions** (Q3–Q6) that everyone answers regardless of path. A final **synthesis step** (S) plays the inferred ethos back as a one-sentence statement the user either accepts or edits.

Design principles that shaped the tree:

- **Start from pain, not from taxonomy.** Asking "what problem do you want solved first?" gets a more honest answer than "pick a methodology." Every opinionated stack that exists was built because of a specific frustration; the question should surface the user's version of that frustration.
- **Let one answer collapse many downstream ones.** Someone who names their craft discipline at Q1 has already told you more than six taxonomy questions could. Don't re-ask what's already implied.
- **Keep universal questions short and orthogonal.** Autonomy, codebase context, platform, and distribution are cheap to ask and compose cleanly with any branch.
- **Always let the user describe in prose.** The multiple-choice options are recommendations, not constraints. A parser maps free text onto the same axes so the skill can still synthesize.

---

## Q1 — Root pivot: what's the pain?

> "What's the first thing that made you want your own stack? What does your agent do (or not do) today that frustrates you?"

The user picks one option as the dominant frustration. Multi-select is allowed, but the first selection is weighted as the dominant branch and determines which Q2 the tree shows next.

**A — "My agent charges into code before understanding the problem."**
→ Dominant trait: *plan-heavy.* Branch to Q2-A.

**B — "My agent claims 'done' when tests fail or the feature is half-built."**
→ Dominant trait: *verification-heavy.* Branch to Q2-B.

**C — "My agent forgets what we decided last session and re-litigates it."**
→ Dominant trait: *memory-heavy.* Branch to Q2-C.

**D — "My agent breaks or changes things I didn't ask it to touch."**
→ Dominant trait: *safety-heavy.* Branch to Q2-D.

**E — "I'm one person trying to do a team's worth of work."**
→ Dominant trait: *role-simulation.* Branch to Q2-E.

**F — "I want a specific craft discipline baked in (TDD, DDD, vertical slices, etc.)."**
→ Dominant trait: *craft-opinionated.* Branch to Q2-F.

**G — "Not sure — I want to see the landscape first."**
→ Show a short tour of what the other six options *mean* in practice (one paragraph each, no stack names), then loop back to Q1.

---

## Q2 — Conditional question (options depend on Q1)

### If Q1 = A (plan-heavy) → "How rigorous should planning be?"

A1. *Lightweight.* A design doc or napkin spec before coding is enough.

A2. *Multi-role review.* Product framing, engineering architecture, and design critique each sign off before code starts.

A3. *Full specification.* Requirements, solution document, and explicit test scenarios — persisted to disk so sessions can resume.

A4. *Socratic interview.* The agent interrogates me until every decision branch is resolved. No assumptions carried forward silently.

A5. *Combine A2 and A4.* Interrogate first, then run the multi-role review on the result.

### If Q1 = B (verification-heavy) → "How should 'done' get verified?" (multi-select)

B1. *Test-first.* No production code exists without a failing test first.

B2. *Cross-model second opinion.* A different model reviews the output independently before it's accepted.

B3. *Parallel multi-dimensional review.* Fan out to specialized reviewers — security, performance, correctness, data integrity, migrations — running in parallel.

B4. *Blind evaluation.* The agent that writes code never sees the scenarios it will be scored against. Scenarios are authored before the code.

B5. *Real-environment QA.* Clicks through the running app in a real browser, screenshots the result, files regression tests for anything broken.

B6. *Explicit verification gate.* Before any "done" claim, the agent must run the verification command fresh and quote the output.

### If Q1 = C (memory-heavy) → "What kind of memory do you want?" (multi-select)

C1. *Decision ledger.* Every architectural choice logged with rationale, queryable on demand.

C2. *Solved-problem library.* Each time we fix something non-obvious, the fix gets documented so we don't relearn it.

C3. *Domain glossary.* A ubiquitous-language file that formalizes terms and flags ambiguities.

C4. *Per-project learnings file.* A running list of operational gotchas the agent loads at the start of each session.

C5. *External knowledge vault.* I curate the source of truth (Obsidian, a wiki, a docs repo); the agent reads from it.

C6. *Session history search.* The agent can query across past sessions — its own and other tools' — to recover context.

### If Q1 = D (safety-heavy) → "Which rails do you want?" (multi-select)

D1. *Block dangerous git operations.* Force-push, reset --hard, branch deletion, and similar are hard-blocked.

D2. *Warn before destructive shell commands.* The agent pauses and confirms before anything irreversible.

D3. *Scope lock.* While debugging, restrict edits to a single directory so the blast radius is bounded.

D4. *Hard gates at specific moments.* The agent cannot proceed past design, test-writing, or verification without my explicit approval.

D5. *Maximum.* All of the above, composed into one safety mode.

### If Q1 = E (role-simulation) → "How do you want the team modeled?"

E1. *Named human roles.* Product lead, engineering lead, designer, QA, reliability — each with a distinct voice and remit.

E2. *Activity-based specialists.* Build-feature, review-security, design-system, test-strategy — routed by a dispatcher based on what the user asked for.

E3. *Review dimensions.* One code-writing agent, many reviewer personas fanned out in parallel.

E4. *Fresh subagent per task.* Same underlying model, isolated context per unit of work, with a separate reviewer pass.

E5. *Industry-style personas.* Reviewers modeled after recognizable practitioner archetypes for a given framework or language.

### If Q1 = F (craft-opinionated) → "Which discipline is the north star?"

F1. *Test-Driven Development.* Red → green → refactor is non-negotiable.

F2. *Domain-Driven Design.* Ubiquitous language, bounded contexts, and context maps treated as living artifacts.

F3. *Vertical-slice delivery.* Tracer bullets end-to-end, never layer-by-layer.

F4. *Deep modules.* Small interfaces, significant complexity hidden — in the spirit of *A Philosophy of Software Design.*

F5. *Spec-driven development.* Measure twice, cut once. No code without a spec.

F6. *Framework-idiomatic.* The stack ships strong opinions about a specific framework's conventions and rejects deviations.

---

## Q3 — Autonomy posture (universal)

> "Between your check-ins, how much should the agent do before stopping?"

1. *One small step.* Edit one file, show me the diff, wait.

2. *One feature.* Plan → code → review → PR opened, then stop.

3. *A batch.* Several independent features in parallel; I review the batch when it's ready.

4. *Fire-and-forget.* Wake me when it's merged. Run overnight if needed.

This answer reshapes recommendations across the rest of the tree. Choosing Option 1 strips out any skill that runs unattended for more than a few minutes. Choosing Option 4 forces mandatory verification gates in regardless of what Q1 said, because autonomy without gates is the exact anti-pattern the stack should prevent.

---

## Q4 — Codebase context (universal)

> "Where will this stack mostly run?"

1. *Greenfield.* I'm starting a new project.

2. *Solo internal tool.* Small, fast-moving, one maintainer.

3. *Small-team repo.* 2–5 developers, shared conventions.

4. *Large org codebase.* Many contributors, strict conventions, slow-moving.

5. *Data-sensitive.* Finance, medical, analytics — correctness outranks speed.

6. *UI-heavy product.* Visual quality matters; the app is looked at, not just called.

Options 5 and 6 are flags, not branches. They compose with any of 1–4, and they pull schema-verification skills (for 5) or browser-automation and design skills (for 6) into the recommended set regardless of Q1.

---

## Q5 — Platform target (universal, multi-select)

> "Where do you want these skills to run?"

1. *One IDE or agent tool only.* Simplest distribution, fewest conventions to enforce.

2. *One primary plus one secondary.* Author for one, keep compatibility with the other.

3. *Everywhere.* The same skill file should work across many agents. Requires trigger-only descriptions, no platform-specific environment assumptions, and usually a compile step.

4. *A team's custom agent.* Not a public-platform install — lives inside an internal tool.

---

## Q6 — Distribution scope (universal)

> "Who's going to use the stack?"

1. *Just me.* No need for install docs, telemetry, or versioning ceremony.

2. *My team.* Needs onboarding notes and a way to update everyone at once.

3. *Public / open-source.* Needs README, contribution guidelines, maybe cross-platform support, maybe telemetry.

Scope gates a later recommendation about whether to scaffold README, LICENSE, CHANGELOG, and a contribution process, and how much of the install flow to automate.

---

## S — Synthesis step

After Q1–Q6 the meta-skill composes the inferred ethos into a single sentence and shows it with three options: **accept**, **edit wording**, or **change an answer**. The sentence is generated from a template selected by the dominant Q1 branch and modulated by Q2–Q6.

Template sketches (the skill fills in the bracketed fragments from canonical keys):

- *Plan-heavy dominant:* "[Plan depth — "Measure twice, cut once" / "Interrogate before coding" / "Multi-role review before any commit"]. [Autonomy clause]. [Scope clause]."

- *Verification-heavy dominant:* "Discipline over speed. [Verification clause — "No code without a failing test" / "Every claim of done is verified fresh" / "Every change earns parallel review"]. [Autonomy clause]."

- *Memory-heavy dominant:* "Speed, but not at the cost of correctness. [Memory clause — "Decisions are written down and queryable" / "Every lesson compounds" / "The glossary is the contract"]."

- *Safety-heavy dominant:* "Guardrails first. [Safety clause — "Destructive operations are blocked by default" / "The agent asks before it breaks things" / "Scope is locked until I unlock it"]."

- *Role-simulation dominant:* "One builder, [role metaphor — "a virtual team" / "a rotating bench of specialists" / "a pipeline of reviewers"]. [Autonomy clause]."

- *Craft-opinionated dominant:* "[Craft name] is the standard. [Craft-specific clause — "Red-green-refactor or no commit" / "Ubiquitous language is non-negotiable" / "Deep modules, small interfaces"]."

The synthesis sentence becomes the opening line of the generated stack's ETHOS.md and README, and the canonical keys behind it drive skill selection in the next stage.

---

## Notes on implementation

- Each answer is stored with a canonical key (e.g., `pain=verification`, `plan_depth=spec`, `autonomy=batch`) so the skill can reason about combinations without re-parsing prose.
- The "describe in your own words" path runs the free text through a small classifier prompt that maps to the same canonical keys and confirms the mapping with the user before proceeding.
- The tree is versioned. When new patterns surface that the tree doesn't capture, options get added rather than renamed, so saved ethos profiles keep resolving against newer versions of the tree.
- After synthesis, the skill hands off to a second stage — *skill selection and scaffolding* — which uses the ethos keys as filters over a catalog of skill patterns. That stage is out of scope for this document.
