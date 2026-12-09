# Vibration Alarm for Induction Motor Condition Monitoring (IC 741 + IC 555)

An analog early-warning alarm for machine vibration, built from three IC 741 op-amp stages and one IC 555 timer. A vibration sensor on the motor housing is amplified, filtered, compared with a preset level, and a 555 monostable turns a short vibration event into an alarm of about 3 s.

**Status:** designed by hand calculation and simulated in LTspice.  **Not yet built or tested on hardware.**


## 1. The problem

Bearing wear, shaft imbalance and misalignment raise the vibration of a motor housing before the machine fails. An unplanned stop costs more than a bearing, so an early alarm lets maintenance be scheduled. This project is a low-cost analog alarm for small motors where a full monitoring system is not justified.

**Alarm level.** ISO 10816 (replaced by ISO 20816-1) gives 4.5 mm/s rms as the boundary between "unsatisfactory" and "unacceptable" for Class I machines (small machines, up to about 15 kW). For a 2-pole motor at 50 Hz:

```
a_rms = 2π · 50 · 4.5e-3 = 1.414 m/s²  = 0.144 g
a_pk  = √2 · 1.414       = 2.00 m/s²   = 0.204 g
V_pk  = 0.204 g × 100 mV/g (assumed sensor) = 20.4 mV peak
```

Check the ISO limits in your own copy of the standard before relying on them.

## 2. Specification

| Item | Value |
|---|---|
| Alarm level | 20.4 mV peak at 50 Hz (0.204 g peak), adjustable with P1 |
| Pass band | about 4 Hz to 100 Hz |
| Noise rejection | about 40 dB at 1 kHz, about 68 dB at 5 kHz (relative to pass band) |
| Hysteresis | about 5 % of the threshold |
| Alarm hold time | 2.97 s per detected event |
| Supplies | ±12 V (IC 741), +12 V (IC 555) |

## 3. How it works


1. **Input coupling (C1, Rb)** blocks DC from the sensor and gives U1 a bias path.
2. **U1** is a non-inverting amplifier with AC gain 1 + Rf/Rg = 101. A capacitor (Cg) in series with Rg makes the DC gain 1, so the op-amp offset is not multiplied by 101.
3. **U2** is a unity-gain Sallen-Key low-pass filter (second-order Butterworth, 102 Hz). It removes high-frequency noise.
4. **U3** compares the filtered signal with a reference set by P1. Resistor Rh adds hysteresis. The output goes low when the signal exceeds the upper trip level.
5. **R_i and R_p** shift the comparator output to a level the 555 trigger pin accepts.
6. **The 555** is a monostable. The first low level on pin 2 starts a pulse of T = R_T·C_T·ln 3 = 2.97 s. Later comparator pulses are ignored while the output is high.


## 4. Component values

| Part | Value | Function |
|---|---|---|
| C1 | 1 µF | Input DC blocking |
| Rb | 100 kΩ | Bias path at U1 + input |
| Rf, Rg | 100 kΩ, 1 kΩ | U1 gain 101 |
| Cg | 47 µF | Makes U1 DC gain unity |
| R1, R2 | 11 kΩ | U2 filter resistors |
| C_fb, C_gnd | 200 nF, 100 nF | U2 capacitors (Q = 0.707) |
| Ra | 10 kΩ | Reference divider |
| P1 | 1.95 kΩ (5 kΩ trimmer on the bench) | Sets the threshold |
| Rh | 330 kΩ | Comparator hysteresis |
| R_i, R_p | 10 kΩ, 10 kΩ | Level shift to 555 pin 2 |
| R_T, C_T | 270 kΩ, 10 µF | 555 timing |
| C5 | 10 nF | 555 control-pin decoupling |
| R12 | 1 kΩ | LED current limit |

## 5. Key design results

| Quantity | Value |
|---|---|
| Chain gain at 50 Hz | 97.96 (39.8 dB) |
| U2 cutoff / Q | 102.3 Hz / 0.707 |
| Comparator trip / release (real IC 741, ±10 V swing) | 2.00 V / 1.90 V, hysteresis 98 mV |
| Comparator trip / release (LTspice model, ±12 V swing) | 2.008 V / 1.889 V, hysteresis 118 mV |
| Trip / release at the sensor (±12 V model) | 20.5 mV / 19.3 mV peak |
| 555 pulse width | 2.966 s |

## 6. Results

Both columns use a 50 Hz burst of 10 cycles starting at 0.5 s. "Model" is the Python behavioural model with ideal op-amps and a ±12 V comparator. "LTspice" values were read from plots with an accuracy of about ±0.05 V and ±1 ms.

| Sensor amplitude | Model: V(f) peak | Model: alarm | LTspice |
|---|---|---|---|
| 10 mV | 0.98 V | none | no alarm |
| 22 mV | 2.16 V | starts at 527 ms, ends at 3.49 s, 9 comparator pulses | alarm starts at about 526 ms, ends at about 3.50 s, 9 comparator pulses |
| 50 mV | 4.91 V | starts at 504 ms, ends at 3.47 s, 10 comparator pulses | alarm starts at about 0.50 s, ends at about 3.48 s, 10 comparator pulses |

What the results show:

- The alarm appears only above the preset level (no alarm at 10 mV).
- The alarm duration is set by the 555 only, so it is the same (about 3 s) for 22 mV and 50 mV.
- Detection is later for signals close to the threshold. At 22 mV the first positive peak (about 1.9 V) is below the 2.008 V trip level, because the coupling networks distort the first cycles of a burst. The alarm starts at the second peak, about 26 ms after the burst starts. At 50 mV it starts within the first cycle.
- One burst gives one alarm pulse. The 555 ignores the other comparator pulses.


## 7. References

1. IC 741 operational amplifier datasheet (state manufacturer and revision).
2. NE555 precision timer datasheet (state manufacturer and revision).
3. ISO 10816-1 (replaced by ISO 20816-1), Mechanical vibration: evaluation of machine vibration.
4. S. Franco, *Design with Operational Amplifiers and Analog Integrated Circuits*.
5. A. S. Sedra and K. C. Smith, *Microelectronic Circuits*.
