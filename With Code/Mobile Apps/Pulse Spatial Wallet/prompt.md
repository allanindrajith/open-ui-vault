# Pulse Spatial Wallet — 3D Mobile App Showcase Prompt

Build a responsive split-screen mobile app showcase called **Pulse Spatial Wallet**, featuring a 3D pointer-tilting smartphone mockup and an interactive Z-depth virtual card stack.

## Visual Direction
- **Canvas:** Deep slate `#0b0e18` illuminated by soft warm coral (`#fb923c`), electric indigo (`#818cf8`), and mint (`#34d399`) radial studio halos.
- **Typography:** High-contrast bold hero headline (`MONEY THAT MOVES WITH MOMENTUM`) with an inline coral gradient accent, paired with clean `tabular-nums` financial readouts.
- **3D Spatial Device Frame:** Floating rounded-bezel smartphone frame (`perspective(1200px)`) that subtly rotates along `rotateX` / `rotateY` based on pointer coordinates (`--rx`, `--ry`).

## Layout & Interactions
1. **Left Editorial Column:** Spatial OS eyebrow badge, headline, concise lead copy, 3-pill vault selector (`Solar Metal`, `Obsidian Pro`, `Aurora Yield`), and dual spec cards (`0.4s FX`, `4.85% APY`).
2. **Dynamic Island Telemetry:** Live pill inside the device top notch displaying real-time FX rate / APY status with animated 3-bar equalizer pulse.
3. **Interactive 3-Card Spatial Stack:** Three layered virtual debit/vault cards positioned with stepped `translate3d` Z-depth and scale. Clicking the stack or `Cycle` smoothly cycles cards forward with spring easing while updating the balance, SVG spending ring, and Dynamic Island label.
4. **Quick Action Dock & Feed:** Interactive `Send`, `Cycle`, `Split`, and `Freeze` buttons that trigger live UI states (prepending transactions or applying a frozen desaturation state to the active card).

## Technical Constraints
- Single standalone HTML file with inline CSS, inline SVG spending ring, and vanilla JS.
- Stacks vertically on viewports `<= 880px` with full `prefers-reduced-motion` support.
