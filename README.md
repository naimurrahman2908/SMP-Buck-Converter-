# Closed-Loop Voltage-Mode Buck Converter (LTspice)

## Overview
Designed and simulated a 12V → 5V closed-loop voltage-mode Buck converter in LTspice. The project models a non-ideal power stage with feedback voltage divider, error amplifier, Type II/III RC compensation network, and PWM modulation. Loop stability was verified in the frequency domain via an averaged-model Bode plot, and dynamic performance was verified via a 10× load-step transient simulation.

## Specifications
| Parameter | Value |
| :--- | :--- |
| Input Voltage (Vin) | 12V |
| Output Voltage (Vout) | 5V |
| Switching Frequency (fsw) | 83.3 kHz |
| Output Inductor (L1) | 220 µH |
| Output Capacitor (C1) | 100 µF |
| Feedback Divider | R_top = 10 kΩ, R_bot = 10 kΩ |
| Feedforward Cap (C_ff) | 15 nF |
| Compensation Network | R_c = 20 kΩ, C_c = 22 nF, C_p = 100 pF |
| Reference Voltage (Vref) | 2.5V |
| Load Step | 0.1A ↔ 1A |

---

## 1. Closed-Loop Switching Schematic
![Transient Schematic](Screenshots/Transient_Schematic.png)

### Control Loop Operation
1. **Sensing:** `R_top` and `R_bot` divide `Vout` by 2, producing `Vfb = 2.5V` at steady state (`Vout = 5V`).
2. **Error Amplification:** `U1` (`UniversalOpamp2`) compares `Vfb` (−) against `Vref = 2.5V` (+) and generates `Vctrl`.
3. **Compensation:** The RC network (`R_c`, `C_c`, `C_p`) and feedforward capacitor (`C_ff`) shape loop gain and phase to stabilize the 1.07 kHz output LC double pole.
4. **PWM Generation:** `Vctrl` is compared against an 83.3 kHz sawtooth ramp (`Vramp`) to generate the ~42% duty-cycle gate signal (since $D \approx V_{out}/V_{in} = 5/12 = 41.7\%$)

---

## 2. Load-Step Transient Response
![Load Step Response](Screenshots/Load_Step_Response.png)

**Test condition:** Load current pulsed `PULSE(0.1 1 2m 1u 1u 2m 4m)` (0.1A → 1A → 0.1A).

| Metric | Result |
| :--- | :--- |
| Steady-State Output | ~5.0V |
| Undershoot (0.1A → 1A) | ~0.7V (14%) |
| Overshoot (1A → 0.1A) | ~0.35V (7%) |
| Settling Time | ~0.5 – 1.5 ms |
| Stability | Stable recovery, no sustained oscillation |

---

## 3. AC Stability Analysis (Averaged Model + Bode Plot)
Because `.ac` analysis is linearized around a DC operating point and cannot directly simulate a nonlinear switching MOSFET, an averaged model was created replacing the switch stage with a behavioral source:

$$
V_{sw,avg} = V_{in} \cdot \frac{V_{ctrl}}{V_{ramp,max}} = 12 \cdot \frac{V_{ctrl}}{5}
$$

The feedback loop was broken using a Bias-T network (`L_brk = 1kH`, `C_brk = 10F`, `AC = 1`) and loop gain was plotted as `-V(vctrl)/V(vctrl_mod)`.

![AC Averaged Schematic](Screenshots/AC_schematic.png)

![Bode Plot](Screenshots/bode_plot.png)

| Stability Metric | Value | Target | Status |
| :--- | :--- | :--- | :--- |
| Crossover Frequency (\(f_c\)) | 5.65 kHz | — | — |
| Phase at \(f_c\) | −104.38° | — | — |
| **Phase Margin** | **75.62°** | > 45° | ✅ Pass |
| **Gain Margin** | **> 25 dB** | > 10 dB | ✅ Pass |

---

## Key Engineering Takeaways
- Identified the output LC filter resonance at ~1.07 kHz and prevented instability using RC compensation + feedforward capacitance.
- Verified closed-loop stability in both time domain (load-step transient) and frequency domain (Bode plot).
- Demonstrated why averaged models and Bias-T loop-breaking are needed for AC loop stability analysis of switching converters.

## Tools Used
- **LTspice XVII** (Transient `.tran`, AC `.ac`, behavioral modeling, cursor measurements)
