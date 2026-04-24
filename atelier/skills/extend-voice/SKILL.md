---
name: atelier-extend-voice
description: Use to add or re-tune a shared voice style for all skills in an atelier stack — terse, warm, teacher-tone, or "write like [person or publication]." Optional layer — only needed if voice was skipped during /atelier:init or if the current voice has drifted. Triggers on "/atelier:extend-voice", "my skills sound off", "make them terser", "set a voice for my stack". Writes a VOICE.md style guide every skill references, and optionally patches existing skills to match.
---

# `/atelier:extend-voice` — Stage 7c: voice and style (optional)

Voice is a structural decision: it affects every generated skill. When a user answers the voice question in `/atelier:init`, the answer is captured and carried into populate. Users who skip voice in init can add it here, or re-tune it if the stack drifted.

**State file:** reads and writes `.atelier/state.yaml`. See `../../references/state-schema.md`.

## The four dimensions

Same as the optional question at the end of Stage 2.

- **Formality** — `terse` / `neutral` / `warm`.
- **Explanation depth** — `just_do_it` / `show_work` / `teach`.
- **Emoji** — `never` / `sparingly` / `freely`.
- **Voice reference** — free text. "Write like <person, publication, author>." Lets the user paste a voice exemplar by name without enumerating every attribute.

Show them as a single screen. Defaults: `neutral` / `show_work` / `never` / blank. Accept or edit.

Store under top-level `voice:` key in state. Set `extensions.voice = "present"`.

## Write VOICE.md

Write `<plugin_root>/VOICE.md` — a short style guide every skill can reference:

```markdown
# Voice

<Stack name> skills share a voice:

- **Formality.** <prose for formality choice — e.g., "Terse. No throat-clearing, no restating the question. Short sentences. The user is an expert and doesn't need warmup.">
- **Explanation depth.** <prose — e.g., "Show your work. Reasoning before conclusions. The user should understand *why* a step matters, not just what to do.">
- **Emoji.** <prose — e.g., "Never in skill output. Code comments stay clean too.">
- **Reference.** <if set, include the free-text reference verbatim. Otherwise omit this line.>

## Examples

**Instead of:** "I'll now analyze your codebase to determine the architecture."
**Say:** "Reading the codebase."

**Instead of:** "🎉 Great question! Let me walk you through..."
**Say:** "Here's how it works."

(etc. — generate 3–5 example pairs from the voice keys.)
```

## Patch existing skills (optional)

If `populate[]` has any `status: populated` entries, offer to patch them:

> "You have `<N>` populated skills. Patch them to match the new voice?"

If yes, delegate one sub-agent per skill, in parallel:

```
Task: Rewrite a SKILL.md to match a voice style guide.
Skill path: <path>
Voice guide: <contents of VOICE.md>
Rules: Preserve all frontmatter, all steps, all inputs/outputs. Only rewrite prose tone. Don't change the skill's behavior, purpose, or structure. Keep markdown headings identical. If a section is already voice-appropriate, leave it.
```

Collect results, show diffs, approve per skill. Mark approved ones `status: rewritten` in state — distinct from `edited` (user hand-edit, never overwrite) so future populate runs know the body was machine-regenerated and can re-rewrite it if voice changes again. Update `populated_at` to now.

## End-of-stage prompt

> "Voice saved to `<plugin_root>/VOICE.md`. Run `/atelier:extend-env`, `/atelier:extend-integrations`, or `/atelier:finalize` when ready."

---

## Notes

- Voice set in `/atelier:init` → carries into populate automatically; this stage is only for re-tuning or adding later.
- Voice set here → requires the patch pass to propagate through already-populated skills.
- The `reference` free-text field is the most powerful lever. "Write like Michael Lewis" or "write like 37signals blog posts" compresses a lot of voice decisions into one line.
