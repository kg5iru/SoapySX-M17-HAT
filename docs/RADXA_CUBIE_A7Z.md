# Radxa Cubie A7Z (Allwinner A733)

The SX1255 HATs plug into the Cubie A7Z 40-pin header unchanged, but the
board has different SPI, I2S and GPIO controllers from a Raspberry Pi and
does not read the HAT EEPROM. `sxxcvr/dts` provides one overlay per HAT
wiring; each overlay also tells SoapySX which SPI device, sound card and
GPIO lines to use, so `board=auto` works without extra arguments.

The ready-made image built by
[kg5iru/radxa-a733](https://github.com/kg5iru/radxa-a733) contains
everything on this page already built and installed. Use
`sudo sx1255-hat-select <profile>` there to change HAT.

## Select the overlay

| HAT | Overlay | SoapySX profile |
| --- | --- | --- |
| Original SXceiver, hardware 1.1 or later | `sx1255_cubie_a7z` | `board=sxceiver` |
| Original SXceiver 1.0, Z32IT LittlePA/BigPA ([SX1255-Tetra-TMO-HS-HAT](https://github.com/kg5iru/SX1255-Tetra-TMO-HS-HAT)) | `sx1255_v1_0_cubie_a7z` | `board=sxceiver` |
| M17 Project SX1255 HAT | `sx1255_m17_cubie_a7z` | `board=m17` |

The Z32IT boards switch the RF path with Raspberry Pi GPIO12/GPIO13, which
is the SXceiver 1.0 wiring.

| HAT signal | Header pin | A733 pin |
| --- | --- | --- |
| I2S BCLK / LRCK / DIN / DOUT | 12 / 35 / 38 / 40 | PB5 / PB6 / PB8 / PB7 (I2S0) |
| SPI MOSI / MISO / SCLK / CE0 | 19 / 21 / 23 / 24 | PD12 / PD13 / PD11 / PD10 (SPI1, `/dev/spidev1.0`) |
| Reset (SXceiver, Z32IT) | 29 | PB2 (`gpiochip0` line 34) |
| Reset (M17 HAT) | 22 | PL5 (line name `PIN_22`, found by name on the R_PIO gpiochip) |
| TX / RX switch, SXceiver 1.1+ | 15 / 16 | PL7 (`gpiochip1` 7) / PJ24 (`gpiochip0` 312) |
| TX / RX switch, SXceiver 1.0, Z32IT | 32 / 33 | PM5 (`gpiochip1` 37) / PM3 (`gpiochip1` 35) |

## Build and install on a stock Radxa OS image

Follow [Clone and build](../README.md#clone-and-build), then build and install
the overlay for your HAT instead of the Raspberry Pi overlay:

```sh
cd /usr/src/SoapySX-M17-HAT
sudo make -C sxxcvr/dts cubie-a7z-overlays
sudo cp sxxcvr/dts/build/sx1255_v1_0_cubie_a7z.dtbo /boot/dtbo/
sudo u-boot-update
sudo reboot
```

Only one `sx1255_*cubie_a7z` overlay may be enabled. Do not edit
`/boot/firmware/config.txt`; it does not exist on Radxa OS.

## M17 HAT overlay

`sx1255_m17_cubie_a7z` is written for this board and HAT only and does not
share the SXceiver overlays' wiring file. Its pin table, taken from the
HAT's KiCad netlist, is at the top of
[the overlay source](../sxxcvr/dts/sx1255_m17_cubie_a7z.dts). Compared with
the SXceiver overlays it:

- uses soft chip select on SPI1, so CS0 stays low for a whole SX1255
  register burst;
- names the reset line `PIN_22` (from the A7Z board device tree) instead of
  a gpiochip number;
- relies on SoapySX driving RST push-pull with the pull-down on, because
  the M17 HAT has no pull resistor on RST.

Do not enable rsetup's "Enable spidev on SPI1" or "Enable I2S0" overlays
with it.

## Verify

Check the SX1255 register interface first, with MMDVM services stopped:

```sh
sudo ./tools/sx1255-spi-check
```

It pulses reset, reads RegVersion (0x07), and writes and reads back a test
pattern in RegFrfhRx (0x01). `PASS` means SPI and reset work. Then:

```sh
ls /proc/device-tree/sx1255-hat-wiring
aplay -l | grep SX1255
ls -l /dev/spidev1.0
sudo SoapySDRUtil --find="driver=sx"
sudo SoapySDRUtil --probe="driver=sx"
```

`--probe` prints the SPI device, sound card and GPIO lines in use. Any of
them can still be overridden with the arguments listed in
[the SoapySX notes](SOAPYSX.md), plus `reset_gpiochip`, `rx_gpio`,
`rx_gpiochip`, `tx_gpio` and `tx_gpiochip`.

## Status

The overlays apply cleanly to the Cubie A7Z device tree of the Radxa
5.15 BSP kernel, and all programs build for arm64. They have not yet been
tested with a HAT on a Cubie A7Z: check SPI, I2S and the RF switch lines
with the debugging tools before transmitting.
