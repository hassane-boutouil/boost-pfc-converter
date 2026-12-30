# Single-Phase Boost PFC Converter (1 kW)

Simulink model of a single-phase boost power factor correction (PFC) converter, compared with the same diode rectifier without PFC.

![Boost PFC converter and its control](boost_pfc_overview.png)

- **Full report (PDF):** [report_PFC_Boost_EN.pdf](report_PFC_Boost_EN.pdf), with the theory, the sizing, the PI design and the results
- **MathWorks File Exchange:** the model is also published there under the title *Single-Phase Boost PFC Converter (1 kW)*

## Results

Steady state, about 1 kW drawn from a 230 V, 50 Hz grid:

| | With PFC | Without PFC |
|---|---|---|
| Power factor | 0.996 | 0.551 |
| Peak grid current | about 6.5 A | about 26 A |
| Average DC bus voltage | about 400 V, regulated | about 313 V, unregulated |

Without PFC, the poor power factor comes from the current harmonics, not from the phase shift.

## Requirements

- MATLAB and Simulink, developed with R2024a
- Simscape Electrical, with the Specialized Power Systems library

This library was removed in R2026a, so the model does not run in R2026a or later.

## How to run

1. Open `Boost_PFC_Comparison.slx`.
2. Click **Run**. The simulation covers 0.4 s with a 0.5 µs time step, so it can take a few minutes.
3. Open the scopes. Start with `Scope_6_Courants_reseau`, which compares the two grid currents.

## Model content

- **Top:** diode bridge, boost converter, output capacitor and load, with PFC.
- **Middle:** control and PWM modulator.
- **Bottom:** the same rectifier without PFC, with a small line impedance.

Goto and From tags share the same colour for each signal.

### Main parameters

| Parameter | Value |
|---|---|
| DC bus reference | 400 V |
| Switching frequency | 20 kHz |
| Boost inductor | 4 mH |
| Output capacitor | 470 µF |
| Load with PFC / without PFC | 160 Ω / 100 Ω |

### Control

| Loop | Role | Design bandwidth | Kp | Ki |
|---|---|---|---|---|
| Voltage (outer) | Regulates the DC bus and sets the current amplitude | 8 Hz | 0.058 | 0.97 |
| Current (inner) | Makes the inductor current follow a rectified sine wave | 1.3 kHz | 0.082 | 83.4 |

A duty cycle feedforward, `D0 = 1 - |vac|/Vdc`, is added to the output of the current controller.

## Block names (French to English)

| In the model | Meaning |
|---|---|
| `Reseau_AC` | AC grid |
| `Mesure_...` | Measurement of ... |
| `Condensateur_Co` | Output capacitor |
| `Charge_Ro` | Load |
| `Commande_PFC` | PFC control |
| `Modulateur_PWM` | PWM modulator |
| `Porteuse` | Carrier |
| `..._sans` | Circuit without PFC |
| `Impedance_ligne` | Line impedance |

## Limitations

- Idealised semiconductors: switching losses are not modelled.
- No EMI filter.
- Constant load.

## Author

Hassane BOUTOUIL
