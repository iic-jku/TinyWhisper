# TinyWhisper dev board

KiCad 10 project of the dev board for SoC4219, the first TinyWhisper silicon, in its open-molded QFN-48.
Revision 0.2 serves two purposes: debugging the chip, and sending WSPR on 80, 40, 20 and 10 m at low power. It carries a preamplifier, one low-pass filter per band behind PIN diodes, and an antenna socket.
Every board condition of [`ihp130/doc/errata.md`](../ihp130/doc/errata.md) is built in and cited as `TW-Exx`.
The board is not built yet: every power, loss and harmonic figure below is simulated or calculated.

<p align="center">
  <img src="render/board_top.png" alt="Top view of the TinyWhisper dev board" width="48%">
  <img src="render/board_iso.png" alt="Isometric view of the TinyWhisper dev board" width="48%">
</p>
<p align="center">
  <img src="render/board_chip.png" alt="The chip with its series resistors" width="48%">
  <img src="render/board_bottom.png" alt="Bottom view of the TinyWhisper dev board" width="48%">
</p>

## Block diagram

![Block diagram of the TinyWhisper dev board](block_diagram.svg)

`Exx` in the diagram is the errata entry `TW-Exx`.

## Files

| File | Contents |
| --- | --- |
| `tinywhisper_dev_board.kicad_pro` | Project: net classes (`Default`, `Power`), design rules, track and via presets |
| `tinywhisper_dev_board.kicad_sch` | Root sheet: chip, decoupling, straps for the two bond plans, mechanics |
| `power.kicad_sch` | 5 V from the Pico, 3.3 V, `IOVDD` with its supervisor, `VDD`, supply of the preamplifier |
| `host.kicad_sch` | Raspberry Pi Pico H, 56 MHz clock, reset flip-flop, UART, GPS header |
| `memory.kicad_sch` | PSRAM and the chip-side bus buffers |
| `user.kicad_sch` | Encoder, button, LEDs, display, GPIO header |
| `debug.kicad_sch` | LO and modulator monitors, external analog inputs |
| `preamp.kicad_sch` | RF outputs, path jumper, preamplifier |
| `filters.kicad_sch` | Band switch, four low-pass filters, antenna |
| `tinywhisper_dev_board.kicad_pcb` | Board, revision 0.2 |
| `tinywhisper_dev_board.kicad_dru` | Custom rules: fab limits plus house rules |
| `tinywhisper_dev_board_schematics.pdf` | All sheets as PDF |
| `bom.csv` | Parts list with manufacturer part numbers, JLCPCB part numbers (`lcsc`) and who places the part (`assembly`) |
| `lib/` | Symbols and footprints of this board: chip, Pico, TCXO, encoder, logos |
| `render/` | Renders of the board |
| `block_diagram.svg` | Drawn separately from the schematic: update it when a block changes |

Stock parts use the KiCad 10 libraries, and their 3D models resolve through `${KICAD10_3DMODEL_DIR}`.

## Chip

| Item | Value |
| --- | --- |
| Package | QP Technologies `QP-QFN48-7MM-0.50MM` (dwg 500363 rev A), the EUROPRACTICE `OP_QFN48`: 7 × 7 mm, 0.5 mm pitch, 0.23 mm leads, 5.1 mm exposed pad |
| Land pattern | 0.25 mm lands with a 0.55 mm toe for an iron, 5.1 mm exposed pad with a 1.0 mm plated hole for soldering from the bottom |
| Ground | Every ground pad of the die is bonded to the exposed pad ([`ihp130/packaging/config.yaml`](../ihp130/packaging/config.yaml)), so solder it. The ground pins 15, 27, 34 and 46 bond to it too and are grounded on the board. |
| Decoupling | 100 nF per supply pin: `C29` to `C35` for `VDD`, `C36` to `C38` for `IOVDD`, all but `C30` on the bottom side. `C35` (pin 47) and `C36` (pin 7) sit 5.7 mm from their pin, since the pin next to each carries the other supply. The other seven sit within 1.3 mm. |

Pins 14 and 15 were swapped in the bond plan of 2026-11-11 (TW-D03). The board straps both variants, and the wrong pair shorts `VDD` to ground:

| Bond plan | Pin 14 | Pin 15 | Fit |
| --- | --- | --- | --- |
| 2026-11-11 (`ihp130/packaging/result.md`, default) | `VDD` | `IOVSS` lead to the cavity | `R7`, `R9` |
| Before 2026-11-11 | `IOVSS` | `VDD` | `R8`, `R10` instead |

Check one loose part before soldering: pin 15 against the exposed pad reads about 0 Ω for the plan of 2026-11-11.

## Supplies

