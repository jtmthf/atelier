---
name: tdd
description: Use when the user wants red-green-refactor enforced. Produces code with tests written first.
phase: build
artifact: (source files + test files committed together)
skippable: no
loopback: back to plan on failing-test-reveals-scope-change
ethos_affinity:
  - craft=tdd
  - pain=verification
  - pain=craft
inputs:
  - plan or spec with testable acceptance criteria
outputs:
  - one (or more) red → green → refactor commits per behavior
depends_on:
  - write-plan
blocks:
  - verify-done
  - code-review
version: 0.1
---

# TDD

**Purpose.** Enforce the red → green → refactor loop. No production code exists without a failing test written first.

**When to use.** Any build step where the acceptance criterion is testable. Default for craft-opinionated ethos; strongly recommended for verification-heavy.

**When NOT to use.** Prototypes, spikes, or design exploration where the goal is to *learn* rather than to ship. In those cases, use `execute-plan` without the TDD gate.

## Inputs

- A plan or spec with numbered acceptance criteria or test scenarios.

## Outputs

- For each behavior: a failing test commit (red), a passing implementation commit (green), an optional refactor commit with tests still green.

## Steps

For each behavior in order:

1. **Red.** Write a failing test that expresses the behavior. Run it. Confirm it fails *for the right reason* — not because of a typo or missing import.
2. **Green.** Write the simplest implementation that makes the test pass. No gold-plating, no speculative generality. If a second behavior is tempting, park it; it has its own red step coming.
3. **Refactor.** If the green code has duplication, unclear naming, or leaking abstractions, clean it up. Tests stay green through every refactor move.
4. Commit after each step. The commit graph reads red → green → refactor for the behavior.

## Verification

- Each behavior has at least one test that fails before the implementation and passes after.
- The full test suite is green before handoff to the next phase.
- No "red" step is skipped. No production code precedes its test.

## Notes

- "Simplest implementation" does not mean trivial — it means *the smallest thing that honestly makes the test pass*. Hardcoding a return value is fine for the first test in a series; subsequent tests will force the real logic out.
- Ethos variant: `pain=verification` + `verification=gate` requires a separate `verify-done` step after TDD to prove green from a fresh shell, not trusting cached state.
