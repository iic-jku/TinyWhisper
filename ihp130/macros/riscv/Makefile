# SPDX-FileCopyrightText: 2025-2026 The TinyWhisper Team
# SPDX-License-Identifier: Apache-2.0 WITH SHL-2.1

MAKEFILE_DIR := $(shell dirname $(realpath $(firstword $(MAKEFILE_LIST))))

RUN_TAG = $(shell ls -1 $(LIBRELANE_DIR)/runs 2>/dev/null | tail -n 1)

# Variables
TOP = riscv_top

.DEFAULT_GOAL := help

# PDK Guard
# Override with: make <target> REQUIRED_PDK=<pdk>, an empty value skips the check
REQUIRED_PDK ?= ihp-sg13g2

# Goals that do not read the PDK
PDK_FREE_GOALS = help clean

ifneq ($(REQUIRED_PDK),)
ifneq ($(filter-out $(PDK_FREE_GOALS),$(or $(MAKECMDGOALS),$(.DEFAULT_GOAL))),)
ifneq ($(PDK),$(REQUIRED_PDK))
$(error PDK is "$(PDK)", but this macro needs "$(REQUIRED_PDK)". Run `sak-pdk $(REQUIRED_PDK)` in this shell and retry, or pass REQUIRED_PDK= to skip this check)
endif
endif
endif
# ================================================================================================


# Cell name for verification targets (default: top-level cell)
# Override with: make <target> CELL=<cellname>
CELL ?= $(TOP)

# PEX mode (1 = C-decoupled, 2 = C-coupled, 3 = full-RC)
# Override with: make <target> EXT_MODE=<1|2|3>
EXT_MODE ?= 3

# Port net that klayout-pex ties the substrate port sub! of the kpex 2.5D netlist to (sak-pex.sh -g), as Magic ties the substrate to VSS. Empty keeps sub! as a port, which <CELL>_pex.sym does not have.
# Override with: make klayout-pex PEX_SUB_NET=<net>
PEX_SUB_NET ?= VSS

# Reduction of the full-RC netlist of klayout-pex (sak-pex.sh -R, only used in EXT_MODE=3; default: ticer): none, floating (merges the floating islands and removes the capacitor-only nodes) or ticer (floating plus TICER node elimination). TICER leaves fewer elements and a faster simulation, and ngspice with KLU can lose the operating point of an unreduced RC netlist (resistors below 1 mOhm).
# Override with: make klayout-pex KPEX_REDUCE=<none|floating|ticer>
KPEX_REDUCE ?= ticer

# capacitance threshold of magic-pex in fF, smaller capacitors are left out of the netlist (sak-pex.sh -c, used in every EXT_MODE, default: 0.01 = 10 aF)
# Override with: make <target> CTHRESH=<fF>
CTHRESH ?= 0.01

# full-RC extresist threshold in mOhm (sak-pex.sh -t, only used in EXT_MODE=3; default: 10000 = 10 Ohm)
# Override with: make <target> THRESHOLD=<mOhm>
THRESHOLD ?= 10000

# full-RC extresist minres in mOhm (sak-pex.sh -r, only used in EXT_MODE=3; default: 1000 = 1 Ohm)
# Override with: make <target> MINRES=<mOhm>
MINRES ?= 1000

# full-RC extresist mindelay in ps (sak-pex.sh -y, only used in EXT_MODE=3; default: 1; 0 = gate by resistance)
# Override with: make <target> MINDELAY=<ps>
MINDELAY ?= 1

# Floating-point precision (significant digits) for xschem's ev function
# Override with: make <target> EV_PRECISION=<digits>
EV_PRECISION ?= 5

# Set the waveform viewer GTKWave or Surfer (default: gtkwave)
# Override with: make <target> WAVEFORM_VIEWER=<gtkwave|surfer>
WAVEFORM_VIEWER ?= gtkwave

# Target of the dsmod cocotb Makefile that sim-rtl-cocotb runs for CELL=dsmod
# all      = baseline configuration only (DSMOD_ORDER=2, DSMOD_OSR=64), minutes
# all_runs = full order/OSR sweep, regenerates every committed figure, hours
# Override with: make <target> DSMOD_TARGET=<all|all_runs>
DSMOD_TARGET ?= all

# Same for sim-all, and therefore for all, which regenerates the complete figure set
# Override with: make <target> DSMOD_TARGET_SIM_ALL=<all|all_runs>
DSMOD_TARGET_SIM_ALL ?= all_runs

# Gate-level netlist that lec proves equivalent to the RTL (default: the committed final netlist)
# Override with: make lec LEC_NETLIST=<netlist>
LEC_NETLIST ?= final/nl/$(TOP).nl.v

# Time limit of lec per partition in seconds, a partition that runs into it counts as not proved
# Override with: make lec LEC_TIMEOUT=<seconds>
LEC_TIMEOUT ?= 300

# Time limit in seconds of the second strategy, which lec runs only on the partitions the first left unproved
# Override with: make lec LEC_SCORR_TIMEOUT=<seconds>
LEC_SCORR_TIMEOUT ?= 3600

# Partitions lec proves in parallel
# Override with: make lec LEC_JOBS=<n>
LEC_JOBS ?= 4

# Extra options for the sak-open.py file browser (e.g. --all to include build outputs)
# Override with: make open OPEN_ARGS=<options>
OPEN_ARGS ?=

# Folder structure
COCOTB_DIR      := testbenches/cocotb
VERILOG_TB_DIR 	:= testbenches/verilog
XSCHEM_TB_DIR  	:= testbenches/xschem
XSCHEM_SCH_DIR  := schematic/xschem
SCRIPTS_DIR   	:= scripts
RENDER_IMG_DIR 	:= render/img
REPORT_DIR     	:= verification
SRC_DIR 		:= rtl
NET_NL_DIR    	:= netlist/nl
NET_PNL_DIR  	:= netlist/pnl
NET_SPICE_DIR 	:= netlist/spice
XSPICE_DIR  	:= netlist/xspice
NET_PEX_DIR   	:= netlist/pex
LIBRELANE_DIR 	:= flow/librelane
FLOW_FINAL_DIR 	:= flow/final
FINAL_DIR      	:= final
LAY_DIR        	:= final/gds
CURRENT_DIR    	:= final/current
CURRENT_BUDGET_DIR	:= flow/current_density
VIA_RPT_DIR    	:= verification/via_redundancy
CURRENT_RPT_DIR	:= verification/current_density

