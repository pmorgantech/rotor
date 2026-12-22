# Embedded Hardware Project Bootstrap Template (derived from WaveX)

Source: WaveX `develop` branch, read 2026-09-29. WaveX is a dual-MCU project (ESP32-P4 frontend plus Daisy Seed/STM32H750 backend). Names like `WAVEX-*` and `petem` are placeholders to rename. Items marked *(from notes)* come from saved session notes and were not verified in the files.

---

## 1. Repository layout

```
AGENTS.md              # primary agent instructions (tool-neutral)
CLAUDE.md              # thin: points at AGENTS.md, model routing, repo reminders
VERSION                # single semver source; CMake reads it, never hardcode
CHANGELOG.md           # Keep a Changelog; entry in the same commit as the change
Makefile               # the ONLY user-facing entry point
devcontainer.sh        # interactive shell in the toolchain container
.devcontainer/         # Dockerfile, devcontainer.json, udev rules, setup-usb.sh
.githooks/pre-commit   # blocks commits made outside the container
.pre-commit-config.yaml
.clang-format
.claude/settings.json  # hook wiring
.claude/hooks/         # guards + session-history scripts
.agents/skills/<platform>/SKILL.md   # per-MCU / per-library coding skills
docs/                  # roadmap, architecture, coding guides, flashing, logging, HIL
firmware/<mcuA>/  firmware/<mcuB>/  firmware/shared/
    shared/config/     # pin_config.h, hardware_config.h (only home of pin/flag truth)
    shared/<protocol>/ # wire contract, mirrored in docs, round-trip tested
    shared/debug/      # console_command.h (shared, host-tested debug parser)
    shared/tests/      # host GoogleTest suites
scripts/               # serial_ports.py, serial_log.py, flash helpers, benches
tests/hil/             # pytest hardware-in-the-loop suite
hardware/AGENTS.md     # separate agent rules for the PCB/KiCad tree
.github/workflows/ci.yml   # board-free `make test` only
```

## 2. Agent instructions

### `AGENTS.md` sections

1. **Orientation.** Read the roadmap first (current phase and test gate), then the architecture doc. Feature docs are as-built or target design. Never implement from `docs/archive/`. Pin and flag truth lives only in the config headers.
2. **Non-negotiable engineering constraints.** These are product-specific. WaveX uses "audio callback never blocks", "all bulk data movement is DMA-driven", and "wire contract is centralized". Write the new product's equivalents.
3. **Performance discipline.** State which code path is hard real-time, and require a measurement (for example the DWT cycle counter) before claiming a win.
4. **Language conventions.**
   - Exceptions and RTTI off.
   - No heap in ISRs or the hot path.
   - No heavyweight STL on device.
   - C++ standard pinned to what the toolchain accepts.
   - Style comes from `.clang-format`, enforced by pre-commit.
5. **Versioning and changelog.**
   - One `VERSION` file shared by all firmware.
   - Semver, with breaking changes bumping MINOR before 1.0.
   - The wire `PROTOCOL_VERSION` is a separate concern.
   - Version bumps are their own deliberate step.
6. **Building and the devcontainer.**
   - Always build through the container.
   - Mount the repo at a fixed path, `/workspaces/<Name>`.
   - `source <sdk>/export.sh` in raw `docker run`.
   - Pass `-j$(nproc)` to make.
   - A compiler-not-found error usually means a stale cache: run `make clean` or `idf.py fullclean`.
7. **Testing.**
   - Host tests use GoogleTest.
   - Each roadmap phase ends with a test gate.
   - New wire messages need round-trip tests before dependent work.
   - Say explicitly what was and wasn't verified on hardware.
8. **General discipline.** Small reviewable changes. Never duplicate pin tables, wire tables or diagrams; link to the source of truth. Flag contradictions rather than silently picking a side.

### `CLAUDE.md` (thin)

- Points to `AGENTS.md` as the primary source.
- Model-routing table:
  - Architecture and design: strongest model.
  - Standard implementation and refactors: mid-tier model.
  - Git ops, doc edits, builds and test analysis: cheapest model.
- Repo reminders: check the roadmap phase before proposing work, never use `docs/archive/`, and keep pin truth in the config headers only.

