# Eurorack Module Template — Agent Instructions

This repository is a **template for a microcontroller-based Eurorack module**: one KiCad hardware project (circuit PCB(s) plus a front panel) and the firmware that runs on it. It is deliberately platform-neutral until a project built from it chooses an MCU. Names such as `<PROJECT>`, `<mcu>` and `<PREFIX>` are placeholders to rename when the template is instantiated.

The setup is derived from [`docs/embedded-project-bootstrap-template.md`](docs/embedded-project-bootstrap-template.md), which records the WaveX project's layout, tooling and conventions. Use it as reference material; this file and the docs below are the rules for *this* repository.

## Orientation — read before designing, implementing, or reviewing

1. **[`docs/project-principles.md`](docs/project-principles.md)**: the architectural constitution. Every significant design, implementation and review passes its decision filter. Review findings that invoke it cite the principle number and a concrete failure mode.
2. **[`docs/roadmap.md`](docs/roadmap.md)**: implementation order, the active phase, and each phase's test gate. Check which phase is active before proposing work, and don't jump ahead of the gate.
3. **[`docs/architecture.md`](docs/architecture.md)**: the single source of design truth. Each section is labeled *as-built* or *target*. For as-built sections, code wins when code and doc disagree. For target sections, the doc wins.
4. **[`docs/ui-design-constraints.md`](docs/ui-design-constraints.md)**: the module's panel, controls, indicators and interaction budget. Load the [`ui-ux`](.agents/skills/ui-ux/SKILL.md) skill for any front-panel, control-mapping, LED/display or interaction work.
5. **[`hardware/AGENTS.md`](hardware/AGENTS.md)**: rules for the KiCad tree. Load the [`kicad`](.agents/skills/kicad/SKILL.md) skill for any schematic, PCB, footprint, panel or fabrication work.
6. **Per-MCU coding guide and skill** (`docs/<mcu>_coding_guide.md`, `.agents/skills/<mcu>/SKILL.md`): these are created once the MCU is chosen (roadmap Phase 0). Until then, don't assume a platform.
7. **Never read or implement from `docs/archive/`.** Superseded docs are deleted, not archived, and git history is the archive.
8. **Pin assignments and hardware feature flags never go in prose docs.** They live only in `firmware/shared/config/pin_config.h` and `firmware/shared/config/hardware_config.h`, which are created with the firmware tree. Link to them instead of copying values.

If a task isn't clearly covered by the current roadmap phase or the architecture doc, say so and propose where it fits instead of improvising a design.

## Data before code

Model the data and its relationships before you write algorithms. Before coding, refactoring or adding helpers, be able to state:

- the entities and the fields that matter
- how they relate (ownership, identity, cardinality, lifetime)
- the constraints that must hold (ranges, invariants, valid state transitions)
- where the source of truth lives and what is derived from it

If the algorithm is doing a lot of work, the model is probably wrong, so fix the structure first. For hardware, the same rule applies to parts, nets, voltage domains and connectors (see the KiCad skill).

## Non-negotiable engineering constraints

1. **The signal path never blocks.** The audio/CV sample callback (or ISR) does no heap allocation, flash/EEPROM writes, blocking bus transactions, or logging. Control-rate and UI work run outside it.
2. **Bulk data movement is DMA-driven** (codec/DAC streams, ADC scans, display transfers), with explicit buffer ownership and cache/alignment discipline where the MCU has a cache.
3. **The module survives the rack.** A reversed or mis-seated power ribbon must not destroy the module (reverse-polarity protection is required). Every jack tolerates at least ±12 V and hot-patching. Every output tolerates a short to ground. Hardware and firmware changes must not weaken this.
4. **Single sources of truth.** Pins and flags live in the config headers. Mechanical panel/PCB coordinates live in the KiCad design. Signal-level conventions live in `docs/architecture.md`. Never maintain a second copy.

## Real-time performance discipline

- The signal path (sample callback, plus any CV/gate output ISR) is the one place where micro-performance is a correctness property. Glitch-free output is the product.
- State which code runs at audio rate, which at control rate, and which in the main loop/UI. Keep that split visible in `docs/architecture.md`.
- Prefer vendor/DSP libraries (for example CMSIS-DSP) over hand-written loops for filters, interpolation and FFTs.
- Measure before and after any change to the signal path, using a cycle counter or GPIO-toggle scope measurement (see `docs/performance_monitoring.md` once it exists). Don't claim a performance win without a number.
- Offline or background work (preset I/O, calibration maths, sample loading) has no hard budget, but must never be able to starve the signal path.

