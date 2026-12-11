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
| Reset (M17 HAT) | 22 | PL5 (line name `PIN_22` if the device tree has it, else `gpiochip1` line 5) |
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
[the overlay source](../sxxcvr/dts/sx1255_m17_cubie_a7z.dts). It:

- uses soft chip select on SPI1, so CS0 stays low for a whole SX1255
  register burst;
- keeps the `dc1sw1` header supply on (see [Header I/O supply](#header-i-o-supply));
- names the reset line `PIN_22` (from the Radxa BSP board device tree), with
  `gpiochip1` line 5 as the fallback when no line has that name;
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

## Header I/O supply

GPIO bank D, which carries SPI1 on the header, is powered by the AXP8191
`dc1sw1` 3.3 V switch. The vendor device tree does not tie that regulator to
the pin controller, so the kernel switches it off as unused about 30 seconds
after boot. After that every SPI read returns `0x00` and the bank D pins read
low even with pull-ups enabled. The Cubie A7Z overlays mark `dc1sw1` as
`regulator-always-on`. To check it on a running board:

```sh
for r in /sys/class/regulator/regulator.*; do echo "$(cat $r/name) $(cat $r/state 2>/dev/null)"; done | grep dc1sw1
```

[SPI reads return 0x00](CUBIE_A7Z_SPI_READS_ZERO.md) explains how this was
diagnosed and what the overlay changes.

## Status

The overlays apply to the Cubie A7Z device tree of the vendor 6.6 kernel
(`6.6.98-vendor-sun60iw2`, Armbian). With the M17 Project HAT on a Cubie A7Z,
the SX1255 answers on SPI (RegVersion `0x11`) and, after SoapySX
initialization with the 32 MHz reference, reports PLL status `0x7`
(oscillator ready, RX and TX PLLs locked). I2S streaming and the RF switch
lines are not yet verified: check them with the debugging tools before
transmitting.