### Required docs

| Doc | Purpose |
|---|---|
| `docs/roadmap.md` | Phases with test gates, an "Outstanding hardware verification" table, and a "Next steps and backlog" section. Deferrals and unmeasured assumptions go here, not only in commit messages. |
| `docs/architecture.md` | Single source of design truth. Each section is labeled as-built or target. |
| `docs/project-principles.md` | Numbered architectural constitution; skills cite the numbers. |
| `docs/<mcu>_coding_guide.md` | One per MCU. The review-gate section is the checklist for reviews. |
| `docs/flashing.md` | Build, flash and troubleshooting (see section 7). |
| `docs/logging.md` | Logging model and runtime tuning. |
| `docs/features/debug-harness-and-hil.md` | HIL design and as-built record. |
| `docs/testing_guide.md`, `docs/performance_monitoring.md` | Test and profiling guides. |

## 3. Skills

Project skills live in `.agents/skills/<name>/SKILL.md`. WaveX has `daisy`, `esp32p4`, `lvgl9` and `kicad`.

Frontmatter:
```yaml
---
name: <platform>
description: Design, implement, or review <platform> code with <key constraints>.
---
```

Body structure (keep it short, point at docs rather than duplicating them):
1. "Use this skill for any code that runs on X."
2. "Before deciding, read `docs/project-principles.md` and `docs/<platform>_coding_guide.md` in full."
3. A bullet list of platform principles: ISR rules, DMA and cache rules, memory placement, synchronization, and what needs measurement.
4. A **Review gate**:
   - Cite principle numbers.
   - Name the concrete failure mode for each finding.
   - Check that the real-time path can't be disturbed by UI, storage, logging or transport.
   - Check one owner and one writer per piece of state, bounded queues, and explicit buffer lifetimes.
   - Prefer vendor or project facilities over custom code.
   - Require measurements for performance claims.

General-purpose skills (`git-tools`, `makefile-writer`, `pre-commit-setup`, `project-init`, and so on) live in the user's `~/.claude/skills`, not in the repo.

## 4. Claude hooks (`.claude/settings.json`)

| Event | Hook | Behavior |
|---|---|---|
| PreToolUse (Bash) | `devcontainer-build-guard.sh` | Returns `permissionDecision: ask` for host commands matching the toolchain (`idf.py`, `arm-none-eabi-*`, `make all\|<mcu>\|test`). Skips the check inside a container (`/.dockerenv`) or when the command already contains `docker run`, `docker exec` or `devcontainer.sh`. |
| PreToolUse (Bash) | `no-ai-trailer-guard.sh` | Denies `git commit` commands containing a `Co-Authored-By: Claude/Anthropic` trailer. Optional; drop it if the new project wants the trailer. |
| PostToolUse (Edit, Write) | Prompt hook on `docs/**` | A Haiku prompt checks whether the edit puts a pin number, bus assignment or hardware-flag value in prose instead of citing the header. |
| PostToolUse (Edit, Write) | Prompt hook on the real-time source directory | A Haiku prompt checks for allocation, blocking I/O or logging on the hot path. |
| SessionEnd | `session-history.sh` | Condenses the transcript with `jq`, summarizes it with `claude -p`, and appends to `docs/history/YYYYMMDD.md`. |

The prompt hooks use `continueOnBlock: true`, so they are advisory.

Session-history details:
- It resolves the main checkout via `git worktree list`, so history survives worktree deletion.
- It keeps a processed-session state file under `.claude/hooks/.state/`.
- It clips the transcript (100 KB total, 4000 characters per message).
- It sets `PATH` to include `~/.local/bin` because cron lacks it.
- SessionEnd only fires on a graceful exit. A cron sweep (`session-history-sweep.sh`) and backfill scripts (`backfill-from-git-log.sh`, `backfill-from-codex.sh`) cover the rest.

`.claude/settings.local.json` holds per-user permission allowlists and is not shared config.

## 5. Devcontainer and commit gating

