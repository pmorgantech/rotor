# eurorack_project

Template for a Eurorack microcontroller project, covering both hardware (KiCad) and firmware.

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
