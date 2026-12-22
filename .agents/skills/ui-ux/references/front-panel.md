# Front-panel design reference

Guidance for laying out a Eurorack front panel. Numbers marked *rule of
thumb* are common practice, not standards. Check them against the exact parts
(knob diameter, jack nut size, plug body) and a printed 1:1 mockup before
committing to a layout. Physical panel dimensions are in the KiCad skill's
[eurorack-mechanical reference](../../kicad/references/eurorack-mechanical.md).

## Contents

- [Layout structure](#layout-structure)
- [Choosing controls](#choosing-controls)
- [Spacing and clearance](#spacing-and-clearance)
- [Legends and graphics](#legends-and-graphics)
- [Indicators](#indicators)
- [Panel review checklist](#panel-review-checklist)

## Layout structure

- **Zones:** controls in the top and middle, jacks in the bottom third. Cables
  then hang away from the controls instead of across them.
- **Signal flow:** top to bottom and left to right. Place an input jack near
  the control or attenuverter that affects it, and give related groups the same
  shape in every channel.
- **Inputs vs. outputs:** make outputs unmistakable, for example with a
  filled/inverted legend box, a different ring colour, or a separate row
  (commonly bottom right). Pick one convention and use it on every module in
  the family.
- **Hierarchy:** the most-played control is the biggest and easiest to reach.
  Set-and-forget controls (range, mode) can be smaller, or trimmers reached
  through a hole.
- **Symmetry is secondary** to flow and reach. Don't move a control away from
  its related jack for a tidier grid.

## Choosing controls

| Need | Typical control |
|---|---|
| Continuous, played live | Large knob (pot, or an encoder if values are stored per mode) |
| Continuous, set-and-forget | Small knob or trimmer |
| Bipolar CV amount | Attenuverter with a centre detent, or a clearly marked zero |
| 2–3 fixed states | Toggle switch (the position shows the state with no LED) |
| Momentary action or mode | Tactile button with an LED showing the resulting state |
| Many stored values or pages | Encoder with a push switch, plus an indicator of the position |
| Wide sweep with visible position | Slide pot (costs panel height) |

- A pot shows its value physically. An encoder doesn't, so it needs an LED or
  display to show the value, but it survives mode changes without pickup
  problems. Choose deliberately, and record why in the constraints doc.
- Choose the pot taper to match the firmware mapping. Firmware can impose a
  curve on a linear pot, but it can't undo a log pot's resolution loss.

## Spacing and clearance

*Rule of thumb*, to check with the real parts:

- **Jacks:** leave about 12–15 mm centre to centre, so fingers can grip plug
  bodies. Right-angle and stackable plugs need more room.
- **Knobs:** leave at least the knob diameter plus about 4–6 mm centre to
  centre, so one knob can be turned without nudging its neighbours. Leave more
  room next to jacks, where cables crowd.
- **Panel edges:** keep controls and legends clear of the mounting-hole areas
  and the neighbouring module's edge.
- Place buttons where a patched cable won't press them or hide them.

## Legends and graphics

- **Legibility:** high contrast, a clean sans-serif font, a cap height of
  roughly 1.5–2 mm minimum for control labels (larger for the module name), and
  no hairlines thinner than the fab can print reliably.
- Put labels **above** jacks and knobs, because cables and hands cover the
  area below.
- **Secondary functions** get a distinct treatment (a different colour, an
  inverted box, or a small "SHIFT" prefix), matching how the firmware exposes
  them.
- Use scale marks for knobs whose values matter (octaves, time ranges,
  attenuverter zero), and don't imply precision the firmware doesn't deliver.
- Every legend string on the panel should match the manual and the constraints
  doc word for word.

## Indicators

- Give each LED one job, stated in the constraints doc: *state* (on/off),
  *level* (brightness), *activity* (a flash on each event), or *mode* (colour
  or pattern).
- Balance brightness between colours and between LEDs. Dim is usually better:
  bright LEDs dazzle in dark venues. Brightness is a bench check, not a
  datasheet claim.
- Place each LED next to the thing it describes. An LED between two jacks is
  ambiguous.
- Bicolour or RGB LEDs used for bipolar values (for example green positive,
  red negative) still need a brightness cue for magnitude.

## Panel review checklist

- A 1:1 printout or render has been reviewed with real knobs and cables in
  hand, or the lack of it is stated.
- Inputs and outputs are distinguishable at a glance.
- All labels remain readable with every jack patched.
- Spacing meets the rules of thumb above, or the exception is justified.
- Legends match the firmware's function names and the constraints doc.
- Each LED has one documented meaning and is placed next to its subject.