# Variables for simulation and linting targets
# constants.sv defines the shared opcode/funct localparams and must compile before any module that uses them,
# so it is always prepended in MODULES_SIM and in the single-cell branches below.
MODULES_SYNTH := \
	$(SRC_DIR)/uart_tx.v \
	$(SRC_DIR)/uart_rx.v \
	$(SRC_DIR)/i2c_master.sv \
	$(SRC_DIR)/i2c_master_mc.sv \
	$(SRC_DIR)/spi_master.sv \
	$(SRC_DIR)/dsmod.v \
	$(SRC_DIR)/cordic_slice.v \
	$(SRC_DIR)/cordic_iterative.v \
	$(SRC_DIR)/lo_gen.v \
	$(SRC_DIR)/freq_generator.sv \
	$(SRC_DIR)/memory.sv \
	$(SRC_DIR)/regs.sv \
	$(SRC_DIR)/alu.sv \
	$(SRC_DIR)/control.sv \
	$(SRC_DIR)/instructioncounter.sv \
	$(SRC_DIR)/csr.sv \
	$(SRC_DIR)/imm_gen.sv \
	$(SRC_DIR)/riscv_top.sv

MODULES_SIM :=  \
	$(SRC_DIR)/constants.sv \
	$(MODULES_SYNTH) \
	$(SRC_DIR)/sram_sim.sv

# Source files for sim-rtl-verilog: auto-selects MODULES_SIM when CELL == TOP, single-file (auto-detecting .sv/.v) otherwise
_SIM_SRCS = $(if $(filter $(CELL),$(TOP)),$(MODULES_SIM),$(or $(wildcard $(SRC_DIR)/$(CELL).sv),$(SRC_DIR)/$(CELL).v))

# Source files for lint-verilog: constants + all synthesis sources for TOP, constants.sv + single-file (auto-detecting .sv/.v) otherwise
_LINT_SRCS = $(if $(filter $(CELL),$(TOP)),$(SRC_DIR)/constants.sv $(MODULES_SYNTH),$(SRC_DIR)/constants.sv $(or $(wildcard $(SRC_DIR)/$(CELL).sv),$(SRC_DIR)/$(CELL).v))

# Testbench extension: prefers <CELL>_tb.sv, falls back to <CELL>_tb.v (dot is added at use site)
_TB_EXT = $(if $(wildcard $(VERILOG_TB_DIR)/$(CELL)/$(CELL)_tb.sv),sv,v)

# Waveform of a cocotb run: Icarus Verilog writes sim_build/<CELL>.fst, Verilator sim_build/dump.fst
_COCOTB_FST = $(COCOTB_DIR)/$(CELL)/sim_build/$(if $(filter verilator,$(SIM)),dump,$(CELL)).fst


# Help Target
help: ## Show this help message
	@echo 'Usage: make <target> [CELL=<cellname>] [EXT_MODE=<1|2|3>] [KPEX_REDUCE=<none|floating|ticer>] [PEX_SUB_NET=<net>] [CTHRESH=<fF>] [THRESHOLD=<mOhm>] [MINRES=<mOhm>] [MINDELAY=<ps>] [WAVEFORM_VIEWER=<gtkwave|surfer>] [SIM=<icarus|verilator>] [GL_TESTS=<regex>] [SDF_CORNER=<corner>] [SDF_TRIPLE=<min|typ|max>] [TB=<testbenchname>] [DSMOD_TARGET=<all|all_runs>] [DSMOD_TARGET_SIM_ALL=<all|all_runs>] [OPEN_ARGS=<options>] [FORCE=1]'
	@echo ''
	@echo 'Available targets:'
	@grep -E '^[a-zA-Z0-9_.-]+:.*## .*$$' $(MAKEFILE_LIST) | awk 'BEGIN {FS = ":.*## "}; {printf "  %-20s %s\n", $$1, $$2}'
	@echo ''
	@echo 'CELL defaults to $(TOP). Override to lint or simulate subcells.'
	@echo 'EXT_MODE defaults to 3 (full-RC). 1=C-decoupled, 2=C-coupled.'
	@echo 'CTHRESH is the capacitance threshold of magic-pex in fF in every EXT_MODE, smaller capacitors are left out of the netlist (default 0.01 = 10 aF).'
	@echo 'THRESHOLD/MINRES/MINDELAY are full-RC (EXT_MODE=3) extresist settings for magic-pex (defaults 10000 mOhm / 1000 mOhm / 1 ps).'
	@echo 'PEX_SUB_NET defaults to VSS. The port net that klayout-pex ties the substrate port sub! of the kpex 2.5D netlist to (empty keeps sub! as a port).'
	@echo 'KPEX_REDUCE defaults to ticer. Sets the RC network reduction of klayout-pex in EXT_MODE=3 (none|floating|ticer).'
	@echo 'WAVEFORM_VIEWER defaults to gtkwave. Use surfer to launch Surfer instead.'
	@echo 'SIM selects the simulator of sim-rtl-cocotb, icarus (default) or verilator, and the waveform that sim-view-cocotb opens. The gate-level runs need icarus.'
	@echo 'GL_TESTS selects the cocotb tests of sim-gl-cocotb and sim-gl-sdf-cocotb by a regular expression (default: $(GL_TESTS)).'
	@echo 'SDF_CORNER selects the LibreLane corner of the SDF file for sim-gl-sdf-cocotb (default: $(SDF_CORNER)).'
	@echo 'SDF_TRIPLE selects the min, typ or max value of each SDF delay for sim-gl-sdf-cocotb (default: typ).'
	@echo 'TB selects the Xschem testbench for sim-gl-xschem (default: <CELL>_tb_tran).'
	@echo 'DSMOD_TARGET selects the dsmod cocotb target for sim-rtl-cocotb CELL=dsmod (default all = baseline ORDER=2/OSR=64).'
	@echo 'DSMOD_TARGET_SIM_ALL is the same for sim-all and all (default all_runs = every order/OSR figure, takes hours).'
	@echo 'OPEN_ARGS passes extra options to sak-open.py for the open target (e.g. --all).'
	@echo 'LEC_NETLIST selects the netlist for lec (default: final/nl/$(TOP).nl.v).'
	@echo 'LEC_TIMEOUT sets the time limit of lec per partition in seconds (default: 300).'
	@echo 'LEC_SCORR_TIMEOUT sets the time limit of the slower second strategy of lec in seconds (default: 3600).'
	@echo 'LEC_JOBS sets the partitions lec proves in parallel (default: 4).'
	@echo 'FORCE=1 lets symbol-gl overwrite an existing symbol instead of refusing.'
	@echo 'REQUIRED_PDK defaults to $(REQUIRED_PDK). Every target except help and clean aborts if $$PDK differs.'
