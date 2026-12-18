# Kinetic Aura — Cinema-Dark Motion Hero Recreation Prompt

Build a single-screen, cinema-dark hero landing section called **Aura Studio** designed for a motion-first product studio.

## Visual Direction
- **Canvas:** Deep obsidian `#0a0b0d` with a subtle `64px` architectural grid masked radially from the center and three soft ambient radial gradients (`#c4b5fd` lavender, `#fde68a` warm gold, `#fb7185` coral) that track pointer coordinates via CSS custom properties (`--gx`, `--gy`).
- **Typography:** Tight-tracked uppercase heavy sans-serif (`clamp(44px, 7.6vw, 88px)`, weight `900`, tracking `-0.04em`) contrasted with an editorial italic light-weight connector word ("your").
- **Kinetic Glow Headline:** Render the focal phrase (`MOTION VELOCITY`) using `background-clip: text` with a pointer-reactive radial gradient and a blurred `::after` duplicate (`content: attr(data-text)`, `filter: blur(16px)`, `mix-blend-mode: screen`) for a soft neon halo with zero WebGL/canvas overhead.

## Layout & Sections
1. **Top Nav:** Minimal brand mark with glowing dot (`AURA STUDIO`), three muted links, and a frosted pill CTA (`Start a Sprint →`).
2. **Center Hero:** Pulsing eyebrow pill (`Kinetic Interface Architecture`), kinetic glow H1, concise 2-line lead paragraph, and dual pill CTAs (solid high-contrast white primary + translucent glass secondary).
3. **Bottom Telemetry Strip:** 3-column frosted glass metric cards (`60 FPS`, `0 KB WebGL`, `99 / 100`) that stack cleanly to 1 column on mobile (`<= 720px`).

## Technical Constraints
- Single standalone HTML file with inline CSS and minimal vanilla JS (`pointermove` listener updating `--gx` and `--gy`).
- Zero external frameworks or build steps.
