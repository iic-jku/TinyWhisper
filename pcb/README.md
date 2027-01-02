# TinyWhisper board

KiCad 10 project of the board for SoC4219, the first TinyWhisper silicon, in its open-molded QFN-48.
Revision 1.0 is a development board and an application board: it opens every signal of the chip for debugging, and it sends WSPR on 80, 40, 20 and 10 m with 20 mW to 1 W. It carries a preamplifier, an output stage whose power the firmware sets, one low-pass filter per band behind PIN diodes, and an antenna socket.
Every board condition of [`ihp130/doc/errata.md`](../ihp130/doc/errata.md) is built in and cited as `TW-Exx`.
Designed by Simon Dorrer. The board is not built yet: every power, loss and harmonic figure below is simulated or calculated.

<p align="center">
  <img src="render/board_top.png" alt="Top view of the TinyWhisper board" width="48%">
  <img src="render/board_iso.png" alt="Isometric view of the TinyWhisper board" width="48%">
</p>
<p align="center">
  <img src="render/board_chip.png" alt="The chip with its series resistors" width="48%">
  <img src="render/board_bottom.png" alt="Bottom view of the TinyWhisper board" width="48%">
</p>

## Block diagram

![Block diagram of the TinyWhisper board](block_diagram.svg)

`Exx` in the diagram is the errata entry `TW-Exx`.

## Files

| File | Contents |
| --- | --- |
| `tinywhisper_dev_board.kicad_pro` | Project: net classes (`Default`, `Power`, `RF`), design rules, track and via presets |
| `tinywhisper_dev_board.kicad_sch` | Root sheet: chip, decoupling, links of pins 14 and 15, mechanics |
| `power.kicad_sch` | 5 V from the Pico, 3.3 V, `IOVDD` with its supervisor, `VDD`, supply of the output stage |
| `host.kicad_sch` | Raspberry Pi Pico H, 56 MHz clock, reset flip-flop, UART, GPS header |
| `memory.kicad_sch` | PSRAM and the chip-side bus buffers |
| `user.kicad_sch` | Encoder, button, LEDs, display, GPIO header |
| `debug.kicad_sch` | LO and modulator monitors, external analog inputs |
| `preamp.kicad_sch` | RF outputs, path jumper, preamplifier |
| `stage.kicad_sch` | 1 W output stage, DAC for its gate bias, output path jumper |
| `filters.kicad_sch` | Band switch, four low-pass filters, antenna |
| `tinywhisper_dev_board.kicad_pcb` | Board, revision 1.0 |
| `tinywhisper_dev_board.kicad_dru` | Custom rules: fab limits plus house rules |
| `tinywhisper_dev_board_schematics.pdf` | All sheets as PDF |
| `bom.csv` | Parts list with manufacturer part numbers, JLCPCB part numbers (`lcsc`) and who places the part (`assembly`) |
| `lib/` | Symbols and footprints of this board (chip, Pico on its sockets, TCXO, SMA jack, transformer, encoder, display outline, logos) and 3D bodies KiCad has no model for, drawn from their dimensions |
| `render/` | Renders of the board |
| `block_diagram.svg` | Drawn separately from the schematic: update it when a block changes |

Stock parts use the KiCad 10 libraries, and their 3D models resolve through `${KICAD10_3DMODEL_DIR}`.

## Chip

| Item | Value |
| --- | --- |
| Package | QP Technologies `QP-QFN48-7MM-0.50MM` (dwg 500363 rev A), the EUROPRACTICE `OP_QFN48`: 7 × 7 mm, 0.5 mm pitch, 0.23 mm leads, 5.1 mm exposed pad |
| Land pattern | 0.25 mm lands with a 0.55 mm toe for an iron, 5.1 mm exposed pad with a 1.0 mm plated hole for soldering from the bottom |
| Ground | Every ground pad of the die is bonded to the exposed pad ([`ihp130/packaging/config.yaml`](../ihp130/packaging/config.yaml)), so solder it. The ground pins 15, 27, 34 and 46 bond to it too and are grounded on the board. |
| Decoupling | 100 nF per supply pin: `C29` to `C35` for `VDD`, `C36` to `C38` for `IOVDD`. All but `C30` stand in line with their pin on the top side, 5.7 mm from the centre of the chip to their supply land, with a via to the supply between pin and capacitor and a ground via behind it. |

