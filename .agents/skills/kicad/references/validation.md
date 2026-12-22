# KiCad validation and output workflow

Use this reference when checking changed designs or preparing review or
manufacturing outputs. Check installed `--help` before running commands,
because options change between KiCad versions.

## Contents

- [Prerequisites](#prerequisites)
- [Baseline and fresh checks](#baseline-and-fresh-checks)
- [Connectivity and visual review](#connectivity-and-visual-review)
- [Manufacturing handoff when requested](#manufacturing-handoff-when-requested)

## Prerequisites

Run from the repository root on the host with the matching KiCad application,
symbol and footprint libraries, and the saved project available.

```bash
kicad-cli version
kicad-cli sch erc --help
kicad-cli pcb drc --help
kicad-cli sch export svg --help
kicad-cli pcb export svg --help
```

If tools or libraries are missing, do the inspection possible from source and
state which native checks remain unavailable. Never present old checked-in
reports as checks of the current edit.

## Baseline and fresh checks

Before editing, save reports and previews under `hardware/build/before/`.
After editing, use `hardware/build/after/`. Run each command separately and
record its exit status, so an ERC failure doesn't stop DRC from running.
`<project>` is the project's base name:

```bash
mkdir -p hardware/build/after
kicad-cli sch erc --format json --severity-all --exit-code-violations \
  --output hardware/build/after/erc.json hardware/<project>.kicad_sch
kicad-cli pcb drc --format json --severity-all --schematic-parity \
  --refill-zones --exit-code-violations \
  --output hardware/build/after/drc.json hardware/<project>.kicad_pcb
```

With `--exit-code-violations`, a non-zero exit can mean reported violations
rather than a tool failure. Check the installed help for the exact codes.
`--severity-all` includes exclusions, so inspect ignored-check settings too.
Separate inherited exclusions from new ones, and explain any intentional rule
change. Don't relax severities or clear exclusions to change the count.

`--refill-zones` checks refilled copper, but without a save option it doesn't
persist the refill. Save final fills deliberately, inspect the diff, and
validate that saved state before fabrication exports.

Compare findings by rule, affected reference or net, and location, not by count
or report timestamp. Confirm that the expected components and nets exist. An
empty schematic passes ERC, and an unrouted board isn't finished.

For a panel project, run DRC on it as well. It has no schematic, so omit
`--schematic-parity`.

## Connectivity and visual review

For electrical changes, export a netlist (`kicad-cli sch export netlist`) and
compare the intended pin-to-net membership before and after. Verify changed
connectors, the power header and supply domains against the config headers and
the exact datasheets.

Generate review images:

```bash
kicad-cli sch export svg --output hardware/build/after/schematic/ \
  hardware/<project>.kicad_sch
kicad-cli pcb export svg --layers F.Cu,B.Cu,F.SilkS,B.SilkS,Edge.Cuts \
  --output hardware/build/after/pcb/ hardware/<project>.kicad_pcb
```

Adjust the layer list to the real board. Inspect every affected sheet and layer
with an available renderer. If none is available, say so. Check label
readability, junctions, connector orientation, polarity, the power-header pin 1
marking, silkscreen, outline closure, rail-zone keep-outs and the panel overlay
(see [eurorack-mechanical.md](eurorack-mechanical.md)).

## Manufacturing handoff when requested

Use the installed `pcb export` help for Gerbers, drill and placement files, and
`sch export` help for the BOM. Establish layers, units, origin, bottom-side
conventions and assembly variants from the chosen fab's requirements. Don't
invent a fab profile.

Export everything from the same saved, checked revision. Inspect Gerber and
drill alignment, the outline and cutouts in a viewer. Reconcile BOM and
placement references, DNP parts, quantities, exact ordering codes, packages,
sides and rotations. Keep outputs together under a dedicated `hardware/build/`
directory, labeled with the source revision (commit hash, plus "dirty" if
uncommitted) and KiCad version.

Generating an output package doesn't establish fabrication readiness. List
unresolved violations and unverified electrical or mechanical assumptions with
the handoff. Ordering boards is a separate action from generating files, and
it always needs the user's explicit go-ahead.
