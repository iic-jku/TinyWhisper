# Measurements

How SoC4219, the first TinyWhisper silicon, is brought up and characterized on its board, step by step, with the equipment each step needs. Nothing on this page is measured yet.

- The packaged chip is soldered onto the board in [`pcb/`](../pcb/). The board carries the host (a Raspberry Pi Pico H), the PSRAM, the 56 MHz clock, the supplies, debug headers, and the transmit path with preamplifier, output stage and band filters. This protocol is for board revision 1.0. [`pcb/README.md`](../pcb/README.md) is the board contract, and the reference designators below are its own.
- The known deviations of the silicon are listed in [`ihp130/doc/errata.md`](../ihp130/doc/errata.md) and cited here as `TW-Exx` and `TW-Dxx`. Update the status of an entry when a step confirms or clears it.
- Register names and bits come from `ihp130/macros/riscv/rtl/memory.sv`, the LO divider from `lo_gen.v`.

## Equipment

| Function | Requirement | Steps |
| --- | --- | --- |
| Bench supply | Two channels, 0 to 14 V, current limit settable in 1 mA steps, over-voltage limit if available, and a USB cable with open ends to feed the Pico | 2, 3, 4, 10 |
| Multimeter | Continuity and diode test, mV and mA range, 4½ digits | 1, 2, 3, 4, 10 |
| Oscilloscope | 4 channels, 500 MHz or more, 5 GS/s or more, low-capacitance probes. A 0.5 % duty step of the 56 MHz clock is 0.09 ns. | 2, 6, 7, 8 |
| Frequency reference and counter | 10 MHz reference shared by counter, spectrum analyzer and generator, 0.1 ppm resolution at 56 MHz | 2, 7, 11 |
| Spectrum analyzer | 9 kHz to 300 MHz or more, 50 Ω input, resolution bandwidth 1 Hz or less, 10 MHz reference input | 3, 5, 7 to 11 |
| Function generator | Two channels, 50 Ω output. Sine from 3.5 to 28.2 MHz, sine from 1 kHz to 2 MHz with offset. 56 MHz only to replace the TCXO in step 7. | 3, 7, 8 |
| Logic analyzer | 8 channels or more, 200 MS/s or more or clocked from `TP1`, SPI, UART and I2C decoders | 2, 5, 6 |
| Load and attenuators | 50 Ω dummy load and 100 dB of attenuators, the load and the first attenuator rated 2 W or more | 3, 10, 11 |
| WSPR receiver | HF receiver or SDR with USB demodulation and WSJT-X | 11 |
| PC | Python 3 with `pyserial` and `tqdm` for `software/c_toolchain/program_sram.py`, the RISC-V toolchain of `software/c_toolchain/` | all |

## Setup

- The Pico's USB connects the board to the PC and powers it. The Pico loads the chip's program into the PSRAM, hands the PSRAM bus to the chip (`BUS_PICO` low), checks `VDD` on `GP26` and releases reset (`RST_REQ_N` high, `GP3`). The reset flip-flop `U7` then releases `rst_n` on a rising clock edge (TW-E25). Without firmware on the Pico the chip stays in reset.
- The chip's firmware is built in `software/c_toolchain/` with the silicon constants of TW-D02 (`CLK_FREQ` 56e6, not the 12e6 of the FPGA).
- `JP5` sets the path of the four joined RF outputs behind the DC block `C21`:

  | `JP5` | Path | Steps |
  | --- | --- | --- |
  | 1-3 | Chip to the SMA `J2` (RF TEST) through `R5` (1 kΩ) | 5 to 9 |
  | 2-4 | `J2` to the preamplifier, without the chip | 3 |
  | 3-4 | Chip to the preamplifier, the band filters and the antenna SMA `J3` | 10, 11 |

- At `J2` the analyzer's 50 Ω and `R5` load the chip with 1050 Ω, close to the 1 kΩ load of the bench `iqmod_top_tb_tran` (`Rload=1k`). The analyzer sees 50/1050 of the RF voltage, 26.4 dB less. The power into the 1050 Ω load is the analyzer reading plus 13.2 dB (1050/50 = 21).
- `JP10` sets the path behind the preamplifier `U12`, `JP3` the supply of the output stage and the blocking voltage of the PIN diodes:

  | Power | `JP10` | `JP3` | Supply | Gate bias |
  | --- | --- | --- | --- | --- |
  | 21 to 48 mW | One jumper on 2-4, `U12` with `T1` direct | 1-2 | USB | 0 V |
  | 200 mW, 1 W | Two jumpers on 1-2 and 3-4, output stage `Q4` | 2-3 | 13.6 V at `J13` | Step 3 |

