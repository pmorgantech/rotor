# Roadmap

The canonical implementation order. Each phase ends with a **test gate**, and a
phase isn't done until its gate passes. Keep this file focused on remaining
work: completed items move to `CHANGELOG.md`. Deferrals and unmeasured
assumptions are recorded here, not only in commit messages.

**Active phase: Phase 0 — Bootstrap.**

## Phase 0 — Bootstrap

Derived from sections 10 and 11 of
[`embedded-project-bootstrap-template.md`](embedded-project-bootstrap-template.md).

Done:

- [x] Agent instructions (`AGENTS.md`, `CLAUDE.md`, `hardware/AGENTS.md`)
- [x] Project skills: `kicad`, `ui-ux`
- [x] Principles, roadmap, architecture and UI constraint skeletons
- [x] `VERSION`, `CHANGELOG.md`, `hardware/Makefile`

Decisions needed (record the answers in `docs/architecture.md`):

- [x] Parallax concept, 36 HP panel, controls and jack inventory
- [ ] Determine assembled module depth and current budget
- [x] ESP32-P4 and ESP-IDF, with a hard real-time audio path
- [ ] Specify the audio-path hook checks and pin the SDK version
- [ ] Converters: codec vs. MCU ADC/DAC, and CV resolution targets
- [ ] Flash/debug transports and their USB VID:PIDs (for the port resolver)
- [ ] Whether there's room for a volatile fast-load (SWD-to-SRAM) path
- [x] Commit trailer policy: no AI attribution in commits or PRs (`AGENTS.md`)
- [ ] Branch policy (`main` only, or `develop` plus `main`)

Tasks once the MCU is chosen:

- [ ] `firmware/<mcu>/`, `firmware/shared/config/{pin_config.h,hardware_config.h}`
- [ ] `.clang-format`, `.gitignore` review
- [ ] Devcontainer (vendor SDK image, non-root uid 1000 user, udev rules, env
      flag), `devcontainer.sh`, `.githooks/pre-commit` (alongside the
      existing `.githooks/commit-msg`; don't run `pre-commit install`)
- [ ] `make setup` sets `git config core.hooksPath .githooks`
- [ ] `.pre-commit-config.yaml` and a root `Makefile` (`all`, `test`, `setup`,
      `info`, build, flash and log targets)
- [ ] `scripts/serial_ports.py`, `serial_log.py`, `start-logs`/`stop-logs`
- [ ] `docs/<mcu>_coding_guide.md` and `.agents/skills/<mcu>/SKILL.md`
- [ ] `.claude/settings.json` hooks: devcontainer guard, and prompt hooks for
      pins in docs and for the signal-path directory
- [ ] CI (`.github/workflows/ci.yml`) running board-free `make test`
- [ ] KiCad projects: main board in `hardware/`, panel in `hardware/panel/`

**Test gate:** `make test` passes in the container and in CI with at least one
host test. `make -C hardware check` runs on the host against the KiCad
projects. The mechanical reference values have been verified against the
Doepfer spec.

## Phase 1 — Bring-up

Use [P0 and P1](prototype.md) after the bootstrap gate. The bench labels
describe hardware populations and do not replace the project phases.

**Test gate:** demonstrate independent channels, stable matched playback and
four repeatable axis sweeps. Attach HV-002 evidence. P2–P6 remain planned
extensions. No external rack signals during the USB-only stages.

## Outstanding hardware verification

| ID | Check | Setup | Pass criteria | Status |
|---|---|---|---|---|
| HV-001 | Eurorack mechanical values in `eurorack-mechanical.md` | Doepfer A-100 spec + a real case | Panel fits, holes align, PCB clears rails | Open |
| HV-002 | P0–P1 playback and axes | One DAC, four pots, scope and logs | Correct channel identity, independent movement, zero underruns over a recorded run | Open |
| HV-003 | P2–P3 controls and MAIN | Test bank, modes, all depths and both DACs | Verify polarity, cancellation, synchronization, drift and worst block margin | Open |
| HV-004 | Mechanical access | Actual pots, switch levers, LEDs and patch leads | Read every state, reach BANK, clear jack edges and USB | Open |
| HV-005 | P4 control inputs | Compare one analog and one digital depth path | Capture noise, center error, end travel, clipping and filter response | Open |
| HV-006 | P5 calibrated pitch and FM | Precision source, counter and swept modulation | Define error and bandwidth limits first. Verify both voices and normalled pitch. | Open |
| HV-007 | P6 rack qualification | Current-limited fixture, scope and loads | Meet architecture levels and fault requirements. Log startup, steady and peak currents. | Open |

## Next steps and backlog

- Resolve LOCK plus SYNC precedence, Swarm legends, pitch spans and motion endpoints.
- Compare a rear carrier with a single integrated PCB after checking real footprints.
- Decide analog versus digital depth and FM acquisition after HV-005 and HV-006.

- Consider a HIL harness (section 9 of the bootstrap template) once the
  firmware has a console. Start with `PING` and `STATE`.
- Consider the SessionEnd history hook and trailer guard from section 4 of the
  bootstrap template.
