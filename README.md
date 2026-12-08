# Induction Motor Vibration Alarm (IC 741 & NE555)

An analog condition-monitoring alarm circuit designed and simulated in LTspice to detect excessive housing vibration in a 2-pole, 50 Hz Class I induction motor using **IC 741** operational amplifiers and an **NE555** timer.

## System Overview

Per **ISO 10816 / ISO 20816-1**, the Zone C/D vibration severity boundary for Class I machines (up to 15 kW) is **4.5 mm/s RMS**. At 50 Hz, this corresponds to:
* **RMS Acceleration:** 1.414 m/s² (0.144 g)
* **Peak Acceleration:** 2.00 m/s² (0.204 g)
* **Alarm Threshold (100 mV/g sensor):** **20.4 mV peak** at 50 Hz

![Circuit Schematic](images/schematic.png)

## Signal Chain & Architecture

| Stage | Component(s) | Function & Key Parameters |
| :--- | :--- | :--- |
| **Input Coupling** | C1 = 1 µF, Rb = 100 kΩ | AC-couples the accelerometer signal (fc ≈ 1.6 Hz) and provides a DC bias return path. |
| **Pre-Amplifier (U1)** | IC 741 (Rf = 100 kΩ, Rg = 1 kΩ, Cg = 47 µF) | Non-inverting amplifier with AC gain Av = 101 (40.1 dB) and unity DC gain (fc ≈ 3.4 Hz) to prevent input offset saturation. |
| **Low-Pass Filter (U2)** | IC 741 (R1 = R2 = 11 kΩ, C_fb = 200 nF, C_gnd = 100 nF) | 2nd-order unity-gain Sallen-Key Butterworth filter (fc = 102.3 Hz, −40 dB/decade roll-off) rejecting high-frequency noise. |
| **Comparator (U3)** | IC 741 (Ra = 10 kΩ, P1 = 1.95 kΩ, Rh = 330 kΩ) | Inverting Schmitt trigger with adjustable threshold (V_UT ≈ 2.00 V) and hysteresis (≈ 98 mV real / 118 mV ideal rail). |
| **Level Shifter** | Ri = 10 kΩ, Rp = 10 kΩ | Shifts comparator swing to pull NE555 pin 2 (`TRIG`) below 1/3 VCC (4 V) when triggered. |
| **Alarm Timer (U4)** | NE555 (R_T = 270 kΩ, C_T = 10 µF, R12 = 1 kΩ) | Non-retriggerable monostable stretching brief vibration bursts into a T = 1.0986 × R_T × C_T ≈ 2.97 s alarm pulse. |

## LTspice Transient Simulation Results

Tested using a 10-cycle, 50 Hz sinusoidal burst (0.2 s duration starting at t = 0.5 s) across three input amplitudes:

| Test Case | Input Amplitude (A) | Filtered Peak V(f) | Alarm Output V(out) | Behavior |
| :--- | :--- | :--- | :--- | :--- |
| **Below Threshold** | 10 mV | ≈ 0.98 V | 0 V (No trigger) | Correctly ignores normal sub-threshold vibration. |
| **Just Above Threshold** | 22 mV | ≈ 2.16 V | +12 V for 2.97 s | Triggers on the 2nd positive peak (≈ 26 ms delay) due to initial coupling transient; holds alarm for ≈ 3 s. |
| **High Overdrive** | 50 mV | ≈ 4.9 V | +12 V for 2.97 s | Triggers immediately on the 1st positive peak; ignores subsequent cycles during the hold period. |

### Simulation Waveforms
* **Sub-Threshold (A = 10 mV):** ![10mV Test](images/test_10mV_no_alarm.png)
* **Threshold Trigger (A = 22 mV):** ![22mV Test](images/test_22mV_threshold.png)
* **Overdrive Trigger (A = 50 mV):** ![50mV Test](images/test_50mV_overdrive.png)

## Known Design Limitations & Future Improvements
* **Supply Sensitivity:** Because the comparator reference divider is tied to the +12 V rail, a ±10% supply variation shifts the trip threshold by ±10%. Adding a 5.1 V Zener reference reduces this error to ≈ ±0.3%.
* **Acceleration vs. Velocity Threshold:** The fixed threshold corresponds to 4.5 mm/s RMS specifically at 50 Hz. Adding an integrator stage before the comparator would make the alarm true-velocity sensitive across 10–100 Hz.
* **Half-Wave Peak Detection:** Only positive peaks trigger the comparator; adding a precision full-wave rectifier ahead of U3 would make detection symmetric.
