# Solstice Alpine Sanctuary — Editorial Travel & Elevation Showcase Prompt

Build a warm daylight editorial travel booking experience called **SOLSTICE // DOLOMITES** pairing typographic storytelling with an interactive layered mountain vista and altitude telemetry card.

## Visual Direction
- **Canvas:** Warm limestone alabaster `#f5f1e8` paired with crisp ivory paper cards (`#fbf9f4`), deep pine-charcoal `#171c19` ink, burnt sienna `#c85a32`, and alpine sage `#3f6156` accents.
- **Typography:** High-contrast editorial serif headline (`Georgia`) with italic sage emphasis paired with geometric sans labels and monospace elevation coordinates (`46.5405° N · 12.1357° E`).

## Layout & Interactions
1. **Editorial Header:** Brand crest, geographic coordinate readout, and a `Summer / Winter` season switcher that shifts the sky gradient, layered SVG ridge palette, and live weather telemetry.
2. **Altitude Sanctuary Selector:** Three clickable elevation cards (`1,420m Larch Valley Chalet`, `2,180m Timber Ridge Pavilion`, `2,840m Glacier Refuge Observatory`) that update nightly rates, live weather metrics, and glide the SVG elevation pin along the ridge silhouette.
3. **Interactive Stay Dock:** Night count stepper (`1–14 nights`) with live total calculation and reservation hold state.
4. **Panoramic Vista Card:** Pointer-reactive 3-layer SVG Dolomite parallax scene with sun orb and translucent glass telemetry bar (`Temperature`, `Snowpack / Trail Surface`, `Ridge Wind`).

## Technical Constraints
- Self-contained standalone HTML with inline CSS, inline SVG mountain silhouettes, and vanilla JS.
- Responsive stack on viewports `<= 900px` and `<= 560px` with `prefers-reduced-motion` support.