- The gate bias comes from channel A of the DAC `U14` (`MCP4728`, I2C address `0x60`, on `SDA` and `SCL`), 0 V after power-up as delivered. After every power-up write the byte `0x80` once (reference 3.3 V instead of 2.048 V), then the code is the gate bias in volts times 1365. Without that byte the bias stays at 1.86 V or less, too little for 1 W on 10 m. A bias of 0 V does not switch the stage off: off means `gpio_out[2]` low. `gpio_out[2]` switches the preamplifier and the output stage on and `gpio_out[1:0]` selects the band filter, `GP12` to `GP10` of the Pico override them.
- In steps 4 to 9 pull `JP3` and all jumpers of `JP10`, so that nothing reaches `J3`. The chip's outputs are undefined until `VDD` is up and the clock runs (TW-E25, TW-E31), so with the jumpers fitted the transmitter may switch on for a moment at every power-up.
- **Use the output stage only with a 50 Ω load at `J3`**, and never with an open `J3`. **`J13` takes 11.2 to 13.6 V, at most 14 V**: set 13.6 V and a current limit of 0.25 A before you connect it. The fuse `F1` trips at 1 A, which does not protect `Q4`. A short circuit at `J3` raises its heat at 1 W from 0.6 to about 1.4 W while the supply current stays nearly the same, so check the load first. Never fit a jumper on `JP10` 1-3. With the output stage selected `TP3` carries 11 to 13 V DC, so use a 10:1 probe or a DC block there. Change `JP3`, `JP4`, `JP5` and `JP10` and connect `J13` only with the supplies off.
- Scope and logic analyzer reach the clock at `TP1`, reset at `TP2`, the four RF outputs at `TP5` to `TP8`, the LO and modulator monitor pads at `J8` (I) and `J9` (Q), UART at `J5`, GPIO at `J7` and I2C at `J6`.
- `JP1` and `JP2` are the left headers of the pairs printed `IOVDD GND` and `VDD GND`. The right ones are the voltage headers `J11` and `J12`: a jumper cap there shorts the rail to ground.

## Protocol

### 1. Bonding of the packaged parts

The board follows the final bond plan (`ihp130/packaging/result.md`): pin 14 `VDD`, pin 15 an `IOVSS` lead bonded to the cavity. In an older plan the two pins were swapped (TW-D03), and a part bonded to it would short `VDD` to ground on this board.

Measure one loose, unpowered part with the multimeter, pins 14 and 15 against the exposed pad, in both polarities:

| Reading | Bond plan | Links on the board |
| --- | --- | --- |
| Pin 15 a short, pin 14 a diode in one polarity and open in the other (the `VDD` clamp) | Final | `R7` and `R9` fitted (as built) |
| Pin 14 a short (bond wires and the on-chip `IOVSS` rail), pin 15 a diode in one polarity | Older | Remove `R7` and `R9` and wire pin 14 to `GND` and pin 15 to `VDD` |

The short decides, since the `VDD` pin may also conduct in the second polarity through the core. Keep the test current at 1 mA or less. Handle the parts as ESD sensitive: the four RF outputs have primary protection only (TW-E30).

### 2. Board without the chip

Assemble everything except `U1`, and flash the Pico with the bring-up firmware. Leave `JP3` and `JP10` pulled.

