# `.atelier/state.yaml` — canonical schema

One file, one directory, one stack. Every atelier stage reads this first and writes it last. Never overwrite user edits to generated files — those live outside state.

## Generated stack layout

Every atelier-generated stack is a Claude Code **plugin wrapped in a local marketplace**. The outer directory is the marketplace (has `marketplace.json`); the inner, same-named directory is the plugin (has `plugin.json` and `skills/`). This matches the `marketplace add <path>` + `install <name>@<marketplace>` flow documented at [code.claude.com/docs/en/plugin-marketplaces](https://code.claude.com/docs/en/plugin-marketplaces).

```
<stack_name>/                             # marketplace root (= repo root)
├── .claude-plugin/marketplace.json       # marketplace manifest — written in /atelier:init
├── README.md                             # stub in init, finalized in /atelier:finalize
├── .gitignore                            # per distribution_target
├── .atelier/state.yaml                   # atelier's state (gitignored for just_me)
├── (LICENSE, CHANGELOG.md, CONTRIBUTING.md, .github/ — per distribution_target)
└── <stack_name>/                         # plugin root (nested, same name as marketplace)
    ├── .claude-plugin/plugin.json        # plugin manifest — written in /atelier:init
    ├── ETHOS.md                          # ethos synthesis + canonical keys
    ├── PIPELINE.md                       # stub in init, filled in /atelier:wire
    ├── ORCHESTRATOR.md                   # human-readable pipeline summary (written by wire)
    ├── VOICE.md                          # optional, if voice was set
    ├── project.yaml                      # optional, if /atelier:extend-env ran
    ├── integrations.yaml                 # optional, if /atelier:extend-integrations ran
    └── skills/                           # all skills live here, flat
        ├── <slug-1>/SKILL.md
        ├── <slug-2>/SKILL.md
        └── orchestrator/SKILL.md         # the wired orchestrator skill
```

Phase grouping lives in SKILL.md frontmatter and in PIPELINE.md, not in directory hierarchy. Skills are invoked as `/<stack_name>:<slug>` once the plugin is installed.

**Path shorthand used throughout the atelier skills:**
- `<marketplace_root>` = `<stack_name>/`
- `<plugin_root>` = `<stack_name>/<stack_name>/`

The marketplace entry in `marketplace.json` has `"source": "./<stack_name>"`, so `marketplace add <marketplace_root>` followed by `install <stack_name>@<stack_name>` installs the plugin.

## Location

`.atelier/state.yaml` at the root of the directory atelier was invoked in. Create the `.atelier/` directory the first time `/atelier:init` writes state.

## Gitignore policy

- `distribution=just_me` → `.atelier/` is gitignored (add to `.gitignore` if one exists; create one if not and mention it to the user).
- `distribution` ∈ {`team`, `public`, `marketplace`} → `.atelier/` is committed so teammates can resume work.

## Top-level keys

```yaml
version: 1                       # schema version — bump on breaking changes
created_at: <ISO-8601>
last_stage: <init|populate|wire|extend-env|extend-integrations|extend-voice|finalize>
last_updated_at: <ISO-8601>

ethos:
  pain: <plan|verification|memory|safety|roles|craft>   # Q1 dominant branch
  pain_secondary: [<same keys>]                         # multi-select Q1; [] if none
  plan_depth: <lightweight|multi_role|spec|socratic|combined|null>
  verification: [<test_first|cross_model|parallel_review|blind_eval|real_qa|gate>]
  memory: [<decision_ledger|solved_problems|glossary|learnings|external_vault|session_search>]
  safety: [<block_git|warn_shell|scope_lock|hard_gates|maximum>]
  roles: <named|activity|dimensions|fresh_subagent|industry|null>
  craft: <tdd|ddd|vertical_slice|deep_modules|spec_driven|framework|null>
  autonomy: <step|feature|batch|fire>                   # Q3
  codebase: <greenfield|solo|small_team|large_org>      # Q4, base
  codebase_flags: [<data|ui>]                           # Q4, multi-select flags
  platform: [<single|primary_secondary|everywhere|team_custom>]  # Q5
  distribution: <just_me|team|public|marketplace>       # Q6
  synthesis: "<one-sentence ethos the user approved>"

voice:                           # null until extend-voice runs (or Q from init)
  formality: <terse|neutral|warm|null>
  depth: <just_do_it|show_work|teach|null>
  emoji: <never|sparingly|freely|null>
  reference: "<free text — 'write like X' — or null>"

skeleton:
  pipeline_template: <minimal|lean|standard|rigorous|loop_based|design_first|custom>
  phases:                        # ordered
    - name: <slug>               # e.g. plan, build, review
      display: "<Human label>"
      granularity: <one|several>
      skills: [<skill-slug>...]  # populated in Stage 5
  identity:
    stack_name: <slug>
    skill_prefix: <none|match|custom>
    prefix_value: "<string or empty>"
  distribution_target: <same as ethos.distribution; mirrored for convenience>

populate:                        # one entry per skill listed in skeleton.phases[].skills
  <skill-slug>:
    phase: <phase-slug>
    artifact: "<free text>"
    skippable: <yes|no|conditional>
    skippable_condition: "<string or null>"
    loopback: <no|"back to <phase> on <signal>">
    source_asset: "<path or null>"             # user-pointed seed file
    catalog_choice: "<catalog slug or 'custom'>"
    status: <stub|populated|rewritten|edited>  # stub: awaiting populate. populated: wrote by populate. rewritten: machine-regenerated by an extend-* stage. edited: user hand-edited — never overwrite without confirmation.
    populated_at: <ISO-8601 or null>

wiring:                          # null until /atelier:wire runs
  pauses:                        # one entry per phase boundary
    - from: <phase>
      to: <phase>
      pause: <true|false>
  trigger: [<prompt|ticket|pr|signal|schedule>]
  end_condition: <committed|pr_opened|merged|deployed|monitored|explicit>
  parallelism: <serial|within_phase|across_phase>

extensions:
  environment: <null | {languages, frameworks, test_runner, deploy, ci, git}>
  integrations: <null | {issues, comms, design, errors, observability, council, browser, docs}>
  voice: <null | "present" — actual values live under top-level voice:>

existing:                        # captured during /atelier:init if user points at assets
  claude_md: "<path or null>"
  prior_skills_dir: "<path or null>"
  ubiquitous_language: "<path or null>"
  adrs: "<path or null>"
  runbooks: "<path or null>"
  migrating_from: "<path or null>"
```

## Rules for stage skills

1. **Read first, write last.** Open the file at stage start, keep an in-memory copy, only write on completion or at safe checkpoints.
2. **Incremental saves in long stages.** `/atelier:populate` must write state after every individual skill, not only at stage end. If the user Ctrl-Cs, re-invoking resumes from the next `status: stub` entry.
3. **Never overwrite user edits to generated files.** If a skill file on disk has `status: edited`, do not regenerate it without the user's explicit confirmation.
4. **Refuse to run out of order.** `/atelier:populate` without `skeleton` populated → tell the user to run `/atelier:init` first. `/atelier:wire` without all `populate[*].status != stub` → warn, let them override if they want a partial wiring.
5. **Re-running a stage is idempotent when inputs haven't changed.** Running `/atelier:populate` on a fully-populated stack is a no-op. Running it after the user added a new skill stub on disk picks up the new stub only.

## Example — minimal express-path state after `/atelier:init`

```yaml
version: 1
created_at: 2026-04-24T14:02:00Z
last_stage: init
last_updated_at: 2026-04-24T14:06:30Z

ethos:
  pain: verification
  pain_secondary: []
  plan_depth: null
  verification: [gate, parallel_review]
  memory: []
  safety: []
  roles: null
  craft: null
  autonomy: feature
  codebase: solo
  codebase_flags: []
  platform: [single]
  distribution: just_me
  synthesis: "Discipline over speed: every claim of done is verified fresh, every change earns parallel review."

voice: null

skeleton:
  pipeline_template: standard
  phases:
    - {name: think, display: "Think", granularity: one, skills: [brainstorm]}
    - {name: plan, display: "Plan", granularity: one, skills: [write-plan]}
    - {name: build, display: "Build", granularity: one, skills: [execute-plan]}
    - {name: review, display: "Review", granularity: several, skills: [code-review, cross-model-review]}
    - {name: test, display: "Test", granularity: one, skills: [verify-done]}
    - {name: ship, display: "Ship", granularity: one, skills: [land-and-deploy]}
    - {name: reflect, display: "Reflect", granularity: one, skills: [capture-learning]}
  identity:
    stack_name: my-stack
    skill_prefix: none
    prefix_value: ""
  distribution_target: just_me

populate: {}   # populated one skill at a time in Stage 5
wiring: null
extensions: {environment: null, integrations: null, voice: null}
existing: {claude_md: null, prior_skills_dir: null, ubiquitous_language: null, adrs: null, runbooks: null, migrating_from: null}
```
