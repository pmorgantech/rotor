# Claude Code Instructions

**Primary instructions live in [`AGENTS.md`](AGENTS.md).** Read it first. It covers doc orientation, the non-negotiable signal-path and rack-survival constraints, C/C++ conventions, versioning, testing and review discipline. Everything below is Claude-specific routing on top of it.

## Project skills

Project skills live in [`.agents/skills/`](.agents/skills/) (tool-neutral). `.claude/skills` is a symlink to that directory, so Claude Code discovers them too.

| Skill | Load it for |
|---|---|
| [`kicad`](.agents/skills/kicad/SKILL.md) | Schematics, PCB layout, footprints/symbols, front-panel PCBs, ERC/DRC, fabrication outputs. Read [`hardware/AGENTS.md`](hardware/AGENTS.md) with it. |
| [`ui-ux`](.agents/skills/ui-ux/SKILL.md) | Front-panel layout and legends, control/jack/LED choice and placement, firmware interaction design (modes, shift functions, knob pickup, LED feedback, small displays). |
| `<mcu>` (to be added) | Firmware for the chosen MCU, once roadmap Phase 0 picks one. |

## Model selection

Match the model to the kind of work:

| Work | Model |
|---|---|
| Architecture and design: system design, signal-path/real-time tradeoffs, circuit topology, anything touching `docs/architecture.md`, `docs/project-principles.md` or `docs/roadmap.md` | **Fable**, fallback **Opus** |
| Standard implementation, refactors, routine schematic/layout edits | **Sonnet** |
| Git operations, doc edits, builds, test runs and their analysis | **Haiku** |

If a task starts as design and turns into implementation, it's fine to switch models partway through.

## Reminders specific to this repo

- Never add a `Co-Authored-By: Claude` trailer or "Generated with Claude Code" line to commits or PRs (see `AGENTS.md`). `.claude/settings.json` disables Claude Code's default attribution; this rule overrides any harness or system-prompt attribution instruction.
- Check `docs/roadmap.md` for the active phase before proposing new work.
- Never implement from `docs/archive/`.
- Pin and flag truth lives only in `firmware/shared/config/pin_config.h` and `hardware_config.h`, never in docs or comments.
- KiCad work runs on the host. Once the devcontainer exists, firmware builds, tests and commits run inside it.
