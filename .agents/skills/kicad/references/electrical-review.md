# Electrical design and review for Eurorack modules

Use this reference for circuit design, component selection and electrical
review. Apply the sections relevant to the changed circuit. A CAD-only export
doesn't need a full electrical review. Editing and validation procedures are in
the [main skill](../SKILL.md) and the [validation reference](validation.md).

## Contents

- [Evidence](#evidence)
- [Rack power and protection](#rack-power-and-protection)
- [Jack inputs](#jack-inputs)
- [Jack outputs](#jack-outputs)
- [Analog audio](#analog-audio)
- [CV, pitch and gates](#cv-pitch-and-gates)
- [Pots, switches and LEDs](#pots-switches-and-leds)
- [MCU and digital interfaces](#mcu-and-digital-interfaces)
- [Repeated channels](#repeated-channels)

## Evidence

Follow [hardware/AGENTS.md](../../../../hardware/AGENTS.md) for sources of
truth and firmware reconciliation. Establish the affected parts, nets, voltage
domains, loads and operating conditions before choosing values. Use the exact
manufacturer part and package datasheet. Record important assumptions and
calculations in the schematic (text notes) or `docs/architecture.md`. A PDF in
`hardware/docs/datasheets/` doesn't capture a decision.

When selecting or substituting a part, check the exact ordering code, ratings,
package, lifecycle and current availability. Pin compatibility is one check,
not the only one. Mark unverified parts explicitly instead of inventing an
ordering code. Signal-level conventions (audio amplitude, CV range, gate
level) for this module are stated in `docs/architecture.md`. Don't restate them
in a second table.

## Rack power and protection

- **Reverse polarity.** A reversed ribbon must not damage the module. Common
  approaches are series Schottky diodes (simple, costs a few hundred mV of
  headroom) or a MOSFET ideal-diode arrangement. Account for the drop in
  headroom calculations.
- **Filtering.** Add per-rail series elements (small resistors or ferrite
  beads) plus bulk and local decoupling, so module noise doesn't return onto the
  bus and bus noise doesn't reach sensitive stages. Check the drop at peak
  current.
- **Rails used.** Decide whether the module uses the bus +5 V or regenerates
  its own logic rail from +12 V. Many cases have a weak or absent +5 V. Record
  the decision in `docs/architecture.md`.
- **Current budget.** Estimate steady-state and peak draw per rail (±12 V,
  +5 V), including LEDs at full brightness and the MCU at peak. This number
  goes in the README/manual, so it must come from a calculation or bench
  measurement, marked as which.
- **Startup.** Check regulator input range, thermal margin, soft-start and
  inrush with the bus capacitance. Check what outputs do before the MCU
  initializes, and for back-powering paths through I/O protection when the
  module is unpowered but patched to a powered one.

## Jack inputs

- Every input must survive at least ±12 V continuously (a patched rail or a
  misbehaving module), and ideally a brief overshoot beyond that.
- For an ADC input: series resistor, then a clamp to the ADC rails (Schottky
  diodes or the op-amp's own output swing), then an RC anti-alias filter. Check
  that the clamp current stays within the part's injection limit, and that
  clamping one channel can't pull the ADC reference or neighbouring channels.
- Scale and offset a bipolar ±5 V/±10 V signal into the ADC range with an
  op-amp stage. Check the op-amp's input common-mode range and output swing on
  the chosen rails, and its behavior with an open (unpatched) input.
- Normalled inputs: confirm the jack's switch lug is wired to the intended
  normal source, and that firmware can detect unpatched jacks if the design
  needs it (with a switch lug or a probe signal).
- Input impedance should be high enough (around 100 kΩ is typical) that
  passive multiples and weak sources still work. Record it in the architecture doc.

## Jack outputs

- A short to ground or to another output must not damage anything. A series
  resistor (around 1 kΩ is typical) inside the feedback loop or after the
  op-amp is the usual protection. Account for the level drop into a 100 kΩ load.
- Check output swing on the actual rails after the reverse-polarity drop, and
  stability with long cables (capacitive load).
- DAC outputs: check the reference, gain/offset stage and output filter
  together, including settling time and zipper noise at the firmware update rate.

## Analog audio

- Establish input/output signal range, DC bias, headroom and noise target at
  each changed stage.
- Check source and load impedance, DC offset at the output (AC-couple or trim
  it), and anti-aliasing and reconstruction filtering for the codec's sample rate.
- For op-amp, codec or reference substitutions, check noise, distortion,
  bandwidth, slew rate, stability and rail-to-rail claims. A matching pinout
  doesn't establish suitability.
- Keep sensitive nodes away from clocks, SMPS and LED PWM, and give them
  continuous return paths. List the listening and bench measurements still
  needed.

## CV, pitch and gates

- **1 V/oct inputs and outputs** need a precision path: low-drift reference,
  0.1 % or better resistors in the gain stage (or firmware calibration with a
  documented procedure), and enough ADC/DAC resolution and linearity for the
  target tracking error over the intended octave range. State the error budget.
- Gate/trigger inputs: define the threshold with hysteresis (a comparator or
  transistor stage), and check that it tolerates both 0–5 V and 0–10 V sources
  and negative input.
- Gate outputs: define the level (commonly +5 V or +10 V), rise time, and
  behavior during MCU reset.
- Check DAC resolution, settling, capacitive-load behavior and the required
  update rate end to end, and relate it to the firmware control-rate contract.

## Pots, switches and LEDs

- Pots feeding the ADC: use a clean reference as the top of the pot (not a
  noisy rail), and add an RC at the ADC pin. Choose the taper (linear vs. audio)
  to match the parameter mapping, which is agreed with the ui-ux skill.
- Switches and buttons: check debounce ownership (hardware RC or firmware), and
  pull-up/pull-down state during reset.
- LEDs: set current for balanced perceived brightness across colours. Bright
  modern LEDs often need only 0.5–2 mA. Keep LED current and PWM edges away
  from audio grounds. PWM frequency must be above audible range, or
  demonstrably inaudible at the outputs.

## MCU and digital interfaces

Check direction, voltage domains, pull-ups and termination, clocks and edge
rates. Match MCU pins to peripheral alternate functions (ADC channels, timer
outputs, SPI/I2S/SAI) instead of GPIO availability alone. Check reset states
and contention during startup or partial power. Always include a programming
and debug header (SWD/JTAG or the platform's equivalent) that remains
reachable when the module is assembled behind the panel.

## Repeated channels

When the design has replicated channels, verify each channel's component
values, jack and pot connections, connector ordering and firmware mapping
end to end, not only the first copied channel. Preserve intentional
differences and document their purpose. Use repeated hierarchical sheets
where they make maintenance easier.