## C/C++ conventions for the embedded target

- Exceptions and RTTI off. Use return codes, status enums or `std::optional`.
- No heap allocation in ISRs or the signal path, including hidden allocation (`std::vector` growth, `std::string`, `std::function` captures). Preallocate or use fixed-capacity containers.
- No `<iostream>`/`<sstream>` or other heavyweight STL on device.
- Pin the C++ standard explicitly in the build to what the toolchain accepts. Shared code must compile at the lowest standard any consumer (device or host tests) uses.
- Style comes from `.clang-format`, enforced by pre-commit once it is configured. Don't hand-format.

## Versioning and changelog

- **Never put AI attribution in git metadata.** No `Co-Authored-By: Claude ...` (or any other AI/assistant) trailer, no "Generated with ..." line, and no AI author or committer identity in commit messages, tags or PR descriptions. Commits are authored by the human contributor only. The tracked `.githooks/commit-msg` hook strips such lines as a backstop. Enable it once per clone with `git config core.hooksPath .githooks`, and don't bypass it with `--no-verify`. Rebase and cherry-pick don't run it, so check rewritten history with `git log --format=%B`.
- One root `VERSION` file (plain `MAJOR.MINOR.PATCH`) shared by all firmware. The build reads it, and it is never hardcoded in a build file.
- [Semantic Versioning](https://semver.org/). Before 1.0, breaking changes bump MINOR. Treat 1.0.0 as the point where persisted formats (presets, calibration data) are stable.
- Hardware revisions are tracked separately from firmware version. Record the board revision in the KiCad title block and in `CHANGELOG.md` entries that affect hardware.
- Maintain [`CHANGELOG.md`](CHANGELOG.md) in [Keep a Changelog](https://keepachangelog.com/) form: an `[Unreleased]` section, entries under `Added` / `Changed` / `Fixed` / `Removed`, and one dated section per release. Visible changes get an entry in the same commit. Pure refactors and test-only changes don't need one.
- Version bumps are their own deliberate step, done with the release section move and a `vMAJOR.MINOR.PATCH` tag.

## Building

- The Makefile is the only user-facing entry point for firmware (`make all`, `make test`, `make setup`, flash and log targets). It is created in roadmap Phase 0, together with the devcontainer. Until then there is nothing to build.
- Once the devcontainer exists, firmware builds, tests and commits run inside it. Hardware CAD (KiCad, `make -C hardware ...`) runs on the host. See [`hardware/AGENTS.md`](hardware/AGENTS.md).
- Pass `-j$(nproc)` to `make`.
- A compiler-not-found or path error right after switching environments usually means a stale CMake cache. Run `make clean` before investigating further.

## Testing

- Host tests use GoogleTest (`make test`), are board-free, and are the only thing CI runs.
- Every roadmap phase ends with a stated test gate. A phase isn't done until its gate is green.
- Anything that crosses a boundary (persisted preset format, calibration data, any wire protocol) needs round-trip tests before dependent work.
- For hardware-dependent behavior (audio quality, CV accuracy, 1 V/oct tracking, power draw, panel fit), state explicitly what was and wasn't verified on the bench. Record open bench checks in the roadmap's "Outstanding hardware verification" table.

## Review discipline

- Apply the decision filter in `docs/project-principles.md` to every significant review. Cite principle numbers and a concrete bug, risk or ownership conflict in the reviewed scope.
- Trace in this order: signal-path stability, rack survivability, ownership and cross-domain handoffs, hardware/firmware boundary, measurement evidence, roadmap alignment, then docs.
- Don't manufacture style findings or demand big-bang cleanups. Put existing debt in `docs/roadmap.md` under "Next steps and backlog".
- Don't invent a new principle during review. Propose an update to `docs/project-principles.md` instead.

## General discipline

- Prefer small, reviewable changes, and don't bundle unrelated refactors with feature work.
- Keep a change's docs and changelog entry in the same commit as the change.
- Don't duplicate pin tables, signal-level tables, panel coordinates or architecture diagrams. Link to the source of truth.
- When sources contradict each other, trust the canonical doc or code and flag the discrepancy instead of silently picking a side.
- End substantive responses by naming the open roadmap or backlog items most relevant to the work just done.