| Check | Measurement | Expected |
| --- | --- | --- |
| Shorts | Resistance from `+5V` (`JP3` pin 1), `+3V3` (`JP1` pin 1), `IOVDD` (`J11`) and `VDD` (`J12`) to `GND`, unpowered. Record the values for step 4. | No short |
| `+5V` | `JP3` pin 1 | 4.75 to 5.25 V, the supply range of the band driver `U5` |
| `+3V3` and `IOVDD` | `J11` with `JP1` fitted | 3.25 to 3.35 V (AP2112K-3.3, ±1.5 %) |
| `VDD` | `J12` with `JP2` fitted | 1.47 to 1.53 V (LP5907MFX-1.5, ±2 %) |
| Sequence | Scope on `J11` and `J12`, trigger on `IOVDD` at plug-in | `VDD` starts 140 to 460 ms after `IOVDD` passes 2.93 V (MAX809S: 2.89 to 2.96 V at 25 °C) |
| Clock | `JP4` on 1-2, counter and scope at `TP1` | 56 MHz within about 1 ppm at 25 °C, 3.5 ppm over temperature (TX0821A). Record the duty at both ends of `RV2`, about 40 and 60 % (calculated), then set 50 %. |
| Reset | `TP2` against `TP1` | `RST_N` low while `GP3` is low or `SW2` is pressed. With `GP3` high it rises within 7 ns of a rising clock edge (SN74LVC2G74 at 3.3 V). |
| PSRAM | Pico with `BUS_PICO` high: 150 µs after power, reset enable `0x66` and reset `0x99`, then read ID `0x9F` | Known-good-die byte `0x5D` (APS6404L data sheet, table 3) |
| PSRAM data | Pico writes all 8 MB with a pseudo-random pattern and reads it back, read command `0x03` at 33 MHz or less, each burst shorter than the data sheet's `tCEM` | No error |
| Bus default | `BUS_PICO` high, `GP16` to `GP19` as inputs | `CE#` of `U8` high through `R38`. Keep `BUS_PICO` high while no chip is fitted: the inputs of `U9` to `U11` are open then, and the board current can read some milliamperes high. |
| Gate bias DAC | Pico as I2C master on `GP4` and `GP5`, `U14` at address `0x60` | Acknowledges. After `0x80` and code 2048 (Fast Write, which leaves the EEPROM as delivered) the gate of `Q4` reads 1.50 V with `GP12` high and 0 V with `GP12` low. Write code 0 again. Unplug the display for this test, its own pull-ups raise the low level of the Pico on the bus. |
| Encoder | Multimeter from contacts A and B of `SW3` to its common pin, unpowered, at several detents | The data sheet does not say which case applies, so the board takes both. Open at rest: leave `JP6` and `JP7` as delivered (1-2). Closed at rest: cut 1-2 and bridge 2-3 on both, so that `gpio_in[0]` is low at rest (TW-E24). Record the case. |
| Display | Read the pin names printed on the module before plugging it into `J6` | `GND VCC SCL SDA`. A module with `VCC` first does not fit: it gets its supply reversed. |
| Board current | Pico fed with 5.0 V from the bench supply, `JP1` and `JP2` pulled | Record the supply current and the voltage across `JP1` (1 mV is 1 mA through `R119`) for step 4 |

### 3. Transmit path without the chip

This step finds faults in the transmit path before a chip is at risk.

1. `JP5` on 2-4, one jumper of `JP10` on 2-4, `JP3` on 1-2 (USB), `J3` through 30 dB of attenuation to the analyzer. With less, the analyzer's own harmonics reach the level to be shown: a harmonic that changes against the carrier when the input attenuation goes up by 10 dB comes from the analyzer.
2. Generator into `J2`: a sine of 0.72 Vpp set for a 50 Ω load (1.1 dBm). With `R5` it acts like the simulated chip, 0.72 V peak behind 1 kΩ. Set `RV1` with the generator 20 dB lower, where `U12` does not limit: find the end with the higher output, then turn back until the output is 11 dB lower. All expected values below hold for this setting. At the end with the higher output the harmonics rise.
3. The Pico selects the band on `GP11` and `GP10` and switches the transmitter on with `GP12` high. Check that `J3` is silent with `GP12` low.
4. Per band, read the power and the harmonics at `J3` and the voltage at `JP3` pin 2.
5. Supplies off. `JP10` with two jumpers on 1-2 and 3-4, `JP3` on 2-3, 13.6 V at `J13`, current limit 0.25 A, 40 dB of attenuation. The Pico writes the gate bias to `U14` before it switches the transmitter on, starting at 0.4 V.
6. Per band, raise the gate bias from 0.4 V in steps of 0.05 V, with the supply current and the power in view. At 200 mW and at 1 W keep sending for two minutes, adjust the bias again, and record the warm bias, the supply current and the voltage at `GP28` of the Pico (1 V per ampere through `Q4`, minus the reading with the transmitter off). On 10 m at 1 W also measure the tab of `Q4`: about 60 °C is expected in a room at 25 °C, stop above 90 °C. The gate threshold is 1.7 V for a typical part, 1.3 to 2.7 V over all parts, and falls while the transistor warms up, so the biases in the table are a guide only and the current is the better setting. Never load them without this ramp. A part near the upper limit stays below 1 W on 10 m, which is no fault. **Stop at 1 W, at 0.2 A, at 2.3 V, or when a harmonic starts to rise by more than the carrier. Never raise the bias because power is missing: look for the cause first.**
7. Switch the transmitter off (`GP12` low) before you change the band or the load, and whenever nothing is sent. Then set the bias back to 0.4 V.