The board follows the final bond plan in [`ihp130/packaging/`](../ihp130/packaging/) (TW-D03): pin 14 is `VDD` and pin 15 is `IOVSS`, whose lead is bonded to the cavity. The two pins reach their nets through the 0 Ω links `R7` and `R9`.
Check one loose part before soldering: pin 15 against the exposed pad reads about 0 Ω. If a package was bonded differently, remove `R7` and `R9`, since they would short `VDD` to ground.

## Supplies

| Rail | Source | Load |
| --- | --- | --- |
| `+5V` | USB of the Pico through the ferrite `FB1` | `U2`, preamplifier `U12`, band driver, bias of the PIN diodes, output stage with `JP3` on 1-2 |
| `+3V3` | `U2` AP2112K-3.3, 600 mA | All board logic, display, `IOVDD`, regulator of `VDD` |
| `IOVDD` | `+3V3` through `JP1`, voltage header `J11` | Chip I/O ring, pull-ups on chip inputs |
| `VDD` | `U4` LP5907MFX-1.5 from `+3V3` through `JP2`, voltage header `J12` | Chip core: CPU and IQ modulator share it (TW-E28) |
| `VPA` | `JP3`: 1-2 = USB, 2-3 = screw terminal `J13` | Output stage, blocking voltage of the idle PIN diodes |

- **`J13` takes 11.2 to 13.6 V, at most 14 V**, because the outputs of the band driver `U5` are rated for 15 V. `D7` protects against wrong polarity. The electrolytic capacitor `C84` (100 µF, 0.6 Ω) damps the supply lead: plugged in live with only 100 nF behind `D7`, the lead would ring up to 16 to 21 V, above the rating of `U5`. With `C84` it does not rise above the supply voltage. Both are calculated for 0.5 to 2 µH of lead. The resettable fuse `F1` carries 0.5 A and trips at 1 A, which covers a short circuit behind `J13`, and it resets with the supply off. It does not protect `Q4` from a gate bias that is too high or from a short circuit at the antenna, and there is no over-voltage protection, so use a bench supply with its current limit at 0.25 A. A battery needs a fuse of 0.315 A in its own cable, since nothing on the board limits the gate bias.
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
| `GP4`, `GP5` | `SDA`, `SCL` through 390 Ω | Listen to the I2C bus, or write the gate bias to `U14` while no chip is fitted. Keep them inputs while the chip runs: it is the only master and always wins (TW-E14). |
| `GP6` to `GP9` | `gpio_in[0..3]` through 100 Ω, also at `J7` | Override encoder and button |
| `GP10` to `GP12` | `BAND0`, `BAND1`, `PRE_ON`, which `gpio_out[0..2]` drive through 1 kΩ, also at `J7` | Read or override band and preamplifier |
| `GP13` | `gpio_out[3]` through 1 kΩ, also at `J7` | Read |
| `GP16` to `GP19` | PSRAM through 100 Ω | SPI0: MISO, CS, SCK, MOSI |
| `GP20`, `GP21`, `GP22` | GPS header `J4` | UART1 TX, UART1 RX, pulse per second |
| `GP26` | `VDD` | ADC readback |
| `GP27` | not connected | Spare |
| `GP28` | `PA_SENSE` | ADC readback of the output stage: 1 V per ampere through `Q4` |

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
| Preamplifier | `U12` OPA2675, `T1` | Both halves drive the 1:1 transformer `T1` in push-pull, always from 5 V |
| Output stage | `Q4`, `L15`, `U14` | One PMT280ENEA, up to 1 W. The DAC `U14` sets its gate bias and so the power, and the Pico reads its current. |
| Output path | `JP10` | One jumper on 2-4 = preamplifier to the filters, 21 to 48 mW from USB, with `JP3` on 1-2: the idle filters block only while `VPA` is fed. Two jumpers on 1-2 and 3-4 = output stage. Never 1-3. |
| Band switch | `D8` to `D15`, `U5` | Two PIN diodes per filter, the band driver biases one filter with about 30 mA per diode |
| Filters | `C1` to `C20`, `L1` to `L8` | One low-pass per band, C0G capacitors and wirewound coils. `C16` (10 m) stays empty: the capacitance of `Q4` takes its place. |
| Antenna | `J3`, `D6`, `TP4` | 50 Ω SMA with ESD protection |

