<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

TinyWhisper is meant to become a complete transmitter for the WSPR (Weak Signal Propagation Reporter) protocol in the shortwave bands from 3 MHz to 30 MHz. The full system consists of a digital core (CORDIC, delta-sigma modulator, LO generation) and an analog front-end (IQ modulator).

This tapeout contains the analog front-end only. `src/project.v` is an empty wrapper, as this is an analog project, and `clk`, `rst_n`, `ena`, `uo_out` and `uio_*` are unused. The baseband I/Q signals and the four LO phases that the digital core would normally provide have to be supplied externally, for example from an FPGA, a signal generator or [WSPR Encoder](https://tinytapeout.com/chips/ttsky25b/tt_um_cejmu_wspr).

### Layout

![Final layout of the analog front-end](layout.png)

The design occupies 2x2 tiles. Most of the area is taken up by the passive components of the two lowpass filters, the resistor strings and the MIM capacitor arrays. The mixers, the LO logic and the OTAs are comparatively small. The layout is DRC-clean and LVS-clean against the schematic.

### Top-Level

![Top-level schematic of the analog front-end](top_level_schematic.png)

Each branch consists of a fully differential 3rd-order MFB lowpass filter followed by a passive voltage-mode mixer. The I branch takes its baseband input on `ua[4]` and `ua[3]` and is switched by `LO_I` (`ui[3]`) and `LO_IX` (`ui[2]`). The Q branch takes its input on `ua[2]` and `ua[1]` and is switched by `LO_Q` (`ui[1]`) and `LO_QX` (`ui[0]`). Both mixer outputs are tied together and leave the chip on `ua[0]` as `vout_RF`.

### Pinout

| Pin    | Name       | Description                                          |
| ------ | ---------- | ---------------------------------------------------- |
| ui[0]  | `LO_QX_i`  | LO phase 270°, digital, 25 % duty cycle              |
| ui[1]  | `LO_Q_i`   | LO phase 90°, digital, 25 % duty cycle               |
| ui[2]  | `LO_IX_i`  | LO phase 180°, digital, 25 % duty cycle              |
| ui[3]  | `LO_I_i`   | LO phase 0°, digital, 25 % duty cycle                |
| ui[4]  | `afe_en_i` | Analog front-end enable (1 = on, 0 = powered down)   |
| ua[0]  | `vout_RF`  | Single-ended RF output                               |
| ua[1]  | `vinn_Q`   | Q baseband input, negative                           |
| ua[2]  | `vinp_Q`   | Q baseband input, positive                           |
| ua[3]  | `vinn_I`   | I baseband input, negative                           |
| ua[4]  | `vinp_I`   | I baseband input, positive                           |

Supplies: `VDPWR` = 1.8 V, `VGND`. The 3.3 V domain (`VAPWR`) is not used.

Unused: `ui[7:5]`, all of `uo[7:0]` and `uio[7:0]`, `ua[5]`, as well as `clk`, `rst_n` and `ena`.

### Third-order multiple-feedback (MFB) lowpass filter

There is one fully differential filter per branch. It acts as the reconstruction filter for the 1-bit PWM or delta-sigma bitstream coming from the digital core. The -3 dB cutoff is nominally set to fc = 400 kHz. That is high enough to tolerate the +-30 % RC-product spread of untrimmed on-chip resistors and capacitors. Passband gain is designed to be unity differentially.

The active element is a Barthelemy/Manfredini hybrid inverter-based OTA ([paper](https://www.mdpi.com/2674-0729/2/1/1)), which combines high CMRR with usable output headroom. It can be powered down via `afe_en_i`. The filter inputs are rail-to-rail capable, so the filter can be driven either with a clean analog baseband signal or directly with a 0 V/1.8 V PWM bitstream.

### Passive voltage-mode mixer

Each branch uses two transmission gates that switch the rail-to-rail filter output onto the RF node. Dummy devices compensate charge injection and clock feedthrough. Local LO logic conditions each incoming LO phase with a buffer and an inverter, a cross-coupled inverter pair that locks the edges of the true and complementary signals, and a scaling inverter chain of factor 3 that provides the drive strength for the transmission gates.

The LO consists of four 25 % duty-cycle phases (I, Q, IX, QX at 0°, 90°, 180° and 270°). Only one phase is high at a time, so there is minimal overlap and the four mixer outputs can simply be wired together. The wire does the summation.

### Output and miscellaneous

All four mixer outputs are tied to the single-ended RF pin `ua[0]`. The mixer is passive, so there is no gain and no drive capability. `ua[0]` is driven only through the on-resistance of one transmission gate at a time.

`ui[4]` (`afe_en_i`) is an active-high enable for both filter OTAs, where 1 enables and 0 powers down. The LO path is not gated by it. The top level adds on-chip supply decoupling with MIM caps and an NMOS cap. The schematics, the layout and the testbenches used for the post-layout (PEX) simulations shown below are in `magic/iq_modulator/`.

## How to test

### Step 1: Check the lowpass filter alone

First force one transmission gate permanently closed so that the mixer becomes a static pass-through:

- `afe_en` (`ui[4]`) = 1
- `LO_I` (`ui[3]`) = 1, `LO_IX` (`ui[2]`) = 0, `LO_Q` (`ui[1]`) = 0, `LO_QX` (`ui[0]`) = 0

Now `ua[0]` is statically connected to the positive output of the I-branch filter. Drive `ua[4]` and `ua[3]` with a differential sine at 0.9 V common mode, for example 200 mVpp differential, and sweep the frequency from about 10 kHz to about 10 MHz.

You should see a flat passband at -6 dB with respect to the differential input amplitude, followed by a 3rd-order roll-off of 60 dB/dec. The filter itself has roughly 0 dB differential gain. The 6 dB come from observing only one side of the differential output, which is a factor of 2 in amplitude and therefore 6 dB.

A few useful variations:

- Setting `ui[2]` = 1 instead of `ui[3]` selects the inverted filter output. `ui[1]` and `ui[0]` do the same for the Q branch driven on `ua[2]` and `ua[1]`. Use this to check both branches and both polarities.
- Setting `afe_en` = 0 powers down both OTAs, so the output signal should collapse. That is a quick check that the enable works.

The plot below is the reference for this measurement. It shows the AC response of the schematic on the left and of the extracted layout on the right, in both cases measured at `ua[0]` against the differential input.

![AC simulation, schematic versus post-layout](ac_simulation.png)

### Step 2: Test the complete IQ modulator

Once the filter behaves as expected, switch the LO to real quadrature operation.

Apply four 25 % duty-cycle, non-overlapping digital LO phases at the desired carrier frequency between 3 MHz and 30 MHz, in the order `LO_I` (0°), `LO_Q` (90°), `LO_IX` (180°), `LO_QX` (270°).

Then apply a quadrature differential baseband pair, a cosine on `ua[4]` and `ua[3]` and a sine on `ua[2]` and `ua[1]`, both centred on 0.9 V. Alternatively, feed in the 0 V/1.8 V PWM bitstreams that the digital core would generate. Observe `ua[0]` on a spectrum analyzer through a buffer.

The reference simulation below uses f_LO = 10.025 MHz, f_sig = 100 kHz and a PWM rate of 56 MHz. The top row shows the output spectrum and the bottom row the output in the time domain, again with the schematic on the left and the extracted layout on the right.

![Transient simulation with PWM inputs, schematic versus post-layout](tran_simulation.png)

What to expect:

- A carrier at f_LO with the baseband translated around it, single-sideband if the I/Q phasing is correct. Swapping the sign of Q moves the signal to the other sideband, which is a good sanity check that the modulator really is complex and not just a double-sideband mixer.
- Image and carrier suppression are set by the LO phase accuracy and the I/Q gain match, so keep the two baseband paths as symmetric as possible.
- LO harmonics at 3 x f_LO and 5 x f_LO, roughly 15 dB to 20 dB below the carrier. This is inherent to hard-switched square-wave mixing and is why an external bandpass or lowpass filter is required before the power amplifier and the antenna.
- In the time domain, an output that swings roughly between 0.4 V and 1.05 V around a DC level of about 0.7 V.

## External hardware

List external hardware used in your project (e.g. PMOD, LED display, etc), if any

- SPI Master
- UART to USB Breakout Board
- RF Power Amplifier + Filters + Antenna

## KNOWN ISSUES

### Enable transistors in the OTA inverters

![Inverter with enable transistors used in the OTA core](inverter_schematic.png)

The inverters of the OTA core were given enable transistors, M3 and M4, which at the same time were meant to act as two-finger dummy transistors (one finger on each side) for the core devices M1 and M2. Putting both functions into the same devices turned out to be a bad trade.

The whole inverter current has to flow through M3 and M4, and they are considerably narrower than the core devices. M4 is 18/1 against 54/1 for M2, and M3 is 6/1 against 18/1 for M1. The series devices therefore limit the current of the stack. Less current flows through the inverter, its current drive capability drops, and the output impedance of the OTA ends up much higher than intended.

The IHP130 version of the design at [iic-jku/TinyWhisper](https://github.com/iic-jku/TinyWhisper/tree/main/ihp130) fixes this. There M3 and M4 are shorted out and used as pure dummies, and the enable function is implemented with a more sophisticated mechanism inside the OTA.