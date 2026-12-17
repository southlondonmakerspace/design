# Typography and layout

## Typeface

One free typeface: **Source Sans** (Paul D. Hunt for Adobe, SIL Open Font Licence). Our files call it Source Sans Pro. Google Fonts calls it **Source Sans 3**, the updated version, and either is fine. If you can't install it, use Arial. Never use Dosis, which belongs only inside the legacy logotype.

| Weight | CSS | Use |
|---|---|---|
| Black | 900 | Headlines |
| SemiBold | 600 | Our name, subheadings, buttons, emphasis |
| Regular | 400 | Everything you read |
| Italic | 400 italic | Titles of works and the odd aside |

On the web, use the bundled files: [tokens.css](../assets/tokens.css) declares `@font-face` for Regular 400, Semibold 600 and Black 900 (Latin and Latin Extended, WOFF2) from `assets/fonts/`, and sets the stack to `'Source Sans 3', Arial, sans-serif`. Copy `assets/fonts/` next to the CSS, keeping the licence file. For mobile apps and firmware, convert them to what the platform needs; the licence allows it. Don't bundle other weights unless the kit uses them. Needed glyphs include `£ & ? ! × ° % +`.

## Type scale (proposed)

| Style | Weight | Screen (px) | Web (rem) | Mobile (pt on iOS, sp on Android) | Print A4 | Line height |
|---|---|---|---|---|---|---|
| Poster headline | Black | 76 and up | 4.75 and up | 76 and up | 38 pt and up | 1.0 |
| Page headline | Black | 36 to 50 | 2.25 to 3.125 | 36 to 50 | 30 pt | 1.05 |
| Subheading | SemiBold | 24 to 28 | 1.5 to 1.75 | 24 to 28 | 16 pt | 1.2 |
| Introduction | Regular | 22 to 26 | 1.375 to 1.625 | 22 to 26 | 18 to 22 pt | 1.35 |
| Body | Regular | 18 | 1.125 | 18 | 12 to 14 pt | 1.5 |
| Caption and label | Regular | 16 | 1 | 16 | 9 pt | 1.4 |
| Button | SemiBold | 18 | 1.125 | 18 | - | 1.2 |

The kit gives the pixel and print sizes. The other columns are conversions, and the pixel column is the master.

- **rem:** px divided by 16, assuming the browser's default root size. Never set `html { font-size }` in px: leave it alone or use a percentage, so the scale follows the reader's settings.
- **iOS pt and Android sp:** one CSS px equals one pt or sp at 1x, so the numbers match. Use Dynamic Type text styles on iOS and sp (never dp) on Android so system text size applies. Register the bundled 400, 600 and 900 files, not the system weights. Applied by analogy: the kit has no mobile chapter.
- **Line height:** unitless on the web (`1.5`, not `24px`) so it scales with the text. On mobile multiply: body 18 x 1.5 = 27.
- **Embedded:** use the pixel height of the glyphs your display needs. Body is 18 px equivalent, and larger for anything read at arm's length. Scale the whole table by the same factor rather than picking sizes one by one.
- **Print:** points, as in the table. At 72 pt per inch, 1 pt is about 1.33 px, so 12 pt body is 16 px on a screen.

Skip a size or two between headline and text: a big jump looks confident. Use `rem`, not fixed `px`, so the scale follows the reader's settings.

## Say it once, say it heavy

Headlines are Source Sans Black, sentence case, left aligned, six words or fewer, followed by plain Regular text. The contrast between the two does all the work.

## Easy to read

- Line length 45 to 75 characters
- Align left. Don't justify text or centre paragraphs
- Emphasise with SemiBold. Underlines are for links
- No long runs of capitals
- Text must survive 200% zoom and wider spacing, and a 320 px wide screen
- Use real headings in order (h1, h2, h3), so screen readers can jump around
- Labels stay visible on forms, and errors say how to fix the problem
- Describe links by where they go: "Read the laser guide", not "click here"

## Components

- **Radius:** 3 px (`--radius`) for buttons, fields, cards and status labels. The logo, posters and colour blocks stay square.
- **Main button:** Deep Red `--action-fill` with white `--action-text` (5.15:1), SemiBold 18 px, in light and dark mode.
- **Fields:** visible edge of at least 3:1 (`--border`) and a visible label.
- **Focus ring:** two lines, 3 px of Soot inside 3 px of white. `tokens.css` implements it with an outline plus a white box-shadow.
- **Links:** underlined inside paragraphs, `--link` colour.
- **Status labels:** icon plus words plus colour. "Out of order", never a red dot alone.
- **Tap targets:** 44 x 44 px where we can, never below 24 x 24 px.
- **Motion:** anything that moves for over five seconds can be paused.

## Layout motifs (proposed)

Take the M apart and you get the parts of a page. Use one or two in a layout. All four at once is a toolbox tipped on the floor.

| Part | Use |
|---|---|
| The rule | Ticks along one edge. Starts a page, poster or banner |
| The cut | A 59° diagonal between a photo and flat colour. One per layout |
| The slot | A round-ended line for dividers, progress bars and timelines |
| The hinge | A single dot that pins one thing: a place on a map, a date, a step |

### The tab (established)

The red square sits flush to the left edge, like a label sticking out of a drawer. Use the right edge only if the left is taken. Place it down from the top by about half its own height. Size it at about a tenth of the width on a wide layout, a fifth on a tall one. One tab per layout.

### Drawing the rule

Work in units of the tick thickness.

- Ticks are 1 unit thick and start every 3 units
- Short ticks are 2 units long, long ticks are 4. Pattern: short, long, short, then repeat
- Run it the full height or width of the page, never a short piece floating in space
- Let it bleed off the edge (3 mm in print)
- One colour: white on red, or red or Soot on white

### Drawing the cut

- Always 59° from the horizontal: 5 units up for every 3 across
- Leans forward, bottom left to top right, as in the M
- Use it once, to separate a photo from flat colour
- Never cut across a face or the working edge of a tool
- Keep text 40 px clear of the diagonal. If the crop fights you, use a straight edge

### Putting a page together

Every layout answers four questions, in the same order as our poster template: **what, when, why come, where.**

- Margins are one tenth of the shortest side
- Line everything up on the left
- One headline, one picture or illustration, one action
- Leave at least a third of the page quiet
- Put the web address in text, next to any QR code
- Poster template: logo flush left and a fifth of the page wide, event name in Black 38 pt, date in Regular 22 pt, two or three lines of description, web address in red, and the address and map every time. Our road is Norwood Road

## Photos and illustration

- **Photos:** real people making real things, in available light, no flash, with hands and tools in focus. No filters, fake blur, heavy contrast or black and white (except one-colour print). Never use AI to make pictures of the space or members. Credit as "© Name". Alt text is one sentence on what matters, without "photo of". Upload JPEGs at least 2,560 px wide.
- **Text on pictures:** put it on a solid panel flush to an edge, or give the headline its own flat colour with the cut. Never put text straight onto a busy picture.
- **Illustrations:** solid, flat silhouettes on a 120 x 120 grid, details cut out as 3-unit gaps, at least one of the rule, cut, slot or hinge, one red part (the piece that moves or that you hold), everything else Soot (Chalk on dark). No shading, gradients, outlines, textures or smiling faces, and no drawings of people. Check at 48 px.
