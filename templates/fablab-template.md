# FabLab Build Template

Fill out this brief and combine it with [`PROMPT.md`](../PROMPT.md) to generate a custom **FabLab** 3D blowup studio for any build.

## 1. Project Identity
- **Project Name**: `[e.g., MOWER-PLOW, SHOP-PRESS, WORKBENCH-V2]`
- **Build Domain**: `[Electronics | Yard/Industrial | Mechanical | Furniture | Robotics | Other]`
- **Short Summary**: `[1-2 sentences describing what is being built or mounted]`

## 2. Seeded Builds / Variants
1. **Build A**: `[Name, key subassemblies, motion/articulation needed]`
2. **Build B**: `[Name, key subassemblies, motion/articulation needed]`
3. **Blank Canvas**: Included by default for custom `.stl`, CSV, Markdown, or GitHub repo imports.

## 3. Sources & Grounding
- **Manuals / PDFs / Repos**: `[Links or filenames]`
- **Fastener / BOM List**: `[Paste CSV or write "Mark USER-VERIFY"]`
- **Critical Measurements / Clearances**: `[e.g., frame rail width, mounting hole spacing, hose clearance]`

## 4. Domain Safety Gates (L3 Linter)
- `[Gate 1: e.g., Lockout / wheel chocks / jack stands / engine-off before frame work]`
- `[Gate 2: e.g., Relieve hydraulic pressure before disconnecting quick-couplers]`
- `[Gate 3: e.g., Match bolt grade (Grade 5/8 or Metric 8.8/10.9) and torque spec]`
- `[Gate 4: e.g., Counterweight / ballast check to prevent tipping]`
- `[Gate 5: e.g., Assembly ordering gate ensuring base mounts precede heavy loads]`

## 5. UX Requirements
- Include an explicit **Pause Spin / Rotate** button on every auto-orbiting 3D viewport.
- Zero `alert()`/`confirm()`/`prompt()`, `localStorage` wrapped in `try/catch`, zero console errors.
