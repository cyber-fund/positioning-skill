# Positioning

A 15-minute session with your AI agent that produces a real positioning
statement - and the full message architecture a startup needs to hold the
position.

Position or be positioned. If you don't pick a category, you will be assigned
one. And since the market's default setting today is disbelief, claims don't
compete anymore - proof does. This skill forces the choices most teams avoid,
then turns every claim into something provable today or a dated bet.

## How it runs

### Step 1 - each founder does it alone (15 minutes)

Open your AI tool in your project and type `/positioning`. It asks who you are
and what the company does - and while you keep answering, it quietly
researches your competitors in the background.

Then it walks you through the questions in a fixed order, because the order is
the method. Every question is a forced choice, answered from the gut in 30
seconds. No "all of the above" - having to pick is the whole point.

**Target market.** Who exactly are you selling to, and who are you
*deliberately* not selling to? Including: which deal are you chasing right now
that you just said you shouldn't be?

**Category.** Research lands here, before you choose - because it decides which
path is honest. It shows what every competitor says (so you can't say it), what
none of them say (your opening), and which axis the leader owns. It also quotes
your own homepage back to you and marks the lines that are generic. Then you
pick: compete with the leader, change what "good" means, or create a new
category.

**USP.** What is the real benefit (it keeps asking "so what?" until you hit the
wall), why you and not the alternative, and what changed in the world that
makes this urgent now.

**Position.** *Now* you write it, derived from the USP rather than invented
ahead of it. This produces three separate lines and the skill will not let you
confuse them: the **positioning statement** (internal, never published, all
four ONLYness slots filled - it's long on purpose), the **positioning
one-liner** (the distilled version that goes on your website), and the
**zinger** (the tagline: "Think Different", "Keep Thinking", "Do the
Impossible").

**Brand.** You pick how the brand should feel from a twelve-archetype wheel -
the skill proposes one with its reasoning, you overrule it if it's wrong. That
one choice fills four more rows: personality, voice, emotional triggers, and
the narrative.

**Proof.** The smallest real thing that makes the position credible on day one,
then three things you'll ship in the next 90 days that prove your claims, with
dates. If your loudest milestones are confidential, it splits them into a
public track and a private one.

At the end it fact-checks your statement like a suspicious customer would.
Anything it can't verify is rewritten as "By [date] we will…" instead of "We
are…". Your answers are saved to a file. Done.

### Step 2 - the founders' answers collide

Once each co-founder has done their own 15 minutes (without peeking at each
other's answers), any one of you types `/positioning` again. It reads
everyone's files and shows:

- where you **agree** - that's your real positioning;
- where you **contradict** each other - those are decisions nobody has
  actually made yet;
- anything one person said that's clearly right.

For each disagreement it makes you pick a side - or explicitly write "we'll
decide together by [date]". No blending two answers into mush. It works
through the conflicts in dependency order, starting with who you're selling
to, because nothing downstream is comparable until that's settled. Every
founder's original draft is shown next to the final positioning statement.

Solo founder? You get the final pack right after Step 1 - no Step 2 needed.

## What you get

A `positioning/` folder in your project with a working document, plus a styled
PDF of the message architecture you can actually send to a new hire or an
agency. The markdown is the source of truth; the PDF is regenerated from it.

- **Three lines, labelled** - the internal positioning statement, the external
  one-liner for your website, and the tagline
- **Message architecture**, both halves:
  - *Positioning* - target market, category, position, positioning one-liner,
    value proposition, key messages, elevator story
  - *Brand* - mission, archetype, personality, voice, triggers, zingers,
    narrative
- **Current copy audit** - your live headlines, marked table stakes, borrowed,
  or actually yours
- **Category decision** - compete, reframe, or create, with what you give up
- **Compass** - the axis the leader owns, the axis you introduce, and the empty
  quadrant
- **Ignore list** - who you serve, who you deliberately don't
- **Worldview** - what changed in the world and the question you exist to
  answer, timestamped
- **Proof** - a minimum viable proof plus three dated proofs, sequenced to
  compound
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

## Credits

Built at [cyber.fund](https://cyber.fund) by Stepan Gershuni. Message
architecture and archetype wheel from Ekram's (@ekrahm) positioning framework,
"The Positioning Inversion". MIT license.