.PHONY: help
# ================================================================================================


# Open Target
open: ## Open the design files of this folder in the sak-open.py file browser (needs the VNC/X11 desktop)
	sak-open.py $(OPEN_ARGS) .
.PHONY: open
# ================================================================================================


# Linter Targets
lint-verilog: ## Lint Verilog source files with Verilator (usage: make lint-verilog [CELL=<cellname>])
	verilator --lint-only -I"$(SRC_DIR)" $(_LINT_SRCS)
.PHONY: lint-verilog

lint-verilog-all: ## Lint all Verilog source files (dsmod, cordic_iterative, lo_gen, riscv_top)
	$(MAKE) lint-verilog CELL=dsmod
	$(MAKE) lint-verilog CELL=cordic_iterative
	$(MAKE) lint-verilog CELL=lo_gen
	$(MAKE) lint-verilog
.PHONY: lint-verilog-all
# ================================================================================================


# Simulation Targets
# The riscv testbenches are organized in per-cell subfolders: testbenches/verilog/<cell>/ and testbenches/cocotb/<cell>/.
# Testbench for the Xschem simulation targets (default: <CELL>_tb_tran)
# Override with: make <target> TB=<testbenchname>
TB ?= $(CELL)_tb_tran
# cocotb tests of the gate-level simulations, a regular expression (default: the Fibonacci program, all eight tests take 1 h 51 min on a laptop)
# Override with: make <target> GL_TESTS=<regex>
GL_TESTS ?= test_cpu_fibonacci_fast
# LibreLane corner of the SDF file for sim-gl-sdf-cocotb (default: DEFAULT_CORNER of flow/librelane/config.yaml)
# Override with: make sim-gl-sdf-cocotb SDF_CORNER=<corner>
SDF_CORNER ?= nom_typ_1p50V_25C
# Value of each min:typ:max delay in the SDF file for sim-gl-sdf-cocotb (iverilog -T)
# Override with: make sim-gl-sdf-cocotb SDF_TRIPLE=<min|typ|max>
SDF_TRIPLE ?= typ
# Simulator of sim-rtl-cocotb, also selects the waveform of sim-view-cocotb (default: icarus)
# Override with: make <target> SIM=<icarus|verilator>
SIM ?= icarus

sim-rtl-verilog: ## Run RTL simulation of CELL cell with Icarus Verilog (usage: make sim-rtl-verilog [CELL=<cellname>])
	mkdir -p $(VERILOG_TB_DIR)/$(CELL)
	iverilog -g2012 -DSIM -o $(VERILOG_TB_DIR)/$(CELL)/test_$(CELL) $(_SIM_SRCS) $(VERILOG_TB_DIR)/$(CELL)/$(CELL)_tb.$(_TB_EXT)
	cd $(VERILOG_TB_DIR)/$(CELL) && vvp test_$(CELL)
	rm -f $(VERILOG_TB_DIR)/$(CELL)/test_$(CELL)
.PHONY: sim-rtl-verilog

sim-view-verilog: ## View CELL cell Verilog simulation waveforms (usage: make sim-view-verilog [CELL=<cellname>] [WAVEFORM_VIEWER=<gtkwave|surfer>])
	@if [ "$(WAVEFORM_VIEWER)" = "gtkwave" ]; then \
		$(WAVEFORM_VIEWER) $(VERILOG_TB_DIR)/$(CELL)/$(CELL)_tb.vcd $(VERILOG_TB_DIR)/$(CELL)/$(CELL)_tb.gtkw; \
	elif [ "$(WAVEFORM_VIEWER)" = "surfer" ]; then \
		$(WAVEFORM_VIEWER) -s $(VERILOG_TB_DIR)/$(CELL)/$(CELL)_tb.surf.ron $(VERILOG_TB_DIR)/$(CELL)/$(CELL)_tb.vcd; \
	else \
		$(WAVEFORM_VIEWER) $(VERILOG_TB_DIR)/$(CELL)/$(CELL)_tb.vcd; \
	fi
.PHONY: sim-view-verilog

sim-rtl-cocotb: ## Run RTL simulation of CELL cell with cocotb (usage: make sim-rtl-cocotb [CELL=<cellname>] [SIM=<icarus|verilator>] [DSMOD_TARGET=<all|all_runs>])
	@if [ "$(CELL)" = "dsmod" ]; then \
		$(MAKE) -C $(COCOTB_DIR)/$(CELL) $(DSMOD_TARGET); \
	else \
		cd $(COCOTB_DIR)/$(CELL) && SIM=$(SIM) python3 $(CELL)_tb.py; \
	fi
.PHONY: sim-rtl-cocotb

sim-gl-cocotb: ## Run gate-level simulation of CELL cell with cocotb (usage: make sim-gl-cocotb [CELL=<cellname>] [GL_TESTS=<regex>])
	cd $(COCOTB_DIR)/$(CELL) && GL=1 COCOTB_TEST_FILTER='$(GL_TESTS)' python3 $(CELL)_tb.py
.PHONY: sim-gl-cocotb

sim-gl-sdf-cocotb: ## Run timed gate-level simulation of CELL cell with cocotb and the SDF delays of one corner (usage: make sim-gl-sdf-cocotb [CELL=<cellname>] [GL_TESTS=<regex>] [SDF_CORNER=<corner>] [SDF_TRIPLE=<min|typ|max>])
	cd $(COCOTB_DIR)/$(CELL) && GL=1 SDF=1 SDF_CORNER=$(SDF_CORNER) SDF_TRIPLE=$(SDF_TRIPLE) COCOTB_TEST_FILTER='$(GL_TESTS)' python3 $(CELL)_tb.py
.PHONY: sim-gl-sdf-cocotb

sim-view-cocotb: ## View CELL cell cocotb simulation waveforms (usage: make sim-view-cocotb [CELL=<cellname>] [WAVEFORM_VIEWER=<gtkwave|surfer>] [SIM=<icarus|verilator>])
	@if [ "$(WAVEFORM_VIEWER)" = "gtkwave" ]; then \
		$(WAVEFORM_VIEWER) $(_COCOTB_FST) $(COCOTB_DIR)/$(CELL)/$(CELL)_tb.gtkw; \
	elif [ "$(WAVEFORM_VIEWER)" = "surfer" ]; then \
		$(WAVEFORM_VIEWER) -s $(COCOTB_DIR)/$(CELL)/$(CELL)_tb.surf.ron $(_COCOTB_FST); \
	else \
		$(WAVEFORM_VIEWER) $(_COCOTB_FST); \
	fi
.PHONY: sim-view-cocotb

sim-gl-xschem: ## Run gate-level simulation of CELL cell with Xschem in batch mode (usage: make sim-gl-xschem [CELL=<cellname>] [TB=<testbenchname>])
	mkdir -p $(XSCHEM_TB_DIR)/simulations
	cd $(XSCHEM_TB_DIR) && xschem -r -x -q --rcfile xschemrc --command ' \
		xschem set netlist_type spice; \
		set netlist_dir $(abspath $(XSCHEM_TB_DIR)/simulations); \
		xschem save; \
		write_data [save_params] $(abspath $(XSCHEM_TB_DIR)/simulations)/$(TB).save; \
		xschem netlist \
	' $(TB).sch
	cd $(XSCHEM_TB_DIR)/simulations && ngspice -b $(TB).spice
.PHONY: sim-gl-xschem

sim-all: ## Simulate the macro (RTL Verilog + RTL/GL/timed GL cocotb + GL Xschem for riscv_top)
	$(MAKE) sim-rtl-verilog CELL=dsmod
	$(MAKE) sim-rtl-cocotb CELL=dsmod DSMOD_TARGET=$(DSMOD_TARGET_SIM_ALL)
	$(MAKE) sim-rtl-verilog
	$(MAKE) sim-rtl-cocotb
	$(MAKE) sim-gl-cocotb
	$(MAKE) sim-gl-sdf-cocotb
	$(MAKE) sim-gl-xschem
.PHONY: sim-all
# ================================================================================================


# LibreLane Targets
librelane: ## Run LibreLane with Magic and KLayout DRC checks.
	librelane $(LIBRELANE_DIR)/config.yaml --pdk ${PDK} --pdk-root ${PDK_ROOT} --manual-pdk --save-views-to $(FLOW_FINAL_DIR)/
.PHONY: librelane

librelane-nodrc: ## Run LibreLane without DRC checks
	librelane $(LIBRELANE_DIR)/config.yaml --pdk ${PDK} --pdk-root ${PDK_ROOT} --manual-pdk --save-views-to $(FLOW_FINAL_DIR)/ --skip KLayout.DRC --skip Magic.DRC
.PHONY: librelane-nodrc

librelane-magicdrc: ## Run LibreLane with only Magic DRC checks
	librelane $(LIBRELANE_DIR)/config.yaml --pdk ${PDK} --pdk-root ${PDK_ROOT} --manual-pdk --save-views-to $(FLOW_FINAL_DIR)/ --skip KLayout.DRC
.PHONY: librelane-magicdrc

librelane-klayoutdrc: ## Run LibreLane with only KLayout DRC checks
	librelane $(LIBRELANE_DIR)/config.yaml --pdk ${PDK} --pdk-root ${PDK_ROOT} --manual-pdk --save-views-to $(FLOW_FINAL_DIR)/ --skip Magic.DRC
.PHONY: librelane-klayoutdrc

librelane-openroad: ## Open the last LibreLane run in OpenROAD GUI
	librelane $(LIBRELANE_DIR)/config.yaml --pdk ${PDK} --pdk-root ${PDK_ROOT} --manual-pdk --last-run --flow OpenInOpenROAD
.PHONY: librelane-openroad

librelane-klayout: ## Open the last LibreLane run in KLayout
	librelane $(LIBRELANE_DIR)/config.yaml --pdk ${PDK} --pdk-root ${PDK_ROOT} --manual-pdk --last-run --flow OpenInKLayout
.PHONY: librelane-klayout
# ================================================================================================


