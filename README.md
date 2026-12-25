# Parallax

Parallax is the working name for Rotor, a 36 HP Eurorack oscillator with
two independent cursors in a shared wavetable bank. Listen to A and B
separately or use MAIN for cross-modulation, mixing and wavefolding.

![Parallax in the Contour layout and Tide colors](docs/panel/angle.jpg)

[Panel gallery and controls](docs/ui-design-constraints.md) · [Full-size print](docs/panel/print.pdf) · [Bench builds P0–P6](docs/prototype.md)

**Phase 0 · design and bootstrap.** First listen with the ESP32-P4 Core Dev Kit
and one stereo PCM5102. Add four XY pots before building the complete panel.
The mockups show the intended rack instrument. Bench verification is open.

## Map

| Path | Contents |
|---|---|
| [`AGENTS.md`](AGENTS.md) | Rules for coding agents and contributors. Start here. |
| [`CLAUDE.md`](CLAUDE.md) | Claude Code routing on top of `AGENTS.md` |
| [`docs/roadmap.md`](docs/roadmap.md) | Active phase, test gates, open decisions |
| [`docs/architecture.md`](docs/architecture.md) | Design source of truth |
| [`docs/project-principles.md`](docs/project-principles.md) | Numbered principles and the review decision filter |
| [`docs/ui-design-constraints.md`](docs/ui-design-constraints.md) | Panel, controls, indicators and interaction facts |
| [`docs/embedded-project-bootstrap-template.md`](docs/embedded-project-bootstrap-template.md) | Reference setup this repo was bootstrapped from |
| [`hardware/`](hardware/) | KiCad projects. See [`hardware/AGENTS.md`](hardware/AGENTS.md). |
| [`.agents/skills/`](.agents/skills/) | Project skills: `kicad`, `ui-ux` |

## First-time setup

Enable the tracked git hooks (they strip AI-attribution lines from commit messages):

```bash
git config core.hooksPath .githooks
```

## Hardware checks

On a host with KiCad installed:

```bash
make -C hardware help
make -C hardware check
```
