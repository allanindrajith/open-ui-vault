# Kuro Film Lab — Analog Darkroom Agency Hero Prompt

Build a raw Swiss-editorial analog film lab agency hero called **Kuro Film Lab**, centered around a tilted 35mm contact-sheet film strip with live film-stock color emulation.

## Visual Direction
- **Canvas:** Matte darkroom charcoal `#0f0f11` paired with warm Kodak-amber `#f5b841` sprocket-border accents and crisp off-white grotesque typography.
- **35mm Contact Sheet:** Angled 5-frame negative strip with amber frame codes (`01A`–`05A`), custom SVG color-study artwork, and spring lift on selection.

## Layout & Interactions
1. **Film Stock Switcher:** Top-right pills (`Portra 400`, `HP5 B&W`, `800T Night`) apply live CSS darkroom color grading filters across the entire contact sheet.
2. **Interactive Frame Inspector:** Clicking any frame lifts it level and updates the active exposure readout (`ACTIVE FRAME`) in the editorial footer.

## Technical Constraints
- Self-contained standalone HTML with inline CSS, inline SVG frame studies, and vanilla JS.
- Responsive wrap on viewports `<= 820px`.
