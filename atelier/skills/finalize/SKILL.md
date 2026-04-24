---
name: atelier-finalize
description: Use to finish an atelier-built stack — generate install instructions in README, commit the stack, offer a validation pass, and tell the user how to install and try it. Triggers on "/atelier:finalize", "ship my stack", "finalize and deliver", "wrap it up". Runs after /atelier:wire (extensions optional). Terminal stage — after this, the stack is ready to install.
---

# `/atelier:finalize` — Stage 8: deliver

Everything before this stage produced working files on disk. Finalize is about making them installable, shippable, and (optionally) validated.

**State file:** reads and writes `.atelier/state.yaml`. See `../../references/state-schema.md`.

## Precondition

- `skeleton` populated.
- `wiring` non-null (pipeline wired).
- At least one skill `populate[*].status != stub`.

If wiring is null but the user insists on finalizing, warn them: "You haven't wired the pipeline yet. You'll get installable skills but no orchestrator. Proceed anyway?"

---

## What finalize writes

### 1. README.md

Replace the stub written by `/atelier:init` with a real README, placed at the marketplace root (`<stack_name>/README.md`). The shape depends on `distribution_target`:

**Common to all:**

- Title (stack name).
- One-line description (ethos synthesis).
- "What this stack does" — a paragraph summarizing the pipeline.
- "Pipeline" — pull the phase table from PIPELINE.md.
- "Install" — distribution-specific (below).
- "Usage" — how to invoke the orchestrator; example prompt.

