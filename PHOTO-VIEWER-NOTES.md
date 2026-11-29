# Photo viewer notes

Tap a photo spot (any of the 8 pages) to see it full screen. File: `index.html` only, no libraries.

## Behaviour
- Spots are real buttons: "View photo N larger". Enter and Space work.
- A spot with no file yet stays a disabled placeholder ("Photo coming soon") and opens nothing.
- Viewer is a `div role="dialog" aria-modal="true"` (no `<dialog>.showModal`), so it works on older iOS.
- Photo uses `object-fit: contain` at the largest size that fits (dvh, safe-area insets). No cropping.
- Close: 44px X button, Esc, tap on the dark margin, phone Back (one history entry; Back closes the viewer, not the page).
- Focus is trapped (Tab cycles X, prev, next), returns to the tapped spot. Page behind is `inert` + `aria-hidden`. Body scroll is locked.
- Caption: "Avree · n of N" (counts only photos that exist).
- Move: swipe or mouse-drag left/right, arrow keys, prev/next buttons. No wrap at the ends.
- Zoom: pinch, double-tap/double-click (2.5x), mouse wheel, + / - keys. Pan when zoomed. Resets on photo change. Max 4x.
- Animation: fade + zoom-in; none under reduced motion.
- The large image is requested only when the viewer opens (same file, same `.jpg`).

## Add real photos
Put `avree-1.jpg` to `avree-8.jpg` in `images/` (about 1200px wide, under 300KB). The spots switch on by themselves.

## Tested (headless Chrome, puppeteer-core, temporary photos 800x1200 and 1200x800, then deleted)
At 390x844, 320x568, 844x390: open by click, tap, Enter, Space; close by Esc, X, backdrop tap, Back (page and hash unchanged); Tab trap; arrows, buttons, touch swipe, mouse drag; double-tap zoom, pan, pinch, reset on change; placeholders do nothing; no console errors; scroll cue present.

## Not tested
Real iOS Safari / Android (safe-area, pinch feel, rubber-banding), screen readers, Firefox, Back inside Messenger/Viber in-app browsers, more than 3 photos.
