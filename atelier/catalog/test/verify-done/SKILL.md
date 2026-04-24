---
name: verify-done
description: Use before any claim of "done." Produces cited evidence that the verification command passed fresh.
phase: test
artifact: docs/verify/<slug>-evidence.md
skippable: no
loopback: back to build on failure
ethos_affinity:
  - verification=gate
  - pain=verification
  - autonomy=fire
inputs:
  - plan file (for the named verification commands)
  - access to the build artifact / running system
outputs:
  - evidence file quoting each verification command's output
depends_on:
  - execute-plan
blocks:
  - ship
  - land-and-deploy
  - retro
version: 0.1
---

# Verify Done

**Purpose.** Before any "done" claim is accepted, prove it. Run the plan's verification commands fresh — not from cache, not from memory — and quote the output. Attack the failure mode where the agent says "looks good" without checking.

**When to use.** Every pipeline that has verification gates. Mandatory for `autonomy=fire` regardless of other ethos choices (see `ETHOS-DISCOVERY-TREE.md`, Q3 commentary).

**When NOT to use.** Never. If the ethos says done-claims don't need verification, the stack should be `autonomy=step` and this skill becomes an opt-in recommendation.

## Inputs

- The plan file (from `write-plan`) or manifest (from `specify`) — contains the verification commands.
- A clean environment to run them in — fresh shell, no cached state.

## Outputs

- `docs/verify/<slug>-evidence.md` with: each verification command, its exact invocation, its stdout/stderr, its exit code, timestamp.

## Steps

1. Read the verification commands from the plan. If any step has no verification command, halt — the plan is incomplete.
2. Open a fresh shell. Do not reuse the build shell.
3. For each verification command, run it exactly as specified. Capture stdout, stderr, exit code.
4. Quote the output in the evidence file. Do not paraphrase. Do not summarize. Actual command output only.
5. If any command fails, halt the pipeline and surface the failure. Do not proceed. Do not "retry until it works."

## Verification

- Every verification command from the plan is present in the evidence file.
- Every exit code is 0 (or the plan's explicit expected non-zero).
- The evidence file timestamps are all within the current run — no stale evidence allowed.

## Notes

- The "fresh shell" rule matters. An agent that ran `yarn build` earlier in the conversation and says "I already verified" does not satisfy this skill.
- Ethos variant: `codebase=data` adds schema-diff verification to the default command set; `codebase=ui` adds screenshot verification.
