# SiTime DCOCXO / DCTCXO breakout

A breakout board for SiTime's I2C-trimmed MEMS oscillators. It takes a 10 MHz LVCMOS oscillator and gives a buffered 50 Ω output at about +5 dBm, for use as a reference for SDRs and GNSS receivers.

![Rev K assembly, rendered in KiCad](docs/board.png)

*Rev K, default build, rendered in KiCad. The oscillator at Y3 has no 3D model, so only its pads show.*

> **Status:** rev K has not been built or measured yet. Output levels and temperatures are calculated.

## Features

- Four oscillator footprints, one fitted at a time
- LMK1C1103 low-jitter clock buffer, with a separate driver for each output
- Two edge-launch SMA outputs with matched trace lengths (OUT2 is not fitted by default)
- 5 V input, with a TL1963A 3.3 V, 1.5 A linear regulator on board
- I2C on a 6-pin 0.1" header and a Qwiic connector
- 60 × 100 mm, 4 layers, JLCPCB standard process
- 0805 or larger passives, for stencil and hot-plate assembly

## Choosing an oscillator

**Fit only one oscillator, with its own capacitors.** Order the 3.3 V, LVCMOS version.

| Position | Package | Intended parts | Capacitors |
|---|---|---|---|
| Y1 | 5.0 × 3.2 mm | SiT5356 and similar DCTCXOs | C4, C5 |
| Y2 | 7.0 × 5.0 mm | SiT5501 and similar DCTCXOs | C6, C7 |
| **Y3 (default)** | 9.0 × 7.0 mm | SiT7101 | C8, C9, C10 |
| Y4 | 9.0 × 7.0 mm | SiT5721 | C16, C17 |

- **SiT7101:** order output code `-`, logic code `D` and supply code `33`.
- **SiT5721:** Y4's pin 1 is at the bottom right, marked on the board. It draws about 0.7 A while warming up.
- Check the pinout in the datasheet before fitting any other part.
- The output network is meant for 10 to 60 MHz with no value changes.

## Power

Use **5 V, 6.5 V maximum**, on either J5 (screw terminal) or J1 pin 1. Never connect both. Use a supply rated for 1 A or more with the SiT5721.

**Check the polarity before powering up.** Some versions of the regulator have no reverse-input protection.

## Connections

All logic is **3.3 V only**.

| J1 pin | I2C | SPI (Y3 only) |
|---|---|---|
| 1 | 5 V in | 5 V in |
| 2 | GND | GND |
| 3 | SCL | SCLK |
| 4 | SDA | MISO |
| 5 | A0 | CS |
| 6 | A1 | MOSI |

- **J2 (Qwiic):** SDA, SCL and GND. Its 3.3 V pin is not connected, so it doesn't power the board.
- **JP1, JP2:** bridge to pull A0 or A1 low. Leave both open for SPI and for fixed-address parts.
- **J3 (OUT1):** square wave, about +5 dBm into 50 Ω, AC-coupled.
- **J4 (OUT2):** the same as OUT1. To use it, fit R6, R7, C13 and J4.

## Files

| Path | Contents |
|---|---|
| `sit_dcocxo_breakout.kicad_pro` | KiCad 10 project |
| `lib/` | SiTime symbols and footprints |
| `fab/sit_dcocxo_breakout_jlcpcb.zip` | Gerbers and drill files to upload to JLCPCB |
| `fab/BOM_Y3_9x7_build.csv` | Default build, with alternate parts |
| `fab/BOM_digikey.csv` | DigiKey order list for one board, without the oscillator |

To order, use 4 layers, 1.6 mm, stackup JLC04161H-7628. Order a top-side stencil from the same files.
