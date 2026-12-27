# Vesper Agentic Canvas — 3D Spatial Memory Vortex Prompt

Build a full-bleed interactive 3D spatial AI visualization hero called **VESPER // SPATIAL AI**, projecting 144 luminous vector memory shards in real-time 3D perspective on an HTML5 canvas.

## Visual Direction
- **Canvas:** Deep midnight `#05050a` void illuminated by a central cyan-violet plasma core and 144 depth-sorted 3D memory cards rendered with true perspective foreshortening (`fov = 520`), jewel-toned gradients, and crisp specular borders.
- **Minimal Floating HUD:** Translucent glass pills and a single floating cluster probe card keep 90% of the viewport dedicated to the 3D spatial scene.

## Layout & Interactions
1. **3D Formation Switcher:** Top-center segmented pill switching seamlessly between `Memory Well` (cylindrical 3D vortex tunnel), `Neural Helix` (dual-strand rotating helix), and `Vector Sphere` (Fibonacci 3D sphere).
2. **Pointer Depth Steering:** Moving the cursor smoothly interpolates camera parallax (`mx`, `my`) across the 3D perspective field.
3. **Query Burst Trigger:** `Inject Query ↗` expands the 3D radius with a spring shockwave and cycles the live vector cluster readout in the bottom-right probe card.

## Technical Constraints
- Self-contained standalone HTML with inline CSS, HTML5 2D `<canvas>` 3D projection, and vanilla JS (zero WebGL libraries or external assets).
- Responsive layout with `prefers-reduced-motion` support.
