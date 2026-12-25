# Parallax architecture

**Phase 0 design target.** Rotor is the repository name. No firmware, audio
performance, power budget or mechanical fit has been verified on hardware.
The [roadmap](roadmap.md) tracks evidence. The [panel brief](ui-design-constraints.md)
owns the playing controls. The [bench plan](prototype.md) defines reduced builds.

## 1. Module concept — target

Two independent oscillators read the same preloaded 2D wavetable bank. Each
owns a phase accumulator, pitch and an XY cursor. Start with bilinear blending
of four neighboring frames at the same oscillator phase. Interpolate within
each periodic frame, wrapping the last sample to the first. Clamp the upper
grid indices at the bank edges. Cursor motion is independent of audio pitch.

- Free gives A and B independent coordinates.
- Orbit reads A at its cursor. B moves around A with a signed center offset
  from B X/Y. Reflect excursions at the grid boundary. Center both offsets and
  set Radius to zero to compare the same frame on both voices.
- Swarm distributes extra reads around each cursor. Rate controls detuning and
  Radius controls spatial spread. Start with a small fixed voice count, trim
  summed gain and benchmark before increasing it. Sixteen is an experiment.

Proposed routing preserves OUT A and OUT B before cross-modulation and folding.
B modulates A on the MAIN path. XMOD sets FM deviation, AM amount or dry-to-ring
blend. MIX crossfades that result with B, then FOLD shapes the mix. Keep a
separate phase state for FM on MAIN so direct A stays clean. Check aliasing
and headroom under maximum modulation before choosing oversampling.

## 2. Signal conventions — target

| Boundary | Nominal range | Contract |
|---|---|---|
| USB bench | Local 0–3.3 V pots only | No external CV, pitch, FM or rack power. Monitor DACs at line level on high-impedance inputs. |
| Modulation | ±5 V nominal, design for ±10 V | Nine slow bipolar inputs, roughly 100 kΩ each. Unpatched input returns to zero. |
| FM A/B | ±5 V nominal | Two independent linear FM paths. Define maximum deviation and useful bandwidth by test. |
| Pitch A/B | 1 V/oct, −2 to +8 V | Aim for 1 MΩ. Normalize B to buffered A. Calibrate gain and offset independently. |
| OUT A/B, MAIN | 10 Vpp into 100 kΩ | Ground-centered, buffered, short tolerant. No calibrated DC output. |

Rack operation requires reverse and misaligned ribbon protection, hot patching,
±12 V fault tolerance at every jack and safe behavior when unpowered. Validate
power sequencing and USB isolation. Use ±12 V rails with local conversion for
digital supplies. No bus +5 V dependency. Rail currents and depth remain open.

## 3. Hardware split — target

Use the [Waveshare ESP32-P4-Core-DEV-KIT](https://docs.waveshare.com/ESP32-P4-Core-DEV-KIT)
with ESP-IDF. Reserve pin and feature definitions for the future shared config
headers. Two GY PCM5102 stereo boards provide three outputs. One carries A/B,
the other MAIN and a muted spare. Each needs distinct serial data. Verify a
common clock domain, start alignment and drift before relying on concurrent
outputs. Sending the same data to both only duplicates the pair.

Keep panel hardware and analog conditioning together. A removable rear carrier
can hold the P4, DAC modules and power conversion. A single four-layer assembly
is a later option pending actual part placement, USB access, rail clearance,
return paths and noise measurements.

### Acquisition options

The bench uses physical pots for all eleven depth controls. Rack electronics
remain a choice between two paths. Both counts include the two pitch inputs.

| Rack path | Slow ADC inputs | Fast/precision inputs | Total |
|---|---|---|---|
| Analog depth | 13 base pots + 9 scaled CVs | 2 pitch + 2 scaled FM | 26 |
| Digital depth | 13 base pots + 11 depth pots + 9 CVs | 2 pitch + 2 FM | 37 |

For analog depth, buffer the bipolar input, then attenuvert before scaling.
A candidate slow-channel stage uses a 3.3 V MCP6004, 100 kΩ input, 15 kΩ
feedback and a buffered 1.435 V noninverting bias. With a low-impedance
source, Vout ≈ 1.65 − 0.15 × Vin. Restore polarity digitally. Check filtering,
ADC settling, clipping, leakage, powered-off injection and ESD separately.
A raw pot wiper changes the gain. Keep precision pitch on its own path.

Three eight-channel MCP3208s cover 22 slow inputs with analog depth. Digital
depth requires expansion beyond the bench converters. Compare the cost of
multiplexing pots against added analog stages and center-null errors.
[Mutable Instruments' CV notes](https://pichenettes.github.io/mutable-instruments-documentation/tech_notes/cv_inputs/)
explain the software approach.

A candidate [ADS8688A](https://www.ti.com/product/ADS8688A) scans both pitch
and FM pairs at 48 kHz each, then decimates pitch. That is 192 k conversions/s
and 6.144 Mbit/s at 32 clocks per frame before overhead. Its multiplexed inputs
and 15 kHz small-signal bandwidth warrant tests for skew, aliasing and timing.
Consider a separate audio ADC if FM needs simultaneous or wider-band capture.

## 4. Execution model — target

| Owner | Cadence | Responsibility |
|---|---|---|
| Audio | 48 kHz, stereo 32-bit slots, 24 significant bits | Own phases, interpolate controls, render audio into DMA buffers |
| Controls | 500 Hz per pot on bench, 2 kHz per slow CV target | Scan, filter, map, publish complete immutable snapshots |
| UI and service | Outside audio | Debounce, indicators, diagnostics and calibration storage |

Use preallocated DMA buffers with explicit ownership, alignment and cache
handling. Consume snapshots at block boundaries. Never allocate, block, log,
write flash or run control bus transactions in the sample callback. Measure
worst block time against block frames divided by sample rate. Keep high-rate
FM samples time-aligned with audio and separate from pot smoothing.

## 5. Persistence — target

Start with physical control positions and bank one. Keep prototype settings
volatile. Version and round-trip test any later calibration record, with a
safe default for invalid data. Write only outside the signal path.

## 6. Open decisions

See [Phase 0 and hardware verification](roadmap.md) for converter selection,
sync precedence, bench evidence and remaining platform setup.