| Band | Code `gpio_out[1:0]` | Generator | USB, `JP10` 2-4 | Bias for 200 mW | Bias for 1 W | Harmonics at 1 W |
| --- | --- | --- | --- | --- | --- | --- |
| 80 m | 0 | 3.57 MHz | 16.8 dBm | 0.8 V | 1.85 V | −59 dBc |
| 40 m | 1 | 7.04 MHz | 16.7 dBm | 0.5 V | 1.1 V | −56 dBc |
| 20 m | 2 | 14.10 MHz | 15.8 dBm | 0.8 V | 1.4 V | −61 dBc |
| 10 m | 3 | 28.12 MHz | 13.2 dBm | 1.35 V | 1.95 V | −59 dBc |

All expected values are simulated, with a 50 Ω load: harmonics at least 60 dB below the carrier on USB and at least 48 dB at 200 mW, and 0.14 to 0.15 A from 13.6 V at 1 W (0.13 to 0.15 V at `GP28`). The bias for 80 m gives 0.92 W: at 1.03 W the harmonics already rise to −42 dBc, because the peaks of the carrier turn the idle PIN diodes on. `U12` limits at these levels, so the power follows its supply voltage and the gate bias more than the input level.

The harmonics at 1 W depend on the PIN diodes. The idle diodes block only as much as the supply of the output stage: into 100 Ω the harmonics at full power rise to between −15 and −17 dBc and the outputs of `U5` reach 14.9 of their rated 15 V, while at 0.4 W they stay below −48 dBc. Look first at the second harmonic on 80 m, where the carrier lifetime of the conducting diodes matters most.

### 4. First power-up with the chip

Solder `U1` with the links of step 1, its exposed pad from the bottom through the hole. Current-limited bench supplies feed the chip for the first power-up (TW-E31).

1. Unplug the OLED. Pull `JP1`, `JP2`, `JP3` and the jumpers of `JP10`. The chip then gets `IOVDD` through `R119` (1 Ω).
2. Inspect the solder joints under a microscope and look for solder bridges with the multimeter, unpowered. `VDD` pins sit next to 3.3 V pins, and a bridge puts 3.3 V on the 1.5 V core.
   - `IOVDD` and `VDD` to `GND`: compare with step 2.
   - `VDD` (`J12` pin 1) to each neighbor of a `VDD` pin: `IOVDD` (`J11` pin 1), `SDA` (`J6` pin 4), `gpio_out[3]` (the land of `R66` away from `D4`), `gpio_in[3]` (`J7` pin 7), `ds_Q_p` (`J9` pin 1), `ds_I_p` (`J8` pin 1), `TP5` and `TP8`. A bridge reads 0 to 100 Ω in both polarities, because of the series resistors at the headers. Do not power a part that reads less than 1 kΩ in both.
3. Channel 1 at 5.0 V to the Pico's USB socket, limit 30 mA above the board current of step 2. Channel 2 at 1.5 V with a 50 mA limit to `J12` (pin 1 `VDD`, pin 2 `GND`). Check 1.50 V and the turn-on edge of channel 2 on a resistor before you connect it, and set its over-voltage limit to 1.65 V if it has one. Both off. One multimeter reads mV across `JP1`, a second one the voltage at `J12`.
4. Channel 1 on. `IOVDD` comes up, the clock starts and `U7` holds `rst_n` low. `VDD` must stay below 0.3 V while channel 2 is off. Otherwise switch channel 1 off and look for the bridge.
5. Channel 2 on (`VDD`), 500 ms after channel 1, not much later: until `VDD` is up the chip's outputs are undefined (TW-E31).
6. Check that `TP2` is low, then read both currents with the chip in reset and the clock running. Stop if a channel reaches its limit. The Pico firmware must keep `GP3` low here until it gets a command, since no PC is connected.
7. Power down in reverse: channel 2, then channel 1.

Do not feed `IOVDD` from outside: `R119` ties it to `+3V3`, so the supply would drive the whole board logic.

| Rail | Condition | Expected | Source |
| --- | --- | --- | --- |
| `VDD` | Transmitting on 10 m | 29.5 mA | 19.8 mW of `riscv_top` at `nom_typ_1p50V_25C` plus 24.4 mW of the IQ modulator (schematic, 10 m) at 1.5 V, `doc/index.qmd` |
| `IOVDD` | Transmitting on 10 m | About 10 mA, estimate | C·V·f with 10 pF per pin at 3.3 V: `sclk` and the eight monitor pads at 28 MHz give 9 × 0.92 mA = 8.3 mA, plus the board pulls |
| Both | In reset | No prediction | Record it. `analog_en` is 1 in reset (`memory.sv`), so `VDD` carries more than leakage. |