**Dockerfile**
- Base is the vendor SDK image (`espressif/idf:release-v5.5`).
- Add the ARM toolchain, cmake, ninja, openocd, dfu-util, stlink-tools, gdb-multiarch, esptool and pyserial.
- Add the vendor libraries and udev rules (`99-esp32.rules`, `49-daisy.rules`).
- Create a non-root uid 1000 user in `plugdev` and `dialout`, so bind-mounted build output belongs to the host user.
- Bake in an env flag such as `WAVEX_DEVCONTAINER=1`.
- Set `USER` and `WORKDIR` at the end.

**`devcontainer.sh`**
```bash
docker run --rm -it --privileged \
  --device=/dev/bus/usb --volume=/dev:/dev \
  --group-add=plugdev --group-add=dialout \
  -v "$PWD":/workspaces/<Name> \
  -v "$HOME/.gitconfig":/home/<user>/.gitconfig:ro \
  -v <name>-precommit-cache:/home/<user>/.cache/pre-commit \
  -w /workspaces/<Name> <image>:latest \
  bash -c 'source /opt/esp/idf/export.sh >/dev/null 2>&1; \
           git config core.hooksPath .githooks; exec bash'
```

**`devcontainer.json`** uses the same `runArgs`, the VS Code extensions (cpptools, cmake-tools, esp-idf, cortex-debug), `remoteUser`, and a `postCreateCommand` that sources the SDK env from `.bashrc`.

**`.githooks/pre-commit`**
- It refuses unless the container env flag is set.
- It then runs `exec pre-commit run`.
- An escape hatch, `WAVEX_ALLOW_HOST_COMMIT=1`, skips all checks.
- Do not run `pre-commit install`. It refuses when `core.hooksPath` is set.

**`.pre-commit-config.yaml`**
- Standard hooks: clang-format (excluding vendored `libs/` and `managed_components/`), black, isort (black profile), flake8, prettier for YAML, trailing whitespace, end-of-file fixer, check-yaml, check-merge-conflict and check-added-large-files.
- Local hooks that run `make <mcu>` and `make test-*` when the matching paths change.
- All local hooks use `pass_filenames: false` and `require_serial: true`.

**Submodules.** Vendor libraries live in `firmware/<mcu>/libs/`. `make setup` runs `git submodule update --init --recursive`. Do this in any fresh worktree before building or testing.

**CI.** `.github/workflows/ci.yml` runs board-free `make test` only. HIL is never in CI.

**Commit-flow gotchas** *(from notes)*
- The pre-commit hooks auto-fix files and then abort the commit. Re-stage and retry, and read failures from the top of the output.
- Use `git commit -F <file>`, and don't pipe the commit output to `head` (SIGPIPE kills the hook run).
- In a worktree, `.git` is a file with an absolute host path. Mount the repo at its host path as well as at `/workspaces/<Name>`.
- Rebase and cherry-pick skip the hooks. Validate afterwards with `pre-commit run --from-ref develop --to-ref HEAD` in the container.
- Concurrent sessions share the tree. Stage explicit paths and never `git add -A`.

## 6. Makefile targets

Run everything through `make`, with `-j$(nproc)`.

| Group | Targets |
|---|---|
| Build | `all`, `<mcu>`, `<mcu>-clean`, `clean`, `size`, `perf-eval`, `release`, `check-release-clean`, `check-profiles`, `info`, `setup` |
| Host tests | `test` (board-free, CI-safe), `test-shared`, `test-<mcu>`, `test-asan`, `test-clean` |
| Bench tests | `test-hil` |
| Flash | `<mcu>-flash`, `<mcu>-app-flash`, `<mcu>-reset`, `<mcu>-monitor`, `<mcu>-flash-monitor`, `flash-all`, `flash-fast` |
| Debug (SWD) | `<mcu>-debug` (build, SRAM load, run), `-debug-build`, `-debug-server`, `-debug-load` |
| Logs | `start-logs`, `stop-logs` (aliases `logs-start`, `logs-stop`) |
| Extras | `ai-graph*` (graphify), alternative cmake/ninja targets |

**Release hygiene.** `check-release-clean` runs `strings` on the release ELFs and fails if any debug token (`WAVEX-LOG`, `WAVEX-DBG`, `WAVEX-SCREENSHOT`) is present. A build that merely succeeds doesn't prove the harness is gone.

