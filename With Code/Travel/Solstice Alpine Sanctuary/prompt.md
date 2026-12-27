# Solstice Alpine Sanctuary — Alpenglow Film-Strip Travel Hero Prompt

Build a full-bleed atmospheric Dolomites hospitality hero called **SOLSTICE // DOLOMITES**, combining an alpenglow mountain horizon with an interactive tilted photographic film-strip selector.

## Visual Direction
- **Canvas:** Full-bleed warm alpenglow sky gradient (`#221218` → `#7d3138` → `#d87b56`) layered behind a 3-plane mountain ridge silhouette, with a one-click `Glacier Dawn` slate-blue lighting mode.
- **Tilted Film-Strip Cards:** Four cream-bordered polaroid/contact-sheet frames (`Larch Valley 1,420m`, `Timber Ridge 2,180m`, `Glacier Cupola 2,840m`, `Starlight Bivouac 3,110m`) arranged at natural staggered angles with custom illustrated SVG alpine vistas.
- **Typography:** Bold grotesque Swiss kicker (`Climb. Rest. Breathe. Repeat.`) paired with a bottom-right editorial serif display line (`Above the cloud line.`).

## Layout & Interactions
1. **Lighting Switcher:** Top-right pill toggles between `Alpenglow Dusk` and `Glacier Dawn` sky palettes.
2. **Interactive Film Reel:** Pointer movement gently glides the film strip horizontally (`--px`); clicking or hovering any tilted frame snaps it upright with spring lift and updates the glass telemetry strip (`Sanctuary`, `Elevation`, `Conditions`, `Nightly`) and CTA label.

## Technical Constraints
- Self-contained standalone HTML with inline CSS, inline SVG mountain illustrations, and vanilla JS.
- Responsive layout with `prefers-reduced-motion` support.
