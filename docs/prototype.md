# Parallax bench plan

Start with the hardware already available. The P0–P6 labels describe bench
configurations within the [project roadmap](roadmap.md), not completed phases.
No rack patching until protection passes. Use the
[signal conventions](architecture.md#2-signal-conventions--target) throughout.

## First sound

1. With power off, inspect the GY board regulator, VIN label, solder bridges
   and ground continuity. Confirm the board supply for this exact variant.
   Use a common return and short I²S leads. Verify three-wire I²S mode and
   unmute straps against the [PCM5102A documentation](https://www.ti.com/product/PCM5102A).
2. Use one DAC. Verify the word clock and 3.072 MHz bit clock. Send a quiet
   test tone to left alone, then right alone. Listen through a stereo line
   breakout or use a scope. Check channel identity before enabling both voices.
3. Wire four B10K linear pots to local logic supply and ground. Run each wiper
   through 1 kΩ to an exposed ADC1 input with 100 nF to ground at the ADC.
   Use the highest attenuation setting. Read endpoints, clamp and smooth.
   Confirm full travel on the actual board revision. Leave external jacks open.
4. Start both voices at fixed pitch and matched phase. Sweep A X/Y with B
   stationary, then swap. Check the four corners, cell crossings and edges.
   Capture raw control extrema, audio underruns and worst block time.

## Incremental builds

| Build | Fit or enable | Evidence to collect before expanding |
|---|---|---|
| P0 | P4 and one DAC, USB only | Isolated L/R tones, then stable simultaneous A/B with zero underruns during a recorded run |
| P1 | Four XY pots on the P4 | Independent scans without zipper noise, steps or unintended pitch change |
| P2 | 13 main pots, two MCP3208s, switches, BANK and LEDs | Move XY to SPI. Check every control and bank. Add DAC two for MAIN only after clock tests. |
| P3 | 11 depth trimmers and a third MCP3208 | Use internal test sources. Verify polarity, center silence and end stops on all eleven destinations. |
| P4 | Protected slow CV front ends | Compare analog and digital depth on one lane. Measure noise, clipping and aliasing before duplicating it. |
| P5 | Precision pitch and audio-rate FM paths | Log tracking error versus input, B normalization, bandwidth, latency and crosstalk. |
| P6 | Rack supply and protected output stages | Complete the rack verification table before connecting other modules. |

## P2 and P3 harness

Use a shared SPI bus with individual chip selects. Tie the pot supply and ADC
reference to the same quiet rail. Decouple each device locally. Keep ADC
returns clear of clock currents. Check source impedance and acquisition
settling with alternating high and low channels. See the
[MCP3208 data sheet](https://ww1.microchip.com/downloads/en/devicedoc/21298e.pdf).

| Converter | Channels 0 through 7, in order |
|---|---|
| 1 | Tune A, Fine A, A X, A Y, Tune B, Fine B, B X, B Y |
| 2 | Rate, Radius, Mix, Fold, XMOD, FM A depth, A X depth, A Y depth |
| 3 | Rate depth, Radius depth, Mix depth, Fold depth, XMOD depth, B Y depth, B X depth, FM B depth |

At P2 skip the last three channels of converter 2. P3 occupies all 24 inputs.
At the bench scan rate that is 12,000 conversions/s total, 4,000 per ADC.
Measure bus occupancy including setup and scheduling. Leave future external
CV channels out of this harness.

For P3 use repeatable slow triangles or fixed signed test values on the nine
slow destinations. Test the two FM amounts with independent internal sources
at audio rate. A depth trimmer sets signed gain. It does not supply the
modulating waveform. Route only one source per destination. Disable these
fixtures when testing real inputs. Permanent normalized sources are undecided.

## Record each run

Record commit, bench build, board variants, sample and block sizes, duration,
peak callback time, underruns, control jitter and scope capture. Note each
omitted circuit explicitly. A USB listening test provides no evidence of rack
fault tolerance, pitch accuracy or final MAIN output level.
