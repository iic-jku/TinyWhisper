# TinyWhisper dev board

KiCad 10 project of the dev board for SoC4219, the first TinyWhisper silicon, in its open-molded QFN-48.
Revision 0.2 serves two purposes: debugging the chip, and sending WSPR on 80, 40, 20 and 10 m with 10 mW to 1 W. It carries a preamplifier, an output stage whose power the firmware sets, one low-pass filter per band behind PIN diodes, and an antenna socket.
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
| `power.kicad_sch` | 5 V from the Pico, 3.3 V, `IOVDD` with its supervisor, `VDD`, supply of the output stage |
| `host.kicad_sch` | Raspberry Pi Pico H, 56 MHz clock, reset flip-flop, UART, GPS header |
| `memory.kicad_sch` | PSRAM and the chip-side bus buffers |
| `user.kicad_sch` | Encoder, button, LEDs, display, GPIO header |
| `debug.kicad_sch` | LO and modulator monitors, external analog inputs |
| `preamp.kicad_sch` | RF outputs, path jumper, preamplifier |
| `stage.kicad_sch` | 1 W output stage, DAC for its gate bias, output path jumper |
| `filters.kicad_sch` | Band switch, four low-pass filters, antenna |
| `tinywhisper_dev_board.kicad_pcb` | Board, revision 0.2 |
| `tinywhisper_dev_board.kicad_dru` | Custom rules: fab limits plus house rules |
| `tinywhisper_dev_board_schematics.pdf` | All sheets as PDF |
| `bom.csv` | Parts list with manufacturer part numbers, JLCPCB part numbers (`lcsc`) and who places the part (`assembly`) |
| `lib/` | Symbols and footprints of this board (chip, Pico on its sockets, TCXO, encoder, display outline, logos) and 3D bodies of the encoder, the display and the fuse, drawn from their dimensions |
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
| `+5V` | USB of the Pico through the ferrite `FB1` | `U2`, preamplifier `U12`, band driver, bias of the PIN diodes, output stage with `JP3` on 1-2 |
| `+3V3` | `U2` AP2112K-3.3, 600 mA | All board logic, display, `IOVDD`, regulator of `VDD` |
| `IOVDD` | `+3V3` through `JP1`, voltage header `J11` | Chip I/O ring, pull-ups on chip inputs |
| `VDD` | `U4` LP5907MFX-1.5 from `+3V3` through `JP2`, voltage header `J12` | Chip core: CPU and IQ modulator share it (TW-E28) |
| `VPA` | `JP3`: 1-2 = USB, 2-3 = screw terminal `J13` | Output stage, blocking voltage of the idle PIN diodes |

- **`J13` takes 12 to 13.8 V, at most 14 V**, because the outputs of the band driver `U5` are rated for 15 V. `D7` protects against wrong polarity. The resettable fuse `F1` carries 0.5 A and trips at 1 A, which covers a short circuit behind `J13`, and it resets with the supply off. It does not protect `Q4` and `Q5` from a gate bias that is too high or from a short circuit at the antenna, and there is no over-voltage protection, so use a bench supply with its current limit at 0.3 A. A battery also needs a fuse in its own cable.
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
| `GP4`, `GP5` | `SDA`, `SCL` through 220 Ω | Listen to the I2C bus, or write the gate bias to `U14` while no chip is fitted. Keep them inputs while the chip runs: it is the only master and always wins (TW-E14). |
| `GP6` to `GP9` | `gpio_in[0..3]` through 100 Ω | Override encoder and button |
| `GP10` to `GP12` | `gpio_out[0..2]` through 100 Ω | Read or override band and preamplifier |
| `GP13` | `gpio_out[3]` through 1 kΩ | Read |
| `GP16` to `GP19` | PSRAM through 100 Ω | SPI0: MISO, CS, SCK, MOSI |
| `GP20`, `GP21`, `GP22` | GPS header `J4` | UART1 TX, UART1 RX, pulse per second |
| `GP26`, `GP27` | `VDD`, `IOVDD / 2` | ADC readback |
| `GP28` | `PA_SENSE` | ADC readback of the output stage: 1.1 V per ampere through `Q4` and `Q5` |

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
| Drive trim | `RV1` | 1 kΩ load of the chip and drive level |
| Preamplifier | `U12` OPA2674I-14D | Both halves in series, 28 dB, always from 5 V |
| Output stage | `Q4`, `Q5`, `L15`, `U14` | Two AO3442 in parallel, up to 1 W. The DAC `U14` sets their gate bias and so the power, and the Pico reads their current. |
| Output path | `JP10` | 1-2 = `U12` to the filters, about 10 mW, 2-3 = output stage |
| Band switch | `D8` to `D15`, `U5` | Two PIN diodes per filter, the band driver biases one filter with about 30 mA per diode |
| Filters | `C1` to `C20`, `L1` to `L8` | One low-pass per band, C0G capacitors and wirewound coils. `C16` (10 m) stays empty: the capacitance of `Q4` and `Q5` takes its place, which cuts their heat on 10 m by a third. |
| Antenna | `J3`, `D6`, `TP4` | 50 Ω SMA with ESD protection |