The limits sit at 1.7 times (`VDD`) and 3 times (`IOVDD`) the expected values. Once the currents are recorded, refit `JP1` and `JP2` and use the board's regulators for the steps below. For a later `IOVDD` reading pull `JP1` and measure the voltage across it. For `VDD`, switch the board off before you replace `JP2` by an ammeter and check 1.47 V or more at `J12` afterwards: the meter sits behind the regulator `U4`, so its voltage drop lowers `VDD`.

### 5. Boot and digital interfaces

The Pico loads the program with `BUS_PICO` high and the chip in reset, checks that `VDD` is present (1.35 V or more on `GP26`, the tolerance is checked in step 2), sets `GP16` to `GP19` to inputs, sets `BUS_PICO` low and then `RST_REQ_N` high. The order matters: a Pico pin that still drives the bus works against `U9` to `U11` through only 100 Ω. TW-E02 asks for 150 µs or more of reset after the PSRAM supply is valid, which this order exceeds.

| Test | Firmware | Measurement | Pass |
| --- | --- | --- | --- |
| Signal path | `FREQ_STATUS` = `0x9B` as the first store (TW-E04) | `J8`, `J9` and the spectrum at `J2` | The monitor pads start to toggle. A tone appears at 27.8754 MHz, the lower sideband of the reset settings (28 MHz LO, 124.6 kHz IF, TW-E03), outside the amateur band, so into the analyzer only. Before the write the monitor pads are inputs held low by the board's 100 kΩ pull-downs and the analog inputs sit at `VCM` (0.75 V). |
| GPIO out | Walking one on `GPIO_OUT` (`0x00800000`) | LEDs `D1` to `D4`, Pico `GP10` to `GP13`, `JP3` and the jumpers of `JP10` pulled because bit 2 switches the transmitter on | Every bit high and low |
| GPIO in | Read `GPIO_IN` (`0x00800001`) | Pico drives `GP6` to `GP9`, then the encoder `SW3` (bits 0 and 1), its push switch (bit 2) and the button `SW4` (bit 3) | Every bit high and low, bits 2 and 3 high while pressed |
| UART TX | Write `UART_TX_CPB` = 485 before the first character (TW-E08) | Bit time of `UART_TX` at `J5` pin 1 | 8.68 µs (486 clocks) after the write, 9.13 µs (511 clocks) before it. 1000 bytes at 115200 baud without error. |
| UART RX | Leave `UART_RX_CPB` at 510 (TW-E07), poll `mip[16]` (TW-E09) | Host sends 8 data bits and 2 stop bits, the chip echoes | 1000 bytes echoed without error |
| I2C write | Default `SCL_RATIO` 280 (100 kHz) | OLED on `J6`, a Fast-mode slave that does not stretch the clock (TW-E14, TW-E15) | The display shows the text |
| I2C read | Master 1 only (TW-E10, TW-E11), never write `I2C_MC_STOP` (TW-E12) | A target on `J6` that answers reads, logic analyzer on `SDA` and `SCL` | Data correct. Evaluate only the ACK bits of frames written (TW-E16). |
| Interrupt | External interrupt on `gpio_in[0]` (pin 45, driven by `GP6`). The handler clears `mie[11]` until the pin is low (TW-E24). | Count handler entries for a 10 ms high pulse | One entry per pulse |

### 6. LO and modulator monitor pads

With `FREQ_STATUS` = `0x9B` the eight pads on `J8` (I) and `J9` (Q) show the internal LO phases and the delta-sigma streams, driven by 30 mA pads that cannot be switched off (TW-E26). `FREQ_LO_DIV[1:0]` selects the band:

| `FREQ_LO_DIV[1:0]` | LO | Band | Clocks per LO period |
| --- | --- | --- | --- |
| `00` (reset) | 28 MHz | 10 m | 2 |
| `01` | 14 MHz | 20 m | 4 |
| `10` | 7 MHz | 40 m | 8 |
| `11` | 3.5 MHz | 80 m | 16 |

Per band, measure:

- Frequency of `lo_I`, `lo_Q`, `lo_Ix` and `lo_Qx`. Each phase is a 25 % pulse, in the order I, Q, Ix, Qx, so Q lags I by 90° and no two phases overlap.
- On 10 m the I and Ix pulses last the clock high time and the Q and Qx pulses the low time (TW-E27): 8.93 ns each at 50 % duty. Their difference is the clock duty at the chip pin. `lo_I` may arrive 0.16 to 0.25 ns late (TW-E27).
- `ds_I_p` against `ds_I_n` and `ds_Q_p` against `ds_Q_n`: complementary 1-bit streams.

