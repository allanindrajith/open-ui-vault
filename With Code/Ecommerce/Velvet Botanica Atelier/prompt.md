# Velvet Botanica Atelier — Luxury Editorial Ecommerce Hero Prompt

Build a rich, full-bleed color-drenched luxury fragrance storefront hero called **Velvet Botanica**, featuring a floating fluted glass flacon SVG centerpiece and interactive scent-atmosphere switcher.

## Visual Direction
- **Canvas:** Deep crimson-rose gradient (`#5a1226` → `#9b2242` → `#d94e6a`) that smoothly morphs to forest sage (`Smoked Cedar`) or spiced terracotta (`Saffron Ember`) when switching editions.
- **Typography:** Oversized italic editorial serif (`Made to be kept.`) paired with warm gold micro-kickers and crisp uppercase navigation.

## Layout & Interactions
1. **3-Column Editorial Stage:** Left fragrance story + price + `Add to Bag` button, center floating fluted glass SVG perfume bottle whose engraved label updates live, and right glassmorphic edition selector stack.
2. **Live Bag Counter:** Clicking `Add to Bag` increments the header bag counter with tactile confirmation state.

## Technical Constraints
- Self-contained standalone HTML with inline CSS, custom SVG flacon artwork, and vanilla JS.
- Responsive single-column stack on viewports `<= 900px` with `prefers-reduced-motion` support.
