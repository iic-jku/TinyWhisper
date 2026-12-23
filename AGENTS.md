# Repository conventions

Guidance for coding agents and contributors working in this repo (TinyWhisper, a mixed-signal short-wave transmitter chip in IHP SG13G2).

## Reference template

The chip in `ihp130/` follows the structure and tooling of the template https://github.com/iic-jku/ihp-sg13g2-ams-chip-template, and its tutorial (https://iic-jku.github.io/ihp-sg13g2-ams-chip-template/index.html) explains the folder layout and the Makefiles.
When adding or reorganizing a macro, mirror the template layout and its per-macro `Makefile`.

## Environment

- Run every flow inside the IIC-OSIC-TOOLS container (https://github.com/iic-jku/IIC-OSIC-TOOLS), tag `2026.12` or later (`README.md`), whose SAK scripts `check-via-redundancy` and `check-current-density` need. CI uses `hpretl/iic-osic-tools:latest`.
- The PDK is `ihp-sg13g2`. `.designinit` exports `PDK` and the related variables, and `sak-pdk ihp-sg13g2` switches a running shell.
- The chip, macro and IP Makefiles check `$PDK` when they are parsed: every target except `help`, the clean targets and `run-summary` aborts if it is not `ihp-sg13g2`. Fix the PDK instead of passing `REQUIRED_PDK=`. A new target that does not read the PDK goes into `PDK_FREE_GOALS`, every other target inherits the guard.
- After cloning, run `make init-submodules` in `ihp130/`. It fetches `ihp130/flow/artistic` (ArtistIC) and the two submodules under `software/c_toolchain/`.

## Repository layout

| Path | Contents |
| --- | --- |
| `ihp130/` | The chip: `Makefile`, `README.md` (documents every target), `rtl/` (pad ring `tinywhisper_top.sv`, `tinywhisper_core.sv`), `flow/librelane/` (with `plugins/librelane_plugin_chip_finish.py`, the steps `ChipFinish.Logo` and `ChipFinish.Fill`, which write `tinywhisper_top_logo_fill.gds` next to the unfilled `tinywhisper_top.gds`), `flow/lvs/` (inputs of the top-level LVS), `layout/`, `netlist/`, `schematic/xschem/`, `testbenches/`, `verification/`, `packaging/` (bondplan), `release/v.<version>/` |
| `ihp130/macros/<name>/` | One macro per folder: `riscv` (digital), `iqmod` (analog), `coupled_resonator_lc_bpf` (schematic-only). `ihp130/macros/README.md` compares them. |
| `ihp130/ip/<name>/` | Bondpad, RF pad and logo blocks, each with `Makefile` and `README.md` |
| `software/` | C toolchain for the RISC-V core and the Python WSPR reference (`software/README.md`) |
| `doc/` | Quarto documentation site |
| `sky130/` | Legacy sky130 test chip, kept for reference and not maintained |
| `pcb/`, `enclosure/`, `measurements/`, `publications/` | Board, enclosure, lab material, talks and articles |

Inside a macro, folders exist only where the macro kind needs them:

| Folder | Contents |
| --- | --- |
| `rtl/` | SystemVerilog and Verilog sources, `constants.sv` (riscv) |
| `schematic/xschem/`, `layout/` | Schematics and symbols, hand-drawn GDS (iqmod) |
| `testbenches/cocotb/<cell>/`, `testbenches/verilog/<cell>/`, `testbenches/xschem/` | cocotb runners `<cell>_tb.py`, Icarus testbenches, Xschem testbenches with `plot_simulations/` |
| `netlist/` | `nl`, `pnl`, `spice`, `xspice` (riscv) or `schematic`, `layout`, `pex` (iqmod) |
| `flow/librelane/`, `final/` | LibreLane config and SDC, and the views the chip integrates (`gds`, `lef`, `lib`, `vh`, plus `nl`, `pnl`, `spef` for riscv) |
| `flow/eqy/` | EQY script of `make lec` (riscv) |
| `verification/` | Flow reports, DRC and LVS run folders, CACE datasheets (iqmod) |
| `scripts/`, `render/`, `fpga/` | Helper scripts, renders, FPGA emulation (riscv) |

## Makefiles

- `ihp130/`, every macro and every bondpad, RF pad or logo IP has its own `Makefile` and `README.md`. The `README.md` documents each target. Read it before changing a flow.
- Each of these Makefiles sets `.DEFAULT_GOAL := help`, and `make help` lists every target from its `## ` comment. Give every new target a `## ` comment on the rule line and a `.PHONY:` line, and no comment above the rule line: what a target does and why goes into the `README.md` of its folder. A recipe line that looks wrong without its reason (a commented-out line, a `-` that ignores an exit status) carries one short comment right above it. Section headers and a one-line description above a variable stay.
- Overridable variables use `?=` with a `# Override with: make <target> VAR=<value>` comment above them and are set on the command line, for example `CELL=<cell>`, `TB=<testbench>`, `EXT_MODE=<1|2|3>`, `WAVEFORM_VIEWER=surfer`.
- cocotb testbenches are self-contained Python runners (`cocotb_tools.runner.get_runner`). The targets run `python3 <cell>_tb.py` in the testbench folder, with `GL=1` for gate level. The exception is `macros/riscv/testbenches/cocotb/dsmod/`, which has its own `Makefile` that includes cocotb's `Makefile.sim`.
- Start a new macro with `make macro FROM=<macro> NAME=<name>` in `ihp130/macros/`, then follow "What Is Left to Do" in `ihp130/macros/README.md`.
- Each folder with schematics has its own `xschemrc`, and the targets pass it with `--rcfile`. See "Xschem Configuration" in `ihp130/README.md`.

## Build, simulate, verify

Run from `ihp130/`. These are the narrow targets for checking a change. The riscv LibreLane hardening alone takes about 2 h.

```sh
make help                                           # targets of the chip Makefile
make lint-verilog                                   # Verilator lint of the chip RTL against the IO cells and the macro stubs
make sim-rtl-cocotb                                 # chip RTL simulation (cocotb, Icarus)
make sim-gl-cocotb                                  # chip gate-level simulation
make sim-gl-power-cocotb                            # OpenSTA power of the chip from the gate-level cocotb waveform
make -C macros/riscv lint-verilog-all               # Verilator lint of the riscv RTL
make -C macros/riscv sim-rtl-cocotb                 # riscv RTL simulation
make -C macros/riscv lec                            # EQY proof of the committed riscv netlist against the RTL, about 10 min
make -C macros/riscv sim-gl-power-cocotb            # OpenSTA power of the final riscv netlist from the gate-level cocotb waveform
make -C macros/iqmod sim-xschem TB=iqmod_mfb_lpf_tb_ac_cl   # one Xschem/ngspice testbench
make -C macros/iqmod klayout-verify CELL=iqmod_top  # KLayout DRC, LVS, PEX
make -C macros/iqmod magic-verify CELL=iqmod_top    # Netgen LVS, Magic PEX, its DRC is commented out
make -C macros/iqmod gdscheck-drc CELL=iqmod_top    # gdscheck DRC
make -C macros/iqmod davinci-drc CELL=iqmod_top     # DaVinci DRC
make build-top                                      # chip LibreLane run with logo and fill, manifest, copy-back of both GDS, render, run summary
make add-logo-fill FILLER=gdsfill                   # redo only logo and fill on the last LibreLane run (FILLER: klayout, magic or gdsfill)
make lec                                            # EQY proof of the chip netlist against the RTL (macros and IO cells as black boxes)
make check-macro-xor                                # XOR of each macro and IP block in the chip GDS against its own GDS
make klayout-lvs CELL=tinywhisper_top_logo_fill     # top-level KLayout LVS of the delivery GDS, up to an hour
make magic-lvs CELL=tinywhisper_top_logo_fill       # the same with Magic + Netgen, about 35 min
make regression                                     # tool/flow smoke test, reuses the committed riscv views, overwrites the committed chip GDS and netlists
```

## CI

- `.github/workflows/license-check.yml` runs `reuse lint` on pushes and pull requests to `main`.
- `.github/workflows/regression.yml` runs `make regression-full` in `ihp130/` inside `hpretl/iic-osic-tools:latest`, on every push to `main` and on manual dispatch. It is a tool/flow smoke test, not sign-off. "Regression" in `ihp130/README.md` lists what it covers.
- `.github/workflows/quarto-publish.yml` renders `doc/` and publishes it to `gh-pages` on every push to `main`.

## Design conventions

- Digital RTL lives in `ihp130/macros/riscv/rtl/` (mixed `.sv` and `.v`) and the chip top in `ihp130/rtl/`. The files do not share one naming scheme, so match the file you edit (`riscv_top.sv` uses `clk`, an active-low `reset` and `UPPER_SNAKE` parameters).
- Defines in use: `USE_POWER_PINS` (power ports for LibreLane), `FPGA` (FPGA build, set in `macros/riscv/fpga/fpga.mk`), `SIM` (Icarus runs, set by `sim-rtl-verilog` and the cocotb runners).
- Adding or removing a riscv RTL file means updating every source list: `MODULES_SYNTH` and `MODULES_SIM` in `macros/riscv/Makefile`, `VERILOG_FILES` in `macros/riscv/flow/librelane/config.yaml`, `DUT_SRCS` in `macros/riscv/fpga/dut.mk`, the `sources` in `riscv_top_tb.py` and `ihp130/testbenches/cocotb/tinywhisper_top_tb.py`, and `read_slang` in `macros/riscv/flow/eqy/riscv_top.eqy`. `constants.sv` compiles first.
- Keep `make -C macros/riscv lint-verilog-all` clean. It runs `verilator --lint-only` and is part of the regression.
- Give a new riscv FSM a sized enum (`typedef enum logic [N:0]`) and `(* fsm_encoding = "none" *)` on its state register, like the existing ones. Yosys otherwise may re-encode the register one-hot under its RTL name, which `make lec` cannot pair with the RTL, and an unsized enum is 32 bits wide.
- Xschem testbenches run headless with `ngspice -b`, so `plot` commands in a `.control` block do nothing. Export results with `wrdata` to `testbenches/xschem/plot_simulations/data/` and plot them with a script in `plot_simulations/` (`make sim-view-xschem SCRIPT=<script>`).
- `<cell>_pex.sym` is regenerated from `<cell>.sym` before every extraction. Edit `<cell>.sym`, never the generated copy.

## Traps

- Most build outputs are committed (GDS, netlists, reports, renders, `final/` views). Targets overwrite them, and `make clean` and `make clean-all` delete them. Check `git status` after a run, commit only what the change needs, and `git restore` the rest.
- `make release` defaults to `VERSION=2.0.0` and overwrites the committed `ihp130/release/v.2.0.0/`. Never run it without an explicit new `VERSION`.
- `ihp130/macros/riscv/netlist/xspice/riscv_top.xspice` is a committed source that no target rebuilds from the stock RTL. `generate-xspice` skips itself while `freq_status[1:0] <= 2'b11;` is commented out in `rtl/memory.sv`. Leave that guard alone.
- `build-top` runs `librelane-nodrc` on purpose: the flow's KLayout DRC trips on IHP's `metal1_pin_offgrid` rule on the pad ring (IHP-Open-PDK#683). The flow also leaves out its density check, since its own GDS carries no fill. Run DRC separately with `make magic-drc`, `make klayout-drc-regular` or the matching `gdscheck-drc-*` and `davinci-drc-*` targets. `DRC_JOBS=<n>` caps the KLayout processes and sets the gdscheck threads and the DaVinci CPUs (default 4 and every CPU). More than 4 only pays off for the full chip on a server.
- KLayout is the sign-off DRC. `magic-drc` flattens the IO and SRAM subcells the PDK lists (`sak-drc.sh -p`), since Magic flags them read hierarchically. Magic and gdscheck flag IHP's own cells (the nBuLay ring of the `pmos` guard ring PCell, IHP-Open-PDK#954, fixed in gdscheck after 0.2.0), so the flows leave the Magic DRC out until the upstream fixes are in the image: its lines are commented out in `magic-verify`, in the IP `all` and in `make all`. gdscheck stays in and stops `make build-all`, and the KLayout DRC of the chip stops `make all`. `make all` runs KLayout and DaVinci at `regular` with `DRC_RECOMMENDED=0` (`sak-drc.sh -R`), as the templates do, which leaves out the advisory recommended rules, and KLayout and DaVinci still report the `TV1.a`, `TV1.b` and `TM2.b` rules on the chip like gdscheck. `sak-drc.sh -i` and `-R` need the IIC-OSIC-TOOLS image from `2027.01` on. Fix such a report upstream, not with make's `-` prefix in a flow. Keep `-f` patterns for Magic away from the top cell: `sak-drc.sh` refuses one that matches it, because Magic would check an empty cell.
- `check-current-density` of the chip reads the current view `ihp130/macros/riscv/final/current/riscv_top.yaml` (`make current-view` in the macro) and takes the leaf-cell currents of iqmod directly, so that it solves iqmod down to its leaf cells. A view records a digest of the macro's GDS, so after a layout change the checks stop on it as stale until the macro's `current-view` runs again, and the chip check also stops on a chip GDS whose copy of riscv differs from the macro's GDS, as after `regression-full` hardens riscv again. The riscv check reads its budget `ihp130/macros/riscv/flow/current_density/riscv_top.yaml`, which takes the current from the view, and the iqmod check its budget `ihp130/macros/iqmod/flow/current_density/iqmod_top.yaml`, the leaf-cell and RF currents of `iqmod_top_tb_current.sch` (rerun `make current-view` and copy them from `iqmod_top_tb_current_cells.txt` into both budgets when the design changes, since no digest guards them). The iqmod and chip checks fail on the committed layouts, so `make regression` has both commented out until the layout is fixed (#57).
- In `ihp130/`, `klayout-lvs` and `magic-lvs` are the top-level LVS: `scripts/lvs_top.py` builds the reference netlist from the netlists in `flow/lvs/config.yaml`, `sak-lvs.sh -k` gives the KLayout verdict with `-J` for the `join` nets (`lvs_top.py sak-args`), since the deck's own verdict also fails on that port mismatch, `sak-lvs.sh -m -H` gives the Netgen verdict with the options of `config.yaml` and `flow/lvs/netgen_setup.tcl`, and `lvs_top.py check` records both in the summaries. A failing circuit turns its parents `Skipped`, so read the summary in `verification/lvs/<CELL>.<engine>.lvs/`. Change `config.yaml`, never the reference netlist, and give each new entry its reason in a comment.
- `build-all` does not rebuild the macros. The chip integrates the committed views in `macros/riscv/final/` and `macros/iqmod/final/`.
- `klayout-pex` runs the 2.5D engine of `kpex` through `sak-pex.sh -k`, which the image ships from `2026.11` on (with kpex 0.10.0). A full-RC extraction of `iqmod_mixer_tg` takes about 1 min and `EXT_MODE=2` on `iqmod_top` 8 min, where Magic takes seconds, so use `magic-pex` for a quick netlist. On `riscv_top` even a C-coupled extraction had not finished after 5 h, so verify `riscv_top` with its gate-level simulations and the LibreLane STA, not with a PEX netlist.
- Third-party files keep their own license (see `REUSE.toml`): the EUROPRACTICE package GDS in `ihp130/packaging/layout/`.

## License headers

The repo is licensed under the Solderpad Hardware License v2.1 (`LICENSE`), SPDX expression `Apache-2.0 WITH SHL-2.1`, and `reuse lint` must pass.

- Source files (RTL, C, Python, Makefiles, shell, Tcl, SDC, YAML, workflows) start with an SPDX header in their own comment syntax (`//` for SystemVerilog, Verilog and C, `#` otherwise), below the shebang if there is one:

  ```
  # SPDX-FileCopyrightText: 2026 The TinyWhisper Team
  # SPDX-License-Identifier: Apache-2.0 WITH SHL-2.1
  # Description: <one line>
  ```

- Team headers use `2026` or `2025-2026` as the year. The `Description:` line is what newer files carry (for example `ihp130/scripts/check_top_ports.py`). Do not paste the long Apache-2.0 boilerplate.
- Code derived from third-party sources keeps the original notice next to ours (`ihp130/macros/riscv/rtl/uart_tx.v`, `ihp130/flow/librelane/pdn_cfg.tcl`).
- Files without a header (Markdown, schematics, layouts, netlists, data, figures) are covered by path annotations in `REUSE.toml`. A new file without a header in a path no annotation covers fails `reuse lint`, so extend `REUSE.toml` in the same change.

## Writing style

These rules apply to documentation, code comments, commit messages, and pull request descriptions in this repo.

- No em-dashes, no double-hyphen dashes, and no semicolons in prose. Code is exempt. Use commas, colons, periods, or parentheses, and split long sentences instead.
- Plain, factual tone: numbers, paths, and verdicts over adjectives, no filler.
- Never hard-wrap prose at a fixed column. Put each sentence or paragraph on one line and let the editor wrap it. When editing, never reflow neighboring lines.
- Keep comments short and accurate: say what is non-obvious and why, never restate what the code already shows.
- Commits and pull requests carry no AI attribution: no `Co-Authored-By` trailers and no "generated with" lines for any coding agent.