The 100 Ω series resistors `R75` to `R82` and the probe slow the edges, so compare pulse widths only between pads with the same probe.
For external LO or modulator signals, `FREQ_STATUS` bit 3 = 0 (`0x93`) turns the LO pads into inputs and bit 4 = 0 (`0x8B`) the delta-sigma pads, and the IQ modulator then takes its signals from `J8` and `J9` (`memory.sv`, `software/c_toolchain/hardware_test.c`). Connect such signals (3.3 V CMOS levels) only after this write, because the pads drive before it.

### 7. Clock frequency and duty

- **Frequency.** The RF frequency is f_LO + f_IF, and both are derived from the clock, so a clock error of x ppm moves the RF by x ppm. The TCXO may be off by 3.5 ppm, 98 Hz at 28.1261 MHz, plus ±1 ppm of aging in the first year, while WSPR needs the signal within ±100 Hz (3.6 ppm) of the dial frequency plus 1500 Hz. Count `TP1` against the 10 MHz reference and compute the frequency word from the measured clock: `f_c` = (f_target − f_clk/D) × 2^30 × OSR / f_clk, with D = 2, 4, 8 or 16 per band and f_target = dial + 1500 Hz + tone offset (TW-D02). Set `ds_switch` (`FREQ_LO_DIV` bit 7) for the upper sideband (TW-E03). Check of the formula: the reset value 76450417 is 124.6 kHz at OSR 32 and 56 MHz (`memory.sv`).
- **Duty.** Record the duty at `TP1` and the pulse widths of step 6. TW-E27 predicts about 22 dB image rejection on 10 m at 45 %, about 30 dB at 48 %, and 34 to 41 dB from the LO path skew alone. The clock reaches the chip with a 3.3 V swing, not the 1.5 V that TW-E27 suggests, so the duty inside the chip can differ from the one at `TP1`. The pulse widths of step 6 show it.
- **Trim.** Turn `RV2` in steps of about 1 % duty at `TP1`, while step 9 reads the image rejection on 10 m. Report the image rejection against duty, its maximum and the duty where it occurs, and leave `RV2` there. Take the probe off `TP1` for the last adjustment, since its capacitance shifts the duty.
- **External clock.** With `JP4` on 2-3 the SMA `J1` takes 56 MHz from the generator, 0.8 to 3.3 Vpp into 50 Ω, sine or square, locked to the 10 MHz reference. The input is AC-coupled, so `RV2` still sets the duty. Use it to tell the TCXO's error and phase noise from those of the chip. Start the generator before the board and press `SW2` after every interruption of the clock, because without a clock the reset has no effect (TW-E25).

### 8. MFB filter through the external analog inputs

- **Path.** `FREQ_STATUS` = `0xFB`: bits 6 and 5 (`I_ae`, `Q_ae`) connect the analog pads to the filter inputs instead of the delta-sigma streams, bit 3 keeps the internal LO, bits 1 and 0 run the generator that enables the LO (`memory.sv`, the same value as `hardware_test.c`). Measure on 10 m (`FREQ_LO_DIV[1:0]` = `00`), where products up to 2 MHz from the LO stay clear of the other LO and counter lines.
- **Drive.** The generator feeds `J10`: `vinp_I`, `vinn_I`, `vinp_Q` and `vinn_Q` on pins 1, 3, 5 and 7. Each input passes 1 kΩ on the board and about 590 Ω in the pad (TW-E30) and is biased to `VCM` (0.75 V) through 100 kΩ. Keep every input between 0 and 1.5 V (TW-E30): a full-scale delta-sigma stream switches between 0 and 1.5 V, so its baseband reaches at most 0.75 V peak around 0.75 V. **Set the generator's load to high impedance**: `J10` does not load it, so a 50 Ω setting doubles offset and amplitude, and 2.7 V reach the 1.5 V switches. Check offset and peak with the scope on the open cable first, and set a high-level limit of 1.5 V if the generator has one. Switch the generator on only after `IOVDD` and `VDD` are up, and off before reset and power-down.
- **Why f_LO ± f_BB.** The passive mixer multiplies the filter output by the LO. A tone f_BB on the I inputs alone gives two products of equal level, at f_LO − f_BB and f_LO + f_BB. The mixer gain does not depend on f_BB while f_BB is far below f_LO, so either product against f_BB, normalized to its level at 1 kHz, is the filter response.
- **Transfer function.** Sweep f_BB from 1 kHz to 2 MHz on `vinp_I`, with the inverted sine at the same offset on `vinn_I`, then on the Q inputs. An open `vinn` would sit behind its 100 kΩ bias resistor, which is not small against the filter's input resistors of about 220 kΩ and changes the response. Expected: 3 dB down at 401 kHz post-layout, 358 to 519 kHz over 200 Monte Carlo samples (`doc/index.qmd`), and 18.1 dB down at twice the corner for a third-order Butterworth response (10·log10(1 + 2^6)). The board's 1 kΩ and the pad's 590 Ω divide against the filter's input resistance, so only the relative response is measured.
- **THD.** f_BB = 50 kHz, so that the harmonics up to the fifth stay below the corner, at 0.1, 0.3 and 0.6 V peak per input. Read the products at f_LO ± k·f_BB for k = 2 to 5 relative to the wanted product. The mixer adds its own distortion, so the result is an upper bound of the filter's THD. No simulated THD is committed to compare with.

