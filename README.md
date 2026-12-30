# MATLAB Work

A collection of my MATLAB and Simulink projects. Each project has its own folder with the source files and a detailed README.

## Projects

| # | Project | Topic | Tools |
|---|---|---|---|
| 1 | [SHE-PWM Inverter](SHE-PWM-Inverter/) | Removing the 3rd and 5th harmonics from a single-phase inverter | MATLAB, Simulink, LTspice |

## 1. SHE-PWM Inverter

A 12 V DC, 50 Hz single-phase full-bridge inverter that uses **Selective Harmonic Elimination PWM (SHE-PWM)**. Instead of switching at a high carrier frequency, it switches at three calculated angles per quarter cycle, chosen so that the 3rd and 5th harmonics cancel out.

**Result (Simulink):**

| | Square wave | SHE-PWM |
|---|---|---|
| Fundamental (peak) | 15.28 V | 12.11 V |
| 3rd harmonic | about 33% | about 0 |
| 5th harmonic | about 20% | about 0 |
| THD | 48.34% | 46.22% |

![SHE-PWM output spectrum](SHE-PWM-Inverter/images/fft_she_pwm.png)

There are no visible bars at 150 Hz or 250 Hz, so the two targeted harmonics are gone. Total distortion barely changes because the energy moves to the 7th harmonic and above. Those higher frequencies need a smaller output filter to remove.

[Full details →](SHE-PWM-Inverter/)
