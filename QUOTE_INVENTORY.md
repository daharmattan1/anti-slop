# Quote Inventory (threshold >= 40 consecutive words)

Regenerated mechanically by `_tools/quote_inventory.py`. Every flagged run is
deep-checked to confirm it is original prose, not a verbatim third-party passage.

Flagged runs (40 words or more): 21. All are the author's own writing or were written for this repo.
None reproduces a third-party book, article or advertisement. Runs that appear both as a blockquote and
as an inline quote are counted twice by the script.

| File | Kind | Words | What it is |
|------|------|-------|-----------|
| examples/real-edits.md | blockquote and inline | 42-65 | the author's own newsletter, blog and draft passages, before and after his edits |
| README.md | blockquote and inline | 42 | one of the same newsletter edits |
| examples/before-after.md | blockquote | 46 | invented office notice, shown twice because the right edit is no edit |
| guide/00-start-here.md | blockquote | 57 | invented draft |
| guide/03-stance-vs-cadence.md | blockquote | 41-64 | worked demonstration sentences |
| guide/principles/sentence-rhythm.md | blockquote | 54-61 | original rhythm demonstrations |
| skills/*/SKILL.md (all five) | description | 53-60 | the skills' own descriptions |

## Fair-use paraphrase log (attributed, NON-verbatim)

`guide/principles/masters-as-lenses.md` and `copywriting-methodology.md` name real advertising
writers and describe their techniques and campaigns. Every reference is an **attributed paraphrase
in original words** — no advertisement, headline, or book passage is reproduced verbatim; famous
copy is *described*, not quoted; books appear as further-reading pointers, not excerpts. This is
attributed critical commentary on ideas/methods (fair use), not redistribution of protected copy.

| Doc | Reference | Treatment |
|-----|-----------|-----------|
| masters-as-lenses | Ogilvy (luxury-car ad) | Described the "one quiet concrete detail" technique; ad line NOT quoted |
| masters-as-lenses | Hopkins (toothpaste / process-vividness) | Described the reader-confirms-it technique; no ad text reproduced |
| masters-as-lenses | Caples (famous headline arc) | Described structure (embarrassment→triumph); headline NOT quoted |
| masters-as-lenses | Kennedy (maxim) | Short attributed paraphrase of an idea |
| copywriting-methodology | Hopkins (reader self-interest) | Attributed short paraphrase, flagged inline |
| sentence-rhythm + masters | Provost (rhythm passage) | Provost's famous passage deliberately NOT reproduced; a fresh original demonstration written; idea attributed by name |

`00-start-here`, `content-principles` and `productive-tensions` hold no third-party quotes. Their examples
are invented unless marked as real.

## How to re-verify

```bash
python _tools/quote_inventory.py . --threshold 40
```
