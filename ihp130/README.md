# ihp-sg13g2 TinyWhisper

<p align="center">
  <a href="render/img/tinywhisper_top_black.png">
    <img src="render/img/tinywhisper_top_black.png" alt="Chip render of the ihp-sg13g2 TinyWhisper ASIC (2mm x 2mm)" width=70%>
  </a>
  <br>
  <em>Chip render of the ihp-sg13g2 TinyWhisper ASIC (2mm x 2mm).</em>
</p>


## Directory Structure

<details>
<summary>Show Directory Structure</summary>

```text
📁 ihp130/
├─ 📁 doc/
│  ├─ 📁 ihp-sg13g2-Open-PDK/
│  │  ├─ sg13g2_ngspice_mc_mm_guide.md
│  │  └─ sg13g2_os_layout_cheatsheet.xlsx
│  ├─ 📁 klayout/
│  │  └─ klayout_cheatsheet.md
│  ├─ 📁 librelane/
│  │  └─ librelane_cheatsheet.md
│  ├─ 📁 naming/
│  │  ├─ files_naming_convention.txt
│  │  └─ vhdl_naming_convention.txt
│  ├─ 📁 sizing/
│  │  ├─ techsweep_sg13g2_hv_nmos_plots_overview.pdf
│  │  ├─ techsweep_sg13g2_hv_pmos_plots_overview.pdf
│  │  ├─ techsweep_sg13g2_lv_nmos_plots_overview.pdf
│  │  └─ techsweep_sg13g2_lv_pmos_plots_overview.pdf
│  ├─ floorplan.md
│  ├─ pinout.md
│  ├─ pinout.pdf
│  ├─ README.md
│  └─ specifications.md
├─ 📁 flow/
│  ├─ 📁 artistic/
│  ├─ 📁 eqy/
│  │  └─ tinywhisper_top.eqy
│  ├─ 📁 librelane/
│  │  ├─ 📁 plugins/
│  │  │  └─ librelane_plugin_chip_finish.py
│  │  ├─ config.yaml
│  │  ├─ pdn_cfg.tcl
│  │  └─ tinywhisper_top.sdc
│  ├─ 📁 logo/
│  │  └─ tinywhisper_logo_mono.png
│  └─ 📁 lvs/
│     └─ config.yaml
├─ 📁 ip/
│  ├─ 📁 sg13g2_ip__bondpad_70x70/
│  │  ├─ 📁 final/
│  │  ├─ 📁 script/
│  │  ├─ 📁 verification/
│  │  ├─ Makefile
│  │  └─ README.md
│  ├─ 📁 sg13g2_ip__rfpad_70x70/
│  │  ├─ 📁 final/
│  │  ├─ 📁 netlist/
│  │  ├─ 📁 schematic/
│  │  ├─ 📁 script/
│  │  ├─ 📁 verification/
│  │  ├─ Makefile
│  │  └─ README.md
│  ├─ 📁 sg13g2_ip__ce/
│  │  ├─ 📁 final/
│  │  ├─ 📁 logo/
│  │  ├─ 📁 script/
│  │  ├─ 📁 verification/
│  │  ├─ Makefile
│  │  └─ README.md
│  ├─ 📁 sg13g2_ip__ce_names/
│  │  ├─ 📁 final/
│  │  ├─ 📁 logo/
│  │  ├─ 📁 script/
│  │  ├─ 📁 verification/
│  │  ├─ Makefile
│  │  └─ README.md
│  ├─ 📁 sg13g2_ip__jku/
│  │  ├─ 📁 final/
│  │  ├─ 📁 logo/
│  │  ├─ 📁 script/
│  │  ├─ 📁 verification/
│  │  ├─ Makefile
│  │  └─ README.md
│  └─ 📁 sg13g2_ip__jku_names/
│     ├─ 📁 final/
│     ├─ 📁 logo/
│     ├─ 📁 script/
│     ├─ 📁 verification/
│     ├─ Makefile
│     └─ README.md
├─ 📁 layout/
│  ├─ tinywhisper_top.gds.gz
│  └─ tinywhisper_top_logo_fill.gds.gz
├─ 📁 macros/
│  ├─ 📁 coupled_resonator_lc_bpf/
│  │  ├─ 📁 schematic/
│  │  ├─ 📁 scripts/
│  │  ├─ 📁 testbenches/
│  │  ├─ Makefile
│  │  └─ README.md
│  ├─ 📁 iqmod/
│  │  ├─ 📁 final/
│  │  ├─ 📁 layout/
│  │  ├─ 📁 netlist/
│  │  ├─ 📁 render/
│  │  ├─ 📁 schematic/
│  │  ├─ 📁 scripts/
│  │  ├─ 📁 testbenches/
│  │  ├─ 📁 verification/
│  │  ├─ Makefile
│  │  └─ README.md
│  ├─ 📁 riscv/
│  │  ├─ 📁 final/
│  │  ├─ 📁 flow/
│  │  ├─ 📁 fpga/
│  │  ├─ 📁 netlist/
│  │  ├─ 📁 render/
│  │  ├─ 📁 rtl/
│  │  ├─ 📁 schematic/
│  │  ├─ 📁 scripts/
│  │  ├─ 📁 testbenches/
│  │  ├─ 📁 verification/
│  │  ├─ Makefile
│  │  └─ README.md
│  ├─ 📁 scripts/
│  ├─ Makefile
│  └─ README.md
├─ 📁 netlist/
│  ├─ 📁 layout/
│  ├─ 📁 nl/
│  │  └─ tinywhisper_top.nl.v
│  ├─ 📁 pex/
│  │  ├─ tinywhisper_top_klayout_pex_*.spice
│  │  └─ tinywhisper_top_magic_pex_*.spice
│  ├─ 📁 pnl/
│  │  └─ tinywhisper_top.pnl.v
│  ├─ 📁 schematic/
│  ├─ 📁 sdc/
│  │  └─ tinywhisper_top.sdc
│  ├─ 📁 spef/
│  │  └─ tinywhisper_top.nom.spef
│  └─ 📁 spice/
│     └─ tinywhisper_top.spice
├─ 📁 packaging/
│  ├─ 📁 layout/
│  │  ├─ EP_PACKAGES_08022018.gds
│  │  ├─ OP_QFN48_A4_FIT.gds
│  │  ├─ tinywhisper_bondplan.gds
│  │  └─ tinywhisper_top_logo_TM2.gds.gz
│  ├─ 📁 render/
│  │  └─ tinywhisper_bondplan_{white,black}.{png,svg}
│  ├─ 📁 scripts/
│  │  └─ run_bondplan.py
│  ├─ config.yaml
│  ├─ README.md
│  └─ result.md
├─ 📁 release/
│  ├─ 📁 v.1.0.0/
│  │  ├─ 📁 doc/
│  │  ├─ 📁 gds/
│  │  └─ ReleaseNote.md
│  └─ 📁 v.2.0.0/
│     ├─ 📁 gds/
│     └─ 📁 netlist/
├─ 📁 render/
│  ├─ 📁 blender/
│  └─ 📁 img/
│     ├─ tinywhisper_top_black.png
│     ├─ tinywhisper_top_black_TM2.png
│     ├─ tinywhisper_top_librelane.png
│     └─ tinywhisper_top_white.png
├─ 📁 rtl/
│  ├─ tinywhisper_core.sv
│  └─ tinywhisper_top.sv
├─ 📁 schematic/
│  └─ 📁 xschem/
│     ├─ tinywhisper.sch
│     ├─ tinywhisper.sym
│     ├─ tinywhisper_top.sch
│     ├─ tinywhisper_top.sym
│     ├─ tinywhisper_top_pex.sym
│     └─ xschemrc
├─ 📁 scripts/
│  ├─ check_pex_ports.py
│  ├─ lvs_top.py
│  └─ sim_gl_power.tcl
├─ 📁 testbenches/
│  ├─ 📁 cocotb/
│  │  ├─ tinywhisper_top_tb.gtkw
│  │  ├─ tinywhisper_top_tb.surf.ron
│  │  └─ tinywhisper_top_tb.py
│  └─ 📁 xschem/
│     ├─ 📁 plot_simulations/
│     │  ├─ 📁 data/
│     │  └─ ngspice2python.py
│     ├─ tinywhisper_tb_tran.sch
│     ├─ tinywhisper_top_tb_tran.sch
│     └─ xschemrc
├─ 📁 verification/
│  ├─ 📁 drc/
│  │  ├─ 📁 tinywhisper_top.magic.drc/
│  │  └─ 📁 tinywhisper_top_logo_fill.magic.drc/
│  ├─ 📁 lvs/
│  │  ├─ 📁 tinywhisper_top_logo_fill.klayout.lvs/
│  │  ├─ 📁 tinywhisper_top_logo_fill.magic.lvs/
│  │  └─ README.md
│  └─ 📁 reports/
├─ Makefile
└─ README.md
```

</details>


## Xschem Configuration

Xschem reads exactly one `xschemrc` at start-up, and that file decides which symbol libraries are visible and where netlists and simulation output are written. This project ships one per folder that holds schematics:

| `xschemrc` | Belongs to |
| --- | --- |
| [`schematic/xschem/xschemrc`](schematic/xschem/xschemrc) | chip top-level schematics |
| [`testbenches/xschem/xschemrc`](testbenches/xschem/xschemrc) | chip top-level testbenches |
| [`ip/sg13g2_ip__rfpad_70x70/schematic/xschem/xschemrc`](ip/sg13g2_ip__rfpad_70x70/schematic/xschem/xschemrc) | RF pad schematic |
| [`macros/iqmod/schematic/xschem/xschemrc`](macros/iqmod/schematic/xschem/xschemrc) | iqmod schematics |
| [`macros/iqmod/testbenches/xschem/xschemrc`](macros/iqmod/testbenches/xschem/xschemrc) | iqmod testbenches |
| [`macros/iqmod/verification/cace/templates/xschemrc`](macros/iqmod/verification/cace/templates/xschemrc) | CACE testbench templates |
| [`macros/riscv/schematic/xschem/xschemrc`](macros/riscv/schematic/xschem/xschemrc) | riscv schematics |
| [`macros/riscv/testbenches/xschem/xschemrc`](macros/riscv/testbenches/xschem/xschemrc) | riscv testbenches |
| [`macros/coupled_resonator_lc_bpf/schematic/xschem/xschemrc`](macros/coupled_resonator_lc_bpf/schematic/xschem/xschemrc) | coupled_resonator_lc_bpf schematics |
| [`macros/coupled_resonator_lc_bpf/testbenches/xschem/xschemrc`](macros/coupled_resonator_lc_bpf/testbenches/xschem/xschemrc) | coupled_resonator_lc_bpf testbenches |


### What Every File Does

All of them run the same four steps, in this order:

1. **Pick the PDK.** `PDK_ROOT` is probed in the usual install locations if the environment does not set it, and `PDK` falls back to `ihp-sg13g2`. The container already exports `PDK_ROOT`, and [`.designinit`](../.designinit) exports `PDK`, so this step is only a safety net for an Xschem started outside that environment.
2. **Source the PDK `xschemrc`.** `$PDK_ROOT/$PDK/libs.tech/xschem/xschemrc` brings in the IHP device symbols, the ngspice model paths and the IHP menu. It is guarded by `[info exists PDK]` so it is read once even when several project files are chained.
3. **Add the project library paths.** `append_xschem_library_path_unique` appends a folder to `XSCHEM_LIBRARY_PATH` only if it is not already there, so the same folder never appears twice no matter how the files are chained. [`testbenches/xschem/xschemrc`](testbenches/xschem/xschemrc) adds none of its own and gets its paths from the file it sources.
4. **Pin the netlist directory.** `pin_netlist_dir` decides where `xschem netlist` and the simulators write.

Both helper procedures are defined behind an `[info commands ...]` guard, so sourcing one file from another is harmless and the order does not matter.


### How the Files Are Chained

The chip top-level pulls in everything below it:

```text
testbenches/xschem/xschemrc
└─ source schematic/xschem/xschemrc
   ├─ source macros/coupled_resonator_lc_bpf/schematic/xschem/xschemrc
   ├─ source macros/iqmod/schematic/xschem/xschemrc
   │  ├─ source macros/coupled_resonator_lc_bpf/schematic/xschem/xschemrc
   │  └─ source macros/riscv/schematic/xschem/xschemrc
   └─ source macros/riscv/schematic/xschem/xschemrc

macros/iqmod/testbenches/xschem/xschemrc
├─ source macros/coupled_resonator_lc_bpf/schematic/xschem/xschemrc
└─ source macros/riscv/schematic/xschem/xschemrc

macros/iqmod/verification/cace/templates/xschemrc
└─ source macros/iqmod/schematic/xschem/xschemrc
```

Each schematic folder puts itself and its sibling testbenches folder on the library path, and each testbenches folder does the reverse. The chip top-level therefore sees all eight schematic and testbench folders, which is what lets `tinywhisper_top.sch` instantiate `iqmod_top.sym` and `riscv_top.sym`, and what lets you open a macro testbench from a chip top-level session. The riscv and coupled_resonator_lc_bpf files do not source any other macro, so both can be opened and simulated on their own without the top level being present. The iqmod files pull in those two, because the iqmod system-level testbenches (for example `iqmod_mfb_lpf_riscv_tb_tran.sch`) drive the filter from the riscv XSPICE model and load it with the LC band-pass filter.


### Where Netlists and Simulation Output Go

`pin_netlist_dir` maps the folder of the schematic being netlisted to a `simulations/` folder:

