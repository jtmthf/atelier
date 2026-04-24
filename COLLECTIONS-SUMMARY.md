# Six Skill Stacks, Compared

A landscape review of six open-source collections of Claude Code / agentic skills, assembled as input for a meta-skill that helps people build their own stacks. Each collection reflects a distinct worldview about *how* an AI agent should work, not just *what* it can do.

---

## 1. compound-engineering-plugin (Every Inc.)

**Thesis.** Every completed unit of work should make the next one easier. Traditional engineering compounds friction (debt, forgotten context); compound engineering compounds leverage (reusable plans, searchable learnings, calibrated review). 80% of value lives in planning and review, 20% in execution.

**Shape.** ~42 user-facing skills and 50+ specialized sub-agents, all prefixed `ce-`. Distributed as a single plugin that a TypeScript/Bun CLI cross-compiles for Claude Code, Cursor, Codex, Copilot CLI, Gemini, and Pi.

**Skill inventory.** The core loop runs `/ce-ideate` → `/ce-brainstorm` → `/ce-plan` → `/ce-work` (or the fully-autonomous `/lfg`) → `/ce-code-review` → `/ce-compound` → `/ce-optimize`. Around that loop sit utilities for debugging (`/ce-debug`), session and Slack research (`/ce-sessions`, `/ce-slack-research`), doc review (`ce-doc-review`), git hygiene (`ce-commit`, `ce-commit-push-pr`, `ce-worktree`, `ce-clean-gone-branches`, `ce-pr-description`, `/ce-resolve-pr-feedback`), testing (`/ce-test-browser`, `/ce-test-xcode`), media (`/ce-demo-reel`, `ce-gemini-imagegen`), framework opinions (`ce-dhh-rails-style`, `ce-frontend-design`, `ce-agent-native-architecture`), collaboration (`ce-proof`), and plugin maintenance (`/ce-setup`, `/ce-update`, `/ce-release-notes`, `/ce-report-bug`). A beta `/ce-polish-beta` adds human-in-the-loop finishing.

**Distinctive capabilities.** The hallmark is *parallel multi-persona review*: `/ce-code-review` fans out to 27+ reviewer agents (security, performance, correctness, migrations, architecture, plus language- and person-specific ones like `ce-kieran-typescript-reviewer`, `ce-dhh-rails-reviewer`, `ce-julik-frontend-races-reviewer`), deduplicates findings, and gates them by confidence. Document review works the same way with `ce-coherence-reviewer`, `ce-scope-guardian-reviewer`, `ce-product-lens-reviewer`, and siblings. An institutional-memory system (`/ce-compound` + the `ce-learnings-researcher` agent) turns solved problems into searchable precedent, and an optimization loop runs A/B experiments with LLM-as-judge scoring.

---

## 2. gstack (Garry Tan)

**Thesis.** One builder with the right tooling can match a team. Codify a startup's decision process as specialist personas and have them run in order, every sprint.

**Shape.** ~30 slash commands organized around a seven-phase Sprint: **Think → Plan → Build → Review → Test → Ship → Reflect**. Each phase's output is the next phase's input.

**Skill inventory.** Think: `/office-hours` (YC-style reframing). Plan: `/autoplan` chains `/plan-ceo-review`, `/plan-eng-review`, `/plan-design-review`, `/plan-devex-review`; `/design-consultation` bootstraps a brand-new design system. Build: `/ce-work` and `/lfg` (imported from compound-engineering) execute the plan, while `/design-shotgun` and `/design-html` handle UI, and `/browse`, `/setup-browser-cookies`, `/pair-agent`, `/open-gstack-browser` give the agent eyes in a real Chromium instance. Review: `/review`, `/design-review`, `/devex-review`, `/investigate`, `/cso` (security), `/codex` (cross-model second opinion). Test: `/qa`, `/qa-only`, `/benchmark`. Ship: `/ship`, `/land-and-deploy`, `/canary`, `/document-release`. Reflect: `/ce-compound`, `/retro`, `/learn`. Safety rails: `/careful`, `/freeze`, `/guard`, `/unfreeze`, `/setup-deploy`, `/gstack-upgrade`. Standalone CLIs: `gstack-model-benchmark`, `gstack-taste-update`.

**Distinctive capabilities.** Headless-but-real browser automation at ~100ms/command with persistent cookies and cross-agent coordination (`/pair-agent` sharing tokens across OpenClaw, Codex, Hermes, Cursor). A "taste memory" that learns design preferences over time (5%-per-week decay). Opt-in telemetry to Supabase with row-level security. A spec routing system that auto-chooses which reviews to run based on change type. Its `ETHOS.md` articulates philosophy plainly: *Boil the Lake* (when AI makes completeness cheap, always do the complete thing); *Search Before Building*; *User Sovereignty* (models recommend, users decide).

