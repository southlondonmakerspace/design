# Colour

## The red

`#FE0002`, RGB 254 0 2, HSL 0° 100% 50%. Print CMYK 0 100 100 0. Paint finish silk, satin or matt, never gloss. It never changes, and older files that say `#FF0000` are replaced by it.

## Palette

Makerspace Red, Deep Red, Blush, Plaster, Chalk, Soot, black and white already appear on the website or forum. The rest are proposed.

| Name | Hex | Use |
|---|---|---|
| Makerspace Red | `#FE0002` | Logo, big type, big areas |
| Deep Red | `#DD0000` | Text, links and buttons, light mode |
| Glow Red | `#FF6B61` | Text and links, dark mode |
| Blush | `#FFD9D9` | Pale red, as in the forum's pink banners. Links on it use `#B80000` (5.32:1) |
| White | `#FFFFFF` | Light surface |
| Plaster | `#F4F4F4` | Raised light surface |
| Chalk | `#EBE7E1` | Dark mode text |
| Steel | `#949494` | Light mode borders |
| Putty | `#A8A39B` | Dark mode quiet text |
| Grit | `#7C776F` | Dark mode borders |
| Slate | `#5F5B55` | Light mode quiet text |
| Bench | `#24221F` | Raised dark surface |
| Soot | `#171614` | Light text, dark surface |
| Black | `#000000` | Small print on red |
| Tinker Yellow | `#FFCC00` | A nod to our first logo. Backgrounds, and warning in dark mode. Never yellow text on white (1.51:1) |
| Brass | `#8A5A00` | Yellow, for text on light |
| Blueprint | `#0B4FD6` | Accent, and information in light mode |
| Sky | `#8AB4FF` | Blueprint, dark mode |
| Cutting Mat | `#2C8651` | Accent, and success in light mode |
| Mint | `#4FD09A` | Cutting Mat, dark mode |
| Ply | `#E2BE8D` | Accent |
| Walnut | `#7A5326` | Ply, for text |

## Semantic tokens

Use these names in themes, including the website and Discourse themes. The values live in [../assets/tokens.css](../assets/tokens.css).

| Token | Light | Dark | Use for |
|---|---|---|---|
| `--surface` | White | Soot | Page background |
| `--surface-raised` | Plaster | Bench | Cards, banners, code |
| `--text` | Soot | Chalk | Body text and headings |
| `--text-muted` | Slate | Putty | Dates, captions, hints |
| `--link` | Deep Red | Glow Red | Links, selected tabs |
| `--action-fill` | Deep Red | Deep Red | Main button |
| `--action-text` | White | White | Label on main button |
| `--border` | Steel | Grit | Form fields and controls |
| `--brand` | Makerspace Red | Makerspace Red | Logo square, large blocks |
| `--success` | Cutting Mat | Mint | Done, available. As text on white only (4.11:1 on Plaster) |
| `--info` | Blueprint | Sky | Notes and tips |
| `--warning` | Brass | Tinker Yellow | Check before you carry on |

## Dark mode

Warm near-black, not pure black. Glow Red replaces Deep Red for links. The logo square and the main button keep their light-mode colours. Raised panels get lighter, not darker. Photos and avatars stay as they are. Follow the reader's device setting and let them override it.

## Contrast quick reference

WCAG 2.2 ratios, rounded down. Minimum is AA: 4.5:1, or 3:1 for text of 24 px and up, icons and borders. Below 3:1, never use the pair for anything people need to see.

| Text | on White | on Plaster | on Chalk | on Tinker Yellow | on Red | on Deep Red | on Bench | on Soot |
|---|---|---|---|---|---|---|---|---|
| Black | 21.00 | 19.09 | 17.05 | 13.88 | 5.21 | 4.07 | 1.32 | 1.16 |
| Soot | 18.08 | 16.44 | 14.68 | 11.96 | 4.49 | 3.50 | 1.13 | - |
| Slate | 6.74 | 6.13 | 5.47 | 4.45 | 1.67 | 1.30 | 2.35 | 2.68 |
| White | - | 1.09 | 1.23 | 1.51 | 4.02 | 5.15 | 15.86 | 18.08 |
| Chalk | 1.23 | 1.11 | - | 1.22 | 3.26 | 4.18 | 12.88 | 14.68 |
| Makerspace Red | 4.02 | 3.66 | 3.26 | 2.66 | - | 1.27 | 3.94 | 4.49 |
| Deep Red | 5.15 | 4.68 | 4.18 | 3.40 | 1.27 | - | 3.07 | 3.50 |
| Glow Red | 2.78 | 2.53 | 2.26 | 1.84 | 1.44 | 1.84 | 5.68 | 6.48 |
| Blueprint | 6.76 | 6.15 | 5.49 | 4.47 | 1.68 | 1.31 | 2.34 | 2.67 |
| Cutting Mat | 4.52 | 4.11 | 3.67 | 2.99 | 1.12 | 1.13 | 3.50 | 3.99 |

Other pairs the kit relies on: Brass on White 5.92, Mint on Soot 9.31, Sky on Soot 8.65, Tinker Yellow on Soot 11.96, Putty on Soot 7.21, Steel on White 3.03 and Grit on Soot 4.06 (both for control borders), Chalk on Soot 14.68.

## Rules in practice

- **Reading on red:** large white (24 px and up) or logos and icons only. Captions, dates, addresses and small print on red are pure black.
- **Red text on white:** `#FE0002` for headlines only. Links and body text use Deep Red.
- **Red text on dark:** `#FE0002` on Soot is 4.49:1, just short. Use Glow Red.
- **Yellow:** a background with Soot text (11.96:1), never yellow text on white.
- **Never** put red and green, or red and blue, on top of each other (red on green is 1.12:1).
- **Buttons and fields** need a visible edge of at least 3:1.
- **Focus ring:** two lines, 3 px of Soot inside 3 px of white, so one always shows on any of our backgrounds.
- **Status** says "Out of order", not just a red dot, with an icon as well as colour. About 1 in 12 men and 1 in 200 women have some colour blindness.
- **Safety signs come first.** Red, yellow, blue and green have fixed meanings on UK safety signs. Never restyle ISO 7010 signs to match our brand, and keep our red square well away from them.
- **Do not** put paragraphs of small white text on red.

## Forum category colours

Working colours for the forum only. They aren't part of the main palette, so don't use them on posters. Show them as small icons beside a name, never alone.

| Category | Light | Dark |
|---|---|---|
| Discussion | `#C2410C` | `#FF8A5C` |
| Projects | `#8A5A00` | `#FFCC00` |
| Documents | `#556B12` | `#B5CF52` |
| Tools | `#0B6E99` | `#5CC3F0` |
| Events | `#2C8651` | `#4FD09A` |
| Courses | `#0B4FD6` | `#8AB4FF` |

The forum's current link colours fail contrast in the light theme: links on white (3.99:1) become Deep Red, links in pink banners (3.08:1) become `#B80000` (5.32:1), and the "Log In" label (3.99:1) becomes a Deep Red button.