| Rail | Source | Load |
| --- | --- | --- |
| `+5V` | USB of the Pico through the ferrite `FB1` | `U2`, bias of the PIN diodes, preamplifier with `JP3` on 1-2 |
| `+3V3` | `U2` AP2112K-3.3, 600 mA | All board logic, display, `IOVDD`, regulator of `VDD` |
| `IOVDD` | `+3V3` through `JP1`, voltage header `J11` | Chip I/O ring, pull-ups on chip inputs |
| `VDD` | `U4` LP5907MFX-1.5 from `+3V3` through `JP2`, voltage header `J12` | Chip core: CPU and IQ modulator share it (TW-E28) |
| `VPA` | `JP3`: 1-2 = USB, 2-3 = screw terminal `J13` | Preamplifier `U12` |

- **`J13` takes 5 to 12 V, at most 12.6 V.** 13 V destroys `U12`, so never connect a 13.8 V radio supply. `D7` protects against wrong polarity, nothing protects against too much voltage.
- Sequencing (TW-E31): the supervisor `U3` raises `PG_IO` at least 140 ms after `IOVDD` exceeds 2.93 V. `PG_IO` enables `U4` and releases the reset flip-flop, so `VDD` follows `IOVDD`.
- `JP1` is a measuring point: `R119` (1 Ω) stays across it, so with the jumper pulled 1 mV between its pins is 1 mA. It keeps the chip supplied, since powered board logic would otherwise drive current into the unpowered I/O ring.
- `JP2` can be pulled for an ammeter, or to feed `VDD` into pin 2 after `IOVDD` is up.

## Host

A Raspberry Pi Pico H on two 1x20 sockets powers the board from its USB, loads the program, owns reset and the PSRAM bus, bridges USB to the chip's UART and starts WSPR on the minute.

| Pico | Net | Function |
| --- | --- | --- |
| `GP0`, `GP1` | `UART_RX`, `UART_TX` through 1 kΩ | Chip UART |
| `GP2` | `BUS_PICO`, 10 kΩ pull-up | High: the Pico owns the PSRAM and the chip-side buffers are off (TW-E02) |
| `GP3` | `RST_REQ_N`, held low by `R19` | Reset request, the chip stays in reset until the firmware releases it |
| `GP4`, `GP5` | `SDA`, `SCL` through `R32`, `R33` (not fitted) | I2C sniffer, the chip stays the only master (TW-E14) |
| `GP6` to `GP9` | `gpio_in[0..3]` through 100 Ω | Override encoder and button |
| `GP10` to `GP12` | `gpio_out[0..2]` through 100 Ω | Read or override band and preamplifier |
| `GP13` | `gpio_out[3]` through 1 kΩ | Read |
| `GP16` to `GP19` | PSRAM through 100 Ω | SPI0: MISO, CS, SCK, MOSI |
| `GP20`, `GP21`, `GP22` | GPS header `J4` | UART1 TX, UART1 RX, pulse per second |
| `GP26`, `GP27` | `VDD`, `IOVDD / 2` | ADC readback |

`J4` takes an optional 3.3 V GPS module with the pins `VCC GND TX RX PPS`, named as on the module.

The board needs firmware on the Pico: without it the chip stays in reset and the PSRAM bus belongs to the Pico.

## Clock and reset

- `X1` is a 56 MHz TCXO (2.5 ppm) with a clipped sine output. `JP4` selects it (1-2) or the SMA `J1` (2-3), which takes 0.8 to 3.3 Vpp into 50 Ω.
- `U6` turns the sine into a square wave. `RV2` shifts its duty cycle by about 10 % to both sides, which sets the I/Q balance on 10 m (TW-E27).
- `U7` releases `rst_n` synchronous to the clock (TW-E25). `SW2` resets the chip, `SW1` the Pico.

## Memory

The CPU fetches from `U8`, a 64 Mbit SPI PSRAM that is empty after power-up.
The chip drives its bus pins even in reset (TW-E02), so they reach the PSRAM through the tri-state buffers `U9`, `U10` and the inverting `U11` (`sram_ce` is active high, TW-E01), enabled while `BUS_PICO` is low.

## Transmit path

| Stage | Parts | Function |
| --- | --- | --- |
| RF outputs | `TP5` to `TP8`, `R1` to `R4` | One test point per chip output, 0 Ω links join them (TW-E03). Remove the links to measure one output alone. |
| Path jumper | `JP5` | 3-4 = chip to preamplifier, 1-3 = chip to the SMA `J2`, 2-4 = `J2` to preamplifier |
| Power trim | `RV1` | 1 kΩ load of the chip and output power |
| Preamplifier | `U12` OPA2674I-14D | Both halves in series, 28 dB |
| Band switch | `D8` to `D15`, `U5` | Two PIN diodes per filter, the band driver biases one filter with about 14 mA per diode |
| Filters | `C1` to `C20`, `L1` to `L8` | One low-pass per band, C0G capacitors and wirewound coils |
| Antenna | `J3`, `D6`, `TP4` | 50 Ω SMA with ESD protection |

Control from the chip, with the Pico able to override it:

| `gpio_out[2]` | `gpio_out[1:0]` | Function |
| --- | --- | --- |
| 1 | any | Preamplifier on. It stays off in reset and without USB. |
| any | 0, 1, 2, 3 | 80, 40, 20, 10 m filter |

