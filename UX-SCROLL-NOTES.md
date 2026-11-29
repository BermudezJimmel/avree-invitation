# UX scroll and phone fit notes

Problem from a phone tester: they did not know to scroll down, and there was a lot of text.

## Audit: px of content below the fold (before → after)
Measured as `scrollHeight - clientHeight` of the active page, headless Chrome (puppeteer-core), after opening the curtain. Date page measured after "Show the date" (countdown visible). Cake page measured before blowing the candle. Horizontal scroll: none at any size, before or after. Screenshots: `/tmp/ux/` (before-* and after-*), and 3 with the cue in `ux-screenshots/`.

| Page | 320x568 | 360x640 | 390x844 | 412x915 | 430x932 | 844x390 |
|---|---|---|---|---|---|---|
| Welcome | 156 → 57 | 74 → 0 | 0 → 0 | 0 → 0 | 0 → 0 | 419 → 181 |
| Date | 383 → 106 | 235 → 0 | 69 → 0 | 20 → 0 | 17 → 0 | 550 → 131 |
| Where | 554 → 278 | 473 → 34 | 253 → 0 | 201 → 0 | 196 → 0 | 578 → 158 |
| Program | 214 → 0 | 118 → 0 | 0 → 0 | 0 → 0 | 0 → 0 | 332 → 0 |
| Cake | 242 → 0 | 173 → 0 | 0 → 0 | 0 → 0 | 0 → 0 | 462 → 24 |
| Gifts | 384 → 121 | 288 → 39 | 122 → 0 | 71 → 0 | 66 → 0 | 502 → 75 |
| Request | 223 → 0 | 127 → 0 | 0 → 0 | 0 → 0 | 0 → 0 | 338 → 50 |
| Reply | 826 → 507 | 730 → 426 | 510 → 186 | 405 → 102 | 400 → 91 | 918 → 486 |

Horizontal scroll cases after: 0

Pages that still overflow are the 320x568 and landscape cases, and the Reply form everywhere. They now show the scroll cue.

## What changed
- **Scroll cue** (`#scrollCue` + `#cueFade`): soft fade and a bouncing "Scroll down" pill with a sparkle and chevron, above the nav bar. Tap scrolls 80% of a screen, smoothly. It shows when more than 12px is left to scroll and hides near the end. A ResizeObserver, the scroll event, resize and rotation keep it current. Reduced motion: no bounce or hop, still visible. Decoration is `aria-hidden`; the button label is "Scroll down to see more".
- **Photo spot** moved beside the title (small, right side) on pages 2 to 8. It was a full block above the content. Spot size follows height (`13svh`). The "Photo coming soon" caption is hidden in the small spot (heart only). Welcome photo, balloon sky, cake and scratch card scale with `svh`.
- **Units**: `100vh` replaced by `100dvh`/`svh`; the book, ambient layer and progress bar now sit above the nav plus `env(safe-area-inset-bottom)`; left and right safe-area padding added.
- **Spacing**: smaller page padding, title and card gaps; form gaps tighter; buttons in 2-column grids.
- **Text as short lines**: long paragraphs split by sentence into separate lines (Save the date intro, Gifts intro, request, reply note). Key facts bold: date and time, place, "Please do not kiss her.", "December 1, 2026". Icons for date, time, place.

## Wording changes (meaning kept)
| Where | Before | After |
|---|---|---|
| When and where buttons | Open in Google Maps | Google Maps (aria-label keeps the full text) |
| | Open in Waze | Waze |
| | Add to Google Calendar | + Google Calendar |
| | Add to Apple or Outlook | + Apple / Outlook |
| Date line | one line "Saturday, December 12, 2026, 10:00 AM" | two lines: date, then time |
| Spot caption | "Avree photo N / Photo coming soon" in each spot | heart only (full text stays in the aria-label) |
All other copy is unchanged, only split into lines.

## Re-test results (after)
- No console or page errors (missing image 404s ignored: photos and QR are not added yet).
- Curtain swipe opens; 8 pages reachable with Next/Back; scratch "show date" works; candle blows out and the wish box opens; RSVP copy works.
- Cue: appears on Reply at 390x844 (186px below), tap scrolls to the end, cue hides there. Hidden on pages that fit.
- Reduced motion: cue visible, bounce animations off.

## Not tested
Real iOS Safari or Android devices (only Chrome headless; safe-area insets not seen on a notch phone), real touch scrolling feel, the cue at every size on every page after a wish is written, screen reader output, Firefox. The fade colour uses the page background colour, so it is close to, not exact with, the page gradient.