---

## 3. rstack (Russell Moss)

**Thesis.** Agentic development fails from *statelessness*, not capability. Fresh sessions drop context, silently regress invariants, and re-argue decisions already made. Fix this by layering stateful infrastructure on top of a velocity toolkit.

**Shape.** ~42 skills. rstack imports gstack's 23 MIT-licensed sprint/design/safety commands wholesale and layers four pieces of stateful infrastructure on top: a decision ledger (`context-ledger`), documentation-drift detection (`agent-guard`), cross-LLM adversarial review (`council-of-models-mcp`), and optional schema-aware verification (`schema-context-mcp`).

**Skill inventory.** Exploration agents generated per-project by `rstack init`: `/code-inspector`, `/data-verifier`, `/pattern-finder`, `/dependency-mapper`. rstack's own pipeline: `/auto-feature` (parallel exploration → guide → council → triage), `/quick-update` (1–5 files, auto-escalating), `/auto-refactor` (five-lane classification from mechanical to blocked), `/council` (OpenAI + Gemini independent review), `/refine` (triage council feedback), `/decisions` (browse/search/capture precedent), `/rstack-audit`, `/setup-council`, `/help`. Plus the full gstack sprint (`/office-hours`, `/plan-*-review`, `/review`, `/codex`, `/cso`, `/investigate`, `/qa`, `/browse`, `/benchmark`, `/ship`, `/land-and-deploy`, `/canary`, `/document-release`, `/retro`), the design family (`/design-consultation`, `/design-shotgun`, `/design-html`, `/design-review`), and safety rails (`/careful`, `/freeze`, `/guard`, `/unfreeze`).

**Distinctive capabilities.** Every `rstack init` produces *tailored* skills — templates fill with actual project details (directory layout, stack, risk areas), and the wizard shows confidence-scored source-directory detections before generating agents. Three-tier schema verification (live DB → ORM/migrations → types). Eight-phase implementation guides with validation gates at each step. Multi-language support (Node, Python, Rust, Go, Ruby). Per-project learnings file at `~/.rstack/projects/<slug>/learnings.jsonl` with real domain notes (e.g., "AUM aggregations use `is_primary_opp_record` for dedup"). Positioned explicitly at solo developers and small teams on data-sensitive applications.

---

## 4. skills (Matt Pocock)

**Thesis.** Opinionated craft matters. Enforce *vertical-slice TDD inside a Domain-Driven Design frame* — tracer bullets over horizontal layers, behavior-focused tests over implementation coupling, deep modules over shallow ones, ubiquitous language over technical jargon.

**Shape.** 22 flat skills, each a directory with a SKILL.md (plus occasional sub-files for deeper topics). No CLI, no telemetry, no plugins — just skills an agent can load.

**Skill inventory.** Planning and design: `to-prd`, `to-issues`, `grill-me`, `design-an-interface`, `request-refactor-plan`. Development and testing: `tdd` (expanded with `tests.md`, `refactoring.md`, `mocking.md`, `interface-design.md`, `deep-modules.md`), `triage-issue`, `improve-codebase-architecture`, `migrate-to-shoehorn`, `scaffold-exercises`, `qa`. Tooling: `setup-pre-commit`, `git-guardrails-claude-code`, `domain-model`. Writing and knowledge: `write-a-skill`, `edit-article`, `ubiquitous-language`, `obsidian-vault`, `caveman`. Navigation: `zoom-out`.

**Distinctive capabilities.** The collection treats DDD artifacts (context maps, ADRs, a ubiquitous-language glossary) as living, first-class outputs, not byproducts. `design-an-interface` forces divergent exploration by spawning parallel sub-agents to produce radically different interface designs before converging. `caveman` is a communication *mode* that strips filler words and articles from agent output for ~75% token reduction — unusual for any collection. `git-guardrails-claude-code` uses Claude Code hooks (a shell script) to block dangerous git commands outright, acknowledging that agent autonomy needs defensive floors. `grill-me` is a dedicated Socratic interviewer that resolves every branch of a decision tree before coding starts.

---

## 5. superpowers (Jesse Vincent / Prime Radiant)

**Thesis.** Agents drift toward easy shortcuts (guess, skip verification, generate before designing) unless you hard-gate the critical moments. Enforce *iron laws* at each gate and make the skill system itself testable.

**Shape.** ~15 skills plus a handful of commands, agents, and hooks. Zero-dependency design. Cross-platform (Claude Code, Codex, Cursor, Copilot, Gemini, OpenCode) with a brainstorming server bundled in as a visual companion.

