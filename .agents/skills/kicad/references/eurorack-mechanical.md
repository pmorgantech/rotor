# Eurorack mechanical reference

Use this reference for board outlines, front panels, mounting, power headers
and component heights. Figures below follow the Doepfer A-100 convention that
most Eurorack cases use. **They are from memory, not a spec read.** Verify them
against the [Doepfer A-100 technical details](https://www.doepfer.de/a100_man/a100t_e.htm)
before the first fabrication order, then record the verified values and the date
in this file. The module's actual HP, depth and panel coordinates live in the
KiCad design, not here.

## Contents

- [Panel](#panel)
- [Circuit board envelope](#circuit-board-envelope)
- [Power header](#power-header)
- [Panel components](#panel-components)
- [Front panel as a PCB](#front-panel-as-a-pcb)
- [Mechanical review checklist](#mechanical-review-checklist)

## Panel

| Property | Typical value |
|---|---|
| Height (3U) | 128.5 mm |
| Width unit | 1 HP = 5.08 mm |
| Panel width | Slightly under N × 5.08 mm so neighbours don't bind (for example 4 HP ≈ 20.0 mm, 8 HP ≈ 40.3 mm, 10 HP ≈ 50.5 mm, 12 HP ≈ 60.6 mm) |
| Thickness | About 2 mm (aluminium or FR4) |
| Mounting holes | About 3.2 mm diameter (or slots), centred 3.0 mm from the top and bottom edges (122.5 mm apart), 7.5 mm from the left edge; wider panels add holes at multiples of HP |

Use slotted mounting holes where possible, because rail threads and neighbour
panels vary between cases.

## Circuit board envelope

- **Height.** The rails intrude roughly 10 mm top and bottom behind the panel.
  Keep PCBs at around 108–110 mm tall, with no components or copper in the
  rail zones on the panel side. Verify against the target case's rails.
- **Width.** Keep the board inside the panel width minus clearance for
  neighbours, including component overhang on both sides.
- **Depth.** Depth behind the panel (including the power connector and ribbon
  bend) is a product decision. State the target in `docs/architecture.md`
  ("skiff-friendly" usually means under about 40 mm). Check the tallest part and
  the connector with ribbon attached.
- **Stacking.** For sandwiched boards (panel-control board plus main board),
  specify board-to-board connector height, standoff length and the resulting
  spacing as one calculation, and check that tall parts on facing sides don't collide.

## Power header

- 2×5 (±12 V only) or 2×8 (adds +5 V, CV and Gate bus lines), 2.54 mm pitch,
  **shrouded and keyed**, so a keyed ribbon can't be inserted reversed.
  Unshrouded headers still need reverse-polarity protection, because users do
  mis-seat cables.
- Doepfer pinout: pins 1–2 are −12 V (marked by the ribbon's red stripe), 3–8
  GND, 9–10 +12 V. On 16-pin: 11–12 +5 V, 13–14 CV, 15–16 Gate. Only connect
  bus CV/Gate deliberately, because they are shared across the whole bus.
- Print "−12V" or a stripe marker next to pin 1 on the silkscreen, visible
  after assembly.
- Place the header so the ribbon doesn't foul the rails or neighbouring
  modules, and so it is reachable with the module half out of the case.

## Panel components

- Jacks (3.5 mm Thonkiconn-style), 9 mm vertical pots, slide pots, toggle
  switches, tactile buttons with caps, and LEDs (with light pipes or bezels if
  used) each have a specific panel hole diameter and a specific height from the
  PCB. Take both from the exact part's drawing, not from a similar part.
- One coordinate truth: panel hole positions must equal the footprint
  positions on the control PCB, measured from the same origin. Derive one from
  the other with a script or by exporting footprint positions. Don't hand-copy
  coordinates.
- Pot shafts, jack bushings and switch bodies set the panel-to-PCB spacing.
  All panel parts on one board must agree on it. Mixed heights need spacers or a
  different part.
- Leave finger room and plug room: see the ui-ux skill's
  [front-panel reference](../../ui-ux/references/front-panel.md) for spacing
  guidance.

## Front panel as a PCB

A panel made as an FR4 PCB is common and fab-friendly:

- Make it a separate KiCad project under `hardware/panel/`, with its own
  `Edge.Cuts` outline, NPTH holes for controls and mounting, and legends on
  silkscreen or exposed copper (ENIG gives a gold finish).
- Keep copper away from hole edges and mounting slots unless it is
  intentionally bonded to ground. A grounded panel can help shielding, but then
  make the ground bond a deliberate connection.
- Use a 2 mm (or specified) board thickness. The default 1.6 mm may be
  too flexible for wide panels.
- Export a panel-and-PCB overlay (SVG of `Edge.Cuts` plus hole layers from both
  projects) for visual alignment review.

## Mechanical review checklist

- Panel width, height and mounting holes match the verified spec above.
- Every panel hole aligns with its footprint (overlay export, not an eyeball
  check).
- No components or copper sit in the rail zones, and the board depth is under
  target including the ribbon.
- Tallest components clear neighbouring boards and the case bottom.
- The power header is keyed, its pin 1 is marked, and the ribbon path is clear.
- The programming header is reachable with the module assembled.
- The 3D view has been inspected with correct models for panel parts.
