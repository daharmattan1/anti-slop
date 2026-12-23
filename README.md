# anti-slop

Writing instructions for AI tools, for a draft that still reads like AI after you've told it to remove the AI words.

You can't subtract your way to a voice. Taking phrases out leaves you with a tidier version of whatever the draft was already saying, and often it wasn't saying much. My working definition of the whole job:

> "writing intelligence is the ability to decide what deserves to be said, develop the implications of what's there, and recognize when the reader has had enough."

The rules and skills here ask a model to do those three things, then check its edit against your original so it hasn't added a fact or made you sound surer than you were.

## One real edit

An issue of my newsletter had a story about work handed over with a product spec. The AI draft had no banned phrases in it and ended the story like this:

> "the work most in need of a human is the work that arrives looking like it doesn't."

I replaced it with this:

> "What was missing was the hundred small calls about emphasis and structure and which capability claims were actually true enough to put in front of a customer. The expertise required was in the finish, and in this case the finish never happened."

The new version is longer, and it says what was missing. There are more in [real edits](examples/real-edits.md).

## Use it

**Paste one file.** This is the quickest way in. Then ask for a draft, or give it one you have.

| Your tool | File | Where it goes |
|---|---|---|
| Claude Code | [`anti-slop.claude.md`](rules/anti-slop.claude.md) | `CLAUDE.md` |
| Tools that read `AGENTS.md` | [`anti-slop.agents.md`](rules/anti-slop.agents.md) | `AGENTS.md` |
| Cursor | [`anti-slop.cursor.mdc`](rules/anti-slop.cursor.mdc) | copy into `.cursor/rules/` |
| GitHub Copilot | [`anti-slop.copilot.md`](rules/anti-slop.copilot.md) | `.github/copilot-instructions.md` |
| Anything else | [`anti-slop.system-prompt.md`](rules/anti-slop.system-prompt.md) | the system prompt or the chat |

**Or install the skills**, if your tool supports them:

```bash
npx skills add daharmattan1/anti-slop
```

You can also copy a folder from [`skills/`](skills/) to where your tool loads skills. Take the whole folder, because some skills read a second file inside it. Start with `deslop`.

| Skill | Use it when | What you get back |
|---|---|---|
| [`deslop`](skills/deslop/SKILL.md) | a draft reads like AI | the finished edit, the main changes as was and now, and up to three questions only you can answer |
| [`agitate`](skills/agitate/SKILL.md) | a draft is tidy and has no point, or you only have notes | an idea to build it on and an order. Given a draft, the rebuilt piece |
| [`compress`](skills/compress/SKILL.md) | it's too long | a shorter version and numbered cuts, so you can put any of them back |
| [`voice-corpus`](skills/voice-corpus/SKILL.md) | you want drafts steered by your own writing | one file of your passages, and your edits filed by the fault each one fixed |
| [`voice-judge`](skills/voice-judge/SKILL.md) | you want to know if a draft sounds like you | the lines that don't, each beside a passage of yours. No score |

## What it can't do

- Tell you whether the piece was worth writing.
- Supply an experience, a number or an opinion you didn't give it. It should ask, or leave the claim out.
- Judge your voice without samples you wrote yourself.
- Get you past an AI detector. It doesn't try.
- Follow its own instructions every time. Read the edit next to your original before you publish it.

## If you used the first version

It banned phrases, counted dramatic pauses and scored voice out of 100. This one treats a pattern as a question about a line, and leaves the line alone when it's doing a job. Replace your old rules file.

## Read more

[Start here](guide/00-start-here.md) has the method on one page and a map of the guide. [Before and after](examples/before-after.md) has invented pairs, including one where the right edit is to change nothing.

## Licence

Code, meaning `rules/` and `skills/`, is MIT ([LICENSE](LICENSE)). Content, meaning `guide/` and `examples/`, is CC BY 4.0 ([LICENSE-CONTENT](LICENSE-CONTENT)).

Built by Victor Sowers, who writes about the craft at [SteepWorks](https://steepworks.io).