Control from the chip, with the Pico able to override it:

| `gpio_out[2]` | `gpio_out[1:0]` | Function |
| --- | --- | --- |
| 1 | any | Preamplifier and output stage on. Both stay off without USB, and in reset as soon as `VDD` is up. |
| any | 0, 1, 2, 3 | 80, 40, 20, 10 m filter |

Simulated power at the antenna with a 50 Ω load, and the strongest harmonic below the carrier:

| Band | USB, `JP10` 2-4 | 13.6 V, full power | Gate bias for it | Gate bias for 200 mW | 11.2 V, full power | Heat of `Q4` at 13.6 V |
| --- | --- | --- | --- | --- | --- | --- |
| 80 m | 48 mW, 64 dB | 0.92 W, 59 dB | 1.85 V | 0.8 V | 0.5 W, 55 dB | 0.36 W |
| 40 m | 47 mW, 70 dB | 0.9 W, 56 dB | 1.1 V | 0.5 V | 0.5 W, 53 dB | 0.34 W |
| 20 m | 38 mW, 61 dB | 1.0 W, 61 dB | 1.4 V | 0.8 V | 0.6 W, 61 dB | 0.48 W |
| 10 m | 21 mW, 63 dB | 1.0 W, 59 dB | 1.95 V | 1.35 V | 0.4 W, 61 dB | 0.59 W |

On 40 m at 13.6 V the model of the `OPA2675` does not converge at this drive level. That value comes from a run with its predecessor `OPA2674`, which agrees within 10 % at 12 V.
The values at 11.2 V need a lower gate bias: 1.55, 0.85, 1.2 and 1.6 V.

On 80 m stay at or below 1 W: above it the peaks of the carrier turn the idle PIN diodes on, and the harmonics rise to 42 dB below the carrier at 1.03 W.

On USB the amplitude register of the chip (`cordic_I`) lowers the power further, to about 2 mW on 10 m and 10 mW on 80 m at a third of the drive.

Setting the power of the output stage (`JP10` on 1-2 and 3-4, `JP3` on 2-3):

- `U14` is an `MCP4728` on the I2C bus at address `0x60`. Channel A sets the gate bias, which is 0.91 times its output voltage (`R135`, `R136`) and 0 V after power-up as delivered.
- After power-up its reference is the internal 2.048 V, which limits the gate bias to 1.86 V. For 1 W on 10 m first write the single byte `0x80`, which selects the 3.3 V supply as reference. Then the 12-bit code is the gate bias in volts times 1365, written as two data bytes (Fast Write).
- **A bias of 0 V does not switch the stage off**, since the drive of `U12` alone opens `Q4` on 40 m. Off means `gpio_out[2]` low, which stops `U12` and pulls the gate low through `Q3`.
- Start at 0.4 V and raise the bias in steps of 0.05 V, once per board and band, with the power meter and the supply current in view (0.14 to 0.15 A at 1 W). The table holds for a typical transistor with a gate threshold of 1.7 V, but the data sheet allows 1.3 to 2.7 V. So never load these values without this ramp, and expect less than 1 W on 10 m from a part near the upper limit. **Never raise the bias because power is missing**: a wrong filter, an open antenna or a wrong jumper then overheats `Q4`. Stay below 2.3 V.
- The threshold of the gate falls by some millivolts per kelvin, so at a fixed bias the 200 mW setting climbs while `Q4` warms up. The firmware should hold the current instead: the Pico reads it on `GP28` (0.13 to 0.15 V at 1 W, zero measured with the transmitter off) and asks the chip over the UART for a new bias, since only the chip can write `U14` once it is fitted (it drives `SDA` and `SCL` high also in reset). Above 0.20 V, which is 0.20 A, it has to switch the transmitter off.
- `RV1` stays 11 dB below its end with the higher output, measured at a level where `U12` does not limit. All values above hold for this setting. Nearer to that end the USB power rises to about 53 mW on 80 m and 27 mW on 10 m.
- **1 W only into 50 Ω, at most 0.4 W into an antenna whose match is not known.** The idle PIN diodes block only as much as `VPA`, so a higher RF voltage turns them on. Into 100 Ω the harmonics at full power are only 15 to 17 dB below the carrier, and the outputs of `U5` reach 14.9 of their rated 15 V. At 0.4 W they stay at least 48 dB below the carrier. An open antenna at full power lifts the outputs of `U5` to 20 V, so never transmit without a load.
- With the output stage selected `TP3` is the drain of `Q4` with 11 to 13 V DC on it: 10:1 probe or DC block, never a 50 Ω input.
- With `JP3` on 1-2 the output stage runs from USB, with much distortion. Use `JP10` 2-4 on USB.

