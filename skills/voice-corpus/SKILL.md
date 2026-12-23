---
name: voice-corpus
description: "Collects a writer's own passages and edits so AI drafts can be steered by them. Use for 'build a voice corpus', 'save this as a sample', 'capture my edits', 'learn from what I changed', 'add this to my corpus'. Creates one file with samples, before/after edits filed by the fault they fix, and lines that must not be touched."
---

# voice-corpus

A plain file holding how one person writes. Three passages are enough to start. `voice-judge` and `deslop` can both read it.

## What goes in, most useful first

1. **Edits.** What the draft said and what the writer changed it to. These show the direction of the correction, which a finished sample can't.
2. **Whole passages they wrote.** Several paragraphs, so the way one thought leads to the next is visible. Tag each with its form: email, essay, post, instructions.
3. **Fixed lines.** Words that must stay exactly as they are.

**Only the writer's own hand counts.** A draft they approved without changing is evidence that they accepted it. It isn't a sample of how they write. Keep passages exactly as written, mistakes included, and note where each came from. Descriptions of the voice ("warm, direct, wry") are somebody's reading of it. When a description and a passage disagree, the passage wins.

## File edits by the fault they fix

A pile of edits is hard to use. Filed by fault, they can be looked up when the same fault turns up again.

After each edit, write two things:

- **the fault in the before**, named so you'd recognise it in another draft: "ends on a recap", "states a vendor's number as fact", "describes the mess but not what it costs the reader"
- **what the writer did**, described without guessing why

The same writer will make opposite edits. In one issue of a newsletter they might make a passage longer, turn another into a list and delete a third. So don't turn one correction into a rule such as "likes short sentences". Look up the fault, read every edit under it, including any that go the other way, and make the same kind of change.

## Template

```markdown
# Voice corpus: <name>

## Passages
### P1 · <form> · <where from, date>
<the passage, exactly as written>

## Edits by fault
### <the fault, in plain words>
**E1 · <form> · <date>**
Before: <draft>
After: <what they wrote, or "removed">
What they did: <one line>
Reason, if they gave one: "<their words>"

## Fixed lines
- "<exact words>"
```

## Adding to it

- When the writer edits a draft, offer to save the changes that matter. One offer, no interview.
- When they strike a line, put it back or cut it, and file it. A plain "no" settles that line. It doesn't explain itself, so don't invent a reason.
- Treat a correction as local to that piece until they say otherwise or the same one turns up in separate pieces. Then propose one short lesson, with where it applies, and add it only if they agree to the wording.
- Keep the file private unless they decide otherwise. It holds their unpublished writing.
