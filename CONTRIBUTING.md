# Contributing

This repo gets better when people who actually fight slop for a living add what they've caught.
The most useful contribution is not code — it's a **slop pattern** you've seen in the wild that the
taxonomy misses.

## Submit a slop pattern

Open an issue (or a PR against `guide/01-slop-taxonomy.md` and `skills/deslop/references/patterns.md`)
with:

1. **The tell** — the phrase, structure, or move, named plainly.
2. **What it costs the reader** — one line. "It sounds like AI" isn't a cost yet. What do they lose,
   misread or have to work out?
3. **A before/after** — a short synthetic example showing the slop and a fix. Invent it; don't paste
   anyone's real copy. The after can't contain a fact the before didn't have. If the fix needs one, show
   the question you'd ask the writer.
4. **When to leave it alone** — a sentence where the same pattern is doing a job. If you can't think of
   one, say so.
5. **Where it goes** — which of the taxonomy's sections it belongs to (invented logic, nobody decided
   anything, said twice, a shape where the facts should be, the piece talking about itself, performance,
   words, or one of the format sections), or propose a new one.

Good patterns are specific and testable. "AI writing is generic" is not a pattern; "every section
ends on a two-beat 'X. Not Y.' closer" is.

An entry that flags good writing is worth reporting too. Send the sentence it got wrong.

## What makes a pattern land here

- It survives a banned-word scan (the interesting tells always do).
- It generalizes past one topic or author.
- It comes with a fix, not just a complaint.

## Docs, rules and skills

- Prose changes: keep the repo's own standard. A contribution to an anti-slop guide that reads as slop
  won't merge — run your text through `deslop` first.
- Rules changes: the same rules ship as five files, one for each place they get pasted:
  `anti-slop.claude.md`, `anti-slop.agents.md`, `anti-slop.cursor.mdc`, `anti-slop.copilot.md` and
  `anti-slop.system-prompt.md`, all in `rules/`. Change all five together.
- Skill changes: keep them self-contained (no external dependencies, no private data, and every file the
  skill mentions inside its own folder) and add a smoke test showing the behavior.

## Ground rules

- No real third-party copy, no private/identifying data in examples — synthetic or your own only.
- MIT for code (`rules/`, `skills/`), CC BY 4.0 for content (`guide/`, `examples/`). By contributing
  you agree your contribution ships under those licenses.
