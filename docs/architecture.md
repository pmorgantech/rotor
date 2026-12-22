# Architecture

The single source of design truth. Each section is labeled **as-built** (code
and hardware win on disagreement) or **target** (this doc wins). Pins and
hardware flags are never listed here: they live in
`firmware/shared/config/pin_config.h` and `hardware_config.h`.

Everything below is a **target** skeleton to fill in during roadmap Phase 0.

## 1. Module concept — target

- Function: *TBD*
- Width: *TBD* HP. Depth target: *TBD* mm
- Power budget: +12 V *TBD* mA, −12 V *TBD* mA, +5 V *TBD* mA (calculated or
  measured, marked as which)

## 2. Signal conventions — target

The module's signal-level contract. The electrical review and the ui-ux skill
link here instead of restating it.

| Signal | Range | Notes |
|---|---|---|
| Audio in/out | *TBD* (commonly ±5 V) | |
| CV in | *TBD* | Knob + CV summing per `ui-design-constraints.md` |
| Pitch CV | 1 V/oct, *TBD* octave range | Tracking error budget: *TBD* |
| Gate/trigger in | Threshold *TBD*, with hysteresis | Must tolerate ±12 V |
| Gate/trigger out | *TBD* (commonly 0/+5 V or 0/+10 V) | |
| Input impedance | *TBD* (commonly around 100 kΩ) | |

## 3. Hardware split — target

MCU, converters, power tree (including the reverse-polarity scheme and
whether bus +5 V is used), and the board stack (panel, control PCB, main PCB).

## 4. Execution model — target

| Domain | Rate | Owns | Must never |
|---|---|---|---|
| Sample callback / ISR | *TBD* kHz, block *TBD* | DSP, output writes | Block, allocate, log, write flash |
| Control loop | *TBD* Hz | Pot/CV/button scan, parameter snapshot | Touch output buffers directly |
| Main loop / UI | Best effort | LEDs, display, persistence | Delay the control loop |

Parameter handoff from the control loop to the signal path uses a complete
immutable snapshot (Principle 6).

## 5. Persistence — target

What is stored, the record format and versioning, the save policy (idle
delay), and wear budget. See `ui-design-constraints.md` for the user-visible
side.

## 6. Open decisions

Mirror the Phase 0 "decisions needed" list in `roadmap.md` until they are
decided, then record each answer in the relevant section above.
