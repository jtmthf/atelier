---
name: scope-guard
description: Use when the user wants destructive-command warnings and edit-scope locks active during risky work. Produces an active guard and a release hook.
phase: safety
artifact: .stackbuilder/guard.yaml (active guard state)
skippable: yes
loopback: no
ethos_affinity:
  - pain=safety
  - autonomy=step
inputs:
  - user's declared scope (directory / glob) and risk level
outputs:
  - active guard that warns on destructive shell commands and blocks edits outside scope
depends_on: []
blocks: []
version: 0.1
---

# Scope Guard

**Purpose.** When work carries real risk, install a guard that (a) warns before any destructive shell command and (b) blocks edits outside a declared directory. Release the guard explicitly when the work is done.

**When to use.** Debugging a tricky bug, migrating a schema, touching a customer-facing surface, running fire-and-forget autonomy for more than a few minutes.

**When NOT to use.** Read-only exploration, documentation work, or trivial changes where the blast radius is inherently bounded.

## Inputs

- The scope: a directory path or glob inside which edits are allowed.
- The risk level: `strict` (block destructive shell commands entirely), `warn` (pause and confirm before destructive commands).
- Optional: a list of additional commands to treat as destructive (team-specific).

## Outputs

- `.stackbuilder/guard.yaml` with: scope, risk level, active-since timestamp, destructive-command list.
- A release hook — an explicit "release guard" step the user must invoke when done.

## Steps

1. Read the user's declared scope. Resolve to an absolute path.
2. Write the guard state file.
3. Install the hook that: checks every Edit / Write against scope and refuses if outside; checks every shell command against the destructive list and pauses (strict: blocks; warn: confirms).
4. Surface the guard state to the user: "Guard active — edits restricted to X, destructive commands Y." Keep the message on-screen at a cadence (at start of each response) until released.
5. Release only on explicit user request. Do not time out; do not auto-release.

## Verification

- Guard state file exists and matches the user's declared scope.
- At least one test destructive command was intercepted (as a sanity check) before real work starts.

## Notes

- Destructive defaults: `rm -rf`, `git reset --hard`, `git push --force`, `DROP TABLE`, `TRUNCATE`, `drop database`, `kill -9`, production deploy commands. Team can extend.
- Ethos variant: `pain=safety` at maximum composes this skill with a git-hook layer that blocks dangerous git operations outright even outside an active guard session.
