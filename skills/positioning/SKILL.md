---
name: positioning
description: Run a 15-minute positioning session for a startup. Work in order - the market, then the category, then the client segments, then the top three reasons those clients chose you, then the USP per segment, then the position that derives from it. Produces the full message architecture (target market, category, target clients, position, positioning one-liner, value proposition, key messages, elevator story, mission, archetype, personality, voice, triggers, zingers, narrative), three distinct lines (internal positioning statement, external one-liner, tagline), and a brand archetype off the twelve-archetype wheel. Outputs both a markdown pack and a styled PDF of the message architecture. Every session ends with the finished pack - solo founder or whole team in one room. Use when a company needs positioning, messaging, category strategy, a value proposition, brand voice, or an answer to "why us".
license: MIT
metadata:
  author: "Stepan Gershuni, cyber.fund"
  version: "4.0.0"
---

# Positioning

A 15-minute session that produces a positioning statement and the full message
architecture behind it: position, value proposition, key messages, elevator
story, mission, archetype, personality, voice, triggers, zingers, narrative -
plus the compass, the ignore list, the worldview, and the minimum viable proof.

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

**Open input, not multiple choice.** Market, clients, why those clients chose
you, and the USP are the founder's own words. Never offer a menu of candidate
answers there, never draft a suggestion to get them started, and never read a
tidied version back. Ask, wait, capture, move on. A founder shown four
plausible markets picks the best-written one instead of the true one, and
everything downstream inherits the error. Hold all synthesis until the pack.

**Questions.** Category and position are the phases where options belong. If an
interactive question tool is available (for example AskUserQuestion in Claude
Code or Cowork), use it for every forced choice there, and batch up to four
*related* choices per round to protect the time budget. Otherwise ask in plain
text: one question at a time, numbered options, wait for the answer. Never
stack questions in plain-text mode.

**Forced choice.** In the choice phases: no "all of the above". Gut answers
over polished answers - tell the user 30 seconds per question is enough. The
pain of choosing is the exercise.

**Time.** The session targets 15 minutes total. Never block on research; never
loop. Phase budgets are in the session script. Fifteen architecture rows do
not mean fifteen questions: the brand rows below Archetype are drafted and
confirmed in one pass, not asked one at a time.

**Research.** If a subagent tool is available, launch research in the
background during setup. If only web search is available, run a few quick
searches inline. If there is no web access, skip research and say so in the
output. Never invent competitors. Research is consumed at the **category**
phase, not at the positioning statement - it changes which path is honest, so
it has to land before the path is chosen. Category starts at minute 3, so the
runway is short: launch inside the first thirty seconds, and if the findings
are late, take the founder's read, mark the path `pending-research`, and
re-check it against the findings before writing the pack.

**Audit what already exists.** If the company has live copy, quote its
headline lines verbatim and mark each one against the table-stakes list before
writing anything new. Founders discover their homepage is generic faster than
they discover their position.

**Files.** All artifacts live in `positioning/` under the current working
directory (create it if needed). Never overwrite another founder's answers file
or another founder's pack.

**No merge step.** Co-founders either answer together in one session or each
run their own and read the finished packs side by side. Never ask a founder to
paste a co-founder's answers in, and never blend two sessions into one pack.

**Two outputs, always.** Whenever you write `positioning/positioning.md`, also
produce `positioning/positioning.html` and `positioning/positioning.pdf` per
`references/pdf.md`. The markdown is the working document and the source of
truth; the PDF is what actually gets read and forwarded. Regenerate the PDF
from the markdown every time the pack changes, and never hand-edit it.

## Which moment is this?

Every run is a session. Check `positioning/` in the current directory only to
work out whose files are already there:

| State | What to do |
|---|---|
| No `positioning/` dir, or no `answers-*.md` files | Run the session, write `answers-<name>.md` and `positioning.md` |
| Files exist from **this** respondent | Re-run the session, or update the answers that changed - client replies to Q8 are the usual reason - and regenerate the pack in place |
| Files exist from a **different** respondent | Run a fresh session and write it alongside as `answers-<name>.md` / `positioning-<name>.md`. Do not read the other person's answers into this session |

Every row ends the same way: one session, one finished pack. There is no
second-round mode to route to.

## The method in one breath

**Market** first - the name of the market, in their words, one line. Then
**category** - compete, reframe, or create, decided against real research, with
the compass showing which axis the leader owns and which one you introduce.
Market and category are settled before anyone describes a client, because a
segment only means something inside a named market and against a named set of
peers. Then the **clients**: up to three segments the founder names and
describes, with real examples, one of them marked primary, plus who they
ignore and the off-profile deal they are chasing anyway. Then **the top three
reasons those clients chose you**, ranked, asked after telling the founder to
message three clients on the spot, each one tagged belief or evidence and tied
to a segment. Then the **USP**, per segment and built on those three reasons:
the So-what drill down to the value proposition, the differentiator that is
relevant and structural, and the irreversible moment behind "why now". Only
then the **position**, built on the primary segment and compressed into an
ONLYness or FIRSTness statement under 30 words - derived from the USP, never
invented ahead of it. That phase produces **three separate lines and they are
not interchangeable**: the positioning statement (internal, all four ONLYness
slots filled, never published), the positioning one-liner (external, the
website headline, the statement distilled), and the zinger (the tagline -
"Think Different", "Keep Thinking", "Do the Impossible"). Then the archetype
that gives the position a feel and fills four more rows, and a minimum viable
proof. Detail lives in the reference scripts - load only the one you need.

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
- Each of the three reasons clients chose them is labelled **belief** or
  **evidence**. Never present the founder's guess as something a client said.
- A claim that is true by construction is not evidence. Flag it as such.
- The elevator story is dry and factual; the narrative is the emotional
  version of the same facts. If they read the same, one is wrong.
- If it reads like a SaaS landing page, rewrite it drier.

## Files in this skill

- `references/session.md` - the 15-minute founder session (phases, questions, timings)
- `references/research.md` - competitor research briefs and timebox
- `references/archetypes.md` - the twelve-archetype wheel and the 90-second picker
- `references/pdf.md` - fill the HTML, convert to PDF, verify it rendered
- `assets/pack-template.md` - template for `positioning/positioning.md`
- `assets/pack-template.html` - template for the PDF, styled after the framework's architecture slide
- `assets/answers-template.md` - template for per-founder answers files
