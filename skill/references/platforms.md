# Platforms

The kit's rules are platform-neutral, but only the web is covered directly. Each section below separates **From the kit** (stated or measured there) from **Applied by analogy** (our reading of the kit for a platform it doesn't mention). When you rely on something applied by analogy, say so to the user, and don't invent new brand elements: no new colours, logo variants or typefaces. Questions go to the forum, then systems@southlondonmakerspace.org.

## Web and Discourse themes

**From the kit**

- Use the semantic tokens in [tokens.css](../assets/tokens.css). Use the same names in the website theme, the Discourse theme and anything else we build.
- Follow the reader's device setting for dark mode and let them override it. `tokens.css` supports `prefers-color-scheme` and a `data-theme="light|dark"` attribute on `<html>`.
- Set `lang="en-GB"`. Titles and headings are real headings in order. Text survives 200% zoom and a 320 px wide screen.
- The logo (without the name) goes in the site and forum header, since the name is in the title and address. The favicon is the regular icon: `small.png`, the same file southlondonmakerspace.org uses, with no separate 16 px version. The social avatar is the 512 px PNG.
- Links are underlined inside paragraphs. Buttons and fields have a visible 3:1 edge and a 3 px radius. The focus ring is always visible.
- Forum: Deep Red for links, tabs and the main button, Soot on white for reading and nothing lighter than Slate for text. The rule marks the welcome banner in place of the pink panel. Category colours appear as small icons beside a name, never alone (see [colour.md](colour.md)).

**Starter**

```html
<html lang="en-GB">
<head>
  <meta name="color-scheme" content="light dark">
  <link rel="stylesheet" href="tokens.css">
  <link rel="icon" href="logo/small.png" sizes="32x32 192x192">
  <link rel="apple-touch-icon" href="logo/small.png">
</head>
```

```css
body { background: var(--surface); color: var(--text); font: 400 1.125rem/1.5 var(--font); }
a { color: var(--link); text-decoration: underline; }
.button {
  background: var(--action-fill); color: var(--action-text);
  border-radius: var(--radius); font-weight: 600; padding: .75rem 1.25rem;
}
```

## Mobile apps

**Applied by analogy**

- **Colour:** map the semantic tokens to the platform's own light and dark colour system (Android `values` and `values-night`, iOS colour sets with Any and Dark appearances, or the framework's theme), then reference roles, never raw hex. Follow the system dark setting and offer an override. The logo square and main button keep their light-mode colours in dark mode.
- **Icon:** use the full square logo, with its padding, and let the platform apply its own mask or corner rounding. Never pre-round it or add effects. If the tightest platform mask clips the M, don't alter it: ask the systems team.
- **Notification and status-bar icons** that must be a single-colour silhouette: use the **M alone**, which the kit allows when there is one material and so no red square.
- **Splash and launch screens:** the red square logo on white, Plaster or Soot, held still. Don't animate or tilt the M. Put the fun around it.
- **Type:** bundle Source Sans 3 in Regular, SemiBold, Black and Italic (the licence allows it) and use the type scale from [typography-and-layout.md](typography-and-layout.md). Support the system text size up to at least 200% without clipping or overlap. Don't cap dynamic type.
- **Touch targets:** 44 x 44 pt on iOS and 48 x 48 dp on Android both exceed the kit's floor of 44 x 44 px where we can and never below 24 x 24 px.
- **Accessibility:** give every control an accessible name, use real heading roles, keep labels visible on forms, honour reduced-motion and bold-text settings, make anything that moves for over five seconds pausable, and never signal state by colour alone.
- **Formats:** use the device locale (en-GB) for dates and times, then check the output against house style ("Wednesday, 6th January", "19:00–21:00", "£12.50").
- **Store listings:** the full name, "South London Makerspace", and the kit's one-line description.

## Embedded software and firmware

For displays, LEDs, kiosks and command lines on makerspace machines and signs. **All of this is applied by analogy.**

**Colour**

- Define colours once, from the tokens, and never retune the red by eye: the kit says it never changes. On RGB565 panels the red `#FE0002` is `0xF800`, the nearest value.
- A macro keeps hex and device values in step:

```c
#define SLMS_RGB565(r, g, b) ((((r) & 0xF8) << 8) | (((g) & 0xFC) << 3) | ((b) >> 3))
#define SLMS_RED     SLMS_RGB565(0xFE, 0x00, 0x02)
#define SLMS_DEEP_RED SLMS_RGB565(0xDD, 0x00, 0x00)
#define SLMS_SOOT    SLMS_RGB565(0x17, 0x16, 0x14)
#define SLMS_CHALK   SLMS_RGB565(0xEB, 0xE7, 0xE1)
#define SLMS_WHITE   SLMS_RGB565(0xFF, 0xFF, 0xFF)
```

- Use the palette pairs in [colour.md](colour.md). Both modes pass AA, so choose light (white surface, Soot text) or dark (Soot surface, Chalk text) by the room and the panel. Panels shift colour and brightness, so check readability on the real device at the brightness it runs at, including from across the room.
- Brand red is never small text. Large white on red, or black for small print.

**Type**

- Convert Source Sans 3 (the licence allows it) to the bitmap or vector format your display driver needs, at the scale sizes (body 18 px equivalent, and larger for anything read at arm's length). Use only Black, SemiBold and Regular.
- If the toolchain only offers built-in fonts, use a plain sans like Arial, as the kit does when Source Sans can't be installed. Never use thin, decorative or Dosis lettering.
- Sentence case, left aligned, no long runs of capitals.

**Logo**

- At 100 px square or larger, pre-render `icon.svg` to a bitmap in the build step at the exact pixel size. Don't scale a bitmap at runtime: the ticks fill in.
- Below 100 px there is no sanctioned file: the 64 px logo (`small.png`) is for the forum and the favicon. Ask the systems team for one drawn for the job rather than shrinking the SVG.
- On a one-colour display (e-paper, mono OLED, LED matrix) the nearest rule is "M alone, one material, no red square". Get that agreed before shipping.

**Status and safety**

- Never colour alone. An LED needs a pattern, or the display needs words and an icon. A red light is not enough: say "Out of order", with a next step.
- Don't copy the look of ISO 7010 safety signs, and keep our red square well away from them. Interlocks, emergency stops and hazard warnings follow the machine's own standards, not our brand. Safety wording is short and serious, in "do not" form, with no jokes.
- Anything that moves for over five seconds (scrolling text, blinking, animation) can be paused or stopped.
- Touch targets 44 x 44 px where the screen allows, never below 24 x 24 px.

**Text**

- UK English strings in sentence case, 24-hour times (19:00), metric units with a space (200 °C), `£` for money, "Wednesday, 6th January" dates. See [content.md](content.md).
- Errors say what happened and how to fix it ("Extractor is off. Turn it on before you start cutting.").
- Command lines and serial output: plain words from the voice guide, no emoji instead of a word, don't depend on colour for meaning, and respect `NO_COLOR`.