# Copy Targets
# TODO: The KLayout DRC report and the nom_slow_1p08V_125C corner are commented out because the riscv
# LibreLane flow runs with Magic DRC only and the 1.08 V corner is disabled in flow/librelane/config.yaml.
# Using * wildcard to ignore step numbers
copy-reports: ## Copy yosys, antenna, STA, power, IR-drop, DRC, LVS and manufacturability reports from the last LibreLane run to verification/
	rm -rf $(REPORT_DIR)/
	mkdir -p $(REPORT_DIR)/
	cp $(LIBRELANE_DIR)/runs/${RUN_TAG}/*-yosys-synthesis/reports/pre_synth_chk.rpt $(REPORT_DIR)/yosys_synth_check.rpt
	cp $(LIBRELANE_DIR)/runs/${RUN_TAG}/*-yosys-synthesis/reports/pre_techmap.rpt $(REPORT_DIR)/yosys_pre_techmap.rpt
	cp $(LIBRELANE_DIR)/runs/${RUN_TAG}/*-yosys-synthesis/reports/post_dff.rpt $(REPORT_DIR)/yosys_post_dff.rpt
	cp $(LIBRELANE_DIR)/runs/${RUN_TAG}/*-yosys-synthesis/reports/stat.rpt $(REPORT_DIR)/stat.rpt
	cp $(LIBRELANE_DIR)/runs/${RUN_TAG}/*-openroad-checkantennas-1/reports/antenna.rpt $(REPORT_DIR)/antenna_violations.rpt
	cp $(LIBRELANE_DIR)/runs/${RUN_TAG}/*-openroad-checkantennas-1/reports/antenna_summary.rpt $(REPORT_DIR)/antenna_summary.rpt
	cp $(LIBRELANE_DIR)/runs/${RUN_TAG}/*-openroad-stapostpnr/summary.rpt $(REPORT_DIR)/stapostpnr_summary.rpt
	cp $(LIBRELANE_DIR)/runs/${RUN_TAG}/*-openroad-stapostpnr/nom_fast_1p32V_m40C/power.rpt $(REPORT_DIR)/stapostpnr_nom_fast_1p32V_m40C_power.rpt
	cp $(LIBRELANE_DIR)/runs/${RUN_TAG}/*-openroad-stapostpnr/nom_fast_1p65V_m40C/power.rpt $(REPORT_DIR)/stapostpnr_nom_fast_1p65V_m40C_power.rpt
	cp $(LIBRELANE_DIR)/runs/${RUN_TAG}/*-openroad-stapostpnr/nom_slow_1p35V_125C/power.rpt $(REPORT_DIR)/stapostpnr_nom_slow_1p35V_125C_power.rpt
	cp $(LIBRELANE_DIR)/runs/${RUN_TAG}/*-openroad-stapostpnr/nom_typ_1p20V_25C/power.rpt $(REPORT_DIR)/stapostpnr_nom_typ_1p20V_25C_power.rpt
	cp $(LIBRELANE_DIR)/runs/${RUN_TAG}/*-openroad-stapostpnr/nom_typ_1p50V_25C/power.rpt $(REPORT_DIR)/stapostpnr_nom_typ_1p50V_25C_power.rpt
	cp $(LIBRELANE_DIR)/runs/${RUN_TAG}/*-openroad-irdropreport/irdrop.rpt $(REPORT_DIR)/irdrop.rpt
	cp $(LIBRELANE_DIR)/runs/${RUN_TAG}/*-magic-drc/reports/drc.magic.rpt $(REPORT_DIR)/drc.magic.rpt
# 	cp $(LIBRELANE_DIR)/runs/${RUN_TAG}/*-klayout-drc/reports/drc.klayout.json $(REPORT_DIR)/drc.klayout.json
	cp $(LIBRELANE_DIR)/runs/${RUN_TAG}/*-netgen-lvs/reports/lvs.netgen.rpt $(REPORT_DIR)/lvs.netgen.rpt
	cp $(LIBRELANE_DIR)/runs/${RUN_TAG}/*-misc-reportmanufacturability/manufacturability.rpt $(REPORT_DIR)/manufacturability.rpt
.PHONY: copy-reports

copy-final: ## Copy final output gds, lef, lib, nl, pnl, sdf, spef, and vh folders from the last LibreLane run to final/
	rm -rf $(FINAL_DIR)/
	mkdir -p $(FINAL_DIR)/
	cp -r $(FLOW_FINAL_DIR)/gds  $(FINAL_DIR)/gds
	cp -r $(FLOW_FINAL_DIR)/lef  $(FINAL_DIR)/lef
	cp -r $(FLOW_FINAL_DIR)/lib  $(FINAL_DIR)/lib
	cp -r $(FLOW_FINAL_DIR)/nl   $(FINAL_DIR)/nl
	cp -r $(FLOW_FINAL_DIR)/pnl  $(FINAL_DIR)/pnl
	cp -r $(FLOW_FINAL_DIR)/sdf  $(FINAL_DIR)/sdf
	cp -r $(FLOW_FINAL_DIR)/spef $(FINAL_DIR)/spef
	cp -r $(FLOW_FINAL_DIR)/vh   $(FINAL_DIR)/vh
.PHONY: copy-final

copy-netlist: ## Copy final output spice, pnl and nl netlists from the last LibreLane run to netlist/
	rm -rf $(NET_SPICE_DIR)/
	mkdir -p $(NET_SPICE_DIR)/
	cp -r $(FLOW_FINAL_DIR)/spice/${TOP}.spice $(NET_SPICE_DIR)/${TOP}.spice

	rm -rf $(NET_PNL_DIR)/
	mkdir -p $(NET_PNL_DIR)/
	cp -r $(FLOW_FINAL_DIR)/pnl/${TOP}.pnl.v $(NET_PNL_DIR)/${TOP}.pnl.v

	rm -rf $(NET_NL_DIR)/
	mkdir -p $(NET_NL_DIR)/
	cp -r $(FLOW_FINAL_DIR)/nl/${TOP}.nl.v $(NET_NL_DIR)/${TOP}.nl.v
.PHONY: copy-netlist

copy-render: ## Copy macro render from the last LibreLane run to render/img/
	mkdir -p $(RENDER_IMG_DIR)/
	cp -r $(FLOW_FINAL_DIR)/render/${TOP}.png $(RENDER_IMG_DIR)/${TOP}_librelane.png
.PHONY: copy-render
# ================================================================================================


# Render Target
render-gds: ## Render images from the final GDS using sak-render.py
	mkdir -p $(RENDER_IMG_DIR)/
	sak-render.py -t ihp-sg13g2 -w 2048 -s 4 -o $(RENDER_IMG_DIR)/${TOP} $(FINAL_DIR)/gds/${TOP}.gds
.PHONY: render-gds
# ================================================================================================


# Xschem Symbol Targets
symbol-gl: ## Scaffold <CELL>.sym for a new macro, once, from the powered netlist ports (usage: make symbol-gl [CELL=<cellname>] [FORCE=1])
	python3 $(SCRIPTS_DIR)/verilog2sym.py $(NET_PNL_DIR)/$(CELL).pnl.v $(XSCHEM_SCH_DIR)/$(CELL).sym $(if $(FORCE),--force)
.PHONY: symbol-gl

symbol-check: ## Check <CELL>.sym against the powered netlist ports, runs inside generate-xspice (usage: make symbol-check [CELL=<cellname>])
	python3 $(SCRIPTS_DIR)/verilog2sym.py $(NET_PNL_DIR)/$(CELL).pnl.v $(XSCHEM_SCH_DIR)/$(CELL).sym --check
.PHONY: symbol-check
# ================================================================================================


# Generate XSPICE Target
# This XSPICE file is generated once with specific CPU settings for a more convenient simulation, so a build must not overwrite it by accident.
# The guard below is what makes it safe to call from `build-top`: with the stock RTL the target prints a message and does nothing, and it only regenerates when the RTL actually carries those settings.
# Called from `build-top` the RTL check is exact rather than a proxy, because the LibreLane run earlier in the same `build-top` hardened that very RTL, and `copy-netlist` put its extracted netlist in place just before.
# FREQ_FREERUN_ON is non-empty while that line is active. The guard below skips the regeneration when it is commented out, so a stray `make generate-xspice` cannot overwrite the committed model with a dead-CPU one.
FREQ_FREERUN_ON := $(filter-out 0,$(shell grep -cE "^[[:space:]]*freq_status\[1:0\][[:space:]]*<=[[:space:]]*2'b11;" $(SRC_DIR)/memory.sv 2>/dev/null))

generate-xspice: ## Generate XSPICE model from the LibreLane-extracted SPICE netlist (skipped while rtl/memory.sv has the free-running frequency generation commented out)
ifeq ($(FREQ_FREERUN_ON),)
	@echo "Skipping generate-xspice: freq_status[1:0] <= 2'b11; is commented out in $(SRC_DIR)/memory.sv."
	@echo "The committed $(XSPICE_DIR)/$(TOP).xspice was generated with that line active. Regenerating now would give"
	@echo "a model whose CPU never starts, because the gate-level Xschem testbench has no SPI SRAM model."
	@echo "To regenerate on purpose: uncomment the line, re-run 'make librelane-magicdrc' and 'make copy-netlist',"
	@echo "then 'make generate-xspice', and comment the line back afterwards."
else
	$(MAKE) symbol-check CELL=$(TOP)
	mkdir -p $(XSPICE_DIR)
	python3 $(SCRIPTS_DIR)/spi2xspice.py $(PDK_ROOT)/$(PDK)/libs.ref/sg13g2_stdcell/lib/sg13g2_stdcell_typ_1p50V_25C.lib.gz -io_time=500p -time=50p -idelay=5p -odelay=50p -cload=250f $(NET_SPICE_DIR)/${TOP}.spice $(XSPICE_DIR)/${TOP}.xspice
	sak-pin-reorder.py $(XSCHEM_SCH_DIR)/${TOP}.sym $(XSPICE_DIR)/${TOP}.xspice --format xspice
endif
.PHONY: generate-xspice
# ================================================================================================


# Build Targets
build-fpga: ## Build target for FPGA usage
	@$(MAKE) -C fpga all
.PHONY: build-fpga

# TODO: `make librelane-magicdrc` is used instead of `make librelane` until the KLayout DRC issues are resolved.
build-top: ## Build macro (run LibreLane with only Magic DRC checks, copy reports, copy final files, copy netlists, generate XSPICE model if the RTL enables it, copy render, and render final GDS)
	$(MAKE) librelane-magicdrc
	$(MAKE) copy-reports
	$(MAKE) copy-final
	$(MAKE) copy-netlist
	$(MAKE) generate-xspice
	$(MAKE) copy-render
	$(MAKE) render-gds
#	$(MAKE) librelane-openroad
.PHONY: build-top
# ================================================================================================


# DRC & LVS Verification Targets
# The LibreLane flow already includes DRC and LVS checks with Magic and KLayout, and they are saved in the verification/ folder.
# ================================================================================================


# PEX Targets
symbol-pex: ## Build the Xschem PEX symbol <CELL>_pex.sym from <CELL>.sym (usage: make symbol-pex [CELL=<cellname>])
	@if [ ! -f $(XSCHEM_SCH_DIR)/$(CELL).sym ]; then \
		echo "No symbol $(XSCHEM_SCH_DIR)/$(CELL).sym found, skipping PEX symbol generation."; \
	else \
		sed 's/type=subcircuit/type=primitive/' $(XSCHEM_SCH_DIR)/$(CELL).sym > $(XSCHEM_SCH_DIR)/$(CELL)_pex.sym; \
		if ! grep -q 'type=primitive' $(XSCHEM_SCH_DIR)/$(CELL)_pex.sym; then \
			rm -f $(XSCHEM_SCH_DIR)/$(CELL)_pex.sym; \
			echo "ERROR: $(XSCHEM_SCH_DIR)/$(CELL).sym declares neither type=subcircuit nor type=primitive!"; \
			exit 1; \
		fi; \
		echo "Wrote $(XSCHEM_SCH_DIR)/$(CELL)_pex.sym (copy of $(CELL).sym with type=primitive)."; \
	fi
.PHONY: symbol-pex

klayout-pex: ## Run Parasitic Extraction with the KPEX 2.5D engine on the final GDS (usage: make klayout-pex [CELL=<cellname>] [EXT_MODE=<1|2|3>] [KPEX_REDUCE=<none|floating|ticer>] [PEX_SUB_NET=<net>])
	@if [ ! -f $(LAY_DIR)/$(CELL).gds ]; then \
		echo "No layout $(LAY_DIR)/$(CELL).gds found. Run 'make build-top' (or 'make copy-final') first."; \
		exit 1; \
	fi
	mkdir -p $(NET_PEX_DIR)
	$(MAKE) symbol-pex CELL=$(CELL)
#	LibreLane's netlist keeps the standard cells as empty black boxes, so kpex gets their transistors from the CDL of the PDK.
	{ cat $(PDK_ROOT)/$(PDK)/libs.ref/sg13g2_stdcell/cdl/sg13g2_stdcell.cdl; sed '/^\* Black-box entry/,/^\.ends/d' $(NET_SPICE_DIR)/$(CELL).spice; } > $(NET_PEX_DIR)/$(CELL)_kpex_schematic.spice
	sak-pex.sh -d -k -m $(EXT_MODE) -n $(CELL)_pex -R $(KPEX_REDUCE) -g "$(PEX_SUB_NET)" -S $(NET_PEX_DIR)/$(CELL)_kpex_schematic.spice -w $(NET_PEX_DIR) $(LAY_DIR)/$(CELL).gds
	mv $(NET_PEX_DIR)/$(CELL).pex.spice $(NET_PEX_DIR)/$(CELL)_klayout_pex_$(EXT_MODE).spice
	rm -f $(NET_PEX_DIR)/$(CELL)_kpex_schematic.spice
	@if [ -f $(XSCHEM_SCH_DIR)/$(CELL)_pex.sym ]; then \
		echo "Reordering pins in $(CELL)_klayout_pex_$(EXT_MODE).spice to match $(CELL)_pex.sym..."; \
		sak-pin-reorder.py $(XSCHEM_SCH_DIR)/$(CELL)_pex.sym $(NET_PEX_DIR)/$(CELL)_klayout_pex_$(EXT_MODE).spice --format spice; \
	else \
		echo "No symbol $(XSCHEM_SCH_DIR)/$(CELL)_pex.sym found, skipping pin reorder."; \
	fi
	python3 $(SCRIPTS_DIR)/check_pex_ports.py $(NET_PEX_DIR)/$(CELL)_klayout_pex_$(EXT_MODE).spice
.PHONY: klayout-pex

magic-pex: ## Run Parasitic Extraction with Magic on the final GDS (usage: make magic-pex [CELL=<cellname>] [EXT_MODE=<1|2|3>] [CTHRESH=<fF>] [THRESHOLD=<mOhm>] [MINRES=<mOhm>] [MINDELAY=<ps>])
	@if [ ! -f $(LAY_DIR)/$(CELL).gds ]; then \
		echo "No layout $(LAY_DIR)/$(CELL).gds found. Run 'make build-top' (or 'make copy-final') first."; \
		exit 1; \
	fi
	mkdir -p $(NET_PEX_DIR)
	$(MAKE) symbol-pex CELL=$(CELL)
	sak-pex.sh -d -m $(EXT_MODE) -n $(CELL)_pex -c $(CTHRESH) -t $(THRESHOLD) -r $(MINRES) -y $(MINDELAY) -w $(NET_PEX_DIR) $(LAY_DIR)/$(CELL).gds
	mv $(NET_PEX_DIR)/$(CELL).pex.spice $(NET_PEX_DIR)/$(CELL)_magic_pex_$(EXT_MODE).spice
	rm -f $(NET_PEX_DIR)/pex_$(CELL).tcl
	@if [ -f $(XSCHEM_SCH_DIR)/$(CELL)_pex.sym ]; then \
		echo "Reordering pins in $(CELL)_magic_pex_$(EXT_MODE).spice to match $(CELL)_pex.sym..."; \
		sak-pin-reorder.py $(XSCHEM_SCH_DIR)/$(CELL)_pex.sym $(NET_PEX_DIR)/$(CELL)_magic_pex_$(EXT_MODE).spice --format spice; \
	else \
		echo "No symbol $(XSCHEM_SCH_DIR)/$(CELL)_pex.sym found, skipping pin reorder."; \
	fi
	python3 $(SCRIPTS_DIR)/check_pex_ports.py $(NET_PEX_DIR)/$(CELL)_magic_pex_$(EXT_MODE).spice
.PHONY: magic-pex
# ================================================================================================


# Logic Equivalence Check Targets
LEC_DIR := flow/eqy
LEC_LIB := $(PDK_ROOT)/$(PDK)/libs.ref/sg13g2_stdcell/lib/sg13g2_stdcell_typ_1p20V_25C.lib.gz

# Read the RTL with the other front end than synthesis (USE_SLANG in config.yaml),
# so that a front end that misreads the RTL cannot do so on both sides
ifneq ($(shell grep -Eis '^[[:space:]]*USE_SLANG:[[:space:]]*true' $(LIBRELANE_DIR)/config.yaml),)
LEC_GOLD_READ := 'read_verilog -sv $(abspath $(SRC_DIR)/constants.sv $(MODULES_SYNTH))'
else
LEC_GOLD_READ := 'plugin -i slang' 'read_slang --single-unit --top $(TOP) $(abspath $(SRC_DIR)/constants.sv $(MODULES_SYNTH))'
endif

# Registers that synthesis merged into one with the same next state, so EQY cannot pair them by name.
# EQY proves every pair it is given, so a wrong pair fails.
LEC_MATCH := 'gold-match memory_i.i2c_master_mc.en_scl memory_i.i2c_master_mc.busy' \
	'gold-match memory_i.i2c_master_mc.rw memory_i.i2c_master_mc.addr[0]' \
	'gold-match memory_i.gpio_in_sync[0] csr_i.intr_ext_sync' \
	'gold-match memory_i.freq_inst.lo_enable memory_i.freq_inst.dsmod_cos.i_ena_mod' \
	$(foreach d,cos sin,$(foreach b,33 34 35 36 37, \
		'gold-match memory_i.freq_inst.dsmod_$(d).data_step_r[$(b)] memory_i.freq_inst.dsmod_$(d).data_step_r[32]'))

# Yosys turned the CORDIC's atan_value table into a ROM with shift_value in its read port, so Z_o is proved together with shift_value.
LEC_COLLECT := 'group /memory_i\.freq_inst\.(Z_o|cordic\.shift_value)\[\d+\]/'

# Both sides start after four reset cycles, since EQY lets only the netlist's uninitialized registers start from any value.
LEC_RESET := 'sim -clock clk -resetn reset -rstlen 4 -n 4 -w'

# memory_map because EQY cannot partition the memory slang keeps for the register file.
# splitnets because the netlist keeps single-bit register names, and EQY pairs registers by name.
# clk2fflogic on both sides makes the clock an input of the proof: EQY's own SBY script assumes one clock,
# so without it a flop on the wrong clock net would pass, and the design uses both clock edges.
# EQY runs the second strategy only where the first timed out, a fallback for a busy machine.
lec: ## Prove the gate-level netlist equivalent to the RTL with EQY (usage: make lec [LEC_NETLIST=<netlist>] [LEC_TIMEOUT=<seconds>] [LEC_SCORR_TIMEOUT=<seconds>] [LEC_JOBS=<n>])
	@if [ ! -f $(LEC_NETLIST) ]; then \
		echo "No netlist $(LEC_NETLIST) found. Run 'make build-top' (or 'make copy-final') first."; \
		exit 1; \
	fi
	rm -rf $(LEC_DIR)/work
	mkdir -p $(LEC_DIR)
	@printf '%s\n' \
		'[gold]' \
		$(LEC_GOLD_READ) \
		'hierarchy -check -top $(TOP)' \
		'proc' \
		'memory_map' \
		'flatten -noscopeinfo' \
		'splitnets -format []' \
		$(LEC_RESET) \
		'clk2fflogic' \
		'' \
		'[gate]' \
		'read_liberty -ignore_miss_func $(LEC_LIB)' \
		'read_verilog $(abspath $(LEC_NETLIST))' \
		'hierarchy -check -top $(TOP)' \
		'flatten -noscopeinfo' \
		'select -assert-none t:sg13g2_*' \
		$(LEC_RESET) \
		'clk2fflogic' \
		'' \
		'[match $(TOP)]' \
		$(LEC_MATCH) \
		'' \
		'[collect $(TOP)]' \
		$(LEC_COLLECT) \
		'' \
		'[strategy sby]' \
		'use sby' \
		'timeout $(LEC_TIMEOUT)' \
		'engine abc pdr' \
		'' \
		'[strategy scorr]' \
		'use sby' \
		'timeout $(LEC_SCORR_TIMEOUT)' \
		'engine abc scorr; pdr' > $(LEC_DIR)/$(TOP).eqy
	cd $(LEC_DIR) && eqy -j $(LEC_JOBS) -f $(TOP).eqy -d work
.PHONY: lec

lec-mutant: ## Check that lec catches a difference: change one cell and one clock pin in copies of the netlist and expect lec to fail on each
	mkdir -p $(LEC_DIR)
	sed '0,/sg13g2_nand2_1 /s//sg13g2_nor2_1 /' $(LEC_NETLIST) > $(LEC_DIR)/mutant_cell.nl.v
	sed '0,/\.CLK([^)]*)/s//.CLK(rx)/' $(LEC_NETLIST) > $(LEC_DIR)/mutant_clock.nl.v
#	Only a partition's own FAIL counts: lec also exits non-zero when it never ran a proof
	@for m in cell clock; do \
		if cmp -s $(LEC_NETLIST) $(LEC_DIR)/mutant_$$m.nl.v; then \
			echo "lec-mutant: nothing to change for the $$m mutant in $(LEC_NETLIST)"; \
			exit 1; \
		fi; \
		$(MAKE) --no-print-directory lec LEC_NETLIST=$(LEC_DIR)/mutant_$$m.nl.v || true; \
		if grep -qx FAIL $(LEC_DIR)/work/strategies/*/*/status 2>/dev/null; then \
			echo "lec-mutant: PASS, lec found the $$m mutant"; \
		else \
			echo "lec-mutant: FAIL, no partition failed on the $$m mutant: lec proved it equivalent or never ran a proof"; \
			exit 1; \
		fi; \
	done