**Skill inventory.** Design and planning: `brainstorming` (design approval gate; includes a small Node server that renders HTML mockups and diagrams), `writing-plans` (bite-sized 2–5 minute tasks with exact code and verification steps), `writing-skills` (applies TDD to skill authoring itself — test with subagents, watch them fail without the skill, write it, verify compliance), `using-superpowers`. Execution: `test-driven-development`, `subagent-driven-development` (fresh subagent per task, two-stage spec + code-quality review), `executing-plans`, `dispatching-parallel-agents`, `using-git-worktrees`. Review: `requesting-code-review`, `receiving-code-review`, `finishing-a-development-branch`. Debugging/validation: `systematic-debugging` (four phases: investigate → pattern → hypothesize → fix), `verification-before-completion` (run the verification command fresh, read output, cite evidence). Commands `/brainstorm`, `/write-plan`, `/execute-plan`. Agents: `code-reviewer`.

**Distinctive capabilities.** The iron-law posture is explicit and unapologetic — skills emit HARD-GATE blocks that prevent progression if the user tries to skip tests, skip design, or claim success without verification. Subagent-driven development dispatches each plan item to a fresh subagent with isolated context, then two reviewers (spec compliance first, then code quality), enabling multi-hour autonomous runs. Skill descriptions follow a strict "Use when..." trigger-only convention (*Claude Search Optimization*) to stop the agent from shortcut-reading and skipping the body. A documented 94% PR rejection rate in CLAUDE.md signals a deliberate quality gate on the collection itself.

---

## 6. the-startup (rsmdt)

**Thesis.** Don't ask one Claude to do everything. Simulate a startup team — analysts, architects, developers, testers, designers, platform engineers — each specialized by *activity*, coordinated by an orchestrator, and gated by comprehensive specifications. Research shows activity-based specialization beats a single broad agent by 2–22% in accuracy.

**Shape.** Two core plugins plus an optional governance plugin. A Start plugin provides the workflow; a Team plugin provides the specialized agents; an optional Constitution plugin enforces project rules.

**Skill inventory.** User-invocable skills in Start: `/specify` (produce requirements.md + solution.md + manifest.md + units/ + scenarios/), `/implement` (parallel code agents + blind evaluators), `/validate` (3-Cs quality gate — Completeness, Consistency, Correctness), `/test` (strict code-ownership enforcement), `/review` (multi-agent: security, performance, quality, tests, optional concurrency/deps/a11y), `/document`, `/analyze`, `/refactor` (test-validated with auto-rollback), `/debug`, `/constitution`. Autonomous (auto-activating) skills: `specify-meta`, `specify-requirements`, `specify-solution`, `specify-factory`, `writing-skills`. Two output styles: "The Startup" (high-energy) and "The ScaleUp" (calm). Team plugin agents span eight roles with 15 activities: The Chief (routing), The Analyst (`research-product`), The Architect (`design-system`, `review-security`, `review-robustness`, `review-compatibility`), The Developer (`build-feature`, `optimize-performance`), The Tester (`test-strategy`), The Designer (`research-user`, `design-interaction`, `design-visual`), The DevOps (`build-platform`, `monitor-production`), and The Meta Agent. Fourteen reusable cross-cutting skills are referenced across role frontmatter.

**Distinctive capabilities.** *Blind evaluation*: during `/implement`, the code agents and the evaluator agents never see each other's work — evaluators score against scenarios they generated pre-implementation, preventing confirmation bias. *Factory decomposition*: every spec ships a `manifest.md` with unit-sized tasks, dependencies, and execution order. *Resumable sessions*: because the spec is fully persisted, `/specify 001` resumes exactly where a prior context died. *Constitution enforcement* layers L1/L2/L3 rules auto-checked in the SDD phase, during implementation, and at review. *Activity-routed agents* mean a user request goes to the Chief who picks the right activity specialist, not to a job-title persona.

---

## Where they overlap

All six collections converge on a few load-bearing ideas.

**Plan-before-code gating.** Every collection has a "stop and think" skill before code is written. gstack's `/office-hours`, compound's `/ce-brainstorm` + `/ce-plan`, rstack's `/auto-feature` + `/council`, superpowers' `brainstorming` + `writing-plans`, the-startup's `/specify`, and skills' `to-prd` + `grill-me` are structurally the same move: refuse to start coding until scope, architecture, and assumptions are pinned down.

