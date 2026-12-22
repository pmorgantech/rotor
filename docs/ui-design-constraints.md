# UI Design Constraints

The brief for panel and interaction design (human or AI). If a design
conflicts with this page, the design loses, or this page is deliberately
updated in the same change. Method and rationale are in the
[ui-ux skill](../.agents/skills/ui-ux/SKILL.md). This page holds this module's
*facts*.

**Status:** skeleton. Fill it in during roadmap Phase 0.

## Panel

- Width: *TBD* HP (the panel's KiCad project is the geometry source of truth)
- Panel material and finish: *TBD*
- Output-jack convention: *TBD* (for example inverted legend box)
- Secondary-function legend convention: *TBD*

## Control inventory

One row per control. Mapping, CV and pickup behaviour follow the
[interaction reference](../.agents/skills/ui-ux/references/interaction.md).

| Legend | Type | Parameter | Range / units | Curve | CV input | Shared (mode/shift)? | Pickup |
|---|---|---|---|---|---|---|---|
| *TBD* | | | | | | | |

## Jacks

| Legend | Direction | Signal (see architecture §2) | Normalled to |
|---|---|---|---|
| *TBD* | | | |

## Indicators

| LED / display | Job (state, level, activity, mode) | Encoding | Location |
|---|---|---|---|
| *TBD* | | | |

## Interaction model

- Shift: *TBD* (momentary or latching)
- Gesture thresholds: debounce *TBD* ms, long press *TBD* ms
- Modes and how to exit them: *TBD*
- Persistence: what is saved, and the idle delay before a save: *TBD*
- Startup behaviour and delay: *TBD*
- Calibration entry and procedure: *TBD*

## Budgets

- Control scan rate: *TBD* Hz. Knob-to-audible latency target: *TBD* ms
- LED refresh rate and PWM frequency: *TBD*
- Display (if any): resolution, refresh budget, transfer method: *TBD*
