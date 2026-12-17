# Logo

The mark is an M built from tools: a steel **rule** for the left leg (ticks down the edge), a **cut** at 59° splitting the M like a blade, a round-ended **slot** down the right leg, and a **hinge** hole where two blades pivot. All four parts stay in every use.

## Files

Use the supplied files, unedited. SVG first, PNG if you must. Our older logo files use `#FF0000`; use the corrected files in `assets/logo/` and export new PNGs from them.

| You need | File | Format |
|---|---|---|
| Anything scalable: print, vinyl, laser, web, app icon | [icon.svg](../assets/logo/icon.svg) | SVG (512 x 512) |
| Social or forum avatar | avatar | PNG, 512 px |
| On a coloured background | icon-transparent | PNG or AI |
| Favicon, browser tab and home-screen icon | [small.png](../assets/logo/small.png) | 64 px, drawn pixel by pixel. The same file southlondonmakerspace.org serves as its favicon |
| Forum, at its real size | [small.png](../assets/logo/small.png) | 64 px, drawn pixel by pixel |
| Directors and systems accounts | directors, systems | PNG, 512 px |
| Poster, sign or notice templates | poster template, notice | SVG or AI, in the forum topic |

This skill bundles `icon.svg` and `small.png`. The rest are in Logo / Brand Assets on the members-only forum (discourse.southlondonmakerspace.org/t/5475). `logotype.svg` in the design repo is the **legacy logotype**: never use it on anything new.

## Main logo

A white M in a Makerspace Red `#FE0002` square. The square is part of the logo: it protects the white M on any background. Keep the same red square in dark mode, with no special version. Never place the M on a photo without its red square.

The M is drawn on a 38-unit grid, each leg 10 units wide, with 13 units of padding inside the square (64 units in all). So in `icon.svg`, 1 unit = 8 px of the 512 px square.

## Clear space

Keep **one leg's width** clear around the square: 10 units, which is **15.625%** of its side (80 px on the 512 px file). Measure from the square's outside edge, and don't trim its padding. Keep out other logos, folds, screw holes, text and busy parts of a photo. Our own name is the only thing that sits closer. One side of the square should touch the page edge whenever it can: see "The tab" in [typography-and-layout.md](typography-and-layout.md).

## Minimum sizes

| Process | Smallest square | Watch for |
|---|---|---|
| Screen | 100 px | Below that, use the small logo (`small.png`) |
| Print | 12 mm | Ticks filling in on cheap printers |
| Vinyl | 60 mm | Weeding the ticks |
| Laser engraving | 20 mm | Grain direction in plywood |
| Laser-cut stencil | 100 mm | Fragile ticks. The slot and hinge need bridges |
| Embroidery | 50 mm | Ticks under 1 mm merge |

Process sizes are starting points to test. Don't scale the SVG below 100 px on screen: the ticks fill in. The 64 px logo is for the forum and the favicon only.

## With our name

The square doesn't say who we are. Add "South London Makerspace" when people might not know us. The name is **live text**, never outlines or an image.

- Square flush to the left edge, name beside it
- Gap between square and name: one fifth of the square
- Name: Source Sans SemiBold, sentence case, one line, type size three tenths of the square
- Baseline: three fifths of the way down the square
- Name is white on red or on dark backgrounds
- Address (optional): SemiBold, one fifth of the square, lined up with the name, in Makerspace Red (proposed: Deep Red under 24 px). Lines are "Arch 1129–1130", "41 Norwood Road", "SE24 9AJ"

On a 160 px square: name 48 px, address 32 px. The full name is always "South London Makerspace".

Inline the SVG so the name is live text in Source Sans (a font can't load inside an `<img>`). Measurements are for the 512 px square: the gap is 102.4, the name 153.6 and the baseline 307.2.

```html
<svg viewBox="0 0 2444 512" role="img" aria-label="South London Makerspace" style="color: var(--soot)">
  <image href="icon.svg" width="512" height="512"/>
  <text x="614.4" y="307.2" font-size="153.6" font-weight="600"
        font-family="'Source Sans 3', Arial, sans-serif" fill="currentColor">South London Makerspace</text>
</svg>
```

Set `color` to white when the name sits on red or a dark background.

## With the name, or without?

Ask: would a stranger know who this is from here? If not, add the name. If the full name is already close by, the square is enough. One logo is enough in any single view.

| Where | Use |
|---|---|
| Signs, banners, pavement board | Logo with name |
| Leaflets and letters | Logo with name |
| Partner and sponsor pages | Logo with name |
| Posters | Logo |
| Notices inside the space | Logo |
| Website and forum header | Logo (the name is in the title and address) |
| Social media avatar | Logo (the account name sits beside it) |
| Browser tab | Favicon |
| Etched, cut, stitched or stamped | M alone (one material, so there's no red square) |

## Backgrounds

The red square works on white, Plaster, Soot and Tinker Yellow, and on photos. On a red background it simply blends in. For round avatars, use the full square file: the padding is there for this, and the platform does the rounding.

## Colourways

White on Makerspace Red is first choice, always. Two others exist and are reserved:

- **Black:** the directors' avatar, telling members a message is official. Also fine for one-colour printing.
- **Blue:** the systems team's avatar. If you see it, something's being fixed.

Don't use either as decoration, or make new colours for other teams without agreeing it with the directors.

## Never

Stretch or squash it. Tilt it. Recolour it. Add shadows, glows or bevels. Use gradients in or behind it. Round its corners (let the platform do it if it has to). Crop the square or trim its padding. Simplify the M. Use the M as a letter in a word. Decorate it for the season (put the fun around it). Set our name in any other font. Combine it with another logo to make a new one. Use the old logotype on anything new.

## Alongside others

Every logo gets equal visual weight and its own space. Ours goes first when we're hosting and last when we're a guest. Match heights by eye, leave at least one M between logos, and separate them with space or a thin vertical line, never a plus sign. Use each partner's own file and follow their rules. Teams, courses and events don't get their own logos: write the name in Source Sans SemiBold next to the red square.

## The legacy logotype

The thin-lettered red logotype (Dosis ExtraLight and Regular) is our old logo and is still on the front of the arch. Leave existing uses alone, never redraw it or mix it with the current logo, and never use Dosis anywhere else. Its strokes vanish at small sizes and break when cut.

## Members and merchandise

Members can use the logo on things they make for the Makerspace. To sell something with it, ask the directors first.
