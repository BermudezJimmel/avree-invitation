# Fairyland theme notes

Branch `fairyland`. Only `index.html`, `images/og-image.png`, `CHANGES.md` and this file changed. Copy, links, placeholders, program and RSVP logic are unchanged, except the curtain hint text.

## What was added

- **Palette:** the approved soft pink stays. Added lavender `#E9DDF8` / `#D9C8F2`, mint `#D3F0E3`, and gold `#E3B341` used only for decoration.
- **Page art (inline SVG, built in script, used as CSS backgrounds):** vine and flower garland across the top of every page, a meadow with mushrooms and flowers at the bottom, a lavender storybook castle with trees on the Welcome page, and a gold flourish under each heading.
- **Crown with fairy wings** above "Avree" on the curtain and on Welcome.
- **Ambient (about 20 items):** 9 fireflies, 8 floating sparkles, 3 butterflies. 6 twinkling stars on the curtain. Gold stars replace the timeline dots.
- **Magic dust:** a short gold trail follows a finger or mouse. Capped at 160 live particles, 2 per 45 ms.
- **Balloons and confetti** use the new palette.

## Curtain (page 1)

- "Open the invitation" button removed. A glowing orb handle with pulsing arrows and the text "Swipe to open the magic curtain" show the way.
- Drag or swipe anywhere on the curtain, sideways or up (pointer events: touch and mouse). Opens at 40% of the drag distance (35% of screen width sideways, or 30% of screen height up). Less than that springs back with a small bounce.
- Keyboard: the handle is focused on load. Enter, Space, or any arrow key opens it. It has an `aria-label`. A plain tap on the handle only wiggles it.
- Reduced motion: simple fade, no sliding.
- Kept: `inert` and `aria-hidden` on the book until open, Back button history (`#p1` to `#p8`). No skip shortcut.

## Performance and motion

- `index.html` is 84 KB (was 70 KB). `og-image.png` is 50 KB. No new files besides the notes.
- Only `transform` and `opacity` are animated. All ambient animation pauses when the tab is hidden (`visibilitychange`).
- `prefers-reduced-motion`: fireflies, butterflies, sparkles, dust, orb, arrows and crown twinkle are off. Curtain stars stay as still shapes.

## Contrast (WCAG 2.x, computed)

| Text | Background | Ratio |
|---|---|---|
| Body plum `#5E2540` | Welcome top `#FBDDE8` | 9.15 |
| Body plum | lavender `#E9DDF8` (page gradient ends) | 8.91 |
| Body plum | darkest art colour `#D9C9F2` (castle, under text) | 7.49 |
| Body plum | `#FEF1F5` / `#F4FBF7` / `#FFFAF5` | 10.53 / 11.02 / 11.16 |
| Body plum | mint `#D3F0E3` | 9.56 |
| Body plum | Make-a-wish `#F8CFDE` / `#E3D4F6` | 8.25 / 8.27 |
| Heading ube `#9E4A68` (large text, needs 3) | page backgrounds | 4.12 to 5.57 (lowest on `#F8CFDE`, a page that uses the darker heading instead) |
| Heading ube-deep `#8A3F5D` on Make-a-wish / Program pages | `#F8CFDE` / `#E3D4F6` | 5.08 / 5.09 |
| Button text `#8A3F5D` | mango `#FBE0B0` | 5.56 |
| Bottom bar `#FFFAF5` | `#8A3F5D` | 6.86 |
| Form text `#4A2636` | white | 12.95 |
| Handle border `#9E4A68` (non-text, needs 3) | `#D9C8F2` | 3.71 |
| Gold fireflies under text (worst case) | plum text | 5.95 |

Small ube text on lavender is 4.45 (just under 4.5) only for large headings and big numbers (allowed at 3). No body text uses ube on lavender.

## Tested (headless Chrome, 390x800, plus 1000x700 and 320x568)

Touch drag opens; short touch drag (30 px) springs back; short mouse drag springs back; sideways mouse and touch drag open; upward drag opens; Enter, Space and ArrowRight open; a mouse tap on the handle does not open; Back button returns to `#p1`; all 8 pages reached; scratch card, candle and RSVP copy work; reduced motion fades (no ambient items); 320px: gate card fits (92 to 475 px of 568) and no sideways scroll. No script errors. The only console errors were 404s for the not-yet-added photos and QR file, as before.

## Not tested

Real phones, iOS Safari, Messenger and Viber in-app browsers, battery and frame rate on a low-end phone, a screen reader. The pointer, scroll and swipe-to-turn-page gestures were not checked on a real touch device.
