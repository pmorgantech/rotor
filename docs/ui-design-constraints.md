# Parallax panel and playing controls

**Phase 0 target** · 36 HP · mirrored Dual XY · Contour layout in Tide colors.
The mockups illustrate placement. The future KiCad panel will own mechanical
coordinates. No drawing here is a drill template.

![Contour control layout with 16 jacks](panel/contour.png)

[Print at actual size](panel/print.pdf) · [Front](panel/front.jpg) · [Angled](panel/angle.jpg) · [Low profile](panel/profile.jpg)

## Panel

A is left in teal, B right in copper. Both turn clockwise for increasing values.
The shared controls sit between them. A dark blue-black face, staggered arcs and
waveform lines leave the tick marks clear. Output names use filled labels and
rings, with MAIN in amber. The switch positions read vertically. Only the
internal SYNC switch remains. There are no external sync jacks.

![View from the patch row showing control heights](panel/profile.jpg)

Use 20 mm coarse knobs, 11 Davies 1900-H medium knobs and 11 Song Huei
R0904N tall trimmers. The model assumes projections of 18, 16.8 and 12 mm
respectively. Test with actual shaft lengths, nuts and plugged cables.
The Radius and Fold knobs can hide mode markings at a shallow angle.

## Control inventory

The 13 main pots follow their physical positions. Proposed mappings below
use normalized ranges until listening tests settle the endpoints. No shift
layer or preset recall. For shared controls, initially slew to the current
physical setting on mode changes and listen for discontinuities.

| Legend | Control | Mapping | CV or sharing |
|---|---|---|---|
| TUNE A | Coarse | A semitones, span open | V/OCT A |
| FINE A | Fine | A trim, proposed ±50 cents | None |
| TUNE B | Coarse | B semitones, span open | V/OCT B |
| FINE B | Fine | B trim, proposed ±50 cents | None |
| A X | Main | A horizontal, linear 0–1 | A X |
| A Y | Main | A vertical, linear 0–1 | A Y |
| B X | Main | B horizontal, linear 0–1 | B X, Orbit offset |
| B Y | Main | B vertical, linear 0–1 | B Y, Orbit offset |
| RATE | Main | Orbit speed, exponential | RATE, Swarm detune |
| RADIUS | Main | Orbit distance, linear 0–1 | RADIUS, Swarm spread |
| MIX | Main | Processed A through B | MIX |
| FOLD | Main | MAIN wavefold amount | FOLD |
| XMOD | Main | Depth or blend, 0–1 | XMOD, selected modulation |

Each modulation jack has its own center-zero trimmer immediately above it.
Negative depth inverts, center cancels and positive depth preserves polarity.
For normalized destinations clamp the sum of base and signed modulation to
the parameter limits. For FM use signed frequency deviation. Calibrate center
and endpoints before evaluating a software deadband.

| Trimmer / jack | Destination |
|---|---|
| FM A | External linear FM of A |
| A X | A horizontal position |
| A Y | A vertical position |
| RATE | Speed or detune |
| RADIUS | Distance or spread |
| MIX | MAIN balance |
| FOLD | MAIN fold amount |
| XMOD | B-to-A modulation amount |
| B Y | B vertical position or offset |
| B X | B horizontal position or offset |
| FM B | External linear FM of B |

## Switches and feedback

| Legend, top to bottom | Behavior |
|---|---|
| LOCK / OFF | Proposed B pitch and phase follow A. Release restores B controls. |
| FREE / ORBIT / SWARM | Select cursor motion. Free exits motion and idles Rate and Radius. |
| BANK | Momentary press advances the shared bank, wrapping after four. |
| FM / AM / RM | B modulates A on MAIN. FM here is independent of the FM jacks. |
| SYNC / OFF | Proposed internal hard reset of B on A wrap. B pitch remains independent. |

Resolve simultaneous LOCK and SYNC before implementation. Add readable
Swarm secondary legends before artwork approval. Start with 15 ms debounce,
no long press. Four position-coded flat-top indicators below BANK show one
active bank. Start on bank one, read switches and pots before ramping audio.
No display. Avoid LED updates in the callback. Bench calibration entry and
final latency budget remain open. See [execution rates](architecture.md#4-execution-model--target).

## Patch inventory and mechanical checks

The eleven trimmer inputs plus V/OCT A and V/OCT B make 13 inputs.
OUT A, MAIN and OUT B bring the total to 16. See the
[signal conventions](architecture.md#2-signal-conventions--target) for
normalization and levels. P0–P3 omit all external inputs.

- Print the face and place actual components. Check two-hand access to A X
  and B X, BANK between toggles, and the full switch travel with all leads fitted.
- Trial [2 mm orange lighthouse LEDs](https://static.rapidonline.com/pdf/56-0716.pdf)
  with the narrow body dimension along the row. Fit the panel before soldering.
  Check the body behind the lens and clearance to the button. Use one resistor
  per LED and audition brightness in a dark room.
- An estimated 178 × 110 mm board leaves only about 0.25 mm at the lowest
  jack bodies. Check real footprints, solder tails, rail lips and cable bends.
  The renders omit exact rear hardware and are unsuitable for depth sign-off.
