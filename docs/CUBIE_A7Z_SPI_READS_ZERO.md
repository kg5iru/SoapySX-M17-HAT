# Troubleshooting: SPI reads return 0x00 on the Radxa Cubie A7Z

This page records why every SX1255 register read on the Cubie A7Z returned
`0x00`, how the cause was found, and the device tree fix. The fix is already
in the Cubie A7Z overlays in `sxxcvr/dts` (kg5iru/sxxcvr#3 and the M17
overlay from kg5iru/sxxcvr#2), so a current build does not need any extra
step. Read this page if the symptom comes back, for example with a
different kernel or base device tree.

## Symptom

- `sudo ./tools/sx1255-spi-check` prints `RegVersion (0x07) = 0x00` and the
  RegFrfhRx write/read-back test fails.
- SoapySX probes the SX1255 but every register reads `0x00`.
- Reads may work for a short time after boot and then stop, about 30
  seconds after the kernel starts.
- `dmesg` shows the kernel switching off an unused regulator:

  ```text
  axp8191-dc1sw1: disabling
  ```

## Cause

SPI1 on header pins 19, 21, 23 and 24 uses the A733 pins PD12, PD13, PD11
and PD10. GPIO bank D gets its I/O supply from the 3.3 V `dc1sw1` switch on
the AXP8191 PMIC.

The bootloader turns `dc1sw1` on, so the bank works right after boot. The
vendor device tree's `pio` node does not declare a `vcc-pd-supply`, so no
driver claims the regulator. About 30 seconds after boot,
`regulator_late_cleanup` switches off every regulator that nothing claims,
and `dc1sw1` goes with them.

With its supply off, bank D cannot drive or sense anything. MISO (PD13)
reads as a constant low, so every SPI read returns `0x00`, whatever is on
the bus. The SX1255 itself is fine.

## How it was diagnosed

1. **Rule out the HAT with a header loopback.** With the HAT removed, a
   jumper from pin 19 (MOSI) to pin 21 (MISO) should echo every byte sent on
   `/dev/spidev1.0`. It read back `00 00`, so the fault was on the board
   side of the header, not in the SX1255, the HAT or the SoapySX driver.

2. **Read the bank D pins as plain GPIOs.** A diagnostic device tree that
   left out the SPI1 pin mux, so PD10 to PD13 stay ordinary GPIO inputs,
   showed that all four pins read `0` even with their pull-ups enabled. A
   pin with a pull-up and nothing driving it reads `1`, so the bank itself
   was not working. On `gpiochip0` bank D starts at line 96, so PD10 to
   PD13 are lines 106 to 109 (libgpiod 1.x syntax shown; with libgpiod 2.x
   use `gpioget -c gpiochip0 --bias=pull-up 106 107 108 109`):

   ```sh
   sudo gpioget --bias=pull-up gpiochip0 106 107 108 109
   ```

   Every pin reading low with pull-ups on points at the bank's I/O supply,
   not at the pin mux or the SPI controller.

3. **Find the supply and see when it goes off.** The A733 device tree ties
   bank D to the AXP8191 `dc1sw1` switch. Its state in sysfs, together with
   the `axp8191-dc1sw1: disabling` line in `dmesg` at about 30 seconds,
   matched the moment SPI stopped working:

   ```sh
   for r in /sys/class/regulator/regulator.*; do
     echo "$(cat $r/name) $(cat $r/state 2>/dev/null)"
   done | grep dc1sw1
   dmesg | grep -i dc1sw1
   ```

4. **Confirm with the fix.** With `dc1sw1` kept on, the SX1255 on the M17
   Project HAT read `RegVersion` `0x11`, and after SoapySX initialization
   (m17 profile, 32 MHz reference) the mode register read `0x0f` and PLL
   status read `0x7`: oscillator ready, RX and TX PLLs locked. The `bldo2`
   regulator, which the kernel switches off at the same time, is not needed:
   keeping only `dc1sw1` on was enough.

## Fix

The Cubie A7Z overlays mark the regulator always-on, so the late cleanup no
longer switches it off. In `sxxcvr/dts/sx1255_cubie_a7z_common.dtsi` (used
by the SXceiver overlays) and in `sxxcvr/dts/sx1255_m17_cubie_a7z.dts`:

```dts
/*
 * GPIO bank D (PD10-PD13, SPI1 on header pins 19/21/23/24) is powered by
 * the AXP8191 dc1sw1 3.3 V switch. The vendor pio node declares no
 * vcc-pd-supply, so the kernel disables dc1sw1 as an unused regulator about
 * 30 s after boot. Keep it on.
 */
&reg_dc1sw1 {
	regulator-always-on;
};
```

Build and install the overlay as in [Radxa Cubie A7Z](RADXA_CUBIE_A7Z.md),
reboot, wait at least a minute and check:

```sh
for r in /sys/class/regulator/regulator.*; do
  echo "$(cat $r/name) $(cat $r/state 2>/dev/null)"
done | grep dc1sw1          # expect: ... dc1sw1 enabled
sudo ./tools/sx1255-spi-check   # expect: PASS
```

`sx1255-spi-check` also prints the `dc1sw1` state and warns when it is off.

A cleaner fix would be a `vcc-pd-supply = <&reg_dc1sw1>;` property in the
base device tree's `pio` node, which lets the pin controller claim the
supply. That belongs in the board device tree, not in a HAT overlay, so the
overlays use `regulator-always-on` instead.

## Limits

- The overlays need the base device tree to export the `reg_dc1sw1` label.
  The device tree of the vendor 6.6 kernel (`6.6.98-vendor-sun60iw2`) does,
  and the overlays were tested there. The Radxa 5.15 BSP device tree has not
  been checked: if it lacks the label, the overlays fail to apply.
- Any other header device on SPI1 or bank D (for example Radxa's own SPI1
  overlays) hits the same problem unless something keeps `dc1sw1` on.
