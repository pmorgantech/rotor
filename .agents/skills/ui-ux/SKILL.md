---
name: ui-ux
description: Design, implement, or review this Eurorack module's user experience — front-panel layout and legends, choice and placement of jacks, knobs, switches and LEDs, and the firmware interaction model (modes, shift/alt functions, knob pickup, CV/knob combination, LED and display feedback, persistence, calibration). Use for any panel design, control-mapping, indicator, or interaction-behaviour work.
---

# Eurorack module UI/UX

Use this skill for anything a performer sees, touches or patches: the panel
layout, the controls and indicators, and the firmware behaviour behind them.

Before deciding, read [`docs/ui-design-constraints.md`](../../../docs/ui-design-constraints.md)
in full. It holds this module's HP, control inventory, indicator set, display
(if any) and interaction budget. If a design conflicts with it, the design
loses, or the constraints doc is deliberately updated in the same change. Also
read [`docs/project-principles.md`](../../../docs/project-principles.md)
(Principles 1 and 8 especially).

Load the reference that matches the task:

| Task | Reference |
|---|---|
| Panel layout, legends, spacing, jack/knob/LED placement | [references/front-panel.md](references/front-panel.md) |
| Firmware behaviour: modes, pickup, CV+knob, LEDs, display, persistence | [references/interaction.md](references/interaction.md) |

For physical dimensions, use the KiCad skill's
[eurorack-mechanical reference](../kicad/references/eurorack-mechanical.md),
and for anything that changes KiCad files, the [kicad skill](../kicad/SKILL.md).

## The core rules

- **The panel is the manual.** A performer should reach every function from
  the panel, and understand the module's current state by looking at it. Hidden
  modes need a visible indicator and a known way out.
- **Signal flow reads top to bottom (and left to right).** Controls above,
  jacks at the bottom, and outputs visually distinct from inputs.
- **One control, one meaning, as far as possible.** Every secondary (shift/alt)
  function is a cost. Justify it against a panel that is too full, and give it a
  legend.
- **Patching must not hide the interface.** Cables hang downward, so labels go
  above jacks, and knobs near jacks need clearance for fingers and plugs.
- **The signal path wins.** UI polling, LED refresh, display drawing and
  preset saving must never glitch the audio/CV output (Principle 1). If a UI
  idea needs signal-path time, it needs a measurement first.
- **Perceived response is part of the design.** A knob turn must be audible
  immediately. LEDs and the display confirm actions within a frame or so.
  Latency, jitter and zipper noise are UX bugs, not polish items.
- **Don't rely on colour alone.** Pair LED colour with position, blink
  pattern or brightness, so the module is usable by colour-blind performers
  and under stage lighting.

## Design workflow

1. **Inventory before layout.** List every parameter, input, output and
   indicator, with its range, whether it is CV-controllable, and how often it
   is touched. The panel follows from that list, not the other way round.
2. **Choose each control from how it is used** (see the front-panel
   reference): continuous vs. stepped, performance vs. set-and-forget,
   unipolar vs. bipolar.
3. **Specify the behaviour** for each control (mapping curve, CV summing,
   pickup, response time) and each indicator (what state it shows, and how it
   is encoded), using the interaction reference.
4. **Lay out the panel** in the KiCad panel project, keeping one coordinate
   truth with the control PCB. Review it at 1:1 scale on paper or a screen
   with real cable and knob dimensions in mind.
5. **Update `docs/ui-design-constraints.md`** with the decisions, and the
   roadmap with any open bench checks (legibility, LED brightness, reachability).

## Review gate

For every significant UI/UX review:

- Cite the relevant principle numbers from `docs/project-principles.md` for
  constitutional findings, and name the concrete failure mode ("the reset
  label is hidden when the clock cable is patched", "Shift+Knob 2 changes
  range with no visible indication").
- Check that every function is reachable from the panel and every mode is
  visible and escapable.
- Check that inputs and outputs are distinguishable, and that labels stay
  readable with cables patched.
- Check spacing and clearance against the front-panel reference and the
  actual part dimensions.
- Check that the firmware behaviour matches the spec: pickup mode, CV+knob
  combination, debounce and hold thresholds, LED encoding, and persistence
  timing.
- Check that no UI path can disturb the signal path (polling cost, LED PWM
  noise, flash writes during playback), with a measurement where timing is
  claimed.
- Check that `docs/ui-design-constraints.md` was updated in the same change
  when the control inventory, legends or interaction model changed.

Report concrete, actionable findings only. Taste is not a finding unless it
breaks a stated rule or makes the module harder to use in a named situation.
