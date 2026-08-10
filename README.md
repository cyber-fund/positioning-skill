# Positioning

A 15-minute session with your AI agent that produces a real positioning
statement - and the full message architecture a startup needs to hold the
position. It starts from your market and your actual clients, and it makes you
ask those clients why they picked you.

Position or be positioned. If you don't pick a category, you will be assigned
one. And since the market's default setting today is disbelief, claims don't
compete anymore - proof does. This skill forces the choices most teams avoid,
then turns every claim into something provable today or a dated bet.

## How it runs

One session, 15 minutes, and you end it holding the finished pack. Open your AI
tool in your project and type `/positioning`. It asks who you are and what the
company does - and while you keep answering, it quietly researches your
competitors in the background.

Then it walks you through the questions in a fixed order, because the order is
the method.

The opening questions are yours to answer, not multiple choice. The skill will
not offer you a menu of markets or a draft differentiator "to get you started",
because you'd pick the best-written option instead of the true one. It asks,
it shuts up, it writes down your words. Everything it derives comes at the end.

**Market.** What market are you in? Not the category you'd like to own - the
one you sell into today, named the way you'd name it. One line.

**Category.** Research lands here, before you choose - because it decides which
path is honest. It shows what every competitor says (so you can't say it), what
none of them say (your opening), and which axis the leader owns. It also quotes
your own homepage back to you and marks the lines that are generic. Then you
pick: compete with the leader, change what "good" means, or create a new
category. This is the one phase where the skill puts options on the table.

**Clients.** Now, inside that market and against those peers: who are your
clients? Up to three types, and you choose the types. For each: the role, two
or three real names, and a line on what makes them buy. Then you mark one
primary - that's the one the position gets built on. Plus: who are you
*deliberately* not selling to, and which deal are you chasing right now that
you just said you shouldn't be?

**The top three reasons they chose you.** Ranked. Before you answer, the skill
tells you to message three clients on the spot and ask them. You don't wait for
the replies - you answer from your own read, and each of the three is filed as
**belief** (your guess) or **evidence** (a client's actual words) and tagged to
the segment it came from. When the replies land you re-run and update, and
everything downstream regenerates.

**USP - per segment.** Built on those three reasons, not on what you'd like to
be true. It keeps asking "so what?" until you hit the wall, then asks why you
and not the alternative - separately for each client segment, because a
treasurer doesn't buy what a developer buys. Then, once: what changed in the
world that makes this urgent now.

**Position.** *Now* you write it, derived from the primary segment's USP rather
than invented ahead of it. This produces three separate lines and the skill
will not let you confuse them: the **positioning statement** (internal, never
published, all four ONLYness slots filled - it's long on purpose), the
**positioning one-liner** (the distilled version that goes on your website),
and the **zinger** (the tagline: "Think Different", "Keep Thinking", "Do the
Impossible").

**Brand.** You pick how the brand should feel from a twelve-archetype wheel -
the skill proposes one with its reasoning, you overrule it if it's wrong. That
one choice fills four more rows: personality, voice, emotional triggers, and
the narrative. It also sends you to
[thebrandarchetypes.com](https://thebrandarchetypes.com/archetypes/) and tells
you to spend five minutes there afterwards: all twelve written up with real
brands on each. You'll recognise your competitors on that wheel, and you'll
spot the archetype you've been drifting into by accident. Changing the row is a
one-line edit and everything under it redraws.

**Proof.** The smallest real thing that makes the position credible on day one.
Then it fact-checks your claims like a suspicious customer would. Anything it
can't verify is rewritten as "By [date] we will…" instead of "We are…", with
the date and the mechanism logged.

Your answers are saved to a file, the pack is generated, done.

### Co-founders

Two ways, and no third one. Either you sit in a room and answer together in one
session, or each of you runs your own and you read the finished packs side by
side. There is no merge step: the skill will never ask you to paste a
co-founder's answers in, and it will never blend two sessions into one
document. If a second person runs it in the same folder, their pack is written
alongside yours instead of over it.

## What you get

A `positioning/` folder in your project with a working document, plus a styled
PDF of the message architecture you can actually send to a new hire or an
agency. The markdown is the source of truth; the PDF is regenerated from it.

- **Three lines, labelled** - the internal positioning statement, the external
  one-liner for your website, and the tagline
- **Message architecture**, both halves:
  - *Positioning* - target market, category, target clients, position,
    positioning one-liner, value proposition, key messages, elevator story
  - *Brand* - mission, archetype, personality, voice, triggers, zingers,
    narrative
- **The top three reasons clients chose you**, ranked, each marked belief or
  evidence and tied to a segment
- **Client table** - up to three segments side by side, with what each one buys
  on and the value proposition and differentiator for each
- **Current copy audit** - your live headlines, marked table stakes, borrowed,
  or actually yours
- **Category decision** - compete, reframe, or create, with what you give up
- **Compass** - the axis the leader owns, the axis you introduce, and the empty
  quadrant
- **Ignore list** - who you serve, who you deliberately don't
- **Worldview** - what changed in the world and the question you exist to
  answer, timestamped
- **Proof** - the minimum viable proof that makes the position credible on day
  one
- **Verification log** - every claim marked survives or bet, nothing deleted
  silently

## Install

Ships as a one-command plugin for Claude Code / Cowork / Codex, and as a
portable [Agent Skill](https://agentskills.io) folder for everything else.

**Claude Code / Claude Cowork**

```
/plugin marketplace add cyber-fund/positioning-skill
/plugin install positioning@positioning-plugins
```

Then run `/positioning`.

**Codex**

Settings → Plugins → **Add plugin marketplace** → paste
`cyber-fund/positioning-skill` as the source (leave Git ref on `main`) → **Add
marketplace** → install **positioning**.

Then invoke `$positioning` (or browse `/skills`).

**claude.ai** - upload the `skills/positioning/` folder as a Skill.

**Manual / any Agent Skills runtime** - the skill is spec-compliant. Clone the
repo and copy `skills/positioning` into your `~/.claude/skills/` (or a
project's `.claude/skills/`), or point your agent at `skills/positioning/`
directly.

## Example output

The positioning statement (internal, all four slots filled):

> We are the only incident-response platform that finds root cause before
> customers notice, unlike dashboard-first monitoring tools, which only show
> symptoms.

## Quality rules

- No sentence over 20 words, except the positioning statement, which keeps all
  four of its slots. Brevity belongs in the one-liner and the tagline
- No unverifiable adjectives - "innovative", "cutting-edge", "world-class"
  don't survive
- Every claim is true today or explicitly a bet with a proof date
- A claim that's true by construction isn't evidence, and gets flagged as such
- The elevator story is dry; the narrative is the emotional version of the same
  facts. If they read the same, one is wrong
- No "all of the above" - the pain of choosing is the exercise
- Your guess about why clients buy is never presented as something a client
  said - each of the three reasons is marked belief or evidence

## Credits

Built at [cyber.fund](https://cyber.fund) by Stepan Gershuni. Message
architecture and archetype wheel from Ekram's (@ekrahm) positioning framework,
"The Positioning Inversion". MIT license.