| Schematic lives in | `netlist_dir` |
| --- | --- |
| `<x>/testbenches/xschem` | `<x>/testbenches/xschem/simulations` |
| `<x>/schematic/xschem` | `<x>/testbenches/xschem/simulations` |
| `.../cace/templates` | `.../cace/templates/simulations` |
| anywhere else (a PDK example) | left at the value the `xschemrc` pinned |

It runs twice: once while the `xschemrc` is read, using that file's own folder, and again through Xschem's `load_file_postprocess` hook for every schematic that is opened afterwards. The second call is the important one. Because the chip top-level puts the macro folders on the library path, a macro testbench can be opened from a chip top-level session, and without the hook its netlist would land in `testbenches/xschem/simulations/`. Its relative includes such as `.include ../../../netlist/pex/iqmod_top_pex.spice` are resolved by ngspice relative to the netlist file, so they would then point at the wrong tree and the simulation would abort. With the hook, the netlist always lands next to its own schematic and the includes resolve. The hook acts only on a schematic loaded at the top of the hierarchy (`xschem get currsch` is 0), so descending into a macro, by hand or through `save_params` when a testbench writes its `.save` file, keeps the `netlist_dir` of the testbench.

A `set netlist_dir` passed on the Xschem command line still wins, because `--command` runs after the file is loaded. The LVS netlist targets rely on this to write into `netlist/schematic/` instead.

All `simulations/` folders are generated and git-ignored.


### Which File Is Used

- The Makefile targets always name one explicitly with `--rcfile`, so a target behaves the same from any working directory.
- Inside the container, [`.designinit`](../.designinit) only exports the PDK variables. It does not wrap `xschem`, so a plain `xschem <file>` uses whatever the current directory provides.
- Starting Xschem from within one of the folders in the table above picks up that folder's file, which is the normal interactive case.
- `make open` starts Xschem in the file's own directory, so the same rule applies to every button of the file browser, see [Open the Design Files](#open-the-design-files).


## Makefile Structure

