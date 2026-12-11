# Prototype alignment results

These results document one M17 Project SX1255 HAT installation. RF levels,
antenna isolation and local noise will differ elsewhere.

| RX gain | DMR BER | M17 BER | Observation |
|---:|---:|---:|---|
| 60 dB | up to 2.1% / lost call | 0.2% | adjacent false lock; inadequate duplex headroom |
| 48 dB | 0.0% | 0.2% | clean simultaneous decode |
| 42 dB | 0.0% | 0.2% | clean simultaneous decode |
| 36 dB | 0.0% | 0.2% | clean, increased headroom |
| 30 dB | 0.0% | 0.2% | selected balance of sensitivity and headroom |
| 24 dB | 0.3% | 0.2% | lower floor but no BER improvement |

At aggregate RX gain 30 dB, SoapySX selected LNA 12 dB and PGA 18 dB. The
intended DMR and M17 channels measured approximately 82 dB and 86 dB above
their quiet digital baselines during the test. Strong windows reached about
-13 dBFS (DMR) and -5 dBFS (M17). TX DAC and mixer gain were both 0 dB, the
minimum settings exposed by the SX1255 driver. The organized configuration now
expresses those same four analog settings explicitly.

The one-time RX overrun and late-TX warnings occurred during process startup
and did not continue during steady-state reception.

## TX carrier and TX gain (Radxa Cubie A7Z)

Measured on a Radxa Cubie A7Z with the M17 Project HAT at 425.450 MHz,
over the air between two identical antennas on `TX_SMA` and `RX_SMA`, with
RX tuned 50 kHz above TX. SoapySX includes kg5iru/sxxcvr#4, which enables
TX only while a TX stream is active.

The SX1255 radiates an unmodulated carrier at its LO frequency whenever TX
is keyed. The datasheet gives "TX LO Leakage (Before DC offset
Calibration)" as -8 dBc typical and leaves the calibration to the host.
Neither SoapySX nor MMDVM-Multi applies a TX DC correction. MMDVM-Multi
tunes the LO 12.5 kHz below channel 1, so the carrier falls between
channels and does not affect decoding, but it is still transmitted.

The carrier level does not change with the TX DAC and MIXER gains, while
the signal does. Raising TX gain lowers the carrier relative to the
signal, but it also raises intermodulation. Two-tone test, tones at +10
and +15 kHz of 0.25 full scale each (0.5 full scale peak). Values are
relative to one tone and were the same at two RX gains 6 dB apart, so they
come from the transmitter:

| DAC / MIXER | TX gain | Carrier | IMD3 | Image |
|---:|---:|---:|---:|---:|
| 0 / 26 | 26 dB | -12.0 dB | -59 dB | -59 dB |
| 0 / 28 | 28 dB | -13.8 dB | -53 dB | -57 dB |
| 0 / 30 | 30 dB | -15.4 dB | -45 dB | -56 dB |
| 3 / 28 | 31 dB | -16.5 dB | -39 dB | -53 dB |
| 6 / 24 | 30 dB | -16.0 dB | -42 dB | -55 dB |
| 9 / 22 | 31 dB | -16.7 dB | -37.5 dB | -56 dB |
| 6 / 30 | 36 dB | -21.1 dB | -24 dB | -58 dB |
| 9 / 30 | 39 dB | -23.8 dB | -21 dB | -46.5 dB |

With a single tone of 0.5 full scale, the carrier was +7 dB above the tone
at DAC 0 / MIXER 0, the minimum settings used for the alignment above.

Conclusions:

- TX DAC 0 / MIXER 0 gives the cleanest intermodulation but the worst
  carrier: the carrier is stronger than the wanted signal.
- Above about 31 dB of TX gain the transmitter compresses
  (intermodulation -21 to -24 dB).
- For the same total gain, putting it on the MIXER rather than the DAC
  gives lower intermodulation.
- DAC 0 / MIXER 28 is a reasonable balance for multi-channel use, where
  intermodulation lands on other channels and the carrier lands between
  them, and is the default in `config/site.example.ini` and the
  MMDVM-Multi template. DAC 0 / MIXER 30 gives 1.6 dB less carrier at
  -45 dB IMD3.

Adding a DC offset to the TX samples reduced the carrier by only 2-4 dB,
both over the air and through the SX1255 RF loopback; the reason is not
known. Intermodulation also depends on the digital signal level, which
these tests did not vary.
