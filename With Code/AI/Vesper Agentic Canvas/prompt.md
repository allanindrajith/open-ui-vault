# Vesper Agentic Canvas — Multi-Agent Spatial DAG Orchestrator Prompt

Build a spatial AI agent workflow studio called **VESPER // FLOW**, pairing a draggable bezier node graph canvas with a live execution inspector.

## Visual Direction
- **Canvas:** Deep carbon `#08090f` layered with a crisp `24px` architectural dot grid and soft violet (`#a78bfa`) and sky cyan (`#38bdf8`) atmospheric halos.
- **Node Cards:** Dark glassmorphic cards (`rgba(19, 22, 36, 0.92)`) with input/output ports, latency badges, active lime (`#a3e635`) execution glow, and smooth cubic-bezier connecting edges with animated dash-offset data streams.

## Layout & Interactions
1. **Top Studio Bar:** Brand badge (`VESPER // FLOW`), 3 topology preset switches (`Parallel Fan-Out`, `Linear Pipeline`, `Critic Loop`) that smoothly reposition the DAG and rewire edges, plus a `Run Trace ▶` execution trigger.
2. **Draggable Spatial Canvas:** Four interactive agent nodes (`01 Intent Classifier`, `02A Hybrid Vector RAG`, `02B Code Interpreter`, `03 Guardrail Critic`) that can be dragged anywhere inside the stage while dynamically recalculating connected SVG cubic-bezier paths at 60 FPS.
3. **Node Inspector & JSON Contract:** Selecting any node—or running a trace replay—updates the right-hand inspector with model badge, latency, token budget, confidence score, and structured JSON output preview.

## Technical Constraints
- Self-contained standalone HTML with inline CSS, inline SVG graph edges, and vanilla JS.
- Responsive stack on viewports `<= 960px` and `<= 600px` with native `prefers-reduced-motion` support.