**Build profiles.** Debug and release are separate build directories (`build/`, `build-debug/`, `build-release/`), all gitignored via `build*/`. A `daisy-stageb`-style target compiles an alternate hardware flag set into its own directory.

## 7. Flash and debug mechanisms

### Port resolution by USB VID:PID

`scripts/serial_ports.py` is stdlib-only and works on the host and in the container.
- It has a table of names mapped to VID:PID, with a tuple allowed for a device that has several PIDs.
- `serial_ports.py <name>` prints the tty path.
- `--present <name>` exits 0 or non-zero, and also covers non-tty devices such as DFU mode and ST-Link probes.
- `ESP32_PORT=/dev/ttyACMn` overrides the resolution.

Do this because `/dev/ttyACMn` numbering is unstable. The Daisy re-enumerates on every reset or DFU cycle and can claim ACM0.

### Flash paths

| Path | Use | Cost |
|---|---|---|
| Native USB-JTAG to the ESP32 | Preferred and fastest, no firmware involvement | about 6 s for a 1 MB app |
| UART bridge (CH343) | Fallback and ROM recovery | about 10 s at 2 Mbaud |
| Daisy DFU to QSPI (`dfu-util -d 0483:df11 -s 0x90040000:leave`) | Persistent | about 20 s |
| `daisy-flash-auto` | Touchless: a script sends `WAVEX-ENTER-DFU` over CDC | about 20 s |
| SWD SRAM load (`daisy-debug`, ST-Link + OpenOCD + gdb-multiarch) | Volatile, edit/test loop | about 3 s |

