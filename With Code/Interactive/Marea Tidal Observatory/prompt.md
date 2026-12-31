# Marea Tidal Observatory — Interactive Bathymetric Ocean Canvas Prompt

Build a full-bleed marine telemetry and bathymetric wave observatory called **MAREA // OCEAN OBSERVATORY**.

## Visual Direction
- **Canvas:** Deep pelagic gradient (`#061217` → `#0b242c`) across `100vw × 100vh` rendering 26 live bathymetric contour isolines in bioluminescent teal (`#4fd1c5`) and brass index intervals (`#e8c987`).
- **HUD Overlay:** Minimalist Swiss maritime coordinates, sea-state selector pills, floating serif-accented display typography, and a frosted telemetry placard with animated SVG wind/swell compass.

## Layout & Interactions
1. **Pointer Acoustic Ripple:** Moving the cursor across the ocean chart bends nearby depth contours with live radial sonar waves.
2. **Buoy Station Selector:** Four North Atlantic buoy stations (`01 BISCAY`, `02 AZORES`, `03 FAROE`, `04 DOGGER`) glide the sonar reticle ring and update depth, swell height, period, and lunar tide data.
3. **Sea State & Gain Scrubber:** Switching between `Slack Tide`, `Spring Swell`, and `Abyssal Storm` plus adjusting `SWELL GAIN` dynamically changes wave amplitude, speed, and color temperature.

## Technical Constraints
- Self-contained standalone HTML with inline CSS, inline SVG compass, HTML5 `<canvas>`, and vanilla JS (zero external CDNs).
- Responsive layout with `prefers-reduced-motion` support.
