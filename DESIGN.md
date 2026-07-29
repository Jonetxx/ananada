# Design

## Mood

Golden-hour jungle bungalow — sun-warmed concrete, teak and rattan, terracotta linen, one hour before dusk. Photography carries the tropical warmth; the interface now runs a bright, warm off-white/palm-green system (client-specified palette, superseding the earlier near-black draft below).

## Color strategy

**Client-specified tropical-modern palette (2026-07 revision).** Off-white and deep palm green dominate (~70% combined) as the primary light/dark surfaces; sand is the secondary/neutral surface (split-text panels); terracotta is a supporting accent (secondary buttons, small text marks, non-text borders); coral is reserved for the single primary CTA fill, repeated only because "Book on Airbnb" is the one recurring action the whole site drives toward, never used for unrelated highlights.

```css
:root {
  --palm:       #2F4A3C;  /* deep palm green — dark UI: footer, floating bar, photo scrims */
  --offwhite:   #FAF6EE;  /* primary canvas: body, plain text sections */
  --sand:       #E8DCC8;  /* secondary/neutral bg: split-text panels */
  --terracotta: #C97B4A;  /* secondary accent — fills/icons on light bg only, not text */
  --coral:      #E8664A;  /* single CTA highlight, used sparingly */

  --ink:            #1E2B23;                 /* text on off-white/sand: 9-11:1 */
  --muted:          #4E5E54;                 /* secondary text on off-white/sand: >=5:1 */
  --ink-on-dark:    var(--offwhite);         /* text on palm green / photo scrims: ~9:1 */
  --muted-on-dark:  rgb(250 246 238 / 0.72); /* secondary text on palm green / photo scrims */
  --primary-ink:    #1E2B23;                 /* dark ink on coral: 4.5:1 (off-white on coral fails at 3:1) */
  --accent:         #8C4F2C;                 /* terracotta darkened for AA text use (kickers/labels) */
  --terracotta-on-dark: #D68C61;             /* terracotta borders/marks on palm green or photo scrims */
}
```

Every pairing above was checked against actual relative-luminance contrast math, not eyeballed — several needed tuning past the "obvious" choice: coral CTA fill needs **dark** ink text (off-white fails at 3:1, dark ink clears 4.5:1); the kicker's terracotta had to be darkened twice (once for off-white, again for sand) to hold 4.5:1 on both; terracotta as a border/mark on palm green needed lightening to clear the 3:1 non-text threshold.

Strategy classification: Full palette (4-5 named roles, each with one deliberate job) — client brand mandate, not a from-scratch composition.

<details>
<summary>Superseded 2026-07 draft (near-black warm-stone canvas)</summary>

The original direction ran a near-black warm-stone canvas with a single terracotta CTA accent, on the reasoning that a dark, restrained UI would let full-bleed photography dominate. Replaced wholesale by the client-specified palette above; kept here only as a record of the earlier reasoning (including the deliberate override of `/impeccable`'s randomized violet/indigo seed anchor, which still applies — the brand color comes from the client/photos, not an abstract hue).

</details>

## Typography

Contrast-axis pairing: soft optical-size serif for display, humanist sans for body/UI.

- **Display / headings:** `Fraunces` (variable, soft-serif — warm and editorial without the Playfair-Display cliché). Weight 400-500, optical size "soft". Letter-spacing ≥ -0.02em, never below -0.04em floor.
- **Body / UI / labels:** `Inter`. Weight 400 body, 500 for CTA labels and nav.
- Hero heading clamp ceiling ≤ 6rem. Body max-width 65-75ch.
- `text-wrap: balance` on all headings; `text-wrap: pretty` on prose paragraphs.

## Motion

Slow, cinematic, momentum-building — not bouncy. `cubic-bezier(0.16, 1, 0.3, 1)` (ease-out-quint) throughout.

- Section entrances: fade + 24px rise, staggered per element type (photos crossfade only — no rise, to avoid a "sliding photo" artifact; text blocks fade+rise; small marks/dividers scale-in).
- No uniform reflex: hero behaves differently from the gallery, which behaves differently from the final CTA.
- Every animation has a `prefers-reduced-motion: reduce` fallback (instant/crossfade, no transform).
- No CSS layout-property animation; transform/opacity/filter only.
- Full-bleed photo sections carry subtle scroll parallax (factor 0.10-0.18, varied per section, translateY on an oversized/cropped image inside an `overflow: hidden` section) — cinematic technique confirmed against three Awwwards luxury real-estate references (Range Developments, Stone Investment, Stewart & Co). Disabled entirely under `prefers-reduced-motion`.

## Layout & components

- Single continuous scroll (per PRODUCT.md principle 1) — no persistent multi-item nav; the only repeating chrome is a quiet floating "Book" affordance that appears after the hero.
- No cards. Sections are full-bleed photo blocks or generous-margin text blocks, never boxed panels.
- Two real CTAs everywhere a CTA appears: **Book on Airbnb** (primary/filled coral) and **Book on Booking.com** (secondary/outlined, terracotta border) — side by side, equal visual weight, no false urgency copy.
- Excluded from the live photo set: the French internal positioning deck (source photo 9) — it's a pitch-deck collage with overlaid strategy text, not guest-facing photography. Kept as background context only.

## Accessibility

WCAG AA minimum (body text targets AAA per the ink/bg pairing above). Scrims/gradients under any text-on-photo. All CTAs are real `<a>` elements to the Airbnb/Booking URLs, keyboard-focusable, visible focus ring in `--primary`.