| Band | Power from USB at 4.8 V | Power from 12 V at `J13` | Filter and diode loss | 2nd harmonic | 3rd harmonic |
| --- | --- | --- | --- | --- | --- |
| 80 m | 10.6 mW | 121 mW | 2.1 dB | 43 dB | 50 dB |
| 40 m | 11.3 mW | 132 mW | 1.7 dB | 42 dB | 59 dB |
| 20 m | 11.6 mW | 138 mW | 1.3 dB | 51 dB | 43 dB |
| 10 m | 10.3 mW | 122 mW | 1.1 dB | 50 dB | 39 dB |

The harmonic columns are the attenuation of the filter alone. The simulated harmonics at the antenna are at least 47 dB below the carrier on all bands.
Connect an antenna or a 50 Ω load before switching the preamplifier on: at 12 V `U12` heats up by about 60 °C, and by about 100 °C with `J3` open.

## User I/O and headers

| Part | Function |
| --- | --- |
| `SW3`, `SW4` | Encoder on `gpio_in[0]`, `gpio_in[1]`, its push switch on `gpio_in[2]`, button on `gpio_in[3]`, cleaned by the Schmitt inverters `U13` |
| `JP6`, `JP7` | Polarity of the encoder contacts, 1-2 as delivered. Measure the first encoder: its data sheet does not say whether the contacts are open or closed at rest. |
| `D1` to `D4` | LEDs on `gpio_out[0..3]` |
| `J5` | UART: 1 `tx` (chip output), 2 `rx` (chip input), 3 `GND`. The host sends 2 stop bits (TW-E07). |
| `J6` | I2C display with 4 pins, `GND VCC SCL SDA` as delivered (TW-E14, TW-E15). For `VCC GND SCL SDA` cut 1-2 and bridge 2-3 on both `JP8` and `JP9` on the bottom side. |
| `J7` | GPIO: `gpio_in[0..3]` on pins 1, 3, 5, 7 through 220 Ω, `gpio_out[0..3]` on pins 9, 11, 13, 15 through 100 Ω |
| `J8` | Monitor I: `ds_I_p`, `ds_I_n`, `lo_I`, `lo_Ix` on pins 1, 3, 5, 7 |
| `J9` | Monitor Q: `ds_Q_p`, `ds_Q_n`, `lo_Q`, `lo_Qx` on pins 1, 3, 5, 7 |
| `J10` | External analog inputs `vinp_I`, `vinn_I`, `vinp_Q`, `vinn_Q` on pins 1, 3, 5, 7, 0 to 1.5 V, never driven with the chip unpowered (TW-E30) |

The even pins of `J7` to `J10` are `GND`.
The monitor pads toggle at the LO rate whenever the chip sends (TW-E26). For on-air tests remove `R75` to `R82` at the chip, so that the lines to `J8` and `J9` are dead.

## Fabrication and assembly

| Item | Value |
| --- | --- |
| Board | 128 × 77 mm, 4 layers, 1.6 mm, ENIG, green |
| Stackup | JLCPCB `JLC04161H-7628`, in the board file. No line needs a controlled impedance. |
| Track and space | 0.125 mm or more, signals routed at 0.25 mm |
| Vias | 0.3 mm hole in a 0.6 mm pad, 0.25 mm in 0.45 mm at the chip supply pins |

`bom.csv` says per part who places it:

- `JLCPCB`: 235 SMD parts on the top side. One-sided placement is the cheaper of the two JLCPCB assembly types.
- `by hand`: the chip, the TCXO, the preamplifier `U12`, the nine 100 nF on the bottom, and all connectors, switches and test points.
- `not fitted`: `R8`, `R10` (straps of the older bond plan) and `R32`, `R33` (I2C sniffer).

Solder the chip before the capacitors below it, since its exposed pad is soldered from the bottom through its 1.0 mm hole.

## Checks

From the repo root:

```sh
mkdir -p build
kicad-cli sch erc --severity-all --format json -o build/pcb_erc.json pcb/tinywhisper_dev_board.kicad_sch
kicad-cli pcb drc --severity-all --schematic-parity --format json -o build/pcb_drc.json pcb/tinywhisper_dev_board.kicad_pcb
```

ERC reports nothing. DRC reports no error, no unconnected item and no difference to the schematic. Its warnings are 148 `track_angle` (the house 45° rule at the T-junctions of the autorouted signals) and 2 `lib_footprint_mismatch` (changed silkscreen of `J3` and `J13`).

## Open points

- The bond diagram of the delivered parts (TW-D03), before the first part is soldered.
- The QFN-48 land pattern against a real part: the package maker publishes no land pattern.
- Pico firmware: PSRAM load, bus handover, `VDD` check, reset release, UART bridge, time for WSPR.
- After the build: output power and harmonics per band, above all on 80 m, where the carrier lifetime of the PIN diodes matters most. If the harmonics are too high, BAR64-03W fits the same footprint.