The whole flow is driven by Makefiles. The top-level `Makefile` builds the chip, and every component under [`macros/`](macros/) and [`ip/`](ip/) has its own `Makefile` and `README.md` following the same conventions (`make help`, `make all`, and so on). You can run each component from the top level or directly from inside its own folder. The `macros/` folder also has a `Makefile` of its own with one target, `make macro FROM=<macro> NAME=<name>`, which starts a new macro as a renamed copy of an existing one, see [macros/README.md](macros/README.md#start-a-new-macro-from-an-existing-one).

At the top level, `make all` runs nine steps in this order:

1. `build-all` initialises the submodules and builds every component by calling its own `all` target: bondpad, RF pad, logos, and finally the chip assembly with `build-top` (LibreLane with logo and fill insertion, copy-back of all artifacts, the manifest, final GDS render, run summary). It does not build the macros, see [Build All](#build-all).
2. `lint-verilog` lints the chip RTL with Verilator (see [Lint the Chip RTL](#lint-the-chip-rtl)).
3. `lec` proves the chip netlist of this build equivalent to the RTL (see [Logic Equivalence Check (LEC)](#logic-equivalence-check-lec)).
4. `check-macro-xor` compares each macro and IP block in the chip GDS with the GDS it comes from (see [Check the Macros in the Chip GDS](#check-the-macros-in-the-chip-gds)).
5. `klayout-drc-regular` (the sign-off deck), `gdscheck-drc-regular` and `davinci-drc-regular` run the DRC of the final `tinywhisper_top_logo_fill` GDS, KLayout and DaVinci without the recommended rules (`DRC_RECOMMENDED=0`), as in the templates. A violation stops `make all`, and KLayout, gdscheck and DaVinci report violations on this chip (see [Design Rule Check (DRC)](#design-rule-check-drc)). `magic-drc` is left out until its findings on the chip are resolved.
6. `check-via-redundancy` reports the single cuts whose failure opens a net, and `check-current-density` checks the DC current of the wires and vias against the PDK limits, which stops `make all` above a limit (see [Via Redundancy and Current Density](#via-redundancy-and-current-density)). The chip fails the current density check on its committed layout until #57 is fixed.
7. `klayout-lvs` and `magic-lvs` run the top-level LVS on the final `tinywhisper_top_logo_fill` GDS at transistor level, pad names included (see [Top-Level Layout Versus Schematic (LVS)](#top-level-layout-versus-schematic-lvs)). A mismatch stops `make all`.
8. `sim-all` runs the top-level RTL and gate-level simulations on the netlists produced by this build. Its line in `make all` is commented out at the moment, so run it on its own.
9. `bondplan` generates the bonding diagram, the bondwires, and the pin table.

Every component follows the same principle. The simulations always run last, so they use the artifacts that the same invocation has just produced.

| Makefile | `all` flow |
| --- | --- |
| [`macros/riscv/`](macros/riscv/) (digital) | lint -> build (FPGA and LibreLane) -> LEC (against the RTL, with its mutant check) -> simulate -> via redundancy, current view and current density. DRC and LVS run inside the LibreLane flow. The XSPICE model is a committed source file, rebuilt only when the riscv RTL enables it. |
| [`macros/iqmod/`](macros/iqmod/) (analog) | verify (DRC, LVS, PEX) -> build (LEF, LIB, Verilog stub, GDS, render) -> simulate -> via redundancy, current view and current density |
| [`macros/coupled_resonator_lc_bpf/`](macros/coupled_resonator_lc_bpf/) (schematic-only) | simulate |
| [`ip/*`](ip/) (bondpad, RF pad, logos) | build -> verify (DRC, and LVS on the RF pad) |
| top level | build -> lint -> verify (LEC, macro XOR, DRC, via redundancy, current density) -> simulate -> package |

The following sections describe the top-level targets in detail. The macro and IP targets are documented in the `README.md` of the respective subfolder.


## Makefile Targets

### Show Available Targets

The default Make target is `help`, so running `make` prints usage and all available targets with short descriptions.

```sh
make
make help
```


### PDK Guard

Every target except `help`, `clean` and `clean-all` needs the `ihp-sg13g2` PDK. A wrong `$PDK`, for example `ihp-sg13cmos5l`, silently mixes technologies: LibreLane hardens against the wrong tech LEF and standard cells, DRC and LVS run against the wrong rule deck, Magic reads the wrong `magicrc`, and the results look valid. The Makefile therefore compares `$PDK` against `REQUIRED_PDK` once when it is parsed, before any target runs:

```sh
$ sak-pdk ihp-sg13cmos5l
$ make librelane
Makefile:28: *** PDK is "ihp-sg13cmos5l", but this chip needs "ihp-sg13g2". Run `sak-pdk ihp-sg13g2` in this shell and retry, or pass REQUIRED_PDK= to skip this check.  Stop.
```

The check is a parse-time conditional at the top of the Makefile, not a prerequisite of each target, so it costs nothing and cannot be forgotten when a target is added. `help`, `clean` and `clean-all` are exempt, so the usage text and the cleanup still work under any PDK, and so is `run-summary`, which reads only the LibreLane run. `open` is not exempt: it launches Xschem, KLayout and Magic, which all read the selected PDK. The macro and IP Makefiles carry the same guard, so the recursive `make -C` calls of `build-all` are checked as well.

Switch the PDK with `sak-pdk ihp-sg13g2`, which also sets `PDKPATH`, `KLAYOUT_PATH`, `SPICE_USERINIT_DIR` and `STD_CELL_LIBRARY`. To run a single target against another PDK anyway, pass an empty `REQUIRED_PDK`:

```sh
make <target> REQUIRED_PDK=          # skip the check
make <target> REQUIRED_PDK=<pdk>     # require a different PDK
```


### Open the Design Files

Opens a file browser for this folder with `sak-open.py` from the [IIC-OSIC-TOOLS](https://github.com/iic-jku/IIC-OSIC-TOOLS), one button per design file, grouped by directory:

```sh
make open
```

All file types are ticked at startup, each checkbox showing how many files of that type the tree holds. `None` and `All` untick or tick every type at once, and `Rescan` rereads the tree immediately. The filter field keeps only the files whose path contains the typed text (case-insensitive), so `iqmod` reduces the list to the iqmod macro. Clicking a directory heading folds it away. Hovering a button shows the file's size and age in the status line at the bottom. A right click on a button opens a menu with `Cell view` (all views of that cell, for example its `.sch`, `.sym`, `.gds` and `.nl.v`, wherever they live in the tree), `Scope here` (rescan from that file's directory), `Fold all`, `Save view` (remember the folded directories and ticked types for this tree), `Open shell` and `Copy path`.

Clicking a button launches the matching tool in the file's own directory, so Xschem finds its `simulations/` folder and KLayout its run outputs where they belong:

| File type | Tool |
| --- | --- |
| `.sch`, `.sym` | Xschem |
| `.gds`, `.gds.gz`, `.oas`, `.oas.gz` | KLayout in edit mode |
| `.mag` | Magic |
| `.vcd`, `.fst`, `.gtkw` | GTKWave |
| `.raw` | gaw (ngspice rawfile) |
| `.png`, `.pdf` | the desktop's handler (`xdg-open`) |
| `.sv`, `.svh`, `.v`, `.vh`, `.vhd`, `.vhdl`, `.spice`, `.cir`, `.sp`, `.cdl`, `.sdc`, `.lef`, `.lib`, `.tcl`, `.mk`, `.yaml`, `.json`, `.py`, `.qmd`, `.tex`, `.md` and `Makefile` | gvim |

Only these types get a button. Files with any other extension (`.sh`, `.svg`, `.pcf`, `.save`, `.rpt`, `.txt`, `.csv` and so on) are not listed.

Schematics and symbols that belong to one design unit share a single tabbed Xschem instance instead of one process per click. The unit is the nearest ancestor holding a `Makefile`, so each macro and the top level get their own instance. Every tab then writes its netlists to the folder that macro's `xschemrc` pins, see [Xschem Configuration](#xschem-configuration).

The tree is rescanned every 15 s, so files a running flow produces appear on their own and are highlighted for a minute. Generated directories are skipped by default: `runs/`, `sim_build/`, `obj_dir/`, `simulations/`, `__pycache__/`, `_freeze/` and `.git/`. The Xschem `simulations/` folder is one of them, so the `.raw` files show up only with `--all`. Pass extra options with `OPEN_ARGS`:

```sh
make open OPEN_ARGS=--all              # include the build outputs
make open OPEN_ARGS="--prune backups"  # skip one more directory name
```

At most 400 buttons are drawn at once, because each one is an X window, and what is left out is stated at the end of the list. That cap is easy to hit with `--all`: at the top level it pulls in the LibreLane run directories, the riscv views and every simulation output, tens of thousands of files. Use `--all` from the folder you actually care about, or narrow it with `--prune`, rather than at the top level.

> [!NOTE]
> This target needs a display. Run it inside the container's VNC/noVNC desktop or over X11 forwarding. In a shell-only container it stops with `cannot open a window`. The `.png` and `.pdf` buttons hand the file to the desktop's registered handler, so those two need the full VNC/noVNC session and do not work over a bare X forward.


### Initialise Git Submodules

Initialises and updates the repository submodules (for example [ArtistIC](https://github.com/pulp-platform/artistic) in `flow/artistic/`):

```sh
make init-submodules
```

A clone made with `git clone --recurse-submodules` has them already. Run this after any other clone, or whenever submodule pointers are updated. Without `flow/artistic`, every LibreLane run of the chip stops when it loads its configuration, on the path of `CHIP_FINISH_ARTISTIC_DIR`.


### Lint the Chip RTL

To lint the chip RTL (`rtl/tinywhisper_top.sv` and `rtl/tinywhisper_core.sv`) with Verilator against the IO cells and the stubs of the macros and logos, once with and once without the power pins, run:

```sh
make lint-verilog
```

Verilator cannot read the PDK model of `sg13g2_IOPadAnalog`, whose `pad` and `padres` drive each other, so the IO cells come in as black boxes that Yosys writes from that model, the way LibreLane's own lint step reads them. `rtl/lint_waivers.vlt` waives the unused and undriven signals and file names of the black boxes and the macro stubs, and the case-only difference between the `clk_pad` and `rst_n_pad` instances and their ports. Every other warning fails the target. The run without the power pins leaves the supply pins of the pads unconnected and so waives `PINMISSING`, the run with them checks every pin list. `make all` runs it right after `build-all`. LibreLane lints the same RTL in its first step too, but its warnings do not stop the flow.


### Simulation

We use [cocotb](https://www.cocotb.org/), a Python-based testbench environment, for the verification of the chip.
The underlying simulator is [Icarus Verilog](https://github.com/steveicarus/iverilog).
Verilator cannot build the Verilog models of the IO pads, so the chip testbench stops under `SIM=verilator`.
The cocotb testbench of the `riscv` macro also runs on Verilator, see [`macros/riscv/README.md`](macros/riscv/README.md).

The simulation targets accept an optional `CELL` variable (default: `tinywhisper_top`).
The testbench is located in `testbenches/cocotb/tinywhisper_top_tb.py`. To run the RTL simulation, use:

```sh
make sim-rtl-cocotb
```

To run the gate-level (GL) simulation with cocotb, use:

```sh
make sim-gl-cocotb                # the test test_cpu_fibonacci_fast
make sim-gl-cocotb GL_TESTS=      # all eight tests
```

`GL_TESTS` selects the gate-level tests by a regular expression, as in the riscv macro. The runner simulates the unpowered netlist with `USE_POWER_PINS` undefined, since defining it, also as `False`, makes every cell output X. It drives every input pad to its idle level and fails when a test fails, which cocotb does not do on its own outside pytest.

To estimate the power of the chip from the switching activity of the gate-level cocotb simulation, use:

```sh
make sim-gl-power-cocotb
```

It runs `sim-gl-cocotb`, converts the waveform to `testbenches/cocotb/sim_build/tinywhisper_top.vcd` with `fst2vcd`, and runs OpenSTA with `scripts/sim_gl_power.tcl` at the default corner `nom_typ_1p50V_25C`. OpenSTA reads the Liberty files of the standard cells and the IO cells, the chip netlist `netlist/nl/tinywhisper_top.nl.v` with the SPEF `netlist/spef/tinywhisper_top.nom.spef` and the SDC `netlist/sdc/tinywhisper_top.sdc` that `copy-netlist` copies from the LibreLane run, and the final netlist and SPEF of the `riscv_top` macro. The CPU thus counts with its cells and wires, while the Liberty model of the macro has no power data. The report `verification/reports/sim_gl_power_cocotb.rpt` lists the power per group (`Pad` holds the IO cells) and for the `riscv_top` instance, and the target fails if a pin gets no activity from the simulation. The estimate is the mean over the tests of `GL_TESTS`, by default the Fibonacci program of `test_cpu_fibonacci_fast`. The `iqmod_top` macro has no Liberty file and counts as 0 W, and the outputs drive the 6 fF of `OUTPUT_CAP_LOAD` in the SDC instead of a board. The SDC creates the clock on the pin `clk_pad/p2c` of the clock pad, not on a port, so OpenSTA takes the clock activity from the waveform as well: the estimate holds for the 56 MHz of the testbench, although `CLOCK_PERIOD` in `flow/librelane/config.yaml` is 17 ns (58.8 MHz). The other limits, the mean over the run and no glitches, are those of the riscv macro, see [`macros/riscv/README.md`](macros/riscv/README.md#gate-level-power-estimation).

To run the gate-level simulation with Xschem, use:

```sh
make sim-gl-xschem
make sim-gl-xschem TB=<testbenchname>
```

The testbench is selected with the `TB` variable, given without the `.sch` extension (default: `<CELL>_tb_tran`). All testbench schematics are located in `testbenches/xschem/`, and the generated netlists are written to `testbenches/xschem/simulations/`.

Every testbench pulls in a FET `.save` file through its `SAVE` code block (for example `.include tinywhisper_top_tb_tran.save`). That file lists the operating-point parameters of every transistor (`ids`, `gm`, `gds`, `vth` and so on), which the `annotate_fet_params` symbols and the `Annotate OP` launcher read back from the raw file. The include uses the bare file name, so it resolves inside `testbenches/xschem/simulations/`, where ngspice runs. Both `sim-gl-xschem` and the schematic's `Simulate` launcher write the file on every run, so it always matches the devices currently in the schematic and a fresh clone needs no manual export. Xschem's **IHP > Create FET .save file** menu entry writes the same file by hand.

The simulation runs in **batch mode**: the target netlists the testbench with `xschem netlist` and then invokes `ngspice -b` directly instead of using `xschem simulate`. `xschem simulate` would spawn an interactive ngspice in a terminal detached from `make`: the target would return immediately, the result would never be checked, and the process (with its X server) would leak. Running the simulator directly makes `make` block until the run finishes and see its exit status.

Because the run is headless, the `plot` commands in a testbench's `.control` block are a no-op and no plot windows appear. Every testbench instead exports its results with `wrdata` to `testbenches/xschem/plot_simulations/data/`, from where they are plotted with `sim-view-xschem`.

> [!NOTE]
> `sim-gl-xschem` is part of `sim-all`, but it may take a long time depending on the hardware used.

To plot the Xschem simulation results, use `sim-view-xschem`. It runs a plotting script from `testbenches/xschem/plot_simulations/` (`SIM_PLOT_DIR`), selected with the `SCRIPT` variable, given without the `.py` extension (default: `plot_<CELL>`), and reproduces the plots of the testbench's `.control` block with matplotlib from the exported data in `plot_simulations/data/`:

```sh
make sim-view-xschem                      # run the default plotting script (plot_<CELL>)
make sim-view-xschem SCRIPT=<scriptname>  # run another plotting script
```

The target runs `SHOW_PLOTS=1 python3 testbenches/xschem/plot_simulations/$(SCRIPT).py`. Every script writes its figures to `testbenches/xschem/plot_simulations/figures/`. Run through `sim-view-xschem`, the script additionally opens the plot windows when a display is available (e.g. the container's X/VNC session). Headless, only the figures are written.

> [!NOTE]
> `sim-view-xschem` is intentionally **not** called by `sim-all`.

The cocotb simulations generate a waveform file under `testbenches/cocotb/sim_build/tinywhisper_top.fst`.
You can view it with a waveform viewer such as [GTKWave](https://gtkwave.github.io/gtkwave/) or [Surfer](https://surfer-project.org/).
The waveform viewer can be changed with `WAVEFORM_VIEWER=<gtkwave|surfer>` (default: `gtkwave`).

```sh
make sim-view-cocotb                                          # view tinywhisper_top waveform with GTKWave (default)
make sim-view-cocotb WAVEFORM_VIEWER=surfer                   # use Surfer instead
```

Each cocotb simulation folder contains a pre-configured waveform layout file (`<CELL>_tb.gtkw` for GTKWave, `<CELL>_tb.surf.ron` for Surfer).
The view target loads it automatically together with the current `.fst`, so signal formatting is preserved across runs.

To run all non-interactive simulation targets in sequence (RTL cocotb, GL cocotb, the power estimate from GL cocotb, and GL Xschem), use:

```sh
make sim-all
```

> [!NOTE]
> `sim-view-cocotb` is intentionally **not** called by `sim-all`.
> It opens a waveform viewer GUI (GTKWave or Surfer), which blocks the shell until the window is closed.
> It is designed for interactive use and must be called manually after the simulation has completed.


### LibreLane Flow

Run the LibreLane flow with:

```sh
make librelane
```

Additional targets are available for different DRC configurations:

- `make librelane-nodrc` – run LibreLane without DRC checks
- `make librelane-magicdrc` – run LibreLane with only Magic DRC checks
- `make librelane-klayoutdrc` – run LibreLane with only KLayout DRC checks
- `make librelane-synth` – run LibreLane up to synthesis and its checks (Verilator lint, Yosys, unmapped cells), which takes seconds and finds RTL that does not synthesize before a full run

These targets are also available for the digital macros. After the LibreLane flow completes successfully, the generated views are saved under `flow/final/`. `librelane-synth` saves none, so run the full flow again before the copy targets: `copy-reports` and `add-logo-fill` read the last run and fail on a synthesis-only one, and `copy-gds`, `copy-netlist` and `copy-render` would copy the views of an older run from `flow/final/`.


### View the Design

After completion, you can view the design using the OpenROAD GUI:

```sh
make librelane-openroad
```

Or using KLayout:

```sh
make librelane-klayout
```

These commands are also available for the digital macros.


### Copy Important Reports

To copy the Yosys synthesis checks, antenna reports, post-PnR timing summary, per-corner power reports, IR-drop report, LVS report, manufacturability report, and the metrics of the run (`metrics.json` and `metrics.csv`, every count, slack and area the flow measured) from the latest LibreLane run into `verification/reports/`, run:

```sh
make copy-reports
```

This only works if the latest run completed without errors. This command is also available for the digital macros. The two lines of `copy-reports` that copy `drc.magic.rpt` and `drc.klayout.json` are commented out, since `build-top` runs `librelane-nodrc` (see [Build Top](#build-top)), and they work after `librelane`, `librelane-magicdrc` or `librelane-klayoutdrc`, which run the DRC steps.


### Record the Build

To record the container image tag, the PDK and its commit, the LibreLane version and the git commit of the chip run in `verification/reports/manifest.txt`, run:

```sh
make manifest
```

`make build-top` runs it after `copy-reports`, which deletes that folder. The sources line reads `uncommitted changes` when the `Makefile`, `rtl/` or `flow/` differ from the commit or hold new files, and `committed` otherwise. The views of the macros and IP blocks are left out, since `make all` rebuilds them from unchanged sources into other bytes. It reads the image and the PDK of the shell it runs in, so run it in the container of the run. Git refuses a repository that another user owns, for example one mounted from Windows into the container: the git and sources lines then read `unknown`, and the message of git names the `git config --global --add safe.directory` line that allows it.


### Summarize the Run

To summarize the latest LibreLane run with `sak-run-summary.py` in `verification/reports/run_summary.txt` (setup and hold slack per corner, the DRC, LVS, antenna and routing counts, the area, the slowest steps and the final views), run:

```sh
make run-summary
```

It fails on a non-zero count, on a setup or hold violation and on a run that wrote no final metrics. A `-` instead of a count means that the run skipped that check (`librelane-nodrc` skips both DRC steps), so a run that LibreLane's `--to` stopped early can pass. `make build-top` runs it last, on the complete run it has just made, so the outputs of a failing run are copied before it stops. `make copy-reports` deletes `verification/reports/` first, so run `run-summary` after it. `--max 0` lists every step, so the slowest steps are those of the whole run and not of its first 20.


### Copy the Final GDS

To copy and compress the latest GDS from `flow/final/gds/` into `layout/`, run:

```sh
make copy-gds
```

`gzip -n` leaves the file name and the date out of the gzip header, so the same GDS gives the same `.gds.gz`.


### Copy the Final Netlist

To copy the latest SPICE, PnL, and NL netlists from `flow/final/spice/` into `netlist/spice/`, from `flow/final/pnl/` into `netlist/pnl/`, and from `flow/final/nl/` into `netlist/nl/`, the SPEF of the nominal corner from `flow/final/spef/nom/` into `netlist/spef/`, and the SDC from `flow/final/sdc/` into `netlist/sdc/`, run:

```sh
make copy-netlist
```

This only works if the latest run completed without errors.


### Copy the Final Render

To copy the latest LibreLane chip render from `flow/final/render/` into `render/img/`, run:

```sh
make copy-render
```

This creates `render/img/tinywhisper_top_librelane.png`. This only works if the latest run completed without errors.


### Render Top Layout

Renders the final top-level GDS `layout/tinywhisper_top_logo_fill.gds.gz` (with logo and filler) with `sak-render.py` from the [IIC-OSIC-TOOLS](https://github.com/iic-jku/IIC-OSIC-TOOLS):

```sh
make render-gds
```

Three images are written to the `render/img/` folder:

- `tinywhisper_top_white.png` and `tinywhisper_top_black.png`: all physical mask layers, on a white and on a black background.
- `tinywhisper_top_black_TM2.png`: only `TopMetal2`, `TopVia2`, the `TopMetal2` filler and `Passiv` on a black background, which shows the chip logo and the padframe.

All three images are 2048 px wide and rendered with 4x oversampling. `sak-render.py` reads the layer colours from the PDK's own KLayout layer properties and crops to the drawn geometry, so the images have no border margin.

This only works if the latest run completed without errors. This command is also available for the digital macros.


### Build Bondpad

To build the bondpad in the `ip` folder, run the following command:

```sh
make build-bondpad
```


### Build RF Pad

To build the [RF pad](ip/sg13g2_ip__rfpad_70x70/README.md) in the `ip` folder, run the following command. The chip does not use it by default, the README of the IP lists what a chip needs for it.

```sh
make build-rfpad
```


### Build Logos

To build the logos in the `ip` folder, run the following command:

```sh
make build-logos
```


### Build Macros

To build a specific macro, run the corresponding target from the `Makefile`. To build all currently enabled macros, run:

```sh
make build-macros
```

#### Build Digital Macros

The following command builds the `riscv` digital macro:

```sh
make build-riscv
```

For each digital macro this dispatches to its in-tree `make all`, which runs the macro's full flow: lint, build (FPGA and LibreLane, including netlists), verify (DRC and LVS within the LibreLane flow, then `lec` and `lec-mutant` against the RTL) and simulate. The simulations run after the build, so the gate-level simulations run on the netlists produced by this build.

The FPGA part of that build emulates the macro on a [pico-ice](https://pico-ice.tinyvision.ai/) board (Lattice iCE40UP5K). The flow is split into a board-independent part and one folder per board, selected with `BOARD=`, so a further board is one folder with its `Makefile` and pin constraints. See [macros/riscv/fpga/README.md](macros/riscv/fpga/README.md) for the pin assignment, the toolchain notes, and how to add one.

> [!TIP]
> Each macro has its own `Makefile` and `README.md` with additional targets, such as linting, simulation, and verification.
> For example, to lint the RISC-V CPU or run its simulation, refer to [ihp130/macros/riscv/README.md](macros/riscv/README.md).

#### Build Analog Macros

Each analog macro has a `klayout-verify` target that runs DRC, LVS, and PEX for the top-level cell, `gdscheck-drc` and `davinci-drc` targets for the gdscheck and DaVinci DRC, and a `magic-verify` target that runs LVS and PEX. `magic-drc` runs the Magic DRC on its own.

To build the IQ modulator macro:

```sh
make build-iqmod
```

For each analog macro this dispatches to its in-tree `make all`, which runs the macro's full flow: verify (DRC, LVS, PEX), build, and simulate. The simulations run after the verification, so the top-level testbench includes the PEX netlist produced by this run.

All analog macros are included in `build-macros` alongside the digital macros.


### Build Top

To run LibreLane for the top-level chip, including the logo and the fill structures, copy the resulting reports, both GDS, the netlist, and the chip render back into the source tree, record what built it, render the final GDS, and summarize the run, run:

```sh
make build-top
```

Internally this executes (in order): `librelane-nodrc` -> `copy-reports` -> `manifest` -> `copy-gds` -> `copy-netlist` -> `copy-render` -> `render-gds` -> `run-summary`.

> [!NOTE]
> `build-top` runs `librelane-nodrc` on purpose: the flow's KLayout DRC trips on IHP's `metal1_pin_offgrid` rule on the pad ring ([IHP-Open-PDK#683](https://github.com/IHP-GmbH/IHP-Open-PDK/issues/683#issuecomment-4065791975)), and the [DRC targets](#design-rule-check-drc) check the GDS afterwards, with KLayout, gdscheck, DaVinci or Magic.


### Build All

To initialise submodules, build the bondpad and the RF pad, build the logos, build the macros, and run the full `build-top` flow, run:

```sh
make build-all
```

> [!NOTE]
> The `make build-all` target does **not** currently call `make build-macros`: the RISC-V CPU is built with nix-shell and the top-level with the `next` IIC-OSIC-TOOLS release, for the [auto-taper patch](https://github.com/FPGA-Research/heichips25-tapeout/blob/8944926f1f49e382616fbdd150e356bbdcf23b8c/nix/disable_auto_taper.patch#L4).
> To build specific macros, use `make build-riscv`, `make build-iqmod`, or `make build-macros` to build all enabled macros separately.

This is useful if you want to rebuild the chip from scratch. Clone the repository, enter the IIC-OSIC-TOOLS environment, and run `make build-all`.


### Add Logo and Fill

The LibreLane flow adds the TinyWhisper logo and the fill structures itself, with two steps from the plugin [`flow/librelane/plugins/librelane_plugin_chip_finish.py`](flow/librelane/plugins/librelane_plugin_chip_finish.py) in place of `KLayout.Filler`, after the seal ring:

- `ChipFinish.Logo` draws `flow/logo/tinywhisper_logo_mono.png` with [ArtistIC](https://github.com/pulp-platform/artistic) on TopMetal2 and adds nofill rectangles (`134/23`, `126/23`) 20 µm around it. It puts the logo and the contents of the `tinywhisper_top` top cell, its pins and labels with them, into the new top cell `tinywhisper_top_logo_fill`, since the top-level LVS compares pin names only on the top cell.
- `ChipFinish.Fill` adds the fill with the tool in `FILLER`, checks it and adds the die outline on `189/0` for the density checks. The step fails when fill lies on a layer's drawing or its nofill datatype, metal fill on `NoMetFiller`, or fill outside the seal ring, and when `klayout` or `magic` leave a fill layer empty. `gdsfill` skips a layer that already meets its density target, so for it an empty layer is a warning.

Both steps write `tinywhisper_top_logo_fill.gds`, whose top cell `tinywhisper_top_logo_fill` holds the contents of the `tinywhisper_top` top cell, the logo and the fill. The GDS of the flow stays `tinywhisper_top.gds` without logo and fill, and `make copy-gds` copies both into `layout/`. The `CHIP_FINISH_*` variables in `flow/librelane/config.yaml` set the logo image, its position relative to `CORE_AREA`, the fill layers with their keep-outs and the KLayout fill distances.

The `FILLER` parameter selects the fill tool:

| `FILLER` | Tool | Notes |
| --- | --- | --- |
| `klayout` _(default)_ | KLayout filler macros of the PDK | Fill distances from `CHIP_FINISH_KLAYOUT_DISTANCES`, set in copies of the macros. Gives the same layout as the former `scripts/add_logo_fill.sh`. |
| `magic` | `generate_fill.py` of the PDK | Fixed fill pattern. Needs the `generate_fill.py` of image 2026.12 or later, which carries [IHP-Open-PDK#1382](https://github.com/IHP-GmbH/IHP-Open-PDK/pull/1382): without it, the script also fills the band between the seal ring and the die edge ([IHP-Open-PDK#1381](https://github.com/IHP-GmbH/IHP-Open-PDK/issues/1381)), so the step fails. |
| `gdsfill` | [gdsfill](https://github.com/aesc-silicon/gdsfill) | Fills towards a density target per layer (`CHIP_FINISH_GDSFILL_CONFIG`). Needs gdsfill 0.1.12 or later, which image 2026.12 ships: 0.1.11 fills the nofill layers and `NoMetFiller` ([gdsfill#56](https://github.com/aesc-silicon/gdsfill/issues/56)), so the step fails with it. |

To redo only the logo and the fill on the last LibreLane run, for example with another fill tool, run:

```sh
make add-logo-fill
make add-logo-fill FILLER=gdsfill
```

This reruns `ChipFinish.Logo` and `ChipFinish.Fill` on the state of the last LibreLane run in `flow/librelane/runs/`, which has to be a complete run of a `librelane*` target, and copies `tinywhisper_top_logo_fill.gds.gz` into `layout/`. Without such a run, for example on the committed GDS, the two steps run on a given GDS in a new run, which writes `tinywhisper_top_logo_fill.gds` into its `*-chipfinish-fill` step folder:

```sh
gzip -dc layout/tinywhisper_top.gds.gz > /tmp/tinywhisper_top.gds
PYTHONPATH=flow/librelane/plugins librelane flow/librelane/config.yaml --pdk ${PDK} --pdk-root ${PDK_ROOT} --manual-pdk \
    -c CHIP_FINISH_FILLER=klayout --from ChipFinish.Logo --to ChipFinish.Fill -e gds=/tmp/tinywhisper_top.gds
```


### Design Rule Check (DRC)

Runs DRC on the GDS layout in `layout/`. All four flows use `sak-drc.sh` and write their reports into per-cell run folders: `verification/drc/<CELL>.magic.drc/` (Magic), `verification/drc/<CELL>.klayout.drc/` (KLayout, `.lyrdb`), `verification/drc/<CELL>.gdscheck.drc/` (gdscheck, `.lyrdb`) and `verification/drc/<CELL>.davinci.drc/` (DaVinci, `.lyrdb`). The run folders are wiped at the start of each run, so they always reflect the latest run only.

The `DRC_LEVEL` parameter selects the KLayout DRC level, the gdscheck suite and the DaVinci rule set (`sak-drc.sh -l`). It is ignored by `magic-drc`, since Magic has no selectable rule decks and always runs the full rule set compiled into the PDK's Magic tech file:

- `precheck` = the foundry precheck rule set and the pin checks (fast iteration)
- `macro` = block-in-isolation sign-off: the full FEOL and BEOL rules with off-grid, angle, recommended and pin checks, without chip-level density, the extra rules and antenna (default)
- `regular` = full-chip sign-off: all checks, including density, the extra rules and antenna

For the IHP Open-PDK, `sak-drc.sh` passes `--precheck_drc --no_density --no_offgrid --no_angle --disable_extra_rules --no_recommended` for `precheck`, `--no_density --disable_extra_rules` for `macro` and `--antenna` for `regular` to the PDK's `run_drc.py`, which adds the pin checks at every level:

| Check | `precheck` | `macro` _(default)_ | `regular` |
| --- | :---: | :---: | :---: |
| Foundry precheck rule set | ✓ | ✓ | ✓ |
| Pin / label | ✓ | ✓ | ✓ |
| Full FEOL + BEOL rules | – | ✓ | ✓ |
| Off-grid / angle | – | ✓ | ✓ |
| Recommended rules | – | ✓ | ✓ |
| Extra rules | – | – | ✓ |
| Density (full-chip fill) | – | – | ✓ |
| Antenna | – | – | ✓ |

The `DRC_RECOMMENDED` parameter (`sak-drc.sh -R`) set to `0` leaves the recommended rules out of `klayout-drc-regular`, `klayout-drc`, `davinci-drc-regular` and `davinci-drc` at `macro` and `regular`. They are advisory, their names end in `R` (`Pad.fR` with the metal appended, as `Pad.fR_TM1`), and `precheck` and the gdscheck levels never run them. `make all` sets it for the chip DRC, as in the templates, whose chips fail only these rules at `regular`, all at IHP's IO cells. On `tinywhisper_top_logo_fill`, KLayout reports 331 recommended items at `regular`, 319 `Pad.fR_*` inside IHP's IO cells and 12 `Pad.d1R` in the bondpads next to them, and DaVinci the same 319 `Pad.fR_*`. `klayout-drc-regular` on its own still checks them, so run it once before a tapeout and review every item outside the IO cells. `sak-drc.sh -R` needs the IIC-OSIC-TOOLS image from `2027.01` on.

The `DRC_JOBS` parameter (`sak-drc.sh -j`) sets how many jobs one run uses at most. The default is 4, or the CPU count if lower, for KLayout and every CPU the container may use for gdscheck, which runs as one process with that many threads, and for DaVinci, which plans its processes and threads from the CPUs it may use. Up to 4 jobs, `precheck` and `macro` run as one KLayout process with that many threads, and `regular` runs its four rule sets (main, extra rules, density and antenna) as parallel processes and writes the reports of the last three into the subfolders `maximal/`, `density/` and `antenna/` of the run folder. Above 4, `run_drc.py` splits the rule deck into its tables, one process each, and merges their reports into one. That only pays off for large layouts, for example `DRC_JOBS=8` to `16` for the full chip on a server, since every KLayout process needs about 0.5 GiB of RAM plus the layout.

**KLayout DRC (minimum)** runs a pre-check (`precheck`) KLayout DRC on the final top-level layout with logo and fill structures:

```sh
make klayout-drc-minimum
```

**KLayout DRC (regular)** runs a full (`regular`) KLayout DRC on the final top-level layout with logo and fill structures. `make all` runs it as its first DRC, without the recommended rules. On `tinywhisper_top_logo_fill` it reports 475 items, 144 of them without the recommended rules: 64 `TV1.a` and 64 `TV1.b` inside `iqmod_top`, 12 `TM2.b` east of it and 4 `NW.d` of the extra rules about 10 µm outside the lower corners of `riscv_top` and `iqmod_top`. So `make all` stops there. Each run takes about 35 min with 4 processes on a server:

```sh
make klayout-drc-regular
make klayout-drc-regular DRC_JOBS=16
make klayout-drc-regular DRC_RECOMMENDED=0
```

**KLayout DRC** runs a KLayout DRC at the selected `DRC_LEVEL`:

```sh
make klayout-drc
make klayout-drc CELL=tinywhisper_top
make klayout-drc CELL=tinywhisper_top DRC_LEVEL=regular
```

**Magic DRC** runs Magic's full DRC on the layout (`sak-drc.sh -m -p`), hierarchically except for the cells whose names match the IO and SRAM lists of the PDK (`libs.tech/magic/read_*_gds.tcl`). Read hierarchically, those cells report false errors, so Magic flattens them, as LibreLane's `Magic.DRC` does with `MAGIC_GDS_FLATGLOB`:

```sh
make magic-drc
make magic-drc CELL=tinywhisper_top
```

**gdscheck DRC** runs [gdscheck](https://github.com/aesc-silicon/gdscheck) (`sak-drc.sh -g`), a standalone DRC engine with its own IHP rule decks built into the binary. The DRC levels map onto its suites: `precheck` runs `precheck` (IHP's open-source precheck subset, which includes the density rules, so a single macro fails it), `macro` runs `core` (all geometric rules without density and antenna) and `regular` runs `main` (all rules, density and antenna included). The `GDSCHECK_SUITE` parameter (`sak-drc.sh -s`) replaces this mapping and also reaches the suites `density`, `antenna` and `recommended` (the advisory rules whose names end in `R`, not part of `main`). `gdscheck list-suites --process ihp-sg13g2` lists them. The `GDSCHECK_DECKS` parameter (`sak-drc.sh -D`) runs single rule decks instead of a suite, comma-separated, for example `activ,gatpoly` while working on those layers, and `gdscheck list-decks --process ihp-sg13g2` lists them. It cannot be combined with `GDSCHECK_SUITE`. The IHP layer decks include their fill and density rules, so a single cell can fail a deck run on a rule that `macro` does not check, for example the JKU logo on `M5.j` and `M5Fil.h` with `GDSCHECK_DECKS=metal5`.

**gdscheck DRC (minimum)** runs the `precheck` suite on the final top-level layout with logo and fill structures:

```sh
make gdscheck-drc-minimum
```

**gdscheck DRC (regular)** runs the `main` suite on the final top-level layout with logo and fill structures. `make all` runs it after the KLayout DRC:

```sh
make gdscheck-drc-regular
```

**gdscheck DRC** runs gdscheck at the selected `DRC_LEVEL`, `GDSCHECK_SUITE` or `GDSCHECK_DECKS`:

```sh
make gdscheck-drc
make gdscheck-drc CELL=tinywhisper_top
make gdscheck-drc CELL=tinywhisper_top_logo_fill GDSCHECK_SUITE=density
make gdscheck-drc CELL=tinywhisper_top_logo_fill GDSCHECK_DECKS=metal1,via1
```

**DaVinci DRC** runs [DaVinci](https://github.com/IHP-GmbH/davinci), IHP's DRC engine, with its [rule deck for the IHP PDKs](https://github.com/IHP-GmbH/davinci_IHP_PDK) (`sak-drc.sh -i`, in the IIC-OSIC-TOOLS image from `2027.01` on) and the rule values of the installed PDK. The DRC levels select the same rule groups as for KLayout in the table above, `precheck` with the minimum rule set of the deck (`--minimum_drc`), but `regular` leaves out the extra rules of the deck (`--maximal`), which it does not compare with KLayout. On `tinywhisper_top_logo_fill` it reports 421 markers at `regular` in about 3.5 min on 4 CPUs: 319 `Pad.fR_*` inside IHP's IO cells, 64 `TV1.a` and 32 `TV1.b` inside `iqmod_top` and 6 `TM2.b` east of it. `make all` runs DaVinci at `regular` with `DRC_RECOMMENDED=0` after the gdscheck DRC, as the templates do, which leaves the 102 `TV1.a`, `TV1.b` and `TM2.b` markers, in about 2.5 min on 4 CPUs.

**DaVinci DRC (minimum)** runs the `precheck` level on the final top-level layout with logo and fill structures:

```sh
make davinci-drc-minimum
```

**DaVinci DRC (regular)** runs the `regular` level on the final top-level layout with logo and fill structures. `make all` runs it after the gdscheck DRC, without the recommended rules:

```sh
make davinci-drc-regular
make davinci-drc-regular DRC_RECOMMENDED=0
```

**DaVinci DRC** runs DaVinci at the selected `DRC_LEVEL`:

```sh
make davinci-drc
make davinci-drc CELL=tinywhisper_top
make davinci-drc CELL=tinywhisper_top DRC_LEVEL=regular
```

> [!NOTE]
> KLayout is the sign-off DRC. Magic, gdscheck and DaVinci give a second, a third and a fourth opinion, and Magic and gdscheck report violations that the KLayout deck passes:
>
> - The `SG13_dev` `pmos` PCell draws an nBuLay ring under its n+ tap ring when `guardRingType` is `nwell`, as in `iqmod`. Magic reports `NBL.f` between that ring and the PMOS diffusion inside it, and gdscheck 0.2.0 reports `NBL.f` (26 in `iqmod_mfb_lpf`, 36 in `iqmod_mixer`, 140 in `iqmod_top`). The KLayout deck checks `NBL.f` only against P+ Activ in PWell, as IHP aligned it with the commercial deck in [IHP-Open-PDK#700](https://github.com/IHP-GmbH/IHP-Open-PDK/pull/700). Which reading is right is open in [IHP-Open-PDK#954](https://github.com/IHP-GmbH/IHP-Open-PDK/issues/954). gdscheck reads `NBL.f` like the KLayout deck since [aesc-silicon/gdscheck#51](https://github.com/aesc-silicon/gdscheck/pull/51), which came after 0.2.0.
> - Magic also reports 144 `MIM.e`, 16 `NBL.e` and 8 `pSD.e/f` on `iqmod_top`, which the KLayout deck does not report even at `regular`. Their cause is not traced yet.
> - Read hierarchically, Magic reports "This layer can't abut or partially overlap between subcells" in IHP's IO pads, which `magic-drc` avoids by flattening the subcells the PDK lists ([iic-jku/IHP-Open-PDK#89](https://github.com/iic-jku/IHP-Open-PDK/pull/89)).
> - On `tinywhisper_top_logo_fill`, gdscheck 0.2.1's `main` suite reports 175 hits: 12 `NBL.f`, 128 `TV1.a` and 32 `TV1.b`, all inside `iqmod_top`, and 3 `TM2.b` in the pad ring east of it. None of them is traced yet. DaVinci reports the same rules with other counts, 64 `TV1.a` and 32 `TV1.b` inside `iqmod_top` and 6 `TM2.b` east of it, while `iqmod_top` passes it on its own. The KLayout deck reports them too, 64 `TV1.a`, 64 `TV1.b` and 12 `TM2.b`, plus 4 `NW.d` of its extra rules next to the lower corners of `riscv_top` and `iqmod_top`.
>
> A flow stops on a violation of any engine it calls, so the flows leave the Magic DRC out until the fixes are in the container: its lines are commented out in `magic-verify`, in the IP `all` and in `make all`, and `magic-drc` still runs it on its own. gdscheck and DaVinci stay in. On the chip, the KLayout DRC already stops `make all` at the hits above, and gdscheck stops the `make all` of `iqmod` at its cells. To continue meanwhile, run the later steps directly (`bondplan`). Upstream calls gdscheck experimental, so a clean gdscheck run is no sign-off on its own.


### Top-Level Layout Versus Schematic (LVS)

LibreLane's own LVS ([`verification/reports/lvs.netgen.rpt`](verification/reports/lvs.netgen.rpt)) extracts the DEF with every standard cell, pad and macro as its LEF abstract and compares it with the powered Verilog. It never reads the GDS, and it compares no transistor of any macro. The top-level LVS compares the GDS itself with a transistor-level reference netlist of the whole chip, once with KLayout and once with Magic + Netgen:

```sh
make klayout-lvs                                 # KLayout LVS of layout/tinywhisper_top.gds.gz
make magic-lvs                                   # Magic + Netgen LVS of layout/tinywhisper_top.gds.gz
make klayout-lvs CELL=tinywhisper_top_logo_fill  # the same on the delivery GDS with logos and fill
make magic-lvs CELL=tinywhisper_top_logo_fill
```

`make all` runs both engines on `tinywhisper_top_logo_fill`, the GDS that goes to the foundry, after the DRC, and only their results are committed. On a compute server with eight runs sharing it, KLayout took 35 min and Magic + Netgen 23 min on `tinywhisper_top_logo_fill`.

**Reference netlist.** `klayout-lvs-netlist` and `magic-lvs-netlist` build it with [`scripts/lvs_top.py`](scripts/lvs_top.py) from the netlists the GDS was made from, listed in [`flow/lvs/config.yaml`](flow/lvs/config.yaml), and write it to `netlist/schematic/<CELL>_klayout.cdl` and `netlist/schematic/<CELL>_magic.spice`:

| Part of the chip | Netlist (KLayout / Netgen) |
| --- | --- |
| Pad ring, glue logic, macro instances | [`netlist/pnl/tinywhisper_top.pnl.v`](netlist/pnl/tinywhisper_top.pnl.v), the powered netlist LibreLane wrote |
| Digital macro `riscv_top` | [`macros/riscv/final/pnl/riscv_top.pnl.v`](macros/riscv/final/pnl/riscv_top.pnl.v) |
| Analog macro `iqmod_top` | [`iqmod_top_klayout.cdl`](macros/iqmod/netlist/schematic/iqmod_top_klayout.cdl) / [`iqmod_top_magic.spice`](macros/iqmod/netlist/schematic/iqmod_top_magic.spice), the netlists its own LVS matched |
| Standard cells | PDK `sg13g2_stdcell.cdl` / `sg13g2_stdcell.spice` |
| IO cells | PDK `sg13g2_io.cdl` / `sg13g2_io.spice` |

The script turns the Verilog into subcircuit calls with the pins mapped by name and applies the changes `config.yaml` lists. Each one is a fact of the input files, not of the layout:

- `no_devices`: the bondpads and the logos `sg13g2_ip__ce`, `sg13g2_ip__ce_names`, `sg13g2_ip__jku` and `sg13g2_ip__jku_names` hold metal, passivation openings and labels only, so they are left out by their exact name.
- Taps: the IO cells tie their wells with `ptap1` cards to a global `sub!`. KLayout runs with `--disable_tap_extraction` and Magic extracts no tap devices, so the script removes each tap card and merges its two nets.
- `pin_alias`: `padbare` of `sg13g2_IOPadAnalog` is the bond pad metal of `pad`. The PDK CDL has no such pin, and the PDK SPICE joins it to `pad` with a 1 mΩ resistor that the layout does not draw, so the script leaves the resistor out.
- `join`: `VSS` and `IOVSS` are one net in the layout, joined through the substrate.
- `flatten`: the IO clamps, diodes and three pad types split a net into pieces that only their parent joins. These cells are expanded into their callers, so that the comparer flattens their layout twins too.
- `magic_flatten`, Netgen only: five small cells inside the IO cells get the implant of a shared diffusion from a neighboring cell. Magic extracts each cell on its own and would short the output enable of the bidir pads to `vdd`, so it reads these cells flat (`sak-lvs.sh -F`).
- `diode_wl`, Netgen only: Magic writes W and L of a diode in the order of its orientation, so both netlists get the longer side as W (`sak-lvs.sh -D`).
- The CPU macro's GDS carries its own copy of each standard cell, renamed to `sg13g2_a21o_1$1` and so on when LibreLane merged the GDS, and the GDS of `iqmod_top` names one OTA `iqmod_mfb_lpf_ota_core_hybrid_bm$1`. The reference calls these names where the GDS uses them.
- KLayout gives a layout cell a pin only for a net that leaves the cell. A port that no instance connects, such as the output of the clock tree's load inverters in the CPU, is therefore left out of that cell for KLayout.

The header of each reference netlist lists every change and the MD5 of every input, so the netlist can be read and checked on its own.

**Reference and schematic.** The reference is digital on top: it starts from the netlist LibreLane placed and routed, so it holds every cell of the layout. The Xschem schematic [`schematic/xschem/tinywhisper_top.sch`](schematic/xschem/tinywhisper_top.sch) is drawn by hand for the simulations (`sim-gl-xschem`) and the documentation and is no LVS reference. It holds every pad and both macros, but not the corner and filler cells of the pad ring or the cells LibreLane adds: delay cells of the hold repair, antenna diodes, decaps and fillers. Only `make check-ports` compares it with the chip, and only the pins of its symbol, so a change of the top-level connections starts in `rtl/` and the schematic follows by hand.

**KLayout** runs `sak-lvs.sh -k`, the PDK's `run_lvs.py` in deep mode with `--disable_tap_extraction`, with `-J VSS,IOVSS` for the joined grounds. **Magic + Netgen** runs `sak-lvs.sh -m -H`: Magic extracts the GDS hierarchically, because a flat comparison of the chip does not finish, and Netgen compares it with the PDK setup, `mm_ok` deleted and the lines of [`flow/lvs/netgen_setup.tcl`](flow/lvs/netgen_setup.tcl) (`-N`), where the IO SPICE writes `R` next to W and L of a poly resistor and Magic does not. `lvs_top.py sak-args` takes the options of both engines from `flow/lvs/`. Both engines compare every cell at device level, the chip has no black box.

**Delivery GDS.** Both engines compare pin names only on the top cell. `ChipFinish.Logo` therefore merges the top cell of `tinywhisper_top`, with its routing, pin shapes and labels, into the new top cell `tinywhisper_top_logo_fill`, which also holds the logo and the fill cells (see [Add Logo and Fill](#add-logo-and-fill)). The run on the delivery GDS checks every pad name as the run on `tinywhisper_top` does, and both references write the chip under the name `tinywhisper_top_logo_fill`. `lvs_top.py` stops on a delivery GDS that still holds `tinywhisper_top` as a cell of its own: there the pad labels sit below the top cell, Netgen pairs the pins of `tinywhisper_top` by their connections, and two swapped pad labels would pass.

**Verdict.** For KLayout, `sak-lvs.sh` decides. With `-J` it judges the `.lvsdb` instead of taking the deck's verdict: every circuit pair has to match (a child that fails turns all its parents `Skipped` without naming a mismatch there), the pair of the checked cell has to be among them, and a report cut off while KLayout writes it fails. Every error KLayout records inside a matched pair fails the run as well, except the port mismatch that follows from `join`: the net of the joined `VSS` and `IOVSS` keeps both labels where the reference has one port (`-J`). The deck counts it as a failed comparison, which is why its own verdict is not used. Without `-J`, as on a chip without `join`, `sak-lvs.sh` takes the deck's verdict, which fails on any port mismatch. `lvs_top.py check` records the exit code of `sak-lvs.sh` with the circuit pairs of the report and each pair that did not match, and fails if the report contradicts an exit code of 0. For Netgen, `sak-lvs.sh` decides too: the report has to end with `Circuits match uniquely.` without property errors, and a cell that is empty in one netlist only, which Netgen then compares by its pins, fails. `lvs_top.py check` records that exit code in the same way, with the final result of the report. The result goes to `verification/lvs/<CELL>.klayout.lvs/<CELL>.lvs.summary` and `verification/lvs/<CELL>.magic.lvs/<CELL>.lvs.summary`. The KLayout database (`<CELL>.lvsdb`, 190 to 300 MB), both extracted netlists, the copy of the reference that Netgen reads and the Netgen setup that `sak-lvs.sh` writes stay in the run folders and are not committed. To see a mismatch, open the `.lvsdb` in KLayout (`Tools > Netlist Browser`, `File > Open`) together with the GDS.

**Negative control.** A pass only counts if a wrong reference fails. `--plant <cell>/<instance>:<pin>,<pin>` swaps two nets in the reference, `--plant <cell>/<instance>:<param>=<value>` changes a device parameter, for example `D` and `RESET_B` of a flip-flop inside the CPU macro:

```sh
python3 scripts/lvs_top.py netlist --engine klayout --top tinywhisper_top --cell tinywhisper_top --plant riscv_top/_42997_:D,RESET_B -o /tmp/planted.cdl
sak-lvs.sh -k -J VSS,IOVSS -w /tmp/planted -s /tmp/planted.cdl -l layout/tinywhisper_top.gds.gz -c tinywhisper_top   # must exit 1
```

A wrong label is planted in the GDS instead, by editing a label in the top cell of `tinywhisper_top_logo_fill` in KLayout: swapping `VSS` and `IOVDD` fails both engines.

**Adding a macro.** Add its powered netlist (digital) or its LVS netlists (analog) to `config.yaml`. A cell the chip instantiates that no listed netlist defines stops the script with its name.

**Limits.** Since `VSS` and `IOVSS` are one net here, a metal short between them is invisible to the top-level LVS, and so is a missing label on one of the two. LibreLane's DEF-based LVS keeps them apart and sees it. The top-level LVS checks the chip in `layout/`, the rebuild with the re-hardened CPU, not the `SoC4219` GDS of the March 2026 tapeout.


### Logic Equivalence Check (LEC)

To prove the chip netlist `netlist/nl/tinywhisper_top.nl.v` equivalent to the RTL (`rtl/tinywhisper_top.sv` and `rtl/tinywhisper_core.sv`) with [EQY](https://github.com/YosysHQ/eqy), run:

```sh
make lec
make lec LEC_NETLIST=<netlist>   # another unpowered netlist
```

`flow/eqy/tinywhisper_top.eqy` reads the RTL with yosys-slang and the netlist with the cell functions of the Liberty file, the same way as the `lec` of riscv (see [macros/riscv/README.md](macros/riscv/README.md)). It reads the netlist and the PDK views under fixed names, so `make lec` links them into `flow/eqy/` as `gate.nl.v`, `stdcell.lib.gz` and `io.v`. On both sides the macros and the IO cells are black boxes, whose pins become ports: the proof covers the glue logic of `tinywhisper_core`, the tie-offs and every connection to a pin of these black boxes, the analog ones included, and the buffers and the clock tree of the flow. An `inout` pin that the RTL leaves open is not proved open: tied in the netlist to a constant or to another open pin, it passes, and so can a tie to a net that a macro or an IO cell drives, while a tie to a net that a standard cell drives fails. TinyWhisper has eight such pins, `padbare` of the analog pads 0, 1, 6 and 7 and `padres` of the pads 2 to 5. The cells without logic (supply pads, pad ring corners, fillers and power cuts, bondpads, logos) are removed. All of it is one partition, which the chip proves in a few seconds. `make all` runs it after `build-all`, so on the netlist of that build. A new macro adds its stub to the `read_verilog -lib` lines of both sides, and its cell to the `expose -evert` lines.


### Check the Macros in the Chip GDS

To XOR each macro and IP block in `layout/tinywhisper_top_logo_fill.gds.gz` against the GDS it comes from (the `final/gds/` view of the macro or IP block), run:

```sh
make check-macro-xor
```

It compares the shapes of each cell flat with `sak-gds-xor.py`, layer by layer, and fails on any geometry difference, which it writes to `verification/xor/<cell>.xor.gds` to load over the layout in KLayout. Labels are not compared, the top-level LVS reads the pin names. The cell is found by its name, so it checks the copy of that name in the chip GDS. A difference means that the chip carries another copy of the cell than the one that was verified on its own: a macro rebuilt after the chip run, or a cell the flow changed when it merged the GDS. `MACRO_GDS` in the `Makefile` lists the cells, so a new macro adds its line there. `make all` runs it after `build-all` and `lec`.


### Build Xschem PEX Symbol

Builds the Xschem symbol the PEX flow needs, `schematic/xschem/<CELL>_pex.sym`, from the regular cell symbol `schematic/xschem/<CELL>.sym`:

```sh
make symbol-pex                  # build tinywhisper_top_pex.sym from tinywhisper_top.sym
make symbol-pex CELL=<cellname>  # build the PEX symbol of another cell
```

The generated symbol is a copy of `<CELL>.sym` with two changes: `type=subcircuit` becomes `type=primitive`, and the pin boxes the extracted netlist has no port for are dropped. Everything else (the remaining pin boxes and their order, every text label, `format`, `spectre_format`, `template`, graphics) is inherited, which is exactly what the PEX flow needs:

- **`type=primitive`** stops Xschem from descending into a schematic of the same name. There is no `<CELL>_pex.sch`, so the instance line is emitted as it stands and the subcircuit comes from the `.include`d PEX netlist instead.
- **`format="@name @pinlist @symname"`** makes the instance reference `@symname`, which resolves to `<CELL>_pex`, exactly the `.subckt` name the PEX flow writes.
- **The pin order** is what `sak-pin-reorder.py` reorders the extracted netlist to, so it has to be that of the cell symbol.

`PEX_MERGED_PINS` (default `IOVSS`) names the supply pins that the extraction does not report as ports of their own. `IOVSS` and `VSS` are separate nets in [tinywhisper_top.sv](rtl/tinywhisper_top.sv), in the LibreLane netlist `netlist/spice/tinywhisper_top.spice` and in the pin labels of the GDS, but both ground rings tap the p-substrate, so the flat Magic extraction sees one ground node and names it `VSS`. The extracted `.subckt` has no `IOVSS` port, and a PEX symbol that still carried the pin would fail the reorder with `[ERROR] Pin count mismatch`. Set the variable to an empty string for a cell whose supplies do stay separate: `make magic-pex PEX_MERGED_PINS=`.

[`scripts/prune_pex_symbol.py`](scripts/prune_pex_symbol.py) drops those pins and, for the same reason, every repeat of a pin name after the first: a `.subckt` port list holds one entry per net, so pads that share a supply share a port. Only the pin boxes go and every text label stays, so `<CELL>_pex.sym` still reads as the full pad ring while carrying exactly the pins the netlist has a port for. The chip has 3 IOVDD, 3 IOVSS, 7 VDD and 9 VSS pads on the four supply nets of the RTL, so `tinywhisper_top.sym` draws 56 pins and `tinywhisper_top_pex.sym` comes out at 37.

`symbol-pex` runs automatically at the start of `klayout-pex` and `magic-pex`, so the symbol is rebuilt from the current `<CELL>.sym` before every extraction and cannot go stale when a pin is added, removed or renamed. Calling it by hand is only needed to refresh the symbol without re-running an extraction. Anything added to the generated file by hand is lost at the next extraction, so make the change in `<CELL>.sym` instead.

If `<CELL>.sym` does not exist, the target prints a note and does nothing, which leaves the PEX targets running without a pin reorder just as before. It fails only when `<CELL>.sym` declares neither `type=subcircuit` nor `type=primitive`.

The cell symbol `<CELL>.sym` that this one is derived from is a hand-drawn source file at the chip top-level, because its pins are the pad ring and their placement is part of the drawing. The digital macro has two further targets for its own cell symbol, `symbol-gl` to scaffold one from the ports of a freshly hardened design and `symbol-check` to verify it on every build, see [Build the Xschem Symbol](macros/riscv/README.md#build-the-xschem-symbol). They are macro targets only: they key on the `sim_pinname` property that the gate-level XSPICE flow needs, and `tinywhisper_top.sym` neither carries it nor has an XSPICE model to match.

> [!NOTE]
> Every symbol in this project also carries `spectre_format="@name ( @pinlist ) @symname"`. Xschem writes that line itself whenever a symbol is built from a schematic's pin list (key `a`, `make_sym.awk`), and it is read **only** by the Spectre netlister, which is also the one that drives VACASK (`xschem.tcl` configures `vacask "$N"` as the default simulator for `netlist_type spectre`). The SPICE netlister used for ngspice ignores it, so it has no effect on any target in this Makefile.
> Do not strip it: without it, instances of the symbol are **silently dropped** from a Spectre/VACASK netlist and the `subckt` line of the symbol itself comes out with an empty port list, with no warning at all.


### Check the Cell Symbol Against the Layout Netlist

Compares the pins of `schematic/xschem/<CELL>.sym` with the ports of the layout SPICE netlist `netlist/spice/<CELL>.spice` that LibreLane writes from the RTL:

```sh
make check-ports                  # check tinywhisper_top.sym against netlist/spice/tinywhisper_top.spice
make check-ports CELL=<cellname>  # check the symbol of another cell
```

The layout netlist is generated from the port list of [tinywhisper_top.sv](rtl/tinywhisper_top.sv), so it is the authoritative pin list of the chip, while `tinywhisper_top.sym` is hand-drawn. [`scripts/check_top_ports.py`](scripts/check_top_ports.py) reports two kinds of drift and fails the target on either of them:

- A netlist port with no symbol pin, for example a pad added in the RTL that never reached the drawing.
- A symbol pin with no netlist port, for example a pin whose name drifted apart from the RTL.

A pin name carried by several pads is reported and not rejected, since those pads are one net and therefore one port.

A 1-bit bus is reconciled first: Yosys flattens a `[0:0]` port to a scalar, which matches the symbol pin carrying the `[0]` index.

`check-ports` runs automatically after `symbol-pex` in `klayout-pex` and `magic-pex`, so the drift fails the build there instead of surfacing later as a pin count mismatch in the reorder. For a cell without a layout netlist the check prints a note and passes, which leaves the PEX targets for subcells running as before.


### Parasitic Extraction (PEX)

Runs parasitic extraction on the GDS layout in `layout/`. The extracted SPICE netlist is written to `netlist/pex/`.

The extracted SPICE filenames include the selected extraction mode:
- `klayout-pex` writes `netlist/pex/<CELL>_klayout_pex_<EXT_MODE>.spice`
- `magic-pex` writes `netlist/pex/<CELL>_magic_pex_<EXT_MODE>.spice`

The `EXT_MODE` parameter selects the extraction mode:
- `1` = C-decoupled
- `2` = C-coupled
- `3` = full-RC (default)

> [!NOTE]
> For `klayout-pex`, `EXT_MODE=1` (C-decoupled) runs kpex in its mode `C`, which replaces each coupling capacitance by its full value from both nets to the substrate.

The `.subckt` name in the extracted SPICE file is `<CELL>_pex`: both targets set it via the `sak-pex.sh` option `-n <CELL>_pex`.

Both targets start by running `symbol-pex` (see above), so `schematic/xschem/<CELL>_pex.sym` always reflects the current cell symbol. The `.subckt` pin order in the extracted SPICE file is then reordered with `sak-pin-reorder.py` (installed in the IIC-OSIC-TOOLS container) to match that symbol's pin positions. This ensures the PEX netlist can be used directly with the corresponding Xschem symbol for simulation regardless of the selected `EXT_MODE`.

Both targets finish by running [`scripts/check_pex_ports.py`](scripts/check_pex_ports.py) on the netlist they just wrote. It verifies that every pin of the `.subckt` really reaches the circuit, and fails the target otherwise. Three cases are caught:

- A port that is declared in the `.subckt` line but referenced by no element at all. Whatever is wired to that pin from outside is then left floating.
- A port whose net was split into `<port>.t<n>` and `<port>.n<n>` fragments by `extresist` (`EXT_MODE=3`), where none of the fragments is connected back to the port. The pin is then dangling even though the fragments themselves are wired up.
- A port that reaches no device while nothing drives a device terminal on an internal net, for example an emitter or a bulk that the extraction cut off from its pin. A port without a device is fine by itself, such as the well or the substrate of an isolated device.

All three produce a netlist that ngspice reads without a single warning while the cell behaves completely differently in simulation, so the check is worth the two seconds it costs. It can also be run by hand on any SPICE netlist:

```sh
python3 scripts/check_pex_ports.py netlist/pex/tinywhisper_top_magic_pex_3.spice
python3 scripts/check_pex_ports.py -v netlist/pex/*.spice     # -v also prints the size of each subcircuit
```

**KLayout PEX** uses `sak-pex.sh -k`, which extracts with the 2.5D engine of `kpex`. Both come with the image from `2026.11` on (kpex 0.10.0):

```sh
make klayout-pex
make klayout-pex CELL=tinywhisper_top
make klayout-pex CELL=tinywhisper_top EXT_MODE=3
```

On top of the extraction the target does four things:

- It passes the CDL netlist of `klayout-lvs-netlist`, the reference netlist of the top-level LVS, as schematic (`sak-pex.sh -S`), so that kpex checks its own LVS netlist against the device classes and totals of the schematic. A mismatch fails the target in full-RC (`EXT_MODE=3`) and is only a warning in `EXT_MODE=1` and `2`. A cell without a schematic gets a dummy one.
- It keeps MIM and MOM capacitors as devices with their models (`--blackbox y`), which kpex would otherwise replace by the extracted capacitance of their plates.
- It reduces the full-RC netlist with TICER (`KPEX_REDUCE`, default `ticer`), which leaves far fewer elements and a faster simulation, and ngspice with `klu` can lose the operating point of an unreduced netlist (resistors below 1 mOhm).
- It ties the substrate port `sub!` of the 2.5D netlist to `PEX_SUB_NET` (default `VSS`, `sak-pex.sh -g`), as Magic ties the substrate to `VSS`, so the netlist keeps the pins of `<CELL>_pex.sym`.

The chip top-level has not been extracted with the 2.5D engine yet. `riscv_top` alone had not finished a C-coupled extraction after 5 h, so verify the digital part of `tinywhisper_top` with a gate-level simulation instead, see the warning in [`macros/riscv/README.md`](macros/riscv/README.md#parasitic-extraction-pex).

**Magic PEX** uses `sak-pex.sh`, which extracts the parasitics with Magic (C-decoupled, C-coupled, or full-RC):

```sh
make magic-pex
make magic-pex CELL=tinywhisper_top
make magic-pex CELL=tinywhisper_top EXT_MODE=3
```

In every `EXT_MODE`, `magic-pex` leaves each parasitic capacitor below `CTHRESH` (`sak-pex.sh -c`, in fF, default `0.01` = 10 aF) out of the netlist. `CTHRESH=0.001` keeps every capacitor Magic can resolve, since it writes smaller ones as `0`, and a larger value gives a smaller netlist, for example `make magic-pex CTHRESH=0.1`.

For full-RC extraction (`EXT_MODE=3`), `magic-pex` additionally exposes the three `extresist` tuning parameters of `sak-pex.sh`. They are ignored in `EXT_MODE=1`/`2`.

A full-RC extraction of a whole chip would produce a resistor network far too large to simulate, and most of it would be wires so short that their resistance does not matter. The three parameters are the filters Magic applies to keep only the part of the network that is worth having. They run in this order:

1. **`THRESHOLD`** (`-t`, in mOhm, default `10000` = 10 Ohm) decides **which nets are extracted at all**. Before doing any real work, Magic makes a quick end-to-end resistance guess for every net. The guess is deliberately pessimistic: it is an absolute worst case. Nets that stay below `THRESHOLD` even in that worst case cannot matter, so they are treated as ideal wires and skipped. This is the cheap first pass that removes the many short, low-resistance nets.
2. **`MINDELAY`** (`-y`, in ps, default `1`) decides **which of the extracted nets are kept**. Because the guess above overestimates, Magic re-checks each net once it has been properly extracted and discards its resistor network again if the RC delay it adds stays below `MINDELAY`. Setting `MINDELAY=0` switches the delay criterion off and applies `THRESHOLD` a second time instead, now against the accurately extracted resistance rather than the initial guess.
3. **`MINRES`** (`-r`, in mOhm, default `1000` = 1 Ohm) decides **how detailed the kept networks are**. Inside a net, neighbouring resistors below `MINRES` are merged as far as possible, which shrinks the network without changing its overall resistance much.

In short: `THRESHOLD` and `MINDELAY` control *how many* nets carry parasitic resistance, while `MINRES` controls *how finely* each of them is modelled. Raising all three gives a smaller netlist that simulates faster with less detail. Lowering them gives a more accurate but considerably larger one.

```sh
make magic-pex CELL=tinywhisper_top EXT_MODE=3 THRESHOLD=5000 MINRES=500 MINDELAY=2
```


### Verify a Specific Cell

Runs DRC, LVS, and PEX with KLayout and LVS and PEX with Magic for a specific cell (e.g. `tinywhisper_top`):

```sh
make klayout-verify CELL=tinywhisper_top
make magic-verify CELL=tinywhisper_top
```


### Verify Top Cell

Runs DRC, LVS, and PEX with KLayout and LVS and PEX with Magic for the top cell:

```sh
make klayout-verify
make magic-verify
```


### Via Redundancy and Current Density

DRC and LVS miss two failures that wear a chip out: a lone via that opens a net when it fails, and a wire or a via that carries more current than the process allows. Two checks of the SAK scripts of IIC-OSIC-TOOLS look for them in `layout/tinywhisper_top_logo_fill.gds.gz`. Both read the conductors and cuts as the KLayout LVS deck derives them, and take the cut rules and the current limits from the SG13G2 process specification and layout rules (11 years at 105 C):

```sh
make check-via-redundancy      # single cuts whose failure opens a net, a report that never fails
make check-current-density     # DC current of every wire and cut against its limit, stops above it
```

**Via redundancy** reports the single vias and contacts that are the only connection between two parts of a net that both reach a device, a pad, a label or a black-box pin, each with a room test for a second cut. It checks the wiring of `tinywhisper_top` with the via cells `VIA_*` that LibreLane writes. Every other cell is a black box of which only its pins stay: the macros run the check on themselves, and the IO cells, the IPs and the library cells are not the chip's own wiring.

**Current density** holds the time-averaged DC current of every wire and cut against its limit: a net below the current of one contact passes, a net whose whole current fits through its narrowest wire and every single cut passes the screen, and every other net gets a resistive solve on a pixel mesh of its metal, from its pads to its loads. Its currents come from the budget [`flow/current_density/tinywhisper_top.yaml`](flow/current_density/tinywhisper_top.yaml): the cells of the chip outside the macros (the leakage of the decap cells and 25 hold buffers at the fast corner, from the library and the chip netlist, since the chip's LibreLane power report also holds riscv), the current view of `riscv`, which the macro writes with `make current-view` to `final/current/riscv_top.yaml` from the power report of its LibreLane run at the fast corner, and the leaf cells of `iqmod` with the average drain currents of [`iqmod_top_tb_current.sch`](macros/iqmod/testbenches/xschem/iqmod_top_tb_current.sch) over one baseband period at `mos_ff`, 1.65 V and 105 C, with its RF outputs into 50 Ohm. These leaf cells are black boxes whose pins are all the metal of their net inside the cell, so the check solves `iqmod` from the pads to its leaf cells, its pin stripes and rings included, and only the rails inside a leaf cell, which join the rows of abutting cells, stay unjudged. The budget also gives the four RF outputs of `iqmod` on `analog_PAD[2]` to `analog_PAD[5]` their RMS current from the same bench, held against the DC limits as a bound. A view records a digest of the macro's GDS, so the chip check refuses a view older than the macro's layout and a chip whose copy of `riscv` differs from it. For each solved net the report lists the current of each pad, its IR drop and the current at which the metal from the pad opening through its IO cell reaches its limit, and it holds the analog pad `sg13g2_IOPadAnalog` to its ratings, 27 mA on `pad` and 0.6 mA on `padres`. The budget's `ir_drop` entries limit the static IR drop at each load, the drop on `VDD` plus the rise on `VSS`, to 75 mV: 5 % of the 1.5 V core supply and half the margin to the slow STA corner at 1.35 V (see [doc/specifications.md](doc/specifications.md)). The chip check takes `riscv` as ideal inside, so it holds `riscv` to 70 mV up to its pins, and the macro's own budget holds the other 5 mV from its pins to its cells. It solves `iqmod` down to its leaf cells, so the 75 mV hold there in full. The drop along the pin stripes of `riscv` lies in neither: the chip feeds each of its 18 stripes at 15 points 75.6 um apart, so at 1.7 mA per stripe that is about 0.01 mV. The method is described in detail in the [ihp-sg13g2 template](https://github.com/iic-jku/ihp-sg13g2-ams-chip-template#via-redundancy-and-current-density).

On this chip, the budget holds `VDD` and `VSS`, which carry 36.5 and 36.4 mA: 21.1 mA on `VDD` and 21.0 mA on `VSS` for the leaf cells of `iqmod`, 15.0 mA for `riscv`, 0.41 mA for the leakage of the decap cells and 4 uA for the 25 hold buffers outside the macros. The power of the IO cells is not in the budget yet. Both fail inside `iqmod`, as in its own check: its 1.0 um Metal3 lines to the filter OTAs carry up to 5.2 mA, 2.61 of their limit, and the 2.0 um Metal5 lines from its right `VSS` pin stripe up to 10.7 mA, 2.67. Its `VDD` pin ring passes, 2.2 um of Metal5 at 0.94 of its limit, but the bottom stripe of its `VSS` ring carries 4.59 mA, 1.04 of the limit of the same 2.2 um, and the two single TopVia2 cuts onto its right `VSS` stripe carry 6.7 and 5.8 mA, 0.67 and 0.58. The seven `VDD` pads carry 1.5 to 9.4 mA each and could deliver 186 to 464 mA each before their IO cell reaches a limit, and the nine `VSS` pads carry 2.9 to 5.4 mA each and could deliver about 54 mA each before the Metal3 of their bond pad does. The static IR drop at the leaf cells of `iqmod` reaches 24.7 mV on `VDD` and 52.7 mV on `VSS`, 77.4 mV, above the 75 mV limit, and at the pins of `riscv` it is 8.0 mV of its 70 mV. Between the opening and the far side of the IO cell the largest drop is 1.8 to 3.3 mV on the `VSS` pads and 0.1 to 0.7 mV on the `VDD` pads. The check takes about 15 minutes and 7.5 GB of memory on a laptop, and the via redundancy check about 80 seconds and 4 GB. The via redundancy check reports 211 single cuts on the chip, all LibreLane signal vias without room for a second cut, and one chip wire that ends on the Metal4 of `iqmod_top` beside its pin shapes, a connection it cannot follow into the black box.

The reports and marker databases go to `verification/via_redundancy/` and `verification/current_density/`. The PDK publishes no limit for RMS or peak currents, so the check holds the time average against the DC limits, and the RMS current of the RF outputs as a bound. The macros check their own inside with the same targets: iqmod from its budget [`macros/iqmod/flow/current_density/iqmod_top.yaml`](macros/iqmod/flow/current_density/iqmod_top.yaml), which gives its leaf cells their currents from its current bench, riscv from its budget [`macros/riscv/flow/current_density/riscv_top.yaml`](macros/riscv/flow/current_density/riscv_top.yaml), which spreads the current of its view over its standard cells. The chip check fails on the supply wiring inside `iqmod` and on its IR drop, as above, and on the four RF nets: their 0.2 um Metal3 routes and two-cut via pairs, and the 0.29 um Metal3 of the `padbare` pin of `sg13g2_IOPadAnalog` where a route lands at its end, carry up to 1.58 times their limit ([#57](https://github.com/iic-jku/TinyWhisper/issues/57)).


### Packaging (Bondplan Generation)

Generates the bondplan fully automatically: the die placed in the package cavity, all bondwires, a pin table, and the filled EUROPRACTICE title block. Inputs are the final chip GDS (`layout/tinywhisper_top_logo_fill.gds.gz`) and the EUROPRACTICE package library, from which the QFN48 drawing sheet is extracted:

```sh
make bondplan                        # uses the default VERSION (2.0.0)
make bondplan VERSION=2.1.0          # stamp another version on the sheet
```

The `VERSION` variable is passed to the flow and printed in the title block (`DIE: TINYWHISPER - V.2.0.0`), so the version number is maintained in the Makefile only.

The flow ([packaging/scripts/run_bondplan.py](packaging/scripts/run_bondplan.py)) is driven by [packaging/config.yaml](packaging/config.yaml), which holds the full package-pin-to-die-pad `PINOUT` in a LibreLane-style config format. `PINOUT` and `GUARDED_PINS` name the pads and package pins of this chip: when a change of the `NUM_*_PADS` in `rtl/tinywhisper_top.sv` removes a pad that `PINOUT` names, the run stops with `pinout requests 1 x pad '<pad>' but the die has 0`, and a new pad shows only in the `unbonded named pads` line of the log. It detects the die bondpads (`Passiv` openings and `TopMetal2.text` labels), places the die in the package cavity, draws the bondwires, and checks wire lengths, crossings, spacing, lead skew and RF guard clearances. Outputs:

- `packaging/layout/tinywhisper_bondplan.gds`: the bondplan GDS
- [packaging/result.md](packaging/result.md): bond report with summary and bond table
- `packaging/render/tinywhisper_bondplan_{white,black}.{png,svg}`: bonding diagram images

See [packaging/README.md](packaging/README.md) for the full flow documentation and configuration reference.

<p align="center">
  <a href="packaging/render/tinywhisper_bondplan_white.png">
    <img src="packaging/render/tinywhisper_bondplan_white.png" alt="Bonding diagram of the TinyWhisper ASIC in a QFN48 package" width=70%>
  </a>
  <br>
  <em>Bonding diagram of the TinyWhisper ASIC in a QFN48 package.</em>
</p>


### Chip Dashboard

Builds `doc/dashboard.html`, a self-contained page with the analog and digital key numbers of the chip, published next to the Quarto documentation:

```sh
make dashboard
```

[scripts/gen_dashboard.py](scripts/gen_dashboard.py) parses the committed outputs (the AC curves in `macros/iqmod/testbenches/xschem/plot_simulations/data/`, the CACE samples in `macros/iqmod/verification/cace/scripts/*.csv`, the riscv STA, power and `stat.rpt` reports in `macros/riscv/verification/`, the RTL in `macros/riscv/rtl/` and `doc/errata.md`) and inlines them into [scripts/dashboard_template.html](scripts/dashboard_template.html). The sign-off, chip facts, band plan and nominal analog tables are kept in `CURATED` inside the script, each row with the report it was read from. Update them after a new LibreLane or CACE run, then rerun the target and commit `doc/dashboard.html`. The target needs no PDK.


### Build, Verify and Simulate All

Runs `build-all` first, then `lint-verilog`, the logic equivalence check `lec` of the chip netlist and `check-macro-xor`, followed by the regular KLayout, gdscheck and DaVinci DRC of the final `tinywhisper_top_logo_fill`, then the via redundancy and current density checks, then the top-level LVS of `tinywhisper_top_logo_fill` with KLayout and with Magic + Netgen, then the chip simulations (`sim-all`, commented out at the moment) and finally generates the bondplan (`bondplan`). A violation in the DRC, a mismatch in the LVS or a current above its limit stops the flow, see [Design Rule Check (DRC)](#design-rule-check-drc), [Top-Level Layout Versus Schematic (LVS)](#top-level-layout-versus-schematic-lvs) and [Via Redundancy and Current Density](#via-redundancy-and-current-density):

```sh
make all
```


### Release

Copies the final top-level GDS with logo and fill structures from `layout/` to `release/v.<VERSION>/gds/` and writes its MD5 checksum beside it, copies the generated netlists into `release/v.<VERSION>/netlist/`, and copies the chip renders and the bonding diagram into `release/v.<VERSION>/img/`.

`tinywhisper_top_logo_fill.gds.gz.md5`, in the format of `md5sum`, is the checksum to name in a submission, and `cd release/v.<VERSION>/gds && md5sum -c tinywhisper_top_logo_fill.gds.gz.md5` checks a copy. The GDS carries the date it was written, so a rebuild changes the checksum even of an unchanged layout.

The following netlist folders are exported:

- `netlist/schematic` -> `release/v.<VERSION>/netlist/schematic`
- `netlist/layout` -> `release/v.<VERSION>/netlist/layout`
- `netlist/pnl` -> `release/v.<VERSION>/netlist/pnl`
- `netlist/spice` -> `release/v.<VERSION>/netlist/spice`

The following chip renders are exported:

- `render/img/tinywhisper_top_black.png` -> `release/v.<VERSION>/img/tinywhisper_top_black.png`
- `render/img/tinywhisper_top_white.png` -> `release/v.<VERSION>/img/tinywhisper_top_white.png`
- `render/img/tinywhisper_top_black_TM2.png` -> `release/v.<VERSION>/img/tinywhisper_top_black_TM2.png`
- `render/img/tinywhisper_top_librelane.png` -> `release/v.<VERSION>/img/tinywhisper_top_librelane.png`

The bonding diagram is exported as well (see `make bondplan`):

- `packaging/render/tinywhisper_bondplan_black.png` -> `release/v.<VERSION>/img/tinywhisper_bondplan_black.png`
- `packaging/render/tinywhisper_bondplan_white.png` -> `release/v.<VERSION>/img/tinywhisper_bondplan_white.png`

> [!NOTE]
> `netlist/pex` is **not** copied by the `release` target: the extracted top-level PEX netlists are far too large to commit into every released version. They stay available in `netlist/pex/`.

Run with default version (`2.0.0`):

```sh
make release
```

Run with a custom version:

```sh
make release VERSION=2.1.0
```


### Regression

The `regression` target is the project's end-to-end smoke test for the [IIC-OSIC-TOOLS](https://github.com/iic-jku/IIC-OSIC-TOOLS) environment (IIC-OSIC-TOOLS regression test **28**). Its goal is to exercise **every tool and flow** in the project at least once with the **shortest possible runtime**. It is a tool/flow regression, not a design sign-off. It comes in two variants: the default `regression` reuses the committed riscv macro views for speed, while `regression-full` additionally re-hardens the riscv macro and runs its gate-level flows (it runs `regression` with `FULL_REGRESSION=1`).

```sh
make regression       # fast variant, committed riscv views reused
make regression-full  # full variant, riscv hardening + gate-level flows included
```

This target also runs automatically in continuous integration: the [`regression`](../.github/workflows/regression.yml) GitHub Actions workflow runs `make regression-full` inside the `IIC-OSIC-TOOLS` container on every push to `main` (and on manual dispatch), and its status is shown by the *Regression* badge at the top of the [repository README](../README.md).

To keep the runtime low while still covering the full toolchain, the regression makes the following trade-offs:

- The chip top-level runs `librelane-nodrc`, including the logo and the KLayout fill. All DRC checks are skipped to save runtime on the large top-level assembly. The macros and IP blocks are DRC-checked individually beforehand, so this only leaves the top-level routing/fill unchecked. `copy-gds` then copies both GDS of the run into `layout/`, which overwrites the committed chip GDS when the regression runs locally.
- KLayout DRC (`sak-drc.sh`) is skipped inside the LibreLane runs, but is still exercised in the bondpad, RF pad and logo IP builds, and in the iqmod `klayout-verify`.
- Magic DRC (`sak-drc.sh -m`) runs once, as `magic-drc` of the bondpad, which passes it, so a broken Magic fails the regression. gdscheck DRC (`sak-drc.sh -g`) and DaVinci DRC (`sak-drc.sh -i`) run in the bondpad, RF pad and logo IP builds.
- The via redundancy runs on iqmod, riscv and the chip, the current view and current density on riscv. The current density checks of iqmod and the chip fail on the committed layouts and stay commented out until their layout is fixed ([#57](https://github.com/iic-jku/TinyWhisper/issues/57)), `make all` still runs them. The iqmod current view, a transient of about 30 min, is commented out with them, since only the budgets take its numbers.
- Only **one** logo IP (`sg13g2_ip__jku`) is regenerated. It is the only step that exercises the PNG to GDS script of the logo IPs. The other logos (`sg13g2_ip__jku_names`, `sg13g2_ip__ce`, `sg13g2_ip__ce_names`) use an identical toolchain and reuse their committed views.
- Exactly **one** Xschem testbench (`iqmod_mfb_lpf_tb_ac_cl`) and **one** CACE parameter set (the AC VDD sweep `ac_params` of `iqmod_mfb_lpf.yaml`, no Monte Carlo) are run. Swap `ac_params` for `ac_mc_params` / `ac_mm_params` in the target to also exercise the Monte Carlo flow.
- The top-level LVS runs last, on the chip the run built: `copy-netlist` copies the netlists of the chip run into `netlist/`, which overwrites the committed ones when the regression runs locally, and KLayout checks `tinywhisper_top`. `regression-full` checks the delivery GDS `tinywhisper_top_logo_fill` with KLayout and Magic + Netgen instead, as `make all` does, about an hour together on a compute server.
- In the default `regression` the riscv macro is **not re-hardened**: `librelane-magicdrc` (the full RTL-to-GDS of the CPU, ≈2 h wall clock), the flows that depend on its fresh outputs (`copy-final`, the logic equivalence check `lec` with ≈10 min, the gate-level cocotb simulations `sim-gl-cocotb`, `sim-gl-sdf-cocotb-overclock` (≈21 min) and `sim-gl-sdf-cocotb` and the power estimate `sim-gl-power-cocotb` of the test `test_cpu_fibonacci_fast` (`GL_TESTS`), `generate-xspice`, which is called for consistency with the template but skips itself while the riscv RTL carries its stock settings, and the gate-level Xschem simulation `sim-gl-xschem`) and the Icarus RTL testbench (`sim-rtl-verilog`) only run in `regression-full` (`FULL_REGRESSION=1`). In the default variant the riscv macro is covered at RTL (lint + cocotb, which also exercises Icarus as its simulator), and the LibreLane flow itself is still exercised by the chip top-level `librelane-nodrc` run. `make -C macros/riscv sim-gl-cocotb GL_TESTS=` runs all eight tests on the netlist, 1 h 51 min on a laptop.

The regression runs bottom-up: first the script tests, then the iqmod and riscv macros, then the top-level assembly (submodules, bondpad, RF pad, logo), the lint of the chip RTL and finally the chip top-level LibreLane run that integrates the macros and IP, whose two GDS `copy-gds` copies into `layout/`, then the XOR of each macro in that GDS against the macro's own GDS, `copy-netlist`, the logic equivalence check of the chip (`lec`) and the top-level LVS of that chip. In `regression-full`, `copy-final` copies the freshly hardened `flow/final/` views into `macros/riscv/final/`, so the logic equivalence check (`lec`), the gate-level flows and the chip top-level use the freshly built outputs. In the default `regression` the chip top-level integrates the committed views in `macros/riscv/final/` instead.

The following tools and flows are checked by both variants:

| Tool / flow | Where it is exercised |
| --- | --- |
| Python scripts with UTF-8 text I/O (`EncodingWarning` as an error) | `scripts/test_gen_dashboard.py` |
| git submodules | `init-submodules` |
| KLayout scripting (bondpad generator), KLayout DRC, gdscheck DRC, DaVinci DRC | `build-bondpad` |
| Magic DRC (`sak-drc.sh -m`) | bondpad `magic-drc` |
| KLayout generator with connectivity checks, KLayout LVS of a generated cell | `build-rfpad` |
| PNG to GDS logo generation, KLayout DRC, gdscheck DRC, DaVinci DRC | `sg13g2_ip__jku all` (single logo) |
| Xschem + ngspice (analog simulation) | iqmod `sim-xschem` (`iqmod_mfb_lpf_tb_ac_cl`) |
| CACE (+ ngspice) | iqmod CACE, single parameter set (`ac_params`) |
| KLayout DRC (`sak-drc.sh`) + KLayout LVS (`sak-lvs.sh`) + KLayout PEX (`kpex`) | iqmod `klayout-verify CELL=iqmod_top EXT_MODE=2` |
| Magic extract + Netgen LVS (`sak-lvs.sh`) + Magic PEX (`sak-pex.sh`) | iqmod `magic-verify CELL=iqmod_top` |
| EQY + yosys-slang (logic equivalence check of the chip netlist against the RTL) | chip `lec`, after `copy-netlist` |
| Top-level KLayout LVS (`scripts/lvs_top.py` + `sak-lvs.sh -k`) | `klayout-lvs` of `tinywhisper_top` (default) or of `tinywhisper_top_logo_fill` (`regression-full`), on the GDS of the run, after `copy-netlist` |
| Magic LEF export + LIB + Verilog stub + `sak-render.py` render | iqmod `build-top` |
| Verilator lint | riscv `lint-verilog-all`, chip `lint-verilog` |
| cocotb (RTL, Icarus as simulator) | riscv `sim-rtl-cocotb` |
| LibreLane (OpenROAD / Yosys / KLayout streamout / Netgen LVS) | chip `librelane-nodrc` |
| `sak-gds-xor.py` (each macro and IP block in the chip GDS against its own GDS) | chip `check-macro-xor` on the `tinywhisper_top_logo_fill.gds.gz` of the run, after `copy-gds` |
| `sak-via-redundancy.py` | iqmod, riscv and chip `check-via-redundancy` |
| `sak-current-density.py` (current view from a power report, check of a macro) | riscv `current-view` and `check-current-density` |

The following flows are only covered by `regression-full`, together with the top-level LVS of `tinywhisper_top_logo_fill` with KLayout and Magic + Netgen (`klayout-lvs` and `magic-lvs` in `ihp130/`) in place of the KLayout run on `tinywhisper_top`:

| Tool / flow | Target (in `macros/riscv/`) |
| --- | --- |
| Icarus Verilog with the plain SystemVerilog testbench | `sim-rtl-verilog` |
| LibreLane macro hardening + Magic sign-off DRC (≈2 h) | `librelane-magicdrc` + `copy-final` |
| EQY + yosys-slang (logic equivalence check of the fresh netlist against the RTL, ≈10 min) | `lec` |
| cocotb gate-level, without and with the SDF delays, and the check that they arrive | `sim-gl-cocotb`, `sim-gl-sdf-cocotb-overclock`, `sim-gl-sdf-cocotb` (the test `test_cpu_fibonacci_fast`, `GL_TESTS`) |
| `fst2vcd` + OpenSTA power from the gate-level waveform (`read_vcd`, `report_power`) | `sim-gl-power-cocotb` (the same test) |
| `verilog2sym.py` (Xschem symbol check) + `spi2xspice.py` + `sak-pin-reorder.py` (XSPICE model) | `generate-xspice`, **skipped by its guard** while `macros/riscv/rtl/memory.sv` carries its stock settings, so these three are only exercised when the model is regenerated on purpose |
| Xschem gate-level (ngspice + xspice) | `sim-gl-xschem` |

The FPGA flow (Yosys + nextpnr-ice40 + icepack, riscv `build-fpga`) is not part of either regression variant and must be run manually.


### Clean

`make clean` deletes everything the chip top-level targets generate. The sources stay untouched: the RTL, the schematics, symbols and testbenches, the scripts, the LibreLane, LVS and packaging configurations, the current budget in `flow/current_density/`, the EUROPRACTICE package library `packaging/layout/EP_PACKAGES_08022018.gds`, and `render/blender/`. Deleted are:

- `flow/librelane/runs/` and `flow/final/` (LibreLane run directories and the saved views), and in `flow/eqy/` the `work/` folder and the links of `lec`
- `layout/` (`tinywhisper_top.gds.gz` and `tinywhisper_top_logo_fill.gds.gz`)
- `netlist/` (schematic, layout, PEX, PnL, NL and SPICE netlists, SPEF and SDC)
- `render/img/` (the chip renders)
- `verification/drc/`, `verification/lvs/` (the top-level LVS run folders), `verification/via_redundancy/`, `verification/current_density/`, `verification/xor/` and `verification/reports/`
- `schematic/xschem/simulations/`, `testbenches/xschem/simulations/` and the `plot_simulations/` outputs (`data/`, `figures/`, `__pycache__/`)
- `testbenches/cocotb/sim_build/` and the `__pycache__` folders under `scripts/`, `packaging/scripts/`, `testbenches/cocotb/` and `flow/librelane/plugins/`
- the bondplan outputs in `packaging/` (`render/`, `result.md`, and in `layout/` the generated `tinywhisper_bondplan.gds`, `tinywhisper_top_logo_TM2.gds.gz` and the extracted package footprint `OP_QFN48_A4_FIT.gds`)

The macros under [`macros/`](macros/) and the IPs under [`ip/`](ip/) are left alone. `make clean-all` runs `clean` here and then `make clean` in every IP and macro:

```sh
make clean        # chip top-level only
make clean-all    # chip top-level, IPs and macros
```

[`release/`](release/) is never deleted, so published versions survive a clean. Every target recreates the folders it writes to, so a full rebuild from a clean tree is:

```sh
make clean-all
make all
```

> [!WARNING]
> Most of these outputs are committed in this repository, so `make clean` leaves a large deletion set in `git status`. Run `git restore .` to get the tracked ones back if you did not mean to remove them. The LibreLane run directories under `flow/librelane/runs/` are **not** tracked and cannot be restored that way.

> [!NOTE]
> The chip top-level testbenches include the riscv XSPICE model `macros/riscv/netlist/xspice/riscv_top.xspice`. `clean-all` keeps it on purpose: it is a committed source file that no target regenerates from the committed RTL, so neither `make build-riscv` nor `make all` could bring it back. If it is lost anyway, restore it with `git restore ihp130/macros/riscv/netlist/xspice` before `make sim-gl-xschem`, otherwise the include fails.
