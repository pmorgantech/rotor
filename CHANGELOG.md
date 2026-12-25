# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and firmware follows
[Semantic Versioning](https://semver.org/). Hardware revisions are noted in
the entries that change them.

## [Unreleased]

### Added

- Parallax design target, mirrored 16-jack panel studies, printable front and
  P0–P6 bench plan with hardware verification gates. No board revision issued.

- Project bootstrap from `docs/embedded-project-bootstrap-template.md`: `AGENTS.md`, `CLAUDE.md`, `hardware/AGENTS.md`.
- Project skills in `.agents/skills/` (linked from `.claude/skills`): `kicad` (with electrical-review, Eurorack mechanical and validation references) and `ui-ux` (with front-panel and interaction references).
- Skeleton docs: project principles, roadmap (Phase 0), architecture, UI design constraints.
- `VERSION` (0.1.0) and a host-only `hardware/Makefile` for KiCad ERC/DRC and exports.
- Placeholder `firmware/` and `hardware/docs/datasheets/` directories; root and `hardware/` `.gitignore` files.
- `.claude/settings.json` disabling AI attribution in commits and PRs, per the `AGENTS.md` rule.
- `.githooks/commit-msg` hook that strips AI co-author and "Generated with" lines from commit messages.