### 9. RF output per band

`JP5` on 1-3, analyzer at `J2`. Settings per band: `FREQ_LO_DIV[1:0]` from step 6, the IF from the band table of the top-level `README.md` (124.6, 95.6, 38.6 and 68.6 kHz for 10, 20, 40 and 80 m), `f_c` from step 7, `ds_switch` set, OSR 32 (TW-E06), and either the first-order modulator or a CORDIC amplitude of 0.90 of full scale or less for the second order (TW-E05).

- **Level.** Analyzer reading at f_LO + f_IF plus 13.2 dB is the power into the 1050 Ω load. The simulation gives −11.9 dBm post-layout on 10 m into the band-pass model and its 1 kΩ load (`doc/index.qmd`), which would read about −25 dBm on the analyzer if it holds for the resistive load.
- **Sideband (TW-E03).** With `ds_switch` = 0 the tone sits at f_LO − f_IF, with `ds_switch` = 1 at f_LO + f_IF. The level difference between the two products is the image rejection: 22 to 41 dB expected on 10 m (TW-E27). The lower bands use registered counter states and do not depend on the clock duty (TW-E27).
- **Spectrum.** Read each product in dBc relative to the wanted one:

| Product | Frequency, 10 m example | Origin |
| --- | --- | --- |
| Wanted | f_LO + f_IF, 28.1246 MHz | |
| Opposite sideband | f_LO − f_IF, 27.8754 MHz | I/Q imbalance (TW-E27) |
| LO feedthrough | f_LO, 28 MHz | Carrier leakage, plus `sclk` at 28 MHz (TW-E02) |
| Counter lines | 3.5, 7, 14 and 28 MHz on every band | The LO counter in `lo_gen.v` counts on every clock |
| LO harmonics | 2 to 5 times f_LO, ± f_IF | Switching mixer |
| Clock | 56 MHz and its harmonics | Clock and monitor pads (TW-E26) |
| Delta-sigma noise | More than 400 kHz from the wanted tone | Above the filter corner |

- **CPU activity (TW-E28).** Repeat the spectrum with the CPU running and with it halted in a tight loop, and compare the spur levels.
- **One output alone.** Remove three of the links `R1` to `R4` to see a single RF output on `J2`, with the board off and ESD protection. Refit them before step 10. While all links are fitted, `TP5` to `TP8` show the same joined signal.

### 10. Transmit path with the chip

`JP5` on 3-4, `JP10` on 2-4, `JP3` on 1-2, `J3` through 30 dB of attenuation to the analyzer, 40 dB with the output stage. The chip transmits with the settings of step 9, `RV1` stays as set in step 3.

