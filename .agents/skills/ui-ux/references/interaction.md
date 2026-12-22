# Firmware interaction reference

How the module behaves when the performer touches or patches it. Each decision
here becomes a line in `docs/ui-design-constraints.md`. Implementation details
belong to the MCU skill and the architecture doc. This reference owns the
*behavioural* contract.

## Contents

- [Execution split](#execution-split)
- [Reading pots and CV](#reading-pots-and-cv)
- [Combining knob and CV](#combining-knob-and-cv)
- [Shared controls and pickup](#shared-controls-and-pickup)
- [Buttons, modes and gestures](#buttons-modes-and-gestures)
- [LED and display feedback](#led-and-display-feedback)
- [Persistence and startup](#persistence-and-startup)
- [Calibration](#calibration)
- [Interaction review checklist](#interaction-review-checklist)

## Execution split

- Scan controls at a fixed **control rate** outside the sample callback. The
  signal path consumes a complete, immutable parameter snapshot (Principles 1
  and 6), never a half-updated set.
- Smooth parameter changes at audio rate where a step would be audible (gain,
  cutoff, pitch). The control rate sets the latency, and the smoother removes
  zipper noise without adding lag the performer notices.
- LED and display refresh run at a lower priority than control scanning, and
  both run below the signal path.

## Reading pots and CV

- Filter ADC readings (oversample or IIR) and apply **hysteresis** or a
  deadband, so a resting knob doesn't jitter the parameter. Tune the filter for
  the parameter: pitch needs stability, and a filter sweep needs responsiveness.
- Add small **dead zones at the ends** (and at the centre for attenuverters),
  so the extremes and zero are reachable despite pot tolerance.
- Apply the mapping curve (linear, exponential, stepped) in one place per
  parameter, and document it with the parameter's range and units.
- For stepped parameters from a pot, add hysteresis between steps, so a knob
  resting on a boundary doesn't flicker between values.

## Combining knob and CV

- Default convention: **the knob sets the offset and CV adds to it**, with the
  sum clamped to the parameter range. If there is an attenuverter, it scales
  the CV before the sum.
- State per parameter what full-scale CV does (for example ±5 V sweeps the full
  range, or 1 V/oct for pitch), and keep this consistent across the module.
- With no CV patched, the parameter must behave exactly as the knob alone
  (no offset from an open input).

## Shared controls and pickup

When one pot controls different parameters in different modes (or with Shift),
its physical position won't match the stored value after a switch. Choose one
behaviour per module and document it:

| Mode | Behaviour | Tradeoff |
|---|---|---|
| Jump | The value snaps to the knob when the knob moves | Simple, but causes audible jumps |
| Catch (pickup) | Ignore the knob until it crosses the stored value | No jumps, but needs an indicator of "not caught yet" |
| Scale | Move proportionally toward the knob's end stops | No jumps, no dead travel, less intuitive |

Encoders avoid the problem. That is a strong argument for encoders wherever
controls are shared.

## Buttons, modes and gestures

- Debounce in one place (hardware RC or firmware, not both by accident), with
  a stated time.
- Use distinct, documented thresholds for gestures: press, long press (commonly
  about 0.5–1 s), and double press only if it is truly needed. Don't let a long
  press also trigger the short-press action on release.
- **Every mode is visible and escapable.** An LED pattern or display shows it,
  and one consistent gesture (or a timeout) returns to the main mode.
- Shift is **momentary** (hold) or **latching** (toggle), chosen once and used
  everywhere, with an indicator when latched.
- Destructive actions (factory reset, clearing a sequence) need a deliberate
  gesture such as a long hold or a combination, plus visible confirmation.

## LED and display feedback

- Refresh LEDs at a fixed rate from the latest state snapshot. Use PWM
  frequencies well above audible range, and check the outputs for bleed on the
  bench.
- Use consistent blink vocabulary across the module: for example, a slow blink
  for "waiting or not caught", a fast blink for "error or confirm", and a single
  flash for "event".
- If the module has a display: design for its real resolution and viewing
  angle, show the value of the control being moved (with the parameter name),
  return to a home view after a timeout, and never block the control loop on a
  display transfer (use DMA and a frame budget).

## Persistence and startup

- Say which state persists across power cycles (mode, shift settings,
  calibration) and which doesn't (pot positions are simply re-read).
- Save **after an idle period** following a change, not on every change, and
  never inside the signal path. Budget flash/EEPROM wear, and make saves atomic
  (versioned record, CRC, fallback to defaults) so a power cut mid-save can't
  brick the settings.
- At power-up: outputs go to a defined safe state immediately, then the
  module restores settings and starts producing signal. State any startup
  delay.

## Calibration

- If the module needs calibration (1 V/oct tracking, CV offsets), give it a
  documented procedure that uses only the panel and common equipment.
  Entering it must take an unlikely gesture, such as holding a button at
  power-up.
- Store calibration separately from user settings, so a settings reset doesn't
  destroy it.

## Interaction review checklist

- Each parameter documents its range, units, curve, CV scaling and smoothing.
- Pots are stable at rest and reach both extremes and the centre.
- Shared controls use the documented pickup mode, with an indicator.
- Every mode is visible and has a documented exit.
- Gesture thresholds are documented, and don't double-trigger.
- Persistence is idle-delayed, atomic and outside the signal path.
- The startup output state is defined and has been bench-checked, or stated
  as unverified.
