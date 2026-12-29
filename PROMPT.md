# FabLab Studio: Domain-Agnostic Prompt

Copy the block below into a new session and replace the bracketed fields under **Your Build Brief**. Works for electronics, home-use industrial/yard equipment, tractors/plows, six-wheeler loaders, robotics, furniture, shop jigs, automotive mods, or any multi-part assembly.

```text
Build "FabLab": a single self-contained HTML web app (previewable in Canvas or any modern browser) that creates an interactive 3D blowup studio, guided assembly walkthrough, provenance graph, and domain-tailored safety linter for the specific project described below.

### Your Build Brief
- **Domain / Category**: [e.g., home-use industrial equipment / electronics / furniture / robotics / custom fabrication]
- **Primary Build(s) to Seed**: [List 1-3 concrete builds, e.g., front-mount lawn mower snow plow + rear-mounted six-wheeler loader, OR bookshelf + workbench]
- **Known Source Manuals, Repos, or Files**: [Paste URLs, repo links, PDFs, cut-lists, or write "None yet - mark unverified values USER-VERIFY"]
- **Domain-Specific Motion / Articulation (optional)**: [e.g., plow lift & blade angle; loader boom raise & bucket curl; hinge swing; drawer slide]
- **Safety Checks That Matter Most**: [e.g., lockout/jack stands & hydraulic pressure relief; OR power/polarity & ESD; OR load rating & wall-anchor tipping risk]

### Visual & Architecture Standard (Non-Negotiable)
- Deliver one self-contained HTML file with inline CSS/JS, responsive at mobile, tablet, and desktop widths.
- Use Tailwind CSS (`https://cdn.tailwindcss.com/3.4.17`) and Three.js (`https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js`) with a graceful SVG fallback if WebGL is unavailable.
- No `alert()`, `confirm()`, or `prompt()`; wrap `localStorage` in `try/catch`; zero console errors (never put `height="auto"` on `<svg>`).
- Keep the obsidian studio aesthetic (`#0A0C10` canvas, subtle blueprint grid, `#FFDA1A` accent, Space Grotesk + Inter + JetBrains Mono), glassmorphic single-line pill navigation, `Cmd+K`/`Ctrl+K` command palette, cursor-tracking spotlight cards, muted-by-default Web Audio cues, and slide-over Ingest & Edit drawers.
- Include a visible, accessible **Pause Spin / Rotate** toggle button directly on every auto-orbiting 3D viewport (both Studio Hero and L2 CAD 3D) so users can freeze rotation at any time to inspect details.

### Core App Architecture (L1 through L6)
1. **Studio Overview (Landing View)**: Hero banner with domain-relevant metrics, interactive Three.js 3D blowup viewport (with **Pause Spin / Rotate** toggle, style switcher, and Blowup scrubber), animated Evidence Score ring, 6 clickable L1-L6 layer tiles, and a visual Project Shelf to switch builds in one click.
2. **Guided Walkthrough & Printable A4 Sheet (`Assembly`)**: Split-stage cardstock walkthrough card with isolated step 3D view, oversized step numerals, part/fastener chips, clickable SHA-256 provenance badges, keyboard stepping (`←`/`→`), segmented progress rail, completion celebration, and a toggle to a clean printable A4 booklet.
3. **3D Blowup Studio (`CAD 3D`, L2)**:
   - Procedural multi-part Three.js models with `EdgesGeometry` crease outlines, spring-damped `Axial` / `Radial` / `Layered` explode modes, dynamic dashed insertion lines, and collision-avoided screen-space callout pins with thin leader lines.
   - Four instant render modes: `Blueprint`, `Studio PBR`, `Paper` (black-on-white technical linework), and `X-Ray` (translucent shells showing internal parts).
   - Explicit **Pause Spin / Rotate** toggle, WebGL **Section Cutaway** plane slider, **Camera Presets** (`Iso`, `Top`, `Front`, `Side`), **Raycast click-to-focus** with occlusion dimming, PNG/SVG export, and drag-and-drop binary/ASCII `.stl` mesh support.
   - Add domain-appropriate **articulation / motion sliders** (e.g., lift/angle, boom/curl, lid/hinge) and a toggleable **Center-of-Gravity / Balance** vector overlay when physical stability matters.
4. **Provenance Graph (`Graph`, L1)**: Dark-blueprint animated node graph mapping source files, excerpts, dimensions, parts, and steps to SHA-256 anchors with click-to-inspect source modals. Support file drop (`.md`, `.csv`, `.stl`, `.json`), public GitHub repo fetching (commit SHA pinned), paste drawer, and JSON/SHA bundle export/import.
5. **Domain-Tailored Safety & Sequence Linter (`Linter`, L3)**: Enforce safety and ordering rules fitted to the build domain (e.g., lockout/chocks/jack stands, pressure relief, bolt grades & torques, tipping/ballast for mechanical gear; polarity, fusing, ESD, and default-password lockdown for electronics; load ratings and anti-tip anchors for furniture).
6. **Verification & Checkoff (`Verify`, L4)**: Pre-operation checklist and inspection log (torque-stripe, clearance, leak sweep, WebSerial HIL, or fit test) plus optional WebRTC camera alignment crosshair overlay.
7. **Supply & Cut-List Solver (`Supply`, L5)**: Grouped shopping/cut-list solver separating stock/structure, fasteners/hardware, consumables/finish, and optional add-ons, with live totals and explicit checkout verification badges.
8. **Spec & Forkable CI (`Spec`, L6)**: Exportable `fablab.yaml` manifest capturing dimensions, part specs, safety gates, and revision diffs so builders can fork the build for other models or variations.

### Grounding & Quality Rules
- Never invent real-world OEM prices, torque values, load ratings, or part numbers as verified facts; mark generic engineering examples clearly as `USER-VERIFY FOR YOUR MODEL` until anchored to a user-provided manual or spec sheet.
- Build and validate incrementally, checking for zero runtime/JS errors and clean responsive rendering across narrow and wide viewports before presenting the final Canvas app.
```