Control from the chip, with the Pico able to override it:

| `gpio_out[2]` | `gpio_out[1:0]` | Function |
| --- | --- | --- |
| 1 | any | Preamplifier and output stage on. Both stay off in reset and without USB. |
| any | 0, 1, 2, 3 | 80, 40, 20, 10 m filter |

Simulated power at the antenna with a 50 Ω load, and the strongest harmonic below the carrier:

| Band | `JP10` 1-2, USB | 13.8 V, full power | Gate bias for it | 12 V, full power | Loss of filter and diodes |
| --- | --- | --- | --- | --- | --- |
| 80 m | 11 mW, 53 dB | 0.94 W, 59 dB | 2.15 V | 0.74 W, 46 dB | 1.3 dB |
| 40 m | 13 mW, 50 dB | 0.99 W, 64 dB | 2.15 V | 0.77 W, 65 dB | 0.8 dB |
| 20 m | 13 mW, 54 dB | 1.0 W, 63 dB | 2.35 V | 0.77 W, 64 dB | 0.6 dB |
| 10 m | 12 mW, 55 dB | 0.98 W, 62 dB | 2.6 V | 0.75 W, 60 dB | 0.5 dB |

Setting the power of the output stage (`JP10` and `JP3` on 2-3):

- `U14` is an `MCP4728` on the I2C bus at address `0x60`. Channel A sets the gate bias, which is 0.91 times its output voltage (`R135`, `R136`) and 0 V after power-up as delivered.
- After power-up its reference is the internal 2.048 V, which limits the gate bias to 1.86 V. For 1 W first write the single byte `0x80`, which selects the 3.3 V supply as reference. Then the 12-bit code is the gate bias in volts times 1365, written as two data bytes (Fast Write).
- The power rises steeply above a bias of about 1.5 V, and the transistors differ by up to ±0.6 V. Raise the bias in small steps from 1 V, once per board and band, with the supply current in view (0.14 to 0.16 A at 1 W, about 0.06 A at 200 mW). For 200 mW expect 1.75 V on 80 and 40 m, 1.8 V on 20 m and 2.0 V on 10 m, with harmonics at least 60 dB down.
- The gate threshold falls by about 4 mV per kelvin, so at a fixed bias the 200 mW setting climbs while `Q4` and `Q5` warm up. The firmware should hold the current instead: the Pico reads it on `GP28` (0.16 to 0.18 V at 1 W, about 0.07 V at 200 mW, zero measured with the bias off) and corrects the bias. Above 0.28 V, which is 0.25 A, it has to set the bias to 0 V. The bias also goes to 0 V whenever nothing is sent.
- `RV1` stays 8 dB below its end with the higher output, measured at a level where `U12` does not limit. All values above hold for this setting. At the end the harmonics on 80 m rise by about 8 dB.
- The amplitude register of the chip (`cordic_I`) lowers the drive further.
- **Stop at 1 W.** The idle PIN diodes block only as much as `VPA`, so a higher RF voltage turns them on: 0.3 V more bias raises the harmonics on 80 m to 42 dB below the carrier, and a 100 Ω load instead of 50 Ω raises them to about 13 dB on all bands. It also lifts the outputs of `U5` above their rated 15 V. Use full power only into a 50 Ω load, and less into an antenna that is not matched.
- With `JP3` on 1-2 the stage runs from USB. It then reaches about 0.1 W, but with harmonics only 17 to 24 dB below the carrier, so use `JP10` 1-2 on USB.