**Specialist personas or specialist agents.** Every stack splits work across personas. gstack names them (CEO, Eng Manager, Designer, Staff Engineer, CSO, SRE). compound fans out to 27+ reviewer agents. the-startup organizes them as a simulated team by activity. superpowers uses fresh subagents per task. rstack generates project-tailored exploration agents. Even the smallest collection (Pocock's skills) uses parallel sub-agents inside `design-an-interface` and `improve-codebase-architecture`.

**A red → green loop.** Review, test, and fix cycles appear in all six — `/review` + `/qa` in gstack and rstack, `/ce-code-review` + parallel reviewers in compound, `test-driven-development` + `systematic-debugging` in superpowers, `/test` + `/validate` + `/review` in the-startup, `tdd` + `triage-issue` in skills.

**Verification as a first-class skill.** Compound's confidence-calibrated reviews, superpowers' `verification-before-completion`, the-startup's `/test` code-ownership rule, rstack's `/council`, gstack's `/codex` cross-model second opinion, and skills' `tdd` all attack the same failure mode: an agent claiming done without proving it.

**Reflection / compounding memory.** All six either ship memory or obviously need it. Compound's `/ce-compound` is the explicit version; rstack's context-ledger, learnings.jsonl, and `/decisions` are the stateful version; gstack has `/learn` and `/retro`; superpowers has `writing-skills` as the self-improvement loop; the-startup persists every spec on disk; skills externalizes memory into Obsidian vaults and ubiquitous-language files.

## Where they diverge

**Stance on autonomy.** On one end, compound's `/lfg` and superpowers' subagent-driven development happily run for hours unattended. On the other, skills and gstack are aggressively user-sovereign — gstack's ethos document says "models recommend, users decide"; skills ships explicit guardrails (`git-guardrails`) to prevent autonomous damage. rstack splits the difference with safety commands imported from gstack.

**Scope of tooling.** Compound and gstack are "thick" — they ship telemetry, browser automation, CLIs, translators, hooks, multi-platform distribution. skills and superpowers are deliberately thin: markdown, a few scripts, no dependencies. rstack is thick via borrowed infrastructure; the-startup is thick via plugins but narrow in surface (no browser, no telemetry).

**Organizing metaphor.** gstack is a *sprint* (temporal phases). compound is a *loop* (plan → work → review → compound). the-startup is a *company org chart* (roles × activities). superpowers is a *pipeline of gates* (each gate a non-negotiable iron law). skills is a *craftsperson's toolbox* (discrete, opinionated tools). rstack is *velocity plus correctness infrastructure* (gstack as base + stateful overlay).

**Specialist vs. general-purpose.** skills and superpowers want to be stack-agnostic — they'd apply to a Django or a Svelte project equally. rstack is explicitly for data-sensitive apps (finance, analytics). the-startup targets teams wanting spec-driven discipline. compound has strong Rails/iOS/frontend flavors through its named-person reviewers (DHH, Kieran, Julik, Ankane). gstack targets the solo founder shipping productized SaaS.

**Distribution model.** compound is a single plugin with a CLI that compiles to many platforms. superpowers is zero-dep markdown that any agent platform can load. gstack is a Bun project with global install + symlinks. rstack is project-tailored at `init` time. skills is a plain GitHub repo. the-startup is a Claude Code plugin marketplace entry.

## Common themes — what every stack agrees on

Reading across all six, a consensus worldview emerges that is probably the right starting point for a meta-skill:

1. *Planning outranks coding.* All six put substantial scaffolding in front of the first line of code. An Atelier-style meta-skill should treat "what's the planning ritual?" as question one.

2. *Specialization beats generalism.* Every stack splits work across personas, activities, or sub-agents. The question isn't "should I specialize?" but "along what axis?" — phases (gstack), activities (the-startup), review dimensions (compound), gates (superpowers), or craft disciplines (skills).

3. *Evidence over claim.* Every stack refuses to trust the agent's "I'm done." Cross-model review, verification gates, QA with real browsers, blind evaluation, test-first enforcement — the forms differ, the instinct is identical.

4. *Memory compounds.* The stacks that treat memory seriously (compound, rstack, gstack) all describe a qualitative shift at a certain size: patterns show up, decisions stop getting re-litigated, onboarding a teammate (human or agent) speeds up. The stacks that don't ship memory externalize it (skills → Obsidian, superpowers → skills-as-docs).

5. *Safety rails are not optional.* Even the most autonomous stacks (compound, the-startup) include kill switches and gates. The most autonomy-skeptical (skills, gstack) make the rails explicit and prominent. Nobody trusts the agent unconditionally.

6. *Skills are markdown, not code.* All six converge on SKILL.md with YAML frontmatter (`name`, `description`) and human-readable instructions. Structured triggers ("Use when...") are emerging as a convention. This is good news for a meta-skill: the format is stable enough to build on.

7. *Every stack has an ethos.* compound has "each unit of work makes the next easier." gstack has *Boil the Lake*. superpowers has *iron laws*. skills has *tracer bullets + deep modules*. rstack has *statelessness is the bug*. the-startup has *simulate the team*. A meta-skill for building one's own stack should probably ask, early and pointedly: *what's your ethos?* The skills follow from there.
