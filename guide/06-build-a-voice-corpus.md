# Build a voice corpus

A voice corpus is a small file of passages you actually wrote and edits you actually made, kept somewhere a drafting pass can reach it. That is the whole object. Everything else in this essay is about what to put in it and why.

You need one because imitation-first drafting has a prerequisite: something of your own to imitate. The [geometry essay](02-cant-subtract-to-a-voice.md) covers why the alternative fails, why asking a model to write in your voice just averages everyone who writes a little like you and lands back at the generic center. The fix is not a better instruction. It is raw material, handed over in place of the instruction. And you have to build your own, because a borrowed corpus teaches the model to sound like whoever wrote it. The value is entirely in the samples being yours. There is no shortcut around collecting them, and you would not want one, since the collecting is where you start noticing what your voice actually does.

The passages show a model how you write. They don't tell it what the next piece should say. Your facts, opinions and stories from an old post stay in the old post unless you put them in the new one yourself.

## Registers, as an idea

You do not write in one voice. You write in a few. There is the punchy one for a short post, the reflective one you reach for with room to think out loud, the plain teaching one you use to explain something you know to someone learning it. These are registers, and they differ enough that a sample from one drags a draft in the wrong direction when you use it for another. A reflective seed handed to a punchy post makes it long and slow.

So tag every sample. You do not need a grand taxonomy. The form it was written in is usually enough: email, essay, post, instructions. When you draft, pull the samples that match what you are writing. Tagging is what turns the corpus into something usable rather than a pile.

## Your own passages, kept rough

The passages worth keeping are the ones that could only be you: a specific scene, a number you drop and walk past, a flat line where someone else would have performed. Those carry the fingerprint. The generic sentences in your own writing are not worth saving, because they point back at the same center you are trying to get away from. Save several paragraphs at a time where you can, so the way one thought leads to the next comes along too.

Keep them exactly as you wrote them, typos and all. The instinct is to clean a passage up before filing it, and you should resist it. A sanded-smooth seed teaches sanded-smooth voice, which is a step back toward generic. The small roughness, the odd word choice, the sentence that does not quite resolve, is the part a drafting pass most needs to see.

Only your own hand counts. A draft you approved without changing shows that you accepted it, and that is a different thing from how you write. Feed those back in and the corpus slowly turns into a record of the model.

## Capture your edits, and file them by the fault

The highest-value entries come for free, and most people throw them away. Every time you take a clean machine draft and change it by hand, you have both sides: what the draft said and what you did about it. A finished passage can only show where you ended up. The pair shows the direction of the correction.

So save the before as well as the after. Then file the pair under what was wrong with the before, in words you would recognize in another draft. "Ends on a recap." "States a vendor's number as fact." When the same fault turns up in the next draft, you can look it up and see what you did last time.

Filing by fault matters because the same person makes opposite edits. In one issue of my newsletter I made three:

| Fault in the draft | What I did |
|---|---|
| A story ended on a quotable line, "the work most in need of a human is the work that arrives looking like it doesn't." | Made it longer, and named what had been missing |
| Four sources were strung together with joins like "the macro confirms" | Turned the parallel ones into a list |
| The takeaway was a boxed checklist of five questions | Deleted the box and said it in a sentence |

File those as style and you get "write longer", "use lists" and "cut the lists", which are no use to anybody. File them by fault and each one tells you what to do the next time a story ends on a quotable line. The full text of all three is in [real edits](../examples/real-edits.md).

Write down what you did. If you know why, add the reason in your own words. If a model is keeping the file for you, it should leave the reason blank when you haven't given one, because a guess about your taste will steer every draft after it. And treat one correction as belonging to that piece. When the same one turns up in separate pieces, you may have a lesson worth writing down.

## Fixed lines

Some lines must never be touched by any automated pass. An exact quote. A sentence you fought for and got right. Words where the precise phrasing is the entire point. If a cleanup pass paraphrases one of those, it has broken something it cannot see it broke.

So list them, exact words only, and tell every pass to edit around them and never within. If a pattern check ever flags a line that is yours and works, this is where it goes.

## A corpus you can start today

This is the template the [`voice-corpus`](../skills/voice-corpus/SKILL.md) skill uses. You can also copy it into a file and fill it in by hand.

```markdown
# Voice corpus: <name>

## Passages
### P1 · <form> · <where from, date>
<the passage, exactly as written>

## Edits by fault
### <the fault, in plain words>
**E1 · <form> · <date>**
Before: <draft>
After: <what you wrote, or "removed">
What you did: <one line>
Reason, if you know it: "<your words>"

## Fixed lines
- "<exact words>"
```

If you'd like to see [`voice-judge`](../skills/voice-judge/SKILL.md) work before you have samples of your own, there is an [invented writer](../skills/voice-judge/references/sample-corpus.md) you can try it on.

Fill three passages before anything else. Any three that sound like you, tagged and pasted verbatim, is enough to draft against. Then add to it when you write something from scratch that you would put your name on, or when you change a draft in a way you would want it to remember. Keep the file private unless you decide otherwise, since it holds writing you haven't published.