- **Band filter.** The firmware sets `gpio_out[1:0]` to the band code of step 3 and `gpio_out[2]` to 1 for the transmitter. The band code is the inverse of `FREQ_LO_DIV[1:0]`: `00` (10 m) needs code 3, `11` (80 m) needs code 0. The filter of a higher band lets the harmonics through.
- **USB.** Compare power and harmonics with the table of step 3. This says nothing about the chip's level, because `U12` limits. The chip's level comes from step 9.
- **What the filters cannot remove.** They are low-pass filters, so the opposite sideband, the LO feedthrough and the counter lines below the band reach the antenna. Read the products of the table in step 9 again at `J3`, relative to the wanted one. The limiting changes their ratios and adds new products close to the carrier, so the values differ from step 9. ITU-R SM.329 allows −13 dBm for each of them: 30 dB below the carrier at 48 mW, 36 dB at 200 mW and 43 dB at 1 W. With 22 to 41 dB of image rejection on 10 m (TW-E27) the power there may have to stay low.
- **200 mW and 1 W.** `JP10` on 1-2 and 3-4, `JP3` on 2-3, 13.6 V at `J13`. The chip writes `0x80` and then the gate bias recorded in step 3 to `U14` through I2C master 1 (Fast Write, two data bytes). `GP4` and `GP5` of the Pico stay inputs while the chip runs (TW-E14). Start with the 200 mW value, then 1 W. Meanwhile the Pico reads `GP28` and pulls `GP12` low above 0.20 V (0.20 A). Record power, harmonics, products close to the carrier and supply current at each step, at the start and at the end of a transmission of 111 s.
- **Control from the firmware.** At 1 W, lower the CORDIC amplitude in steps and record the power. Together with the gate bias this gives the table from which the firmware picks a power.

### 11. WSPR

The firmware uses `software/c_toolchain/wspr.c` with the fixes of TW-D02, among them the tone spacing of 12000/8192 = 1.4648 Hz and the frequency word for IF + 1500 Hz + tone offset. A transmission is 162 symbols of 8192/12000 s = 0.683 s, 110.6 s in total, and starts one second into an even UTC minute (WSPR convention). The time comes from the PC over the Pico's USB, or from an optional GPS module on `J4`.

1. **Analyzer.** Four tones 1.4648 Hz apart at the dial frequency plus 1500 Hz, resolution bandwidth 1 Hz or less.
2. **Local decode.** On USB, from `J3` through 80 dB of attenuation into the receiver (100 dB at 1 W), upper sideband at the dial frequency, WSJT-X in WSPR mode. Pass: callsign, locator and power decoded, frequency within 1400 to 1600 Hz above the dial frequency.
3. **On air.** Only by a licensed operator under their own callsign, and only on a band whose harmonics and other products of step 10 meet the national limits. Remove `R75` to `R82` first, so that the lines to `J8` and `J9` do not radiate the LO (TW-E26). The antenna goes to `J3`. Start on USB. Use at most 0.4 W until the match of the antenna is measured, and 1 W only into 50 Ω, since a mismatch raises the harmonics (step 3). The power in the message is the measured one in dBm, rounded to 13, 17, 23 or 30. Spots appear on the [WSPRnet map](https://www.wsprnet.org/drupal/wsprnet/map).

## Data

- One folder per packaged part, `measurements/<part>/`, with the parts numbered `TW01`, `TW02` and so on and the number written on the board's write-on field.
- One Markdown file per step (`01_bond.md` to `11_wspr.md`) with date, board revision, firmware commit, instrument settings and the result against the expected value of this page. Raw data (CSV, scope and analyzer screenshots) goes beside it.
- `REUSE.toml` covers `measurements/**`, so data files need no license header.

## Open points

- The Pico bring-up firmware does not exist yet: PSRAM load, bus handover, reset release, `VDD` check, UART bridge, override of band and transmitter and the gate bias for step 3, the reading of `GP28` with the cut-off at 0.20 V, `GP12` low until the reset release, a mode that keeps the chip in reset until a command for step 4, and the time for WSPR. Reusing the serial protocol of `program_sram.py` keeps that script.
- The chip firmware needs the constant fixes of TW-D02 before steps 5 and 11.
- The chip firmware needs the band code before step 10: `demo.c` writes 255 to `GPIO_OUT` while it sends on 40 m, which switches the transmitter on with the 10 m filter. For 200 mW and 1 W it also has to write the gate bias to `U14`.
- The reading of pins 14 and 15 on a loose part (TW-D03), and the contacts of the encoder (`JP6`, `JP7`).
- No committed simulation gives the absolute RF level into a resistive 1 kΩ load or the THD of the filter, so steps 8 and 9 give the first values.

## Other TinyWhisper chips

Not part of this protocol.

- sky130A, Tiny Tapeout `TTSKY25b`: the digital core [`tt_um_cejmu_wspr`](https://tinytapeout.com/chips/ttsky25b/tt_um_cejmu_wspr) and the analog front end [`tt_um_TinyWhisper`](https://tinytapeout.com/chips/ttsky25b/tt_um_TinyWhisper).
- gf180mcuD, wafer.space run: [`iic-jku/gf180mcu-jku-projects`](https://github.com/iic-jku/gf180mcu-jku-projects).
