---
name: kicad
description: Design, edit, automate, or review this Eurorack module's KiCad schematics, PCB layouts, front-panel PCBs, symbols, footprints and fabrication outputs. Use for any hardware CAD work, electrical design or review, and KiCad CLI or Python IPC workflows.
---

# KiCad development for Eurorack modules

Use this skill with [hardware/AGENTS.md](../../../hardware/AGENTS.md). Keep
electrical intent, native design files and validation evidence consistent.
Read the reference that matches the task:

| Task | Reference |
|---|---|
| Circuit design, part selection, electrical review | [references/electrical-review.md](references/electrical-review.md) |
| Board outline, panel, HP, mounting, power header, component heights | [references/eurorack-mechanical.md](references/eurorack-mechanical.md) |
| ERC/DRC, visual review, fabrication outputs | [references/validation.md](references/validation.md) |

For panel layout and legend decisions, also load the
[ui-ux skill](../ui-ux/SKILL.md).

## Prerequisites and tool choice

Run hardware CAD work on the host with KiCad installed. Inspect the installed
KiCad version, the project file headers, the available libraries and the help
for the specific command. A missing tool is a validation limitation, not
permission to fabricate a result or change the file-format version.

Keep repeatable automation in `hardware/tools/` and its Python dependencies in
an ignored `hardware/.venv/`, installed from `hardware/requirements.txt` (added
when automation needs it). Call the local interpreter explicitly, for example
`hardware/.venv/bin/python hardware/tools/<script>.py`.

Use Ref for current KiCad documentation when available, otherwise Exa to find
official docs. Check the installed version's help and source for signatures,
and don't copy development-branch examples into a released-version workflow.

| Operation | Preferred route |
|---|---|
| ERC, DRC, netlist and visual exports | Installed `kicad-cli`; check subcommand help |
| Live PCB inspection or edits supported by IPC | `kicad-python` (`kipy`) client and a compatible running editor |
| Interactive work unsupported by available APIs | KiCad editor, then verify the saved files |
| Small native-file edits without editor access | Structure-aware edits, then native KiCad validation |

The IPC client needs a running KiCad with its API enabled. Confirm the connected
document's full path before mutating it, and check capabilities for the
installed version: PCB support doesn't imply schematic support. Don't introduce
legacy `pcbnew` SWIG scripts as if they were the IPC client. Keep one writer per
document, so GUI state and disk edits can't overwrite each other. After an IPC
timeout, check whether the change landed before retrying.

## Model the design before editing

State the relevant component instances (reference, value, exact package,
symbol and footprint), nets (endpoints and voltage domain: ±12 V, +5 V, 3V3,
analog reference, signal), sheets and connectors, power sources and loads, and
mechanical constraints. Separate confirmed values from assumptions. Use the
manufacturer's datasheet for the exact part and module revision, and never
infer module header numbering from the MCU package pinout.

Keep these relationships explicit:

- Each component instance has a unique reference and stable identity.
  Multi-unit symbols (dual/quad op-amps) represent the same physical part, and
  every unit, including unused ones, is accounted for.
- Schematic pins map to real footprint pads, including exposed pads, hidden
  power pins, jack switch lugs and connector orientation.
- Net labels, sheet pins and junctions create the connection. Visual overlap
  doesn't.
- PCB footprints stay associated with schematic instances. After electrical
  changes, update the PCB from the schematic and review additions and removals.
- Panel-mounted parts (jacks, pots, switches, LEDs) share one coordinate truth
  between the circuit PCB and the panel. See the mechanical reference.

## Edit the smallest coherent part

Preserve UUIDs, reference designators, hierarchy paths, and unaffected placement
and routing. Allocate new identities only for new objects. Avoid global
reannotation, library refreshes, format upgrades, or serializers that rewrite
the whole project during an unrelated edit.

For direct file edits, use a parser that preserves unknown fields, or make a
narrowly bounded change to a known object. Don't regex-rewrite nested
S-expressions or invent grammar. Balanced parentheses are not validation:
native parsing and export, plus connectivity and visual checks, are.

Keep custom symbols, footprints and library tables project-local, using
`${KIPRJMOD}`-relative paths. Record the source and revision for imported parts
and preserve their licenses. Don't depend on personal global library tables or
absolute workstation paths.

Set pin electrical types and no-connect markers to match the circuit. A
`PWR_FLAG` must represent a real power source. For custom footprints, verify pad
numbering and pin 1 against the manufacturer's drawing, then check courtyard,
fab outline, mask/paste openings and exposed pads. Common Eurorack parts
(3.5 mm jacks, 9 mm pots, shrouded power headers) vary by vendor, so match the
exact part number.

For layout, fix the mechanical constraints and panel-component placement before
routing. Keep decouplers at supply pins and return paths continuous. Keep
digital clocks, switching regulators and LED PWM away from audio and CV nodes.
Use the chosen fab's stackup and rules instead of guessed universal widths.
Refill zones after relevant changes before final checks.

## Completion and review

Use the validation reference for baseline comparison, fresh reports and visual
review. A clean ERC/DRC result doesn't prove audio quality, CV accuracy, power
integrity, thermal margin or panel fit.

Report findings with specific references, nets and regions. Distinguish missing
tooling, design violations and bench work that is still needed. Apply the
principle-based review filter to significant changes, and add a changelog
entry for visible changes. Bump the board revision in the title block for a
fabricated change. Don't bump the firmware `VERSION` for CAD work.

## Related

- [KiCad CLI manual](https://docs.kicad.org/master/en/cli/cli.html) (select the installed version)
- [KiCad IPC API](https://dev-docs.kicad.org/en/apis-and-binding/ipc-api/)
- [kicad-python documentation](https://docs.kicad.org/kicad-python-main/)
- [Native file formats](https://dev-docs.kicad.org/en/file-formats/)
