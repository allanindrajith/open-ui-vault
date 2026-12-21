# Signal Bento Cockpit — Liquid Glass AI Telemetry Dashboard Prompt

Build a single-screen, cinema-dark AI agent observability cockpit called **Helios // OS** using an asymmetric 12-column Bento grid and Liquid Glass 2.0 surfaces.

## Visual Direction
- **Canvas:** Deep obsidian `#07090e` layered with a radially masked `28px` dot-matrix grid and pointer-reactive cyan (`#38bdf8`), indigo (`#818cf8`), and mint (`#34d399`) ambient atmospheric lighting (`--px`, `--py`).
- **Liquid Glass Surfaces:** Translucent `22px`-radius bento cards with `backdrop-filter: blur(20px)`, crisp `1px` specular top-edge inner highlights, and per-card pointer sheen (`--lx`, `--ly`).
- **Typography & Numerics:** Crisp system sans-serif with `tabular-nums` alignment across all live KPI readouts, latency pills, and trace IDs.

## Layout & Interactions
1. **Command Topbar:** Brand mark, live `EU-WEST-2 · 99.98% SLA` status pill with pulsing mint indicator, 3-mode segmented switcher (`Throughput`, `Latency`, `Token Burn`), and a `Simulate Burst ↗` trigger button.
2. **Hero Chart Bento (7 cols, 2 rows):** Live SVG bezier area curve with glowing endpoint dot that smoothly morphs paths, KPI readouts, and compute allocation percentages when switching telemetry modes.
3. **KPI Stack & Allocation (5 cols):** Paired micro-stats (`P99 Edge Latency`, `Active Agent Workers`) above an adaptive multi-segment compute allocation bar (`Planner`, `Retriever`, `Verifier`).
4. **Execution Span Graph & Live Trace Stream (6 cols each):** Clickable 4-stage pipeline (`Ingest`, `Vector RAG`, `Tool Call`, `Synthesize`) that updates span inspection details, paired with a live trace feed updated by the burst simulator.

## Technical Constraints
- Self-contained standalone HTML with inline CSS, inline SVGs, and vanilla JS.
- Responsive down to mobile (`<= 960px` single-column stack, `<= 600px` 2x2 pipeline grid) with `prefers-reduced-motion` support.