.PHONY: lec-mutant
# ================================================================================================


# Via Redundancy and Current Density Targets
# The standard cells are black boxes: their single contacts are the library's, LibreLane's routing is what is checked
check-via-redundancy: ## Report the single cuts whose failure opens a net of the CELL cell's final GDS, the standard cells as black boxes, a report that never fails (usage: make check-via-redundancy [CELL=<cellname>])
	mkdir -p $(VIA_RPT_DIR)
	sak-via-redundancy.py -w $(VIA_RPT_DIR) -b 'sg13g2_*' $(LAY_DIR)/$(CELL).gds
.PHONY: check-via-redundancy

# The current view takes the power of the LibreLane run at its fast corner and highest supply, the worst case of the
# current limits, with LibreLane's default switching activity
CURRENT_VDD := 1.65
CURRENT_RPT := $(REPORT_DIR)/stapostpnr_nom_fast_1p65V_m40C_power.rpt

current-view: ## Write the current view final/current/<TOP>.yaml, the supply current from the power report of the LibreLane run at the fast corner
	mkdir -p $(CURRENT_DIR)
	sak-current-density.py view -o $(CURRENT_DIR)/$(TOP).yaml --gds $(LAY_DIR)/$(TOP).gds \
		--source "$(notdir $(CURRENT_RPT)) of the LibreLane run: OpenSTA total power over $(CURRENT_VDD) V, VSS returns it" \
		--sta-power $(CURRENT_RPT) --supply VDD=$(CURRENT_VDD) --ground VSS
