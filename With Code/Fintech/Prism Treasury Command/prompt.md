# Prism Treasury Command — Institutional Fintech Dashboard Prompt

Build a high-contrast institutional corporate treasury and multi-currency liquidity cockpit called **PRISM // TREASURY** on a deep obsidian-navy canvas.

## Visual Direction
- **Canvas:** Deep graphite `#05080f` layered with a radially masked `48px` architectural grid and pointer-reactive glacier cyan (`#22d3ee`), emerald (`#10b981`), and warm gold (`#f59e0b`) ambient lighting (`--px`, `--py`).
- **Glass Surfaces:** Translucent `20px`-radius institutional cards with `backdrop-filter: blur(20px)`, crisp `1px` specular top-edge highlights, and per-card pointer sheen (`--lx`, `--ly`).
- **Typography & Numerics:** Crisp system sans-serif paired with `tabular-nums` alignment across FX ticker rates, vault balances, runway projections, and ISO 20022 settlement IDs.

## Layout & Interactions
1. **Institutional Command Bar:** Brand mark (`PRISM // TREASURY`), live FX & T-Bill ticker (`EUR/USD`, `GBP/USD`, `T-BILL 4.92%`), 3-currency segmented switcher (`EUR`, `USD`, `GBP`) that converts all balances in real time, and an `Execute Sweep ↗` action trigger.
2. **Liquidity & Runway Forecast (8 cols):** Consolidated net liquidity headline, interactive `Runway` slider (`6M–36M`) that dynamically morphs the SVG bezier forecast curve and endpoint dot, and live net yield projection readout.
3. **Treasury Allocation Stack (4 cols):** Three yield-bearing vault cards (`Overnight US T-Bills`, `Operating Buffer`, `FX Delta Hedge Pool`) paired with an adaptive segmented capital split bar.
4. **Instant Settlement Rails & Live Ledger (6 cols each):** Clickable 4-rail selector (`SEPA Instant`, `FedNow`, `SWIFT gpi`, `USDC Treasury`) updating routing telemetry and finality SLA, paired with a live settlement stream updated on sweep execution.

## Technical Constraints
- Self-contained standalone HTML with inline CSS, inline SVGs, and vanilla JS.
- Responsive down to mobile (`<= 960px` single-column stack, `<= 600px` compact 2x2 rail grid) with `prefers-reduced-motion` support.