The low-pass filters remove harmonics only. ITU-R SM.329 allows −13 dBm for each unwanted signal, which is 30 dB below the carrier at 48 mW, 36 dB at 200 mW and 43 dB at 1 W. The opposite sideband and the LO feedthrough of the chip (TW-E27) have to meet this as well, so measure them before raising the power on an antenna.

Connect an antenna or a 50 Ω load before switching the transmitter on. At 1 W `Q4` turns 0.34 W (40 m) to 0.59 W (10 m) into heat and reaches about 65 °C inside on 10 m in a room at 25 °C, `R12` and `R134` together turn 0.3 W into heat. A short circuit at the antenna raises the heat of `Q4` to about 1.4 W, which is 115 °C inside, while the supply current stays nearly the same.

## User I/O and headers

| Part | Function |
| --- | --- |
| `SW3`, `SW4` | Encoder on `gpio_in[0]`, `gpio_in[1]`, its push switch on `gpio_in[2]`, button on `gpio_in[3]`, cleaned by the Schmitt inverters `U13`. The contacts discharge their capacitors directly, 10 nF at contact A and B, 100 nF at the two buttons (below 1 uJ per click). The data sheet of the encoder shows 10 kΩ in between, which this board leaves out. A bounce longer than about 0.1 ms still reaches `gpio_in[0]` and `gpio_in[1]`, so the firmware has to debounce the encoder. |
| `JP6`, `JP7` | Polarity of the encoder contacts, 1-2 as delivered. Measure the first encoder: its data sheet does not say whether the contacts are open or closed at rest. |
| `D1` to `D4` | LEDs on `gpio_out[0..3]` |
| `J5` | UART: 1 `tx` (chip output), 2 `rx` (chip input), 3 `GND`. The host sends 2 stop bits (TW-E07). 3.3 V levels only, and connect the adapter after the board has power: `rx` has only 100 Ω in front of the input clamp of the chip. |
| `J6` | I2C display with 4 pins, in the order `GND VCC SCL SDA` (TW-E14, TW-E15). Modules with `VCC` first do not fit. |
| `J7` | GPIO: `gpio_in[0..3]` on pins 1, 3, 5, 7 through 100 Ω, `gpio_out[0..3]` on pins 9, 11, 13, 15 through 1 kΩ. The lines are shared with `GP6` to `GP13` of the Pico, which have to be inputs while an external signal drives them. 3.3 V levels only, connected after the board has power. Never put a jumper cap on `J7`: the even pins are ground, and the cap shorts an output of the Pico. |
| `J8` | Monitor I: `ds_I_p`, `ds_I_n`, `lo_I`, `lo_Ix` on pins 1, 3, 5, 7 |
| `J9` | Monitor Q: `ds_Q_p`, `ds_Q_n`, `lo_Q`, `lo_Qx` on pins 1, 3, 5, 7 |
| `J10` | External analog inputs `vinp_I`, `vinn_I`, `vinp_Q`, `vinn_Q` on pins 1, 3, 5, 7, 0 to 1.5 V, never driven with the chip unpowered (TW-E30) |

The even pins of `J7` to `J10` are `GND`.
The monitor pads toggle at the LO rate whenever the chip sends (TW-E26). For on-air tests remove `R75` to `R82` at the chip, so that the lines to `J8` and `J9` are dead.

## Fabrication and assembly

