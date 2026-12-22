# Hardware agent instructions

These instructions apply to `hardware/` and supplement the root
[AGENTS.md](../AGENTS.md). Before designing, editing, generating or reviewing
KiCad files, read the project [KiCad skill](../.agents/skills/kicad/SKILL.md).
Read its references as the task requires:

- [electrical-review.md](../.agents/skills/kicad/references/electrical-review.md)
  for circuit design, component selection or electrical review.
- [eurorack-mechanical.md](../.agents/skills/kicad/references/eurorack-mechanical.md)
  for panel size, board outline, mounting, power header or component height.
- [validation.md](../.agents/skills/kicad/references/validation.md) for
  checks, exports or a manufacturing handoff.

For panel layout, legends and control choice, also load the
[ui-ux skill](../.agents/skills/ui-ux/SKILL.md).

## Sources of truth

- Read [project principles](../docs/project-principles.md),
  [roadmap](../docs/roadmap.md) and [architecture](../docs/architecture.md)
  before making electrical design decisions. An explicit hardware request can
  authorize design work, but it does not close a phase gate.
- MCU pin assignments and feature flags belong in
  `firmware/shared/config/pin_config.h` and `hardware_config.h`. Reconcile
  schematic connectivity against them, and don't create prose pin tables. Flag
  conflicts before changing either side to fit an assumption.
- The schematic owns electrical connectivity and component identity. The PCB
  owns physical placement, routing and stackup. The front-panel design owns
  jack, control and LED positions, and the circuit PCB must match it.
  Reports and manufacturing files are derived artifacts.

## Expected layout

```
hardware/
  AGENTS.md
  Makefile                   # host-only KiCad checks and exports
  <project>.kicad_pro/.kicad_sch/.kicad_pcb   # main circuit board(s)
  panel/<project>-panel.kicad_pro/.kicad_pcb  # front panel as a PCB, if used
  symbols/  footprints/  3dmodels/            # project-local libraries
  docs/datasheets/                            # reference PDFs (not decisions)
  tools/                                      # repeatable automation scripts
  build/                                      # ignored: reports, previews, fab outputs
```

No KiCad project exists yet. Creating it is a roadmap Phase 0 task. Reinspect
the tree on every task instead of trusting this description.

## Prerequisites

Run CAD commands, checks, exports and any Python IPC automation on the **host**
with KiCad installed. This is an explicit exception to the root devcontainer
workflow. Check `kicad-cli version` and the file headers before choosing tools,
and preserve the file-format version unless a migration is requested. If host
tools are missing, report the unavailable checks. Don't downgrade the design.

## Check and export commands

From the repository root:

```bash
make -C hardware help
make -C hardware check      # ERC + DRC, fails if either fails
make -C hardware gerbers    # opt-in fabrication export
make -C hardware docs       # schematic PDF
```

`PROJECT` defaults to the first `*.kicad_pro` in `hardware/`. Override
`KICAD_CLI`, `PROJECT`, `BUILD_DIR` or `GERBER_LAYERS` as needed. Outputs go
under `hardware/build/`. Exports don't certify a design for fabrication.

## Working rules

- Establish the requested circuit, electrical constraints, package choices and
  mechanical constraints (HP width, depth, panel positions) before creating
  geometry.
- Preserve reference designators, UUIDs, sheet paths, library identifiers and
  schematic-to-PCB associations. Avoid whole-file regeneration for local edits.
- Verify symbol pin numbers against footprint pads and the exact part's
  datasheet. A plausible rendering is not evidence of correct connectivity.
- Validate coherent schematic/PCB changes with KiCad, inspect visual exports,
  and report new versus pre-existing ERC/DRC findings. Don't silence checks or
  add `PWR_FLAG`s just to get a clean report.
- Keep reports, previews and fabrication outputs in ignored `hardware/build/`
  unless a reviewed artifact is requested.
- Report what changed, which checks actually ran, unresolved findings, and the
  remaining electrical, mechanical and bench verification.
