# Waggle design system

![Waggle](assets/logos/waggle-banner.svg)

Waggle uses bright honey, near-black ink, heavy round letters, hexagons and one bee. Use this guide for anything visual: docs figures, tables, plots, slides, posters, social images, videos and web pages. The rules are all on this page, and [Files](#files) lists what to copy.

## Two styles

Choose the style before anything else.

| | Regular | Expressive |
| --- | --- | --- |
| For | Docs figures, tables, plots, reports | Slides, posters, social images, the README banner, video, landing pages |
| Goal | Look like clear documentation | Get attention and be remembered |
| Bee, trail, honeycomb, stamps | Never | Yes, with one bee at most |
| Steps | Boxes with 8 px corners | Rounded pills |
| Arrows | Straight and solid, 2 px | Solid for cause and effect, dashed for data flow |
| Titles | `figure-title`, weight 700 | `title`, weight 800 |
| Ground | `cream` | `honey` or `cream` |

Both share the colors, fonts, call marks and number rules. If you aren't sure, use the regular style.

## Start here

1. Choose the style above, then the ground. Use `honey` to announce something and `cream` to explain something.
2. Choose the canvas. Docs figures are 880 px wide and use the `figure-` type styles. For everything else, set the scale `--u` to the canvas's short side divided by 1080, then use the slide styles.
3. Write the headline as a question or a finding. A docs figure can have a plain descriptive title. Then draw the one picture that supports it.
4. Copy the bee, wordmark, honeycomb and call marks from [Files](#files). Never redraw them or generate new ones.
5. Go through the [checklist](#checklist).

| Making | Canvas | Ground | Start from |
| --- | --- | --- | --- |
| Docs figure | 880 px wide, 270 to 320 tall | `cream` | [Docs figure](#docs-figure) |
| Table or plot | Fits its page | `cream` or the page's own | [Tables and plots](#tables-and-plots) |
| Slide or video frame | 1920 × 1080 | `cream`, with `honey` for the opening, key number and end | [Slide](#slide) |
| Poster | Portrait, any size | `honey` | [Poster](#poster) |
| Social image | 1200 × 630 or 1080 × 1080 | `honey` | [Slide](#slide) or [Poster](#poster) |
| README banner | 880 × 152 | `honey` | [`waggle-banner.svg`](assets/logos/waggle-banner.svg) |
| Favicon or avatar | Square | Transparent | [`waggle-icon.svg`](assets/logos/waggle-icon.svg) |

## Color

One yellow, one near-black, one cream and one red do almost all the work.

- `ink` is the only dark color. Set all main text in it.
- `honey` fills large areas or marks the single most important object. It fails as text or a thin line on `cream`.
- `gold` is for ok calls and for the data in a plot. It is dark enough for marks and too light for text.
- `error` means a failure and nothing else. One red thing should be easy to find.
- `muted` is secondary text on `cream`. On `honey`, use `muted-on-honey`.
- Fills are flat. There are no gradients, shadows, transparency effects, greens or blues.

There is one theme. Figures bring their own `cream` ground, so they look the same on a dark page. For a dark moment inside a piece, use an `ink` panel.

![The palette](examples/palette.png)

| Token | Value | Use |
| --- | --- | --- |
| `honey` | `#ffca34` | The Waggle yellow. Full-bleed ground for covers, key numbers and closings; fill for the one highlighted thing. Never text or thin lines on cream (1.5:1). |
| `honey-light` | `#ffde7c` | Honeycomb cells on honey, the more common of the two tints. Decoration only. |
| `honey-pale` | `#ffeab0` | Honeycomb cells on honey, the lighter tint. Decoration only. |
| `cream` | `#fffaf0` | Ground for anything that explains: docs figures, content slides. Text on ink panels and on error. |
| `comb` | `#fff2ce` | Quiet fill on cream: pills, source cards, reply bubbles, corner honeycomb. |
| `ink` | `#231b0e` | All main text on honey, cream and comb. Outlines, bee lines, flight trail. Fill of code panels and tool chips. |
| `muted` | `#6c5840` | Secondary text on cream and comb: column headers, units, captions, plain arrows. On honey use muted-on-honey. |
| `muted-on-honey` | `#4a3a12` | Secondary text on honey: footnotes and sources (7.2:1). |
| `gold` | `#ac7900` | An ok call mark, or the data in a plot. Nothing that must be read: 3.7:1 on cream passes for marks, not for text. |
| `rule` | `#d9cca8` | Hairlines, the line that joins calls in a row, dotted gridlines. Dimmed text on ink. |
| `error` | `#983a24` | A failure: error mark, outline of the failed call, a failure count above zero, Failed stamp. Reads on cream, comb and honey. Never decoration. |
| `bee-body` | `#ffbf1d` | The bee's body only. |
| `wing` | `#ffffff` | The bee's wings only. Page grounds are cream, never white. |

## Letters

Gabarito is the voice and JetBrains Mono is the evidence. If a string came from a trace, a table, a terminal or an API, set it in JetBrains Mono. Everything else is Gabarito.

- Titles are 800, takeaways 700, labels 600, text 500. Don't use weights below 500 in artwork.
- Use sentence case everywhere. No all caps, italics or letter spacing.
- Align left. Center text only inside a pill, cell or column.
- The wordmark is lower case and drawn. In a sentence, write Waggle.
- Both fonts are open source and free on Google Fonts. In an SVG for the docs, embed a subset, because images can't load fonts.

**Slides, posters and social (1080 px short side)**, Gabarito

| Style | Size | Line height | Weight | Use |
| --- | --- | --- | --- | --- |
| `huge` | 380 px | 1 | 900 | One key number on honey. Once per piece. |
| `title` | 104 px | 1.04 | 800 | The headline. One or two short lines. |
| `lead` | 100 px | 1.08 | 700 | Tagline under the wordmark. |
| `lead-small` | 76 px | 1.12 | 700 | Line above or below a huge number. |
| `punch` | 60 px | 1.12 | 700 | The takeaway under the picture. |
| `label` | 60 px | 1.1 | 700 | Row names next to a chart. |
| `count` | 124 px | 1.08 | 800 | A result number in a row. |
| `unit` | 38 px | 1.2 | 600 | The unit after a count, and small captions. In muted. |
| `foot` | 30 px | 1.3 | 500 | Source line. The smallest text allowed at this scale. |

**Code at slide scale**, JetBrains Mono

| Style | Size | Line height | Weight | Use |
| --- | --- | --- | --- | --- |
| `code` | 35 px | 1.5 | 500 | Commands and output in a code panel. |
| `identifier` | 44 px | 1.0 | 600 | Call names in pills, action names in charts. |

**Docs figures (880 px wide)**, Gabarito

| Style | Size | Line height | Weight | Use |
| --- | --- | --- | --- | --- |
| `figure-title` | 26 px | 1.2 | 700 | Figure title, baseline at y 45. |
| `figure-text` | 19 px | 1.2 | 500 | Row names, box text, legend. |
| `figure-label` | 17 px | 1.2 | 600 | Column headers, in muted. The smallest text in a figure. |
| `figure-count` | 24 px | 1.0 | 700 | Result number at the end of a row, right-aligned. |

**Code in docs figures**, JetBrains Mono

| Style | Size | Line height | Weight | Use |
| --- | --- | --- | --- | --- |
| `figure-id` | 18 px | 1.2 | 500 | Trace ids, call indexes, tool names, API calls. |

Font stacks:

- Gabarito: `Gabarito, Arial, Helvetica, sans-serif`
- JetBrains Mono: `'JetBrains Mono', ui-monospace, SFMono-Regular, Consolas, 'Liberation Mono', monospace`

## Numbers

- A result is Gabarito 800 (700 in a docs figure), large, with a small `muted` unit: **2** errors, **0.14 s**.
- An identifier is mono at text size: call `3`, exit code `127`, `drift-fail`.
- Calls count from 0, as they do in Waggle. Say "call 0", not "first call", when a chart shows indexes.
- A failure count is `error` above zero and `ink` at zero.
- Use numerals and commas: 50,000 tool calls. Keep a space before units.
- Every number needs a source: a query in a comment, or a `foot` line with the data and machine.

## Hexagons

Size tells the reader what a hexagon means.

- Small and solid is one tool call. See [Call mark](#call-mark).
- Large with a word inside is a table. See [Table cell](#table-cell).
- Large and empty, in the top right corner, is decoration for the expressive style. See [Honeycomb](#honeycomb).

All of them stand on a point. Don't use flat-top hexagons.

## The bee

The bee points at the finding. It flies left to right, trailing a dashed line with one loop. There is one bee in a picture, and it never sits on text or data. It belongs to the expressive style. Docs figures, tables and plots have no bee, and their arrows are plain arrows.

## Words

Write the way you would explain it to a colleague at their desk. Short words, one idea, no hype.

- Ask the reader's question: "Which one failed?" "Did the retry solve the problem?"
- Then say what the data shows: "Counting errors picks the wrong run."
- A single-line title has no period. A takeaway that is a full sentence has one.
- Say call, trace, step and snapshot as the Waggle docs do. Don't swap in synonyms.
- No exclamation marks, emoji or bee puns.

## Icons

There is no icon set. Use a word, a call mark or a hexagon. Don't add line icons, emoji or other companies' logos.

## Layout

- Everything hangs from one left margin: 32 px in a figure, 128 px on a slide, 80 px on a poster.
- Read order is title, picture, takeaway. Results sit at the right edge of the row they belong to.
- Leave empty space around the bee and the key number. Cut content before you shrink type.
- Corners are round on slides and posters, and nearly square in the regular style. See [Corners](#corners).

### Spacing

| Token | Value | Use |
| --- | --- | --- |
| `space-1` | `8px` | Mark to its label. |
| `space-2` | `16px` | Between chips and stacked cards. |
| `space-3` | `32px` | Inset of a docs figure on every side. Panel padding. |
| `space-4` | `64px` | Between a slide's title, picture and takeaway. |
| `slide-margin` | `128px` | Left and right margin at 1080 px short side. Titles start at y 112. |
| `figure-row` | `38px` | Row pitch in a docs chart. Use 50 px between groups. |
| `call-pitch` | `22px` | Call to call in a docs row. 51 px at slide scale. |

### Corners

| Token | Value | Use |
| --- | --- | --- |
| `radius-figure` | `11px` | Corner of a docs figure and the README banner. |
| `radius-box` | `8px` | Step box in a docs figure. |
| `radius-stamp` | `14px` | Stamp, highlighted row in a code panel. |
| `radius-card` | `22px` | Source card, inline code block, link button. |
| `radius-panel` | `26px` | Large code panel. |
| `radius-bubble` | `36px` | Chat bubble. |
| `radius-pill` | `999px` | Pills and tool chips on slides: half the height. |

### Lines

| Token | Value | Use |
| --- | --- | --- |
| `stroke-rule` | `1.5px` | Hairlines and gridlines in a docs figure. Gridlines dash 2 on, 5 off. |
| `stroke-outline` | `2px` | Outline of the highlighted or failed box in a docs figure, and arrows. |
| `stroke-card` | `4px` | Ink outline of a source card at slide scale. Stamps and failed pills use 5 px. |
| `stroke-trail-slide` | `8px` | Flight trail at slide scale: 3.5 times the bee's scale. Dash 1.1 times the width on, 2.45 times off, with round caps. |

## Components

Each picture is drawn from the HTML file it links to. The classes are in [`waggle.css`](waggle.css).

### Docs figure

![Tool calls in four sample runs](assets/figures/tool-calls.svg)

A cream SVG, 880 px wide, that shows two paths, a sequence or a lifetime. It should look like regular documentation, so it has no bee, trail, honeycomb, pill or stamp.

- Corner radius 11, inset 32. The figure brings its own cream ground, so it looks the same on light and dark pages.
- Title in `figure-title` at x 32, baseline y 45. Column names in `figure-label`, baseline y 97, with a rule hairline under them at y 111. First row near y 140.
- Names on the left, picture from x 210, result right-aligned at x 848 in `figure-count`.
- Steps are 40 px tall boxes with `radius-box` corners and a comb fill. Outline a failed step in error and a kept step in ink, 2 px.
- Arrows are straight, solid and muted, 2 px. Join calls in order with a rule hairline.
- Call marks stay, because each one is a tool call.
- The finished files are [`tool-calls.svg`](assets/figures/tool-calls.svg), [`live-snapshots.svg`](assets/figures/live-snapshots.svg) and [`cache-and-overflow.svg`](assets/figures/cache-and-overflow.svg). Start from the closest one.
- Embed Gabarito and JetBrains Mono as subsets in a `<style>`, because an image can't load fonts. Keep text as text, and check the layout with the Arial fallback too.
- Include `<title>`, a `<desc>` that states every fact in the picture, and the query in a comment.
- Check it at 360 px wide. Readers will zoom for labels, but the shapes and counts should still make the point.

### Tables and plots

[![A table of four runs beside a bar chart of calls by action](examples/tables-and-plots.png)](examples/tables-and-plots.html)

Tables and plots look like ordinary documentation: flat, square and quiet. There is no bee, honeycomb or slanted text.

- Table: column names in `figure-label` with a rule hairline below. Hairlines between rows, no vertical lines, no zebra stripes.
- Align text left and numbers right, with tabular figures. Names from a trace are mono.
- Plot: gold for the data, ink for the one series to notice, muted for the comparison. A line is 2 px and a bar has square corners.
- Error red is for failures only. If a plot needs more than three series, split it into small plots.
- Label bars and lines directly. Use a legend only when labels don't fit.
- Start a bar axis at zero. Gridlines are dotted rule hairlines, and only where a reader needs them.
- In Markdown docs, use a plain Markdown table and let the host style it.

### Slide

[![Sample slides on honey and cream](examples/slide.png)](examples/slide.html)

A 1920 by 1080 frame with a title, one picture and one takeaway. The launch video animates frames like these.

- Honey grounds open, close and carry a single huge number. Cream grounds explain.
- Title at x 128, y 112. Takeaway in `punch` at about y 840. Everything sits on the left margin.
- One idea per slide. If a second picture is needed, make a second slide.
- The bee enters from the bottom edge and lands near the takeaway or the key number.

### Poster

[![A honey poster with a question, honeycomb, bee and wordmark](examples/poster.png)](examples/poster.html)

A portrait piece in the slide scale: honey ground, one question, the full honeycomb, the bee, the wordmark. This one is a sample layout.

- Set `--u` to the short side divided by 1080 and use the slide type styles as they are. The same rule covers square and 1200 by 630 social images.
- Margins are 80 px at 1080 wide. The headline is a question a user would ask, or a result with its number.
- Order: honeycomb at the top, headline in the middle, bee below it, wordmark and link along the bottom.
- One headline and one call to action. Details belong on the page the link opens.

### Call mark

[![Call mark example](examples/call-mark.png)](examples/call-mark.html)

One hexagon is one tool call. That holds everywhere, so a reader can count them.

- Ok: small, gold. Error: 1.5 times larger, error red, with a minus sign. Size and sign carry the state when color doesn't.
- Highlighted: honey fill with an ink outline. Use it for one group in a chart, never as a status.
- Any other state needs its own label in words. Don't invent a new color for it.
- Never use a call mark as a bullet or ornament. Decoration uses [honeycomb](#honeycomb) cells.

### Call row

[![Call row example](examples/call-row.png)](examples/call-row.html)

Tool calls in order along a hairline, one row per trace, with the result number at the end.

- Row name on the left in mono, marks from call 0, count on the right.
- Pitch is 22 px in a docs figure and 51 px at slide scale. Keep the same pitch in every row so lengths compare.
- For totals by category, drop the hairline and put the count straight after the last mark.
- Above about 35 calls a row stops being countable. Group the calls or switch to a plain bar in gold.
- Every mark must match a source row. Put the query in an SVG comment.

### Count

[![Count example](examples/count.png)](examples/count.html)

A result number set large in Gabarito 800, with its unit small and muted beside it. In a docs figure, use `figure-count` and put the unit in the column name.

- A failure count above zero is error red, unit included. Zero and every neutral count are ink.
- Write numerals, including 0. Use commas from 1,000. Put a space before a unit: `0.14 s`, `28 MB`.
- Round to what the reader can use, and give the exact value and its source in the foot line.
- Right-align counts in a column. Turn on tabular figures when digits stack or animate.
- Numbers that name something, such as call 3 or `exit_code` 127, are identifiers and stay in mono.

### Table cell

[![Table cell example](examples/table-cell.png)](examples/table-cell.html)

A large honey hexagon with an ink outline and one word inside. It stands for one of Waggle's tables.

- One lower-case word, Gabarito 800, no wider than two thirds of the cell.
- Arrange cells on the honeycomb lattice or in one row, two to four of them.
- Don't shrink it below 100 px. Small hexagons mean calls.

### Connector

[![Connector example](examples/connector.png)](examples/connector.html)

Three lines with three meanings. Pick by meaning, not by looks.

- Solid muted arrow: one thing becomes another. Label it with the action, in mono if it is a call.
- Dashed ink line, no arrowhead: data flows into something.
- Rule hairline: these items come one after another.
- Arrows are straight. Don't replace one with a [flight trail](#flight-trail).

### Code panel

[![Code panel example](examples/code-panel.png)](examples/code-panel.html)

A command and its real output on an ink panel. There is no window chrome.

- Text is cream, the parts that matter are honey, headers are rule. Those three are the whole syntax theme.
- Highlight at most one output row, in honey with ink text.
- Show output that the command really prints. You may pad columns to line them up.
- For one short call such as `waggle.open("runs/")`, use the same panel with radius-card.

### Pill

[![Pill example](examples/pill.png)](examples/pill.html)

A single call or step in a sequence. The outline tells you what happened to it.

- Plain comb: an ordinary call or step. Lead a call with its mark, then its index and tool name in mono.
- Red outline on cream: the call that failed.
- Ink outline on honey: the step that keeps something or the one to look at.
- Dashed rule outline: something that is gone or was never there.
- Pills are for slides, posters and video. A docs figure uses the same states in boxes with `radius-box` corners, and marks the kept step with an ink outline on comb.
- Join pills in order with a rule hairline. Use at most five in a row.

### Source card

[![Source card example](examples/source-card.png)](examples/source-card.html)

An input from outside Waggle, such as a trace format or a storage service.

- Set the name in plain type. Don't use other companies' logos.
- Stack cards on the left with 16 px gaps and run dashed lines from each to the call that reads them.
- All cards in a stack share one width.

### Tool chip

[![Tool chip example](examples/tool-chip.png)](examples/tool-chip.html)

The name of a Model Context Protocol tool that an agent called, in honey mono on ink.

- Exact tool names only, in the order they were called.
- Place chips between the question and the answer they led to.

### Bubble

[![Bubble example](examples/bubble.png)](examples/bubble.html)

A question and the answer it got. The person is honey on the right, the agent is comb on the left.

- One question and one answer. Two lines each at most.
- No tails, avatars or names. Side and color are enough.
- The answer must be supported by the trace it talks about.

### Stamp

[![Stamp example](examples/stamp.png)](examples/stamp.html)

The verdict on a whole run, tilted 5° so it reads as added afterwards. For slides, posters and video only.

- One word: Passed or Failed. The word carries the meaning, the color repeats it.
- Put it after the row it judges. Only use it when the source records a verdict. The bundled samples carry theirs in the `-pass` and `-fail` names.

### Bee

[![Bee example](examples/bee.png)](examples/bee.html)

The one character in the system. It points at the thing the reader should notice, so it needs something to point at.

- One bee per canvas. It faces right, the way time and call order run.
- Tilt between −28° (climbing) and 22° (descending). Never upside down at rest.
- Use it on slides, posters, social images, the README banner and video. Docs figures, tables and plots never have a bee.
- Scale 1.3 on the 880 px banner, 2 to 3.4 at slide scale. The drawing is about 70 units wide at scale 1.
- It may overlap empty ground, a trail or honeycomb. It never covers text, a mark or a number.
- Copy the drawing from [`bee.svg`](assets/bee/bee.svg). Don't redraw it, change its face, add props or make a second pose.

### Flight trail

[![Flight trail example](examples/flight-trail.png)](examples/flight-trail.html)

A dashed ink line with one loop that ends at the bee's tail. It appears wherever the bee does and nowhere else.

- Start at the canvas edge.
- One loop, never more. Leave the end of the path tangent to the bee's body.
- Stroke is 3.5 times the bee's scale. Dash 1.1 times the stroke, gap 2.45 times, round caps.
- The trail is decoration. To show that one thing leads to another, use a solid [connector](#connector) arrow.

### Honeycomb

[![Honeycomb example](examples/honeycomb.png)](examples/honeycomb.html)

Pointy-top hexagons that bleed off the top right corner. Two arrangements only: the full comb on honey, and a pale six-cell corner on cream slides. Docs figures, tables and plots have none.

- Lattice: cells are 53.7 units apart, rows 46.5 apart, odd rows shifted by 26.85. Cell path `M0-26 22.52-13V13L0 26-22.52 13V-13Z`.
- On honey: mix honey-light and honey-pale, then outline about one cell in four in ink with a honey fill. Outlined cells never sit side by side in the same row.
- On cream: comb fill, no outlines, six cells or fewer.
- Tinted cells get a 5.2 stroke in their own color, which rounds the corners. Outlined cells use 3.5 in ink.
- Keep text off the full comb. Bees and trails may cross it.

### Wordmark

[![Wordmark example](examples/wordmark.png)](examples/wordmark.html)

The name drawn in heavy Gabarito letterforms, always lower case and always ink. Use [the file](assets/logos/waggle-wordmark.svg); don't type it out.

- Place it on honey. Cream works when honey would fight the content next to it.
- Keep clear space of one letter "a" on every side. Minimum width is 120 px; below that use the hexagon icon.
- Never recolor, outline, tilt or add a shadow.
- In running text write Waggle with a capital W. In code and commands write `waggle`.

### Motion

[![Motion example](examples/motion.png)](examples/motion.html)

Things pop in with a small overshoot, words rise into place, and the bee arrives last. Movement explains the order of events, then stops.

| Move | Use | Timing |
| --- | --- | --- |
| Pop | Marks, cells, pills, bubbles | Scale 0 to 1 in 0.35 to 0.45 s with slight overshoot, `cubic-bezier(.34, 1.4, .64, 1)` |
| Rise | Words of a title or takeaway | Up 54 px and fade in, 0.45 s, 0.055 s between words |
| Row | Calls in order | One pop every 0.07 s, left to right |
| Draw | Rules and arrows | Line draws along its length, ease in and out |
| Flight | The bee | 1.5 to 2 s along the trail, which appears behind it. Then a slow 9 px hover |
| Slam | Stamps | Scale 2.4 to 1 in 0.28 s, no bounce |
| Honeycomb wipe | Change of topic between scenes | Cells grow across the screen from the left, 0.95 s |
| Push | Next step in the same topic | Slide left, 0.7 s |

- Give the reader a beat before the answer appears.
- Hold a finished frame for at least 1.5 s.
- Under `prefers-reduced-motion`, show the finished frame.

## Checklist

- Can someone say the point after three seconds?
- Is it in the right style? A docs figure, table or plot has no bee, trail, honeycomb or stamp.
- Is there one bee at most, one highlighted object and no red except failures?
- Does every mark and number match its source?
- Does it still read in grayscale? Error marks differ in size and sign, so they should.
- Does all text use `ink`, `muted` or `error` on `cream`, and `ink` or `muted-on-honey` on `honey`?
- Do the shapes and counts still make the point on a phone, 360 px wide?
- Does an image have alt text or a description that states the finding?

## Files

| File | Use |
| --- | --- |
| [`tokens.json`](tokens.json) | Every color, type style, spacing, corner and line value as data |
| [`waggle.css`](waggle.css) | Fonts, color variables and component classes for a web page |
| [`waggle-banner.svg`](assets/logos/waggle-banner.svg) | The README header, used whole |
| [`waggle-wordmark.svg`](assets/logos/waggle-wordmark.svg) | The name, on honey or cream |
| [`waggle-icon.svg`](assets/logos/waggle-icon.svg) | Favicons and avatars |
| [`bee.svg`](assets/bee/bee.svg) | The bee, level. Its origin is the center of the body, so rotate and scale around 0,0 |
| [`bee-climbing.svg`](assets/bee/bee-climbing.svg) | The bee, tilted up |
| [`bee-with-trail.svg`](assets/bee/bee-with-trail.svg) | The bee and its trail, on honey or cream |
| [`comb-on-honey.svg`](assets/honeycomb/comb-on-honey.svg) | Honeycomb for the top right corner of a honey ground |
| [`comb-corner-on-cream.svg`](assets/honeycomb/comb-corner-on-cream.svg) | Honeycomb for the top right corner of a cream ground |
| [`call-ok.svg`](assets/marks/call-ok.svg), [`call-error.svg`](assets/marks/call-error.svg), [`call-highlight.svg`](assets/marks/call-highlight.svg) | Call marks, with the origin at the center |
| [`tool-calls.svg`](assets/figures/tool-calls.svg) | Docs figure to start from for a chart |
| [`live-snapshots.svg`](assets/figures/live-snapshots.svg) | Docs figure to start from for a sequence |
| [`cache-and-overflow.svg`](assets/figures/cache-and-overflow.svg) | Docs figure to start from for a comparison over time |
| [`Gabarito-latin.woff2`](fonts/Gabarito-latin.woff2), [`JetBrainsMono-latin.woff2`](fonts/JetBrainsMono-latin.woff2) | Variable fonts with every weight, Latin letters only. Google Fonts has the other scripts |

To fetch one file without cloning, add its path to this address:

```bash
curl -O https://raw.githubusercontent.com/listar2000/waggle-design-system/main/assets/bee/bee.svg
```

## License

The design system is under the [MIT License](LICENSE). The fonts keep their own license, the SIL Open Font License 1.1 ([Gabarito](fonts/Gabarito-OFL.txt), [JetBrains Mono](fonts/JetBrainsMono-OFL.txt)).
