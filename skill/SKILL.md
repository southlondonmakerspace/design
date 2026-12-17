---
name: slms-brand
description: South London Makerspace (SLMS) brand guidelines for developers. Use whenever building or styling anything that carries the makerspace's identity or speaks for it - websites, web apps, forum or Discourse themes, mobile apps, embedded or firmware UIs (displays, LEDs, kiosks, CLIs), emails, social assets or UI copy. Covers the fixed red #FE0002, the colour palette and light/dark tokens, logo use and clear space, Source Sans typography, layout motifs, WCAG 2.2 AA contrast rules, and UK English voice. Trigger even if the user only says "make it on-brand", "use our colours", "add the logo" or "write the button text".
---

# South London Makerspace brand

Implementing brand-compliant interfaces from the SLMS Brand kit v1.0 (December 2026). The kit is the source of truth: `south-london-makerspace-brand-kit.pdf` in the design repo.

## Read first

| If you are... | Read |
|---|---|
| Choosing or checking any colour | [references/colour.md](references/colour.md) |
| Placing a logo, avatar, favicon or app icon | [references/logo.md](references/logo.md) |
| Setting type, spacing, components or page layout | [references/typography-and-layout.md](references/typography-and-layout.md) |
| Targeting web, mobile or embedded | [references/platforms.md](references/platforms.md) |
| Writing any text a person will read | [references/content.md](references/content.md) |

For web, start from [assets/tokens.css](assets/tokens.css): the palette, light and dark semantic tokens, radius, font stack and focus ring. Copy logo files from `assets/logo/` and the Source Sans 3 font files from `assets/fonts/` (SIL Open Font Licence, licence file included).

## The rules that matter most

1. **The red is `#FE0002` (RGB 254 0 2) and never changes.** No tints, no darker version with the same name. Older files and the 2017 guidelines say `#FF0000`; replace it. If something can't be read in this red, change what's around it.
2. **Never use `#FE0002` for body text or links on light backgrounds.** It is 3.99:1 on white, so it is for logos, large headings (24 px and up) and big blocks. Links, text and buttons use **Deep Red `#DD0000`** (5.15:1 on white). On dark, links use **Glow Red `#FF6B61`** (6.48:1 on Soot).
3. **Text on red:** white only when large (24 px and up, 4.02:1) or in logos and icons. Anything small on red is pure black (5.21:1). Soot is slightly too light there (4.49:1).
4. **Name colours by job, not by hex.** Use the semantic tokens (`--surface`, `--text`, `--link`...) so light and dark mode switch without anyone hunting for hex codes.
5. **One accent at a time**, from Tinker Yellow, Blueprint, Cutting Mat or Ply. Rough balance: 50% white and Plaster, 25% red as one bold area, 17% Soot, 8% accent.
6. **Never colour alone.** Errors, warnings and status need an icon and words. Links in paragraphs are underlined. Charts are labelled.
7. **Use the supplied logo files unedited.** Never stretch, tilt, recolour, round, crop, shade, simplify or use the M as a letter. Keep one leg's width of clear space.
8. **One typeface: Source Sans 3.** Black (900) for headlines, SemiBold (600) for names, subheadings, buttons and emphasis, Regular (400) for reading. Never Dosis, which belongs only to the legacy logotype.
9. **Corners:** buttons, fields, cards and status labels have a **3 px** radius. The logo, posters and colour blocks stay square.
10. **Accessibility target is WCAG 2.2 AA**: 4.5:1 text (3:1 from 24 px), 3:1 for control edges and icons, visible focus, keyboard access, 200% zoom, 320 px wide, tap targets 44 x 44 px where possible and never below 24 x 24 px, `lang="en-GB"`.
11. **Write in UK English, in plain words.** Sentence case, verb first, "member" not "user". In code, use the language's own spelling (`color` is right in CSS).

## Established or proposed

Every kit page carries a label. **Established** rules already apply on the website, forum or posters. **Proposed** rules are new and up for discussion by members, so treat them as the best available guidance and say so when you apply one. "Must" rules keep us recognisable, accessible or safe; everything else is advice. **The red is not up for discussion.**

## When the kit doesn't cover it

The kit has no mobile or embedded chapter. [references/platforms.md](references/platforms.md) applies its rules to those platforms and marks every extrapolation. Keep to the kit's principles, don't invent new brand elements (colours, logo variants, typefaces), and flag the gap to the user. Questions go to the forum first, then systems@southlondonmakerspace.org. Press and partners go to directors@southlondonmakerspace.org. The members-only brand assets thread is discourse.southlondonmakerspace.org/t/5475.

## Before you finish

- [ ] Red is `#FE0002`, as one big area, never small text
- [ ] Every text and control pair meets the ratios above, in light and dark
- [ ] Logo is an unedited supplied file with clear space
- [ ] Source Sans only, Black headline, Regular body
- [ ] Nothing relies on colour alone, and the focus ring shows
- [ ] Copy is UK English, sentence case, with house-style dates and units
- [ ] Not near a safety sign: ISO 7010 signs are never restyled, and our red square stays well away from them
