---
name: fablab-studio
description: Build a single-file interactive Three.js 3D blowup studio web app (FabLab) for any multi-part build domain including computer hardware, home-use industrial/yard equipment, tractors/plows, loaders, furniture, or mechanical assemblies. Use whenever the user asks to create an exploded-view 3D build manual, implement mounting guide, interactive assembly studio, or FabLab app.
---
# fablab-studio

Build a single self-contained HTML web app ("FabLab") that provides an interactive Three.js 3D blowup studio, kinematics/explode preview, provenance graph, and domain-tailored safety linter for any multi-part project the user wants to build.

## When to Use

- The user wants a 3D exploded-view manual or interactive studio for hardware, electronics, yard/farm/shop equipment, mechanical implements, furniture, or any custom multi-part assembly.
- The user references FabLab, FlatPack Lab, or wants to turn manuals, cut-lists, BOMs, or STL files into an interactive guided studio.

## Steps

1. **Gather and ground specs.** Extract dimensions, parts, fasteners, tools, tolerances, safety limits, and assembly order from user-provided manuals, repos, or files. Mark any unverified generic example explicitly as `USER-VERIFY FOR YOUR MODEL` instead of inventing OEM prices, torque values, or part numbers.

2. **Build one self-contained HTML shell.** Use Tailwind CSS (`https://cdn.tailwindcss.com/3.4.17`) and Three.js (`https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js`) with a graceful SVG fallback if WebGL is unavailable. Follow an obsidian blueprint aesthetic (`#0A0C10` canvas, `#FFDA1A` accent, Space Grotesk + Inter + JetBrains Mono), glassmorphic single-line pill nav, `Cmd+K`/`Ctrl+K` command palette, spotlight hover cards, muted-by-default Web Audio cues, and slide-over Ingest/Edit drawers.

3. **Implement the 6 studio layers (L1 through L6).**
   - **Studio Overview**: Hero metrics tailored to the domain, auto-orbiting Three.js blowup viewport **with an explicit Pause/Rotate toggle button**, Evidence Score ring, L1-L6 tiles, and visual Project Shelf switcher.
   - **Guided Assembly & Printable A4 Sheet**: Split-stage walkthrough card with isolated step 3D view, oversized step numerals, part/fastener chips, SHA-256 provenance badges, `←`/`→` keyboard stepping, segmented progress rail, completion celebration, and printable A4 booklet view.
   - **L2 CAD 3D Blowup Studio**: Procedural multi-part Three.js models with `EdgesGeometry` crease outlines, spring-damped `Axial` / `Radial` / `Layered` explode modes, dashed insertion lines, collision-avoided callout pins with thin leader lines, four render modes (`Blueprint`, `Studio PBR`, `Paper`, `X-Ray`), **explicit Pause/Rotate camera toggle**, WebGL section cutaway slider, camera presets (`Iso`, `Top`, `Front`, `Side`), raycast click-to-focus with occlusion dimming, PNG/SVG export, binary/ASCII `.stl` drop support, and optional articulation/motion sliders plus CG/balance vector overlays for mechanical builds.
   - **L1 Provenance Graph**: Animated node graph linking source files, specs, parts, and steps to SHA-256 anchors, plus file drop (`.md`, `.csv`, `.stl`, `.json`), public GitHub fetcher, paste drawer, and JSON/SHA bundle export/import.
   - **L3 Domain-Tailored Linter**: Enforce safety and ordering rules matching the build domain (e.g., power/polarity/ESD/default-passwords for electronics; lockout, hydraulic pressure relief, bolt grades/torques, shear pins, and CG/ballast tipping risk for mechanical/industrial gear).
   - **L4 Verification & Checkoff**: Pre-operation checklist and live inspection log (WebSerial HIL or garage/shop torque and clearance checks) plus optional WebRTC camera alignment crosshair overlay.
   - **L5 Supply / Cut-List Solver**: Grouped parts list with live totals and explicit checkout verification badges.
   - **L6 Spec & Forkable CI**: Exportable `fablab.yaml` manifest and revision diff for adapting builds to other models or configurations.

4. **Validate before handing off.** Run the web app checker if available, confirm zero console errors (never put `height="auto"` on `<svg>`), verify responsive layouts, test the Pause/Rotate toggle on both Hero and CAD 3D views, and ensure `alert()`/`confirm()`/`prompt()` are avoided with `localStorage` wrapped in `try/catch`.

## Gotchas

- Always include a visible, accessible Pause/Rotate button anywhere the 3D diagram auto-orbits so users can freeze rotation to inspect details.
- Never put `height="auto"` as an SVG attribute; use CSS or omit the attribute so the browser logs zero SVG errors.
- Never claim unverified online checkout support or invent live merchant pricing.
