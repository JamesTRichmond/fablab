# FabLab

**Domain-agnostic 3D blowup studio template, prompt, and agent skill.**

FabLab turns *any* multi-part build into an interactive, single-file Three.js WebGL exploded-view studio web app complete with guided assembly steps, SHA-256 provenance anchoring, a domain-tailored safety linter, printable A4 shop sheets, and a `Cmd+K` command palette.

It is intentionally **build-agnostic**: point the prompt at computer hardware, yard/farm implements (like a riding-mower snow plow or six-wheeler rear loader), robotics, furniture, cabinetry, shop jigs, automotive mods, or custom prototypes.

## What's Inside

- [`PROMPT.md`](PROMPT.md) - Copy-paste, domain-agnostic prompt to direct any AI coding session to build *your* specific FabLab app.
- [`templates/fablab-template.md`](templates/fablab-template.md) - Fill-in-the-blank project brief covering both general multi-part builds and optional heavy-mechanical/industrial extensions.
- [`skills/fablab-studio/SKILL.md`](skills/fablab-studio/SKILL.md) - Portable agent skill you can install into your workflow so FabLab triggers automatically on exploded-view studio requests.

## Quick Start

1. Open [`PROMPT.md`](PROMPT.md) and fill in the **Project Brief** (what you are building, target parts/subassemblies, and any source manuals, repos, or STL files).
2. Hand the prompt to your coding agent session.
3. Receive a single, self-contained HTML file with:
   - Auto-orbiting Three.js WebGL 3D blowup viewer with an explicit **Pause Spin / Rotate** toggle.
   - `Axial` / `Radial` / `Layered` spring-damped explode modes, dashed insertion lines, and collision-avoided callout pins.
   - `Blueprint`, `Studio PBR`, `Paper`, and `X-Ray` render modes plus a real WebGL section cutaway plane.
   - L1 Provenance Graph, L3 Domain-Tailored Safety Linter, L4 Verification Checkoff, L5 Supply/Cut-List Solver, and L6 `fablab.yaml` Spec.

## Adding the Reference Build (`flatpack-lab.html`)

This repo was initialized from the FlatPack Lab session. To commit the standalone HTML example directly (249 KB), drop your exported `flatpack-lab.html` into `examples/flatpack-lab.html` or run it locally in any modern browser with zero build step.

## Grounding & Safety Rules

- Generic engineering examples (dimensions, torque values, hydraulic pressures, prices) are always marked `USER-VERIFY FOR YOUR MODEL` until anchored to a real manual or source file.
- No `alert()`, `confirm()`, or `prompt()`; `localStorage` wrapped in `try/catch`; graceful SVG fallback when WebGL is unavailable.