.PHONY: current-view

# From the view alone VDD and VSS stay unresolved, the budget spreads its current over the standard cells for the solve
check-current-density: ## Check the DC current of the CELL cell's final GDS against the PDK limits from its budget flow/current_density/<CELL>.yaml, the current of its view spread over the standard cells (usage: make check-current-density [CELL=<cellname>])
	mkdir -p $(CURRENT_RPT_DIR)
	sak-current-density.py check -w $(CURRENT_RPT_DIR) -b $(CURRENT_BUDGET_DIR)/$(CELL).yaml $(LAY_DIR)/$(CELL).gds
.PHONY: check-current-density
# ================================================================================================


# Lint, Build, Verify and Simulate All Target
# `magic-pex` is not part of `all` yet. A full-RC extraction of the whole RISC-V macro takes hours and
# writes a netlist far larger than the counter example of the template, so run it by hand when needed.
all: ## Lint, build, verify and simulate the macro
	$(MAKE) lint-verilog-all
	$(MAKE) build-fpga
	$(MAKE) build-top
	$(MAKE) lec
	$(MAKE) lec-mutant
#	$(MAKE) magic-pex
#	$(MAKE) klayout-pex
	$(MAKE) sim-all
	$(MAKE) check-via-redundancy
	$(MAKE) current-view
	$(MAKE) check-current-density
.PHONY: all
# ================================================================================================


# Clean Target
clean: ## Delete all generated files and folders (LibreLane runs, final, netlists, render, reports, simulation and FPGA outputs)
	rm -rf $(LIBRELANE_DIR)/runs $(FLOW_FINAL_DIR) $(LEC_DIR)
	rm -rf $(FINAL_DIR)
	rm -rf $(NET_NL_DIR) $(NET_PNL_DIR) $(NET_SPICE_DIR) $(NET_PEX_DIR)
#	rm -rf $(XSPICE_DIR)
	rm -rf $(RENDER_IMG_DIR)
	rm -rf $(REPORT_DIR)
	rm -rf $(XSCHEM_SCH_DIR)/simulations $(XSCHEM_TB_DIR)/simulations
	rm -rf $(COCOTB_DIR)/*/sim_build $(COCOTB_DIR)/*/dsmod_sim_build
	rm -rf $(SCRIPTS_DIR)/__pycache__ $(COCOTB_DIR)/__pycache__ $(COCOTB_DIR)/*/__pycache__
	rm -f $(VERILOG_TB_DIR)/*/*.vcd
	$(MAKE) -C fpga clean
.PHONY: clean
# ================================================================================================
