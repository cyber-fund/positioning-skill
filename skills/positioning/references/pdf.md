# The PDF

The markdown pack is the working document. The PDF is the one people actually
read: the founder sends it to a new hire, a designer, an agency, a partner. It
leads with the three lines and the message architecture table, styled the way
the framework presents it.

Produce it whenever you produce `positioning/positioning.md`. Two files, same
run.

## Step 1 - fill the HTML

Copy `assets/pack-template.html` to `positioning/positioning.html` and replace
every `{{TOKEN}}`. The template is self-contained: no webfonts, no external CSS,
no images, because the renderer may be offline.

Tokens, and what goes in them:

| Token | Content |
|---|---|
| `{{COMPANY}}` `{{DATE}}` | Company name; compile date |
| `{{DRAFT_BADGE}}` | `<span class="pill red">Draft - not confirmed by founders</span>` when relevant, otherwise `<span class="pill green">Final</span>` |
| `{{POSITIONING_STATEMENT}}` `{{ONE_LINER}}` `{{ZINGER}}` | The three lines, plain text |
| `{{STATEMENT_NOTE}}` `{{ONE_LINER_NOTE}}` `{{ZINGER_NOTE}}` | One line each on what the line does or does not carry. Empty string if nothing to say |
| `{{TARGET_MARKET}}` … `{{NARRATIVE}}` | One per architecture row. `{{ONE_LINER}}` appears twice, in the three lines and in the table |
| `{{CATEGORY}}` | The category, then the path as a pill. The pill text is one of exactly three, verbatim: `Compete in category`, `Redefine category`, `Create new category`. Do not shorten them to compete/reframe/create in output - that shorthand is for the session script, not for the reader |
| `{{KEY_MESSAGES}}` | `<ol><li>…</li></ol>`, three to five. Append `<span class="pill yellow">bet</span>` to any message that did not survive the skeptic pass |
| `{{BANNED_WORDS}}` | Comma-separated table-stakes list from research |
| `{{CATEGORY_BLOCK}}` `{{COMPASS_BLOCK}}` `{{COMMUNITY_BLOCK}}` `{{WORLDVIEW_BLOCK}}` | HTML fragments. Use `<ul class="clean">` with `<span class="k-inline">Label:</span>` leading each item |
| `{{MVP}}` | Minimum viable proof plus its date |
| `{{PROOF_TABLES}}` | One or two `<table class="grid">`. Two when the plan is split public/private |
| `{{VERIFICATION_TABLE}}` | `<table class="grid">`. Verdicts are pills, not plain cells: `<span class="pill green">Survives</span>`, `<span class="pill yellow">Bet</span>`, `<span class="pill red">Fails</span>`, `<span class="pill gray">Not falsifiable</span>` |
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
- The architecture table did not split across a page break mid-block. If it
  did, shorten the elevator story or the narrative rather than editing the CSS.

## What not to do

- Do not put the PDF where the markdown is the source of truth. Regenerate it
  from the markdown every time the pack changes, and never edit the PDF or the
  HTML by hand to fix content.
- Do not send the PDF as the deliverable on its own. The markdown carries the
  verification log and the reasoning; the PDF is the readable face of it.
