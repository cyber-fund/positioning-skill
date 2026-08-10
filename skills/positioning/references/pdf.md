# The PDF

The markdown pack is the working document. The PDF is the one people actually
read: the founder sends it to a new hire, a designer, an agency, a partner. It
leads with the three lines and the message architecture table, styled the way
the framework presents it.

Five pages, in this order: the three lines, the message architecture, where we
stand (category, compass, banned words, worldview, proof), clients and why they
buy, and the internal page.

**Page one carries the three lines and nothing else.** It is the summary
someone reads in ten seconds and the page they screenshot. Do not park the
banned words, the client table, or any other block there because another page
ran out of room - fix the other page instead.

Produce it whenever you produce `positioning/positioning.md`. Two files, same
run. If the markdown carries a respondent suffix - `positioning-<name>.md`,
written because someone else's pack is already in the folder - the HTML and PDF
carry the same suffix.

## Step 1 - fill the HTML

Copy `assets/pack-template.html` to `positioning/positioning.html` and replace
every `{{TOKEN}}`. The template is self-contained: no webfonts, no external CSS,
no images, because the renderer may be offline.

Tokens, and what goes in them:

| Token | Content |
|---|---|
| `{{COMPANY}}` `{{DATE}}` | Company name; the date the session ran |
| `{{RESPONDENT}}` | Who answered - founder name and role, or the team name if they answered together |
| `{{DRAFT_BADGE}}` | `<span class="pill red">Draft - not confirmed by founders</span>` when relevant, otherwise `<span class="pill green">Final</span>` |
| `{{POSITIONING_STATEMENT}}` `{{ONE_LINER}}` `{{ZINGER}}` | The three lines, plain text |
| `{{STATEMENT_NOTE}}` `{{ONE_LINER_NOTE}}` `{{ZINGER_NOTE}}` | One line each on what the line does or does not carry. Empty string if nothing to say |
| Architecture rows | One token per row, `{{TARGET_MARKET}}` through `{{NARRATIVE}}`. `{{ONE_LINER}}` appears twice, in the three lines and in the table |
| `{{TARGET_MARKET}}` | The market as the founder named it. Not the category |
| `{{CATEGORY}}` | The category, then the path as a pill. The pill text is one of exactly three, verbatim: `Compete in category`, `Redefine category`, `Create new category`. Do not shorten them to compete/reframe/create in output - that shorthand is for the session script, not for the reader |
| `{{TARGET_CLIENTS}}` | The segments, primary first, one line each. `<ol class="clean">` when there is more than one. Append `<span class="pill blue">primary</span>` to the one the position is built on |
| `{{KEY_MESSAGES}}` | `<ol><li>…</li></ol>`, three to five. Append `<span class="pill yellow">bet</span>` to any message that did not survive the skeptic pass |
| `{{BANNED_WORDS}}` | Comma-separated table-stakes list from research, on the "where we stand" page. The standing list is already in the template - do not repeat it |
| `{{TOP_REASONS}}` | `<ol class="clean">`, exactly three, ranked, each the sentence a client would say. Tag each with `<span class="pill green">evidence</span>` or `<span class="pill yellow">belief</span>`, and with the segment it came from (or `all`) |
| `{{CLIENTS_TABLE}}` | One `<table class="grid">`, one column per segment, primary first. Rows: Who, Named examples, In one line, Buys on, Value proposition, Differentiator. "Buys on" points at which of the three reasons that segment actually buys on |
| `{{CLIENTS_NOTE}}` | A `<div class="banned">` note: whether the client outreach went out and when, that anything still marked belief is the founder's read, and the cross-segment verdict if all three differentiators matched or none did |
| `{{CATEGORY_BLOCK}}` `{{COMPASS_BLOCK}}` `{{WORLDVIEW_BLOCK}}` `{{COMMUNITY_BLOCK}}` | HTML fragments. Use `<ul class="clean">` with `<span class="k-inline">Label:</span>` leading each item. `{{COMMUNITY_BLOCK}}` is the ignore list and the deal being walked past, and it sits on the clients page |
| `{{MVP}}` | Minimum viable proof plus its date |
| `{{VERIFICATION_TABLE}}` | `<table class="grid">`. Verdicts are pills, not plain cells: `<span class="pill green">Survives</span>`, `<span class="pill yellow">Bet</span>`, `<span class="pill red">Fails</span>`, `<span class="pill gray">Not falsifiable</span>`. A `Bet` carries the promised date and the mechanism that has to exist by then |
| `{{OPEN_DECISIONS}}` | `<ol class="clean">` with an owner and a date per item |

Rules while filling it:

- **Escape** `&`, `<`, `>` in prose. A stray `&` breaks nothing visibly but a
  stray `<` eats the rest of the line.
- Leave no `{{TOKEN}}` unreplaced. Grep for `{{` before converting.
- Do not restyle the CSS to suit one company. The architecture table is meant
  to look the same everywhere; that is what makes it recognisable.

## Step 2 - convert to PDF

Try these in order and stop at the first that works. Write
`positioning/positioning.pdf`.

```bash
IN=positioning/positioning.html
OUT=positioning/positioning.pdf

# 1. weasyprint - best print-CSS fidelity when present
weasyprint "$IN" "$OUT"

# 2. headless Chromium family - present on most machines, renders this template well
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless --disable-gpu --no-pdf-header-footer \
  --print-to-pdf="$PWD/$OUT" "$PWD/$IN"
# also try, in order: Chromium, Microsoft Edge, Brave Browser, `chromium`, `google-chrome`

# 3. pandoc with any available engine
pandoc "$IN" -o "$OUT"

# 4. macOS last resort - loses most styling, use only if nothing above exists
cupsfilter "$IN" > "$OUT"
```

Chromium needs **absolute paths** for both `--print-to-pdf` and the input, and
it silently writes nothing if the input path is wrong. Check the file exists and
is more than a few KB afterwards.

If none of them exist, do not fake it. Keep the HTML, tell the founder to open
it and print to PDF from the browser, and say so in the summary.

## Step 3 - check it

- The file exists and is over ~20KB. A tiny PDF means a blank render.
- No `{{` survives in the HTML.
- Page one shows the three lines and nothing else.
- Five pages, not six. A sixth page means something overflowed - almost always
  the architecture, and almost always because the elevator story or the
  narrative ran long. Shorten the prose rather than editing the CSS, and never
  by relocating a block onto page one.
- The architecture table did not split across a page break mid-block.
- The clients table fits its page. Three verbose segments will push it over;
  tighten the "in one line" cells first.

## What not to do

- Do not put the PDF where the markdown is the source of truth. Regenerate it
  from the markdown every time the pack changes, and never edit the PDF or the
  HTML by hand to fix content.
- Do not send the PDF as the deliverable on its own. The markdown carries the
  verification log and the reasoning; the PDF is the readable face of it.
