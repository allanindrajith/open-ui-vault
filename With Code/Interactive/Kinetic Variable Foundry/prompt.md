# Kinetic Variable Foundry — Interactive Type Specimen Prompt

Build an interactive Swiss-editorial kinetic typography playground called **Kinetix Type Lab** on a warm alabaster drafting canvas.

## Visual Direction
- **Canvas:** Warm paper `#f3f0e8` with a crisp `56px` architectural drafting grid, corner `+` registration marks, and deep carbon `#111216` ink contrasted by cobalt `#2563eb`, vermilion `#ff4d2e`, and acid-lime `#a3e635` accents.
- **Typography:** Oversized uppercase sans display rows (`MOTION` / `MEANING`) paired with a contrasting cobalt italic serif connector (`shapes`), split into individual interactive glyph spans.

## Layout & Interactions
1. **Top Studio Bar:** Specimen badge (`KINETIX TYPE LAB` + `SPECIMEN 026`), live monospace pointer coordinate readout (`X / Y`), and `Reset Physics` button.
2. **Kinetic Proximity Engine:** A `requestAnimationFrame` spring-interpolation loop computes cursor distance to each glyph and smoothly drives `translate3d`, `scale`, `skewX`, and vermilion proximity highlights at 60 FPS.
3. **Kinetic Axis Controls Dock:** Mode switcher (`Magnetic Wave`, `Italic Shear`, `Auto Breathe`) plus real-time `Amplitude` (`4–38px`) and `Shear` (`0–24°`) range sliders.
4. **3-Card Specimen Row:** Architectural feature cards (`Elastic Proximity`, `Swiss Alabaster`, `Zero-Bloat Engine`) with live mini-visualizations.

## Technical Constraints
- Self-contained standalone HTML with inline CSS and vanilla JS.
- Responsive down to mobile (`<= 920px` and `<= 620px`) with native `prefers-reduced-motion` guard.
