# Single-Phase SHE-PWM Inverter

Design and simulation of a 12 V DC, 50 Hz single-phase full-bridge inverter using **Selective Harmonic Elimination PWM** to cancel the 3rd and 5th harmonics.

Mini project for Power Electronics Lab (ELE 3141), Department of Electrical and Electronics Engineering, Manipal Institute of Technology, October 2026.

📄 [Full project report (PDF)](docs/Power_Electronics_Mini_Project_Report.pdf)

## Overview

A square-wave inverter is simple, but its output has strong low-order harmonics (33% 3rd, 20% 5th) that are hard to filter. High-frequency PWM moves them away at the cost of more switching loss.

SHE-PWM sits in between. It uses a few switching instants per cycle, calculated so that chosen harmonics cancel. This project uses three angles per quarter cycle: one sets the fundamental and the other two eliminate the 3rd and 5th harmonics.

## Files

| File | Description |
|---|---|
| `SHE_NEWTONBHAI.mlx` | Newton-Raphson solver for the switching angles, with a harmonic check |
| `HALFBRIDGE_SHE.slx` | Main SHE-PWM inverter model. Despite the name, it is a **full bridge** with four MOSFETs |
| `Squarewave.slx` | Square-wave inverter, used as the baseline |
| `Bipolar.slx` | Bipolar sine-triangle PWM inverter, for reference |
| `docs/` | Project report |
| `images/` | Figures from the report |

### Model settings

| Model | DC input | Load | Switches | Control |
|---|---|---|---|---|
| `HALFBRIDGE_SHE` | 12 V | 20 Ω | MOSFET | α = 25.32°, 44.11°, 52.11° at 50 Hz |
| `Squarewave` | 12 V | 100 Ω | IGBT/diode | 50 Hz, 50% duty |
| `Bipolar` | 150 V | 100 Ω | IGBT/diode | 50 Hz sine (amplitude 5) against a 1050 Hz triangle |

`Bipolar` runs from 150 V, so its output is not directly comparable with the other two.

## Theory

The output has three levels (+Vdc, 0, −Vdc) and quarter-wave symmetry, so only odd harmonics exist:

$$V_n = \frac{4V_{dc}}{n\pi}\left[\cos(n\alpha_1) - \cos(n\alpha_2) + \cos(n\alpha_3)\right]$$

With modulation index $M = V_1/V_{dc}$, the angles must satisfy:

$$\cos\alpha_1 - \cos\alpha_2 + \cos\alpha_3 = \frac{\pi M}{4}$$

$$\cos3\alpha_1 - \cos3\alpha_2 + \cos3\alpha_3 = 0$$

$$\cos5\alpha_1 - \cos5\alpha_2 + \cos5\alpha_3 = 0$$

where $0 < \alpha_1 < \alpha_2 < \alpha_3 < 90°$.

These equations are nonlinear, so the live script solves them with a damped Newton-Raphson method and tries several starting points until one converges.

### Switching angles used

| Set | α₁ | α₂ | α₃ | M | Used in |
|---|---|---|---|---|---|
| A | 25.32° | 44.11° | 52.11° | about 1.02 | Simulink |
| B | 31.420227° | 54.569380° | 69.226875° | 0.80 | Solver output, LTspice |

Both sets cancel the 3rd and 5th harmonics. They differ because they target different fundamental voltages.

### Gate logic

| Output | Switches on |
|---|---|
| +Vdc | Q1 (upper left), Q4 (lower right) |
| −Vdc | Q2 (lower left), Q3 (upper right) |
| 0 | Q2, Q4 (both lower) |

![Simulink SHE-PWM model](images/she_pwm_model.png)

## How to run

You need MATLAB and Simulink with Simscape Electrical (the models use Specialized Power Systems blocks). The files were saved in **R2024b**.

1. Run `SHE_NEWTONBHAI.mlx` to calculate the angles. Change `M` to target a different fundamental.
2. Open `HALFBRIDGE_SHE.slx`. To try other angles, edit the three constant blocks, in degrees.
3. Run the model and open the Scope to see the output voltage and gate signals.
4. For the spectrum, use the FFT Analysis tool in the `powergui` block with a 50 Hz fundamental.
5. Repeat with `Squarewave.slx` to compare.