The low-pass filters remove harmonics only. ITU-R SM.329 allows −13 dBm for each unwanted signal, which is 23 dB below the carrier at 10 mW, 36 dB at 200 mW and 43 dB at 1 W. The opposite sideband and the LO feedthrough of the chip (TW-E27) have to meet this as well, so measure them before raising the power on an antenna.

Connect an antenna or a 50 Ω load before switching the transmitter on. At 1 W `Q4` and `Q5` together turn 0.35 W (80 m) to 0.72 W (10 m) into heat and reach about 100 °C inside on 10 m in a room at 25 °C, `R12` and `R134` together turn 0.3 W into heat. A short circuit at the antenna more than doubles the heat of `Q4` and `Q5` and destroys them, while the supply current stays nearly the same.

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
| Track and space | tracks 0.2 mm or more, signals 0.25 mm, supplies 0.3 mm, RF 0.5 mm, spacing 0.15 mm or more (the rules in the board file allow 0.125 mm) |
| Vias | round, through all layers, covered with solder mask: 536 with a 0.3 mm hole in a 0.6 mm pad, 41 with 0.25 mm in 0.45 mm where space is tight |
| Mounting holes | four for M3, 3.2 mm, not plated, at (27.4, 4), (124, 4), (4, 73) and (124, 73) mm from the top left corner |
| Part sizes | 215 × 0603, 6 × 0805, 8 × 1008, 7 × 1206, 7 × 1210, 1 × 1812, no 0402 |

`bom.csv` says per part who places it:

- `JLCPCB`: 260 SMD parts on the top side. One-sided placement is the cheaper of the two JLCPCB assembly types.
- `by hand`: the chip, the TCXO, the preamplifier `U12`, the nine 100 nF on the bottom, and all connectors, switches and test points.
- `not fitted`: `R8`, `R10` (straps of the older bond plan), `C16` (see the transmit path).

Solder the chip before the capacitors below it, since its exposed pad is soldered from the bottom through its 1.0 mm hole.

## Checks

From the repo root:

```sh
mkdir -p build
kicad-cli sch erc --severity-all --format json -o build/pcb_erc.json pcb/tinywhisper_dev_board.kicad_sch
kicad-cli pcb drc --severity-all --schematic-parity --format json -o build/pcb_drc.json pcb/tinywhisper_dev_board.kicad_pcb
```

ERC reports nothing. DRC reports no error, no unconnected item and no difference to the schematic. Its warnings are 186 `track_angle` (the house 45° rule at the T-junctions of the autorouted signals) and 2 `lib_footprint_mismatch` (changed silkscreen of `J3` and `J13`).

## Open points

- The bond diagram of the delivered parts (TW-D03), before the first part is soldered.
- The QFN-48 land pattern against a real part: the package maker publishes no land pattern.
- Pico firmware: PSRAM load, bus handover, `VDD` check, reset release, UART bridge, gate bias while no chip is fitted, current limit of the output stage (`GP28`, switches it off through `GP12`), time for WSPR.
- Chip firmware: band code on `gpio_out[1:0]`, transmitter on `gpio_out[2]`, gate bias to `U14` over I2C.
- After the build: output power and harmonics per band, above all on 80 m, where the carrier lifetime of the PIN diodes matters most. If the harmonics are too high, BAR64-03W fits the same footprint.