Every atelier stack is a Claude Code **plugin wrapped in a local marketplace**. Users install it via `/plugin marketplace add` + `/plugin install`, not `--plugin-dir`. See [code.claude.com/docs/en/plugin-marketplaces](https://code.claude.com/docs/en/plugin-marketplaces).

**Canonical install — local path (works for all distribution targets):**

```
/plugin marketplace add <absolute-or-relative-path-to-stack_name>
/plugin install <stack_name>@<stack_name>
```

The first command registers the marketplace (the outer `<stack_name>/` directory). The second installs the plugin; the `@<stack_name>` suffix names the marketplace it came from.

After install, invoke skills as `/<stack_name>:<skill-slug>`. To pick up edits: `/plugin marketplace update <stack_name>` followed by `/plugin install <stack_name>@<stack_name>` again (reinstall from the updated marketplace). Never tell users to use `--plugin-dir` or `/reload-plugins` — those are for a different workflow.

**If `distribution_target=just_me`:**

- Install with the local-path form above, pointing at wherever the stack lives on disk.
- No "updates" section needed — the user edits the stack in place and re-runs `/plugin marketplace update` + reinstall.

**If `distribution_target=team`:**

- Teammates `git clone` the repo, then run the local-path install:
  ```
  /plugin marketplace add <path-to-cloned-repo>
  /plugin install <stack_name>@<stack_name>
  ```
- "Keeping it updated" section: `git pull`, then `/plugin marketplace update <stack_name>`, then reinstall the plugin.
- Link to CONTRIBUTING.md.

**If `distribution_target=public`:**

- Publish the repo to GitHub. Users install directly from the GitHub source:
  ```
  /plugin marketplace add <owner>/<repo>
  /plugin install <stack_name>@<stack_name>
  ```
- Badges: version, license, CI status.
- "Contributing" section linked to CONTRIBUTING.md.
- Link to CHANGELOG.md.

**If `distribution_target=marketplace`:**

- Submit via the one-click flow at claude.ai/settings/plugins/submit or platform.claude.com/plugins/submit. Once listed, users install via the in-app marketplace UI.
- Keep the GitHub install form documented as a fallback, for users who want to pin a specific branch or fork.
- Plugin manifest summary.
- Everything from public plus marketplace metadata (`homepage`, `repository`, `license`, `keywords` populated in **both** `plugin.json` and the `marketplace.json` plugin entry).

**Neutrality check.** The README should not name any inspiration collection. If the ethos synthesis or user-authored text mentions one, ask the user whether to keep it (it's their stack, their call) or strip.

### 2. Install script (optional)

Skip unless explicitly requested. The canonical install is already two slash-commands the user types inside Claude Code (`/plugin marketplace add` + `/plugin install`); a shell script that copies files into `~/.claude/skills` would bypass the plugin system and break the `/plugin marketplace update` flow. If the user insists on a one-liner for team onboarding, write `<marketplace_root>/INSTALL.md` with the exact two commands and a note that the plugin system handles the rest.

### 3. Initial commit (if in a git repo)

If the current directory is a git repo (or the marketplace root `<stack_name>/` is one — check both):

- `git add <stack_name>/`.
- `git commit -m "Initial stack via atelier — <ethos synthesis sentence>"`.

Do NOT force-push or push to a remote. Leave that to the user.

If not in a git repo, offer to `git init` inside the marketplace root (`<stack_name>/`).

### 4. Validation pass (optional, for `distribution >= public`)

> "Run a validation pass? I'll check the stack against its declared ethos — every phase in PIPELINE.md has at least one populated skill, every trigger in the orchestrator resolves to a real skill, the voice style is consistently applied, and no neutrality violations (named inspiration collections) survived."

If yes, delegate a sub-agent:

```
Task: Validate an atelier-generated stack against its own ethos.
Stack path: <path>
State: <path to .atelier/state.yaml>

Check:
1. `<marketplace_root>/.claude-plugin/marketplace.json` exists, parses as valid JSON, has non-empty `name`, `owner.name`, and a `plugins` array with exactly one entry whose `source` is `"./<stack_name>"` and whose `name` matches `skeleton.identity.stack_name`.
2. `<plugin_root>/.claude-plugin/plugin.json` exists, parses as valid JSON, has non-empty `name`, `description`, `version`. `name` matches the marketplace plugin-entry `name` and `skeleton.identity.stack_name`.
3. Every `<plugin_root>/skills/<slug>/SKILL.md` has valid YAML frontmatter with non-empty `name` and `description` (≤1024 chars, no XML tags, no reserved words "anthropic"/"claude"), and `name` is lowercase + hyphens only, ≤64 chars.
4. PIPELINE.md: every phase has at least one skill listed that also exists on disk under `<plugin_root>/skills/`.
5. ORCHESTRATOR.md: every referenced skill slug resolves to an on-disk `<plugin_root>/skills/<slug>/SKILL.md`.
6. Voice consistency: if voice is set, spot-check 3 skills for tone alignment.
7. Neutrality: grep for named inspiration collections. Report any hits.
8. README install block uses the `/plugin marketplace add` + `/plugin install <stack>@<stack>` form — grep for `--plugin-dir` and fail the check if it appears.

Report:
- PASS / FAIL per check.
- Specific file paths and line numbers for any failures.
- Suggested fixes.
```

Show the report. Offer to fix failures by re-invoking the relevant stage.

### 5. "Push to remote?" prompt

For `distribution >= public`:

> "Want to push this to GitHub? I can create a new repo and push — you'll need to confirm before anything leaves your machine."

Do not push without explicit confirmation. If the user wants to push, ask for the remote URL; run `git remote add origin <url>` and `git push -u origin <branch>`.

---

## End-of-stage message

After everything is written and (optionally) committed:

> "Your stack is done. Install it in Claude Code with:
>
> ```
> /plugin marketplace add <absolute-path-to-stack_name>
> /plugin install <stack_name>@<stack_name>
> ```
>
> Then say '<example trigger>' to your Claude and watch it walk through <phase list>. Invoke individual skills as `/<stack_name>:<skill-slug>`.
>
> To pick up edits later: `/plugin marketplace update <stack_name>`, then reinstall the plugin.
>
> To add an extension later, run `/atelier:extend-env`, `/atelier:extend-integrations`, or `/atelier:extend-voice` from this directory — state is preserved.
>
> To modify a skill, edit its SKILL.md directly and re-run `/atelier:populate` to refresh any dependents."

Substitute the actual `stack_name` and the absolute path to the marketplace root before showing the message.

Update state: `last_stage: finalize`, `last_updated_at: <now>`.

---

## Failure modes

- **No changes to commit.** Maybe the user hand-committed along the way. Skip the commit step, say so, proceed.
- **Install script permission denied.** Print the chmod command for the user to run manually.
- **Validation failures in a `just_me` stack.** Non-blocking; show them but don't push back. The user can fix them if they care.
- **Pre-existing README.md with user edits.** Back it up to `README.md.backup-<timestamp>` before overwriting, and tell the user.
