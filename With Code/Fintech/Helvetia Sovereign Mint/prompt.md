# Helvetia Sovereign Mint — Tactile Swiss Reserve & Spatial Gallery Prompt

Build a tactile editorial broadsheet and spatial bullion gallery called **HELVETIA // ZÜRICH** for sovereign gold, platinum, and bearer treasury reserves.

## Visual Direction
- **Canvas:** Warm archival rag-paper (`#f4efe5`) layered with a live HTML5 `<canvas>` rendering slowly breathing intaglio banknote guilloché lathe rosettes in forest-green (`#102a22`) and burnished brass (`#b68942`).
- **Editorial Broadsheet:** High-contrast serif headline (`Georgia`), 1px engraved masthead rules, crimson assay seal (`#9e2a2b`), and a crisp monospace custody ledger table.

## Layout & Interactions
1. **Spatial Bullion Stack:** Three 3D-layered reserve plates (`Helvetia Cast Gold`, `Sovereign Treasury Note`, `Alpine Platinum Plate`) fan out in Z-depth. Clicking any plate or the top switcher smoothly rotates it to the front focal plane with pointer-tracked perspective tilt.
2. **Dynamic Ledger Sync:** Switching plates updates the serial lot number, purity, alpine vault location, and settlement window in real time.

## Technical Constraints
- Self-contained standalone HTML with inline CSS, inline SVG emblems, HTML5 `<canvas>`, and vanilla JavaScript (zero external CDNs).
- Responsive layout with `prefers-reduced-motion` support.
