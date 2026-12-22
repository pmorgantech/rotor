# Run on the host with KiCad installed: make -C hardware <target>
# KiCad CLI reference: https://docs.kicad.org/master/en/cli/cli.html
KICAD_CLI ?= kicad-cli
# Default to the first KiCad project in this directory.
PROJECT ?= $(basename $(firstword $(wildcard *.kicad_pro)))
BUILD_DIR ?= build
SCHEMATIC ?= $(PROJECT).kicad_sch
PCB ?= $(PROJECT).kicad_pcb

# Two-layer board default; include inner copper here for a multilayer design.
GERBER_LAYERS ?= F.Cu,B.Cu,F.Mask,B.Mask,F.SilkS,B.SilkS,Edge.Cuts

.DEFAULT_GOAL := help
# KiCad CLI processes share an instance lock; serialize even when given -j.
.NOTPARALLEL:
.PHONY: help all check erc drc gerbers docs pdf require-kicad require-project

help: ## Show targets and configuration
	@awk 'BEGIN {FS = ":.*## "} /^[a-z-]+:.*## / {printf "  %-16s %s\n", $$1, $$2}' $(MAKEFILE_LIST)
	@printf '\nRun on the host with KiCad installed.\n'
	@printf 'Project: %s\n' '$(if $(PROJECT),$(PROJECT),<none found>)'
	@printf 'Overrides: KICAD_CLI, PROJECT, SCHEMATIC, PCB, BUILD_DIR, GERBER_LAYERS\n'
	@printf 'Outputs: $(BUILD_DIR)/reports/, $(BUILD_DIR)/gerbers/, $(BUILD_DIR)/docs/\n'

all: check ## Run checks only; exports are opt-in

# Keep going to collect both reports even if one check fails.
check: ## Run ERC and DRC; fail if either check fails
	+$(MAKE) --no-print-directory -f "$(firstword $(MAKEFILE_LIST))" -k erc drc

require-kicad:
	@command -v "$(KICAD_CLI)" >/dev/null 2>&1 || { \
		printf '%s\n' 'KiCad CLI not found: $(KICAD_CLI). Install KiCad on the host or set KICAD_CLI.' >&2; \
		exit 127; \
	}

require-project:
	@test -n "$(PROJECT)" || { \
		printf '%s\n' 'No *.kicad_pro in hardware/. Create the KiCad project or set PROJECT=<name>.' >&2; \
		exit 2; \
	}

erc: | require-project require-kicad ## Check schematic; write reports/PROJECT-erc.rpt
	mkdir -p "$(BUILD_DIR)/reports"
	"$(KICAD_CLI)" sch erc --severity-all --exit-code-violations \
		--output "$(BUILD_DIR)/reports/$(PROJECT)-erc.rpt" "$(SCHEMATIC)"

# Refill for checking without saving or mutating the source PCB.
drc: | require-project require-kicad ## Check PCB and schematic parity; write reports/PROJECT-drc.rpt
	mkdir -p "$(BUILD_DIR)/reports"
	"$(KICAD_CLI)" pcb drc --severity-all --schematic-parity \
		--refill-zones --exit-code-violations \
		--output "$(BUILD_DIR)/reports/$(PROJECT)-drc.rpt" "$(PCB)"

# Both exports use the absolute origin. These are outputs, not a release gate.
gerbers: | require-project require-kicad ## Export Gerbers and Excellon drill files
	mkdir -p "$(BUILD_DIR)/gerbers"
	"$(KICAD_CLI)" pcb export gerbers --layers "$(GERBER_LAYERS)" --check-zones \
		--output "$(BUILD_DIR)/gerbers/" "$(PCB)"
	"$(KICAD_CLI)" pcb export drill --format excellon --drill-origin absolute \
		--excellon-units mm --output "$(BUILD_DIR)/gerbers/" "$(PCB)"

docs: pdf ## Export schematic documentation (PDF)

pdf: | require-project require-kicad ## Export all schematic sheets to docs/PROJECT.pdf
	mkdir -p "$(BUILD_DIR)/docs"
	"$(KICAD_CLI)" sch export pdf \
		--output "$(BUILD_DIR)/docs/$(PROJECT).pdf" "$(SCHEMATIC)"
