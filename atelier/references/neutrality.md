# Neutrality — the rule about inspiration collections

Atelier was shaped by studying several existing skill collections. **Never name any of them in output the user reads.** No stack names, no GitHub handles, no "this is like that other tool's X."

## Why

Three reasons:

1. **The user's stack is theirs.** Framing it as a derivative undersells their choices and over-promises familiarity. Someone coming from collection X will expect X's exact behaviors; someone who's never heard of X gets confused by the reference.
2. **The patterns are not owned.** Red-green-refactor, multi-role review, decision ledgers, scope locks — these predate any specific skill collection. Crediting one collection for a pattern is both inaccurate and limiting.
3. **Future-proofing.** Inspiration collections come and go. If atelier starts naming "superpowers" or "gstack" in generated output, the output dates itself the moment that collection changes, forks, or disappears.

## How to phrase things instead

| Tempting | Neutral |
|----------|---------|
| "Like gstack's `/ship` skill" | "A skill that merges a PR, waits for CI, and verifies the deploy" |
| "A superpowers-style brainstorming skill" | "A Socratic brainstorming skill" |
| "Uses the-startup's role metaphor" | "Uses named-role reviewers (product, eng, design)" |
| "Borrowed from compound-engineering" | "A fan-out review pattern" |

Describe the **behavior** and **the pattern**, not the provenance.

## The one exception

Atelier's own README can acknowledge that the meta-skill was informed by studying existing collections, in a single general-purpose sentence without naming any of them. Something like: *"Atelier's patterns come from studying how real practitioners have composed their own stacks."* That's the entirety of the permitted disclosure. No list of collections. No links. No names.

## When the user brings them up

If the user says "make me a stack like superpowers," answer the intent, not the literal ask: "Tell me which parts of how you work today you'd want that stack to encode — what's working, what's frustrating?" Then route through ethos discovery. Do not import the named stack's skills wholesale; re-derive from the user's ethos.

The user is allowed to point atelier at an existing collection as a migration source (`/atelier:init` Round 4 — existing assets). In that case, atelier reads the source to understand the user's conventions, but generated skills still use neutral language. The migration becomes a seed, not a re-skin.