- **`flash-all`:** stops the loggers, runs both persistent flashes concurrently, restarts the loggers, and fails per board.
- **`flash-fast`:** the ESP32 app partition only (esptool called directly with the build's `flash_app_args`, skipping `idf.py` startup), concurrently with the Daisy SRAM load. The two paths share no USB device.
- **Keep the ENTER-DFU token outside the debug flag.** It survives into release builds because it is the only reflash path that doesn't need someone holding BOOT and RESET. The script should send a trailing newline, but the firmware must not depend on one.

### Serial logging

`scripts/serial_log.py` replaces minicom so ports stay scriptable.
- It streams a port (by `--port` or `--vid/--pid`) to `logs/<board>.log`.
- It reconnects automatically when a board resets or re-enumerates.
- `--pidfile` lets other tools pause it.

`make start-logs` rotates old logs (`LOG_KEEP=4`) and starts one logger per board. `make stop-logs` kills them by PID file.

`scripts/with_serial_logger_paused.py --pidfile ... -- <cmd>` wraps flash commands so the logger doesn't hold the port.

### SWD preflight

- Confirm an ST-Link is present (`serial_ports.py --present stlink`) before building.
- `daisy-debug-load` fails fast if nothing is listening on the GDB port.
- Detect OpenOCD's `target ... examination failed` and abort.

### Memory profiles

- The persistent build is `-O2`, with code in memory-mapped QSPI.
- The SRAM debug build is `-O0` for stepping, with code in SRAM. Vendor archives are built `-Os` there so the image fits.
- Timing and headroom claims must be made on the persistent profile.

### Troubleshooting entries (copy into `docs/flashing.md`)

- **ESP32 stuck in download mode** (`rst:0x17 ... boot:0x307 (DOWNLOAD...)`, "waiting for download"):
  - Cause: an esptool session over the bridge aborted mid-way, usually because a logger was also reading the port. That left DTR/RTS holding the BOOT strap.
  - Fix: `make esp32-reset`. It stops the loggers, runs one complete esptool `chip_id` session over the bridge, then restarts the loggers.
  - A port showing up doesn't prove the app is running, because the ROM serves the JTAG port in download mode too. Check the console or the boot-mode line.
- **Board not found:** reconnect, run `ls /dev/ttyACM* /dev/ttyUSB*`, ask the resolver directly, and force `ESP32_PORT=`.
- **Visible on the host but not in the container:** reconnect the device and restart the container.
- **`dfu-util` can't find the Daisy:** repeat the BOOT plus reset sequence. If the command is missing, you are not in the container.
- **Stale CMake cache** (compiler not found or a path error): caused by a different mount path or toolchain version. Run `make clean` or `idf.py fullclean`.
- **Macro overrides via compiler flags:** use explicit CMake settings in a fresh build directory. The ESP-IDF build discarded shell `CXXFLAGS`, and edited response files didn't trigger rebuilds.
- **Transport experiments (UART vs SPI):** keep known-good binaries and independent recovery paths, rebuild and flash both boards, and verify startup banners on both.

## 8. Logging model (`docs/logging.md`)

- One X-macro module table (`WAVEX_LOG_MODULE_LIST`) in `shared/config/logging_config.h`.
- Call sites use `LOGE/W/I/D/T(MODULE, fmt, ...)`.
- Two gates apply: a compile-time ceiling per module, and a runtime level byte per module.
- Runtime tuning uses one shared, host-tested grammar: `WAVEX-LOG <MODULE|*> <OFF|ERROR|...|TRACE|0-5>` and `WAVEX-LOG ?` to list levels.
- Emission is per platform: `ESP_LOG` over native USB, a non-blocking log ring on the RT MCU, and `printf` in host tests.
- The hot-path logging flag is independent of the debug profile and off by default.
- ISR log calls are rejected before formatting and counted.

## 9. HIL harness

### Command grammar

```
WAVEX-DBG <seq> <verb> [args...]        # host -> board
WAVEX-DBG: <seq> OK [key=value ...]     # board -> host
WAVEX-DBG: <seq> ERR <reason>           # board -> host
```

- The host chooses `<seq>`, and the board echoes it.
- The host never sleeps and hopes. It waits for the ack carrying its own sequence number.
- A dropped command returns `ERR busy`, so a test fails honestly instead of flaking later.
- One shared header (`shared/debug/console_command.h`) holds the line reader, parser, reply builders and hex helpers, with host tests. Neither board owns the grammar, so it can't drift.
- The marker is matched anywhere in the line, because the first line after a port reopens can carry bytes already in flight.
- Legacy seq-less commands keep working.
- `ERR toolong` is returned for over-length input, never a silent truncation.

### Injection principle

Inject at the boundary where the real driver hands off to the application, never one layer above.
- A harness verb that calls `navigator.push(SomePage)` proves the page renders, not that you can reach it.
- Keys and encoders: post into the input dispatcher queue (the same entry point the keypad task uses).
- Touch: register a second LVGL pointer indev whose `read_cb` drains a queue. A tap must hold PRESSED for several read cycles, and `TOUCH DOWN/MOVE/UP` must be separately addressable for drags.
- Backend messages: call the transport-agnostic message handler directly. This tests the backend without the frontend in the loop, and allows malformed-packet fault injection.
- Set-up verbs (`HOME`, `TRACK`, `PAGE ...`) sit one layer above injection on purpose, so a Load test isn't also a scrolling test.

### Observability: `STATE`, not log scraping

- `STATE` returns a flat `key=value` line (page, depth, softkeys and their button centres, dropped counters, counters).
- It is extensible per page. Each page can append its own pairs and implement its own `PAGE` verb.
- Threading: touching LVGL-owned state happens only in the UI task. The console task raises a request, the UI task fills the buffer under the LVGL lock, and the console task prints it.
- The RT MCU answers `STATE` from its main loop, never from the audio callback or an ISR.
- Screenshots complement `STATE`. Use `STATE` for assertions and screenshots for post-failure diagnosis.

### Real-time discipline

- The USB ISR copies bytes into a fixed buffer and publishes with a release-store. No parsing or logging happens in the ISR.
- Parsing and dispatch run in the main loop.
- If injection outpaces the drain, commands are dropped and counted, never blocked on.

### Compile-out

- One flag (`WAVEX_DEBUG_HARNESS_ENABLED`) gates the line reader, the injectors, the synthetic indev and the `STATE` formatter. It defaults from the debug-build master flag and can be overridden individually.
- The CI proof is `strings` finding no debug token in release images.

### Suite (`tests/hil/`)

- `wavex_target.py` is the driver. Every call is ack-synchronous. It offers `send`, `key`, `enc`, `state`, `wait_state(**expected)`, `home` and `screenshot`.
- `conftest.py` provides session fixtures per board and a per-run transcript at `logs/hil-<stamp>.log`.
- Markers: `esp32`, `daisy`, `both`, `sdcard`, `slow`. Soak tests need `--hil-slow`.
- Asset paths (sample WAV, SFZ) are pytest options with environment-variable defaults.
- An `at_home` fixture starts and ends every UI test on the root page.
- Everything skips silently when no board is enumerated. A laptop run is a no-op, not a failure.
- **Transport (as built):** the driver writes commands to the port without claiming it, and reads replies by tailing the serial logger's log file (following rotation). That keeps the loggers running, and every harness line also lands in `logs/<board>.log`.
- `Target.probe()` requires a PING ack and the log file to move, which detects stale loggers.

### Running it

```
make test-hil                          # from the devcontainer, both boards attached
make test-hil HIL_ARGS="-k load --hil-slow"
```

- The target checks that a board is enumerated (else it exits 0) and starts the loggers if they aren't running.
- It runs `/usr/bin/python3 -m pytest tests/hil -v` because the IDF venv has no pytest.
- It needs `devcontainer.sh` (USB passthrough and groups), not the bare `docker run` one-liner.
- It is a bench command that gates a phase, not a commit, and it doesn't run in CI.
- To triage a red suite *(from notes)*: a stale recorder take can flood the link, and the Daisy's dropped-SDIO state needs a reset via OpenOCD.

### What HIL cannot test

- The input drivers themselves (keypad decode, touch coordinates, debounce), which sit upstream of the injection point.
- Anything audible.
- Human-rate timing. Injection is faster than a person, so it finds races but can invent ones that don't occur in the field.

### What it found on its first run

Three bugs that host tests could not see: Back acting as Select, a rebooted peer wedging the link, and a stale binding cache. This is a good argument for building the harness early.

## 10. Bootstrap order for a new project

1. **Scaffolding:**
   - `AGENTS.md`, thin `CLAUDE.md`, `VERSION`, `CHANGELOG.md`, `.clang-format`, `.gitignore` (with `build*/`).
   - `docs/roadmap.md` with phases and gates, `docs/architecture.md`, `docs/project-principles.md`.
   - `firmware/<mcu>/`, `firmware/shared/config/{pin_config.h,hardware_config.h}`, `hardware/AGENTS.md`.
2. **Container:**
   - Dockerfile from the new vendor SDK image, with a non-root uid 1000 user, udev rules and the env flag.
   - `devcontainer.sh`, `.devcontainer/devcontainer.json`, and `.githooks/pre-commit`.
3. **Make and pre-commit:**
   - `.pre-commit-config.yaml` and a Makefile with `all`, `test`, `setup`, `info` and the build targets.
   - Add the flash and log targets once the port resolver exists.
4. **Port tooling:** `scripts/serial_ports.py` (VID:PID table for the new boards), `serial_log.py`, `with_serial_logger_paused.py`, and the `start-logs`/`stop-logs` targets.
5. **Logging:** the shared X-macro logging model plus the `LOG` runtime command.
6. **Harness:** the shared `console_command.h` with host tests. Add `PING` and `STATE` first, then input injection for the new display and controls. Then `tests/hil/` with `conftest.py` and the driver, and `make test-hil`.
7. **Docs:** `flashing.md` with the troubleshooting list above, `logging.md`, the HIL doc, and a coding guide per MCU.
8. **Skills:** `.agents/skills/<mcu>/SKILL.md` for each MCU and for the display library.
9. **Claude config:** `.claude/settings.json` with the devcontainer guard, the doc-edit and hot-path prompt hooks, and optionally the trailer guard and session-history.
10. **Release hygiene:** `check-release-clean` with your own debug tokens, and `check-profiles`.

## 11. Things to decide for the new project

- Which path is the hard real-time one, and what does a hook watch for there?
- What are the flash transports and their VID:PIDs (add them to the resolver)?
- Do you want a volatile fast-load path (SWD to SRAM), and does the MCU have room for one?
- What is the injection boundary for the new display and input hardware?
- Does the new project keep the no-AI-trailer rule?
- Who owns `develop` versus `main`, and what is the branch policy? WaveX works on `develop`, never on `main` *(from notes)*.