| Item | Value |
| --- | --- |
| Board | 160 × 90 mm, 4 layers, 1.6 mm, ENIG, green |
| Stackup | JLCPCB `JLC04161H-7628`, in the board file. No line needs a controlled impedance. |
| Ground | one net `GND`: inner layer 1 is one plane with two small windows below the feedback pins of `U12`, the top and bottom layers are filled with it around the tracks, so that ground passes between neighbouring tracks wherever the lands allow it. |
| Supplies | inner layer 2 is divided into four areas, each named in copper: `3.3V` (`+3V3`), `1.5V` (`VDD`), `5V` (`+5V`) and `11.2V-13.6V` (`VPA`, 5 V with `JP3` on 1-2). The cuts are 0.254 mm wide, without a via or pin in them. |
| Pads in an area | thermal spokes of 0.4 mm on all pads, solid only on the exposed pads of `U1` and `U12` and in the drain area that cools `Q4` |
| Tracks | signals 0.254 mm, supplies and ground 0.4 mm, transmit path, 5 V and 12 V entry 0.6 mm |
| Spacing | 0.254 mm between all copper and from every ground area, 0.2 mm only between the 0.5 mm pitch lands of `U1` and `U14` and the tracks at them |
| Vias | 386, all with a 0.35 mm hole in a round 0.70 mm pad, through all layers, covered with solder mask. One carries about 1 A. Where the whole current of a supply or of the output stage passes there are two, and four in the exposed pad of `U12`. |
| Mounting holes | four for M3, 3.2 mm, not plated, at (28.3, 4), (156, 4), (4, 86) and (156, 86) mm from the top left corner. Use no metal washer at (28.3, 4): a track of `VBUS` runs 3.6 mm from its centre. |
| Part sizes | 166 x 0603, 28 x 0805, 6 x 1206, 8 x 1008, 7 x 1210, 1 x 1812, no 0402. The capacitors of the filters are 0805, the coils 1008. |
| USB | the Pico stands flush with the upper edge, so its USB socket reaches 1.2 mm past the board and through the wall of a housing |

`bom.csv` says per part who places it:

- `JLCPCB`: 245 SMD parts, all on the top side. One-sided placement is the cheaper of the two JLCPCB assembly types.
- `by hand`: the chip, the TCXO, and all connectors, switches and test points.
- `not fitted`: `C16` (see the transmit path).

The exposed pad of the chip is soldered from the bottom through its 1.0 mm hole. Nothing else stands on the bottom side.

## Resistors

Most resistors belong to one of these groups, and each group uses one value:

| Value | Where | Why |
| --- | --- | --- |
| 10 kΩ, 100 kΩ | Pull-ups and pull-downs: reset, UART, PSRAM, encoder, monitor pins | No pad of the chip has a pull resistor of its own (TW-E29). The eight monitor pins are inputs until the firmware writes `FREQ_STATUS` and steer the mixer in that time, so the errata asks for about 100 kΩ to ground (TW-E04). |
| 100 Ω | `R75` to `R82` at the monitor pins | These pins toggle with 30 mA drivers and cannot be switched off, so the errata asks for 100 to 330 Ω (TW-E26). |
| 100 Ω, 390 Ω, 1 kΩ | Lines with two possible drivers: Pico and chip, encoder and Pico, adapter and Pico | The smaller resistor decides which side wins and limits the current between two outputs. `J7` has no resistor towards the Pico, see its row above. |
| 33 Ω | Clock and PSRAM bus | Source termination of the 56 MHz clock and the 28 MHz bus. |

## Checks

From the repo root:

```sh
mkdir -p build
kicad-cli sch erc --severity-all --format json -o build/pcb_erc.json pcb/tinywhisper_dev_board.kicad_sch
kicad-cli pcb drc --severity-all --schematic-parity --format json -o build/pcb_drc.json pcb/tinywhisper_dev_board.kicad_pcb
```

ERC reports nothing. DRC reports no error, no unconnected item and no difference to the schematic. Its warnings are 120 angle warnings where tracks join as a T (each joint counts twice) and 1 for the footprint of the Pico, whose printed outline was trimmed at the board edge.

## Open points

- Pin 15 against the exposed pad on a loose part (TW-D03), before the first part is soldered.
- The QFN-48 land pattern against a real part: size, pitch and pin order match the package drawing in `ihp130/packaging/layout/`, but the maker publishes no land pattern.
- Pico firmware: PSRAM load (never a quad command, `SIO2` and `SIO3` of `U8` share one pull-up), bus handover, `VDD` check, reset release, UART bridge, gate bias while no chip is fitted, current limit of the output stage (`GP28`, switches it off through `GP12`), time for WSPR.
- Chip firmware: band code on `gpio_out[1:0]`, transmitter on `gpio_out[2]`, gate bias to `U14` over I2C.
- After the build: output power and harmonics per band, above all on 80 m, where the carrier lifetime of the PIN diodes matters most. If the harmonics are too high, BAR64-03W fits the same footprint.