## Results

### Output waveform

![Output voltage and gate signal](images/she_pwm_waveforms.png)

The top trace is the load voltage, stepping between +12 V, 0 and −12 V. The bottom trace is the gate signal.

### Harmonic spectrum

| Square wave | SHE-PWM |
|---|---|
| ![Square-wave FFT](images/fft_squarewave.png) | ![SHE-PWM FFT](images/fft_she_pwm.png) |

| | Square wave | SHE-PWM |
|---|---|---|
| Fundamental (peak) | 15.28 V | 12.11 V |
| 3rd (150 Hz) | about 33% | about 0 |
| 5th (250 Hz) | about 20% | about 0 |
| 7th (350 Hz) | about 14% | about 11% |
| 9th (450 Hz) | about 11% | about 25% |
| THD, all harmonics | 48.34% | 46.22% |

Individual harmonics are read from the plots. The square-wave plot shows 45.69% THD because it counts harmonics only up to 1 kHz. The full-spectrum value of 48.34% is used here so that both columns are on the same basis.

**What this shows**

- **The targeted harmonics are eliminated in simulation.** The equation above gives a 3rd and 5th harmonic of about 0.01% of the fundamental for set A, which agrees with the plot.
- **The fundamental matches theory.** Set A gives 12.22 V for ideal switches. The 0.1 Ω on-resistance of the two conducting MOSFETs with a 20 Ω load brings that to about 12.1 V.
- **THD stays high, as expected.** Three angles control only three quantities. The remaining energy moves to the 7th harmonic and above, where a smaller filter can remove it.

### LTspice

The circuit was also simulated in LTspice with IR2104 driver and IRFZ44N MOSFET models, angle set B and a 10 kΩ load.

![LTspice schematic](images/ltspice_schematic.png)
![LTspice output voltage](images/ltspice_output_voltage.png)
![LTspice load current spectrum](images/ltspice_spectrum.png)

In the load current spectrum, the 3rd and 5th harmonics sit roughly 80 dB below the fundamental. The LTspice files are not included in this repository.

## Hardware

| Part | Choice |
|---|---|
| Controller | ESP32 |
| Gate drivers | 2 × IR2104 half-bridge drivers |
| Switches | 4 × IRFZ44N N-channel MOSFETs |
| Supply | 12 V DC |
| Load | 100 Ω resistive |

> ⚠️ **The MOSFETs heated up substantially during the 12 V trial, and the cause has not been found.** Check dead time, gate-source voltage, the bootstrap supply and wiring, and use a current-limited supply before powering it again.

## Limitations

- Harmonic elimination is shown in simulation only. No hardware waveforms or THD were recorded.
- The gate logic in the Simulink model has no dead time, so it must be added before driving real MOSFETs.
- The models use different loads and switch types, and there is no output filter.

**Next steps:** find the cause of the heating, measure the hardware output, add an LC filter, and solve for more angles to remove the 7th and 9th harmonics.

## Notes on the report

- The report was written before the harmonics were checked against the equations, so it describes the elimination as unverified. The results above include that check.
- Some sections of the report mention an Arduino. The controller used was an ESP32.
- Register numbers have been removed from the copy in this repository.

## Team

| Member | Role |
|---|---|
| Kritagya Tripati | Theoretical analysis and MATLAB |
| Velukuchi Sharan Dhanvanthry Sharma | MATLAB/Simulink modelling |
| Nishan Rao K | Hardware implementation |
| Snehil Krishna | Simulation support, literature review and documentation |

## References

1. L. A. Mohammed, T. A. Husain, and A. M. T. Ibraheem, "Implementation of SHE-PWM technique for single-phase inverter based on Arduino," *International Journal of Electrical and Computer Engineering*, vol. 11, no. 4, pp. 2907–2915, 2021. [doi:10.11591/ijece.v11i4.pp2907-2915](https://doi.org/10.11591/ijece.v11i4.pp2907-2915)
2. Infineon Technologies, *IR2104 Half-Bridge Driver* datasheet.
3. Infineon Technologies, *IRFZ44N N-channel Power MOSFET* datasheet.
4. Texas Instruments, *Bootstrap Circuitry Selection for Half-Bridge Configurations*, SLUA887.
