---
name: positioning
description: Run a 15-minute forced-choice positioning session for a startup. Work in order - target market, then category, then USP, then the position that derives from it. Produces the full message architecture (target market, category, position, positioning one-liner, value proposition, key messages, elevator story, mission, archetype, personality, voice, triggers, zingers, narrative), three distinct lines (internal positioning statement, external one-liner, tagline), a brand archetype off the twelve-archetype wheel, and a 90-day window of proof. Outputs both a markdown pack and a styled PDF of the message architecture. Each co-founder runs it solo; the skill then compiles all answers, surfaces contradictions, and forces decisions. Use when a company needs positioning, messaging, category strategy, a value proposition, brand voice, or founder alignment on "why us".
license: MIT
metadata:
  author: "Stepan Gershuni, cyber.fund"
  version: "3.1.0"
---

# Positioning

A 15-minute forced-choice session that produces a positioning statement and
the full message architecture behind it: position, value proposition, key
messages, elevator story, mission, archetype, personality, voice, triggers,
zingers, narrative - plus the compass, the ignore list, the worldview, and a
90-day proof plan.

Position or be positioned. If you don't pick a category, you will be assigned
one. The market's default setting is disbelief, so competition has shifted from
making claims to surviving verification. This skill forces the choices, then
makes every claim either provable today or a dated bet.

The architecture has two halves and both ship. The logical half - what is it,
why does it matter, why you, why now - is what a buyer can argue with. The
emotional half - archetype, worldview, narrative - is what they cannot copy.
Features get copied overnight, so the second half is increasingly where the
moat is. The finished table is the Magna Carta of the company's messaging:
every hire, every partner, every marketer works from it.

## Operating rules (read first)

**Questions.** If an interactive question tool is available (for example
AskUserQuestion in Claude Code or Cowork), use it for every forced choice, and
batch up to four *related* choices per round to protect the time budget.
Otherwise ask in plain text: one question at a time, numbered options, wait for
the answer. Never stack questions in plain-text mode.

**Forced choice.** No "all of the above". Gut answers over polished answers -
tell the user 30 seconds per question is enough. The pain of choosing is the
exercise.

**Time.** The session targets 15 minutes total. Never block on research; never
loop. Phase budgets are in the session script. Thirteen architecture rows do
not mean thirteen questions: the brand rows below Archetype are drafted and
confirmed in one pass, not asked one at a time.

**Research.** If a subagent tool is available, launch research in the
background during setup. If only web search is available, run a few quick
searches inline. If there is no web access, skip research and say so in the
output. Never invent competitors. Research is consumed at the **category**
phase, not at the positioning statement - it changes which path is honest, so it has to
land before the path is chosen.

**Audit what already exists.** If the company has live copy, quote its
headline lines verbatim and mark each one against the table-stakes list before
writing anything new. Founders discover their homepage is generic faster than
they discover their position.

**Files.** All artifacts live in `positioning/` under the current working
directory (create it if needed). Never overwrite another founder's answers
file.

**Two outputs, always.** Whenever you write `positioning/positioning.md`, also
produce `positioning/positioning.html` and `positioning/positioning.pdf` per
`references/pdf.md`. The markdown is the working document and the source of
truth; the PDF is what actually gets read and forwarded. Regenerate the PDF
from the markdown every time the pack changes, and never hand-edit it.

## Which moment is this?

If the user asked for a specific mode in plain words ("compile", "start
over", "new session"), obey that. Otherwise check `positioning/` in the
current directory and route:

| State | Moment | Script |
|---|---|---|
| No `positioning/` dir, or no `answers-*.md` files | First run - run the session | `references/session.md` |
| One or more `answers-*.md`, no `positioning.md` | Ask: run your own session, or compile the team's answers now? | `references/session.md` or `references/compile.md` |
| `positioning.md` exists | Offer: a new founder session, or recompile to update the pack | `references/session.md` or `references/compile.md` |

A solo founder goes straight from session to the full pack - compile is only
for teams.

## The method in one breath

**Target market** first: who you speak to, who you ignore, and which
off-profile deal you are chasing anyway. Then **category** - compete, reframe,
or create, decided against real research, with the compass showing which axis
the leader owns and which one you introduce. Then **USP**: the So-what drill
down to the value proposition, the differentiator that is relevant and
structural, and the irreversible moment behind "why now". Only then the
**position**, compressed into an ONLYness or FIRSTness statement under 30
words - derived from the USP, never invented ahead of it. That phase produces
**three separate lines and they are not interchangeable**: the positioning
statement (internal, all four ONLYness slots filled, never published), the
positioning one-liner (external, the website headline, the statement
distilled), and the zinger (the tagline - "Think Different", "Keep Thinking",
"Do the Impossible"). Then the archetype that gives the position a feel and
fills four more rows, and a minimum viable proof plus three dated proofs for
the next 90 days. Detail lives in the reference scripts - load only the one you
need.

## Quality rules (apply to every artifact)

- No sentence over 20 words, except the positioning statement, which is long
  on purpose and keeps all four of its slots. Brevity belongs in the one-liner
  and the zinger.
- Never call the positioning statement just "the statement". Say which of the
  three lines you mean and who reads it.
- No unverifiable adjectives: innovative, cutting-edge, world-class, unique,
  seamless, revolutionary. Plus whatever the research returns as table stakes.
- Every claim is either true today or explicitly a bet with a proof date.
- Aspirational is written "By [date] we will..." - never "We are...".
- A claim that is true by construction is not evidence. Flag it as such.
- The elevator story is dry and factual; the narrative is the emotional
  version of the same facts. If they read the same, one is wrong.
- If it reads like a SaaS landing page, rewrite it drier.

## Files in this skill

- `references/session.md` - the 15-minute founder session (phases, questions, timings)
- `references/research.md` - competitor research briefs and timebox
- `references/archetypes.md` - the twelve-archetype wheel and the 90-second picker
- `references/compile.md` - merge co-founder answers, force tiebreaks, emit the pack
- `references/pdf.md` - fill the HTML, convert to PDF, verify it rendered
- `assets/pack-template.md` - template for `positioning/positioning.md`
- `assets/pack-template.html` - template for the PDF, styled after the framework's architecture slide
- `assets/answers-template.md` - template for per-founder answers files
