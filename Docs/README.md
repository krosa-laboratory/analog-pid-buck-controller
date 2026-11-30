# 24 V to 5 V / 10 W Synchronous Buck Converter with Analog PID Control & AFE Telemetry

This repository contains the engineering documentation (`DOC-ANALOG-001` to `DOC-ANALOG-012`) and LTspice electrical simulation models (`SIM-ANALOG-001` to `SIM-ANALOG-023`) for the design, sizing, and verification of a $24\text{ V}$ to $5\text{ V}$ ($2\text{ A}$ nominal) synchronous Buck converter. The system is governed by a discrete analog PID controller, protected by an input hot-swap/surge-stopper stage, and equipped with a 7-channel Analog Front-End (AFE) for ADC telemetry.

## 1. Master Reference Schematics for BOM Extraction

To generate the final manufacturing Bill of Materials (BOM), use **only the two final top-level integration schematics**, excluding ideal simulation stimulus sources and stress-test benches:

1. **Input Protection & Bipolar Auxiliary Rails (**$\pm 15\text{ V}$**) Power Stage:**
   * **Source File:** `SIM-ANALOG-010.asc` (`SIM-ANALOG-010_Input-Protection-and-Bipolar-Rails_FINAL.asc`)
   * **Scope:** Overvoltage/undervoltage protection and current limiting (`LTC4364-2`, $100\text{ V}$ back-to-back N-MOSFETs, `BZX84C15VLY` Zener clamps), $1170\ \mu\text{F}$ hold-up capacitor bank ($3 \times 390\ \mu\text{F}$), switching pre-regulators `LT8610` ($+18\text{ V}$) and `LTC7149` ($-18\text{ V}$), intermediate LC filters, and ultra-low-noise linear regulators `LT3045` ($+15\text{ V}$) and `LT3094` ($-15\text{ V}$).
   * **BOM Revision Note:** Replace `R1` on the `SET` pin of the negative LDO `LT3094` ($8.4\text{ k}\Omega$ in the schematic) with **$150\text{ k}\Omega$** to set the nominal output to $-15.0\text{ V}$, matching `R_set1 = 150 kΩ` on the positive `LT3045`.

2. **Synchronous Buck Power Stage, Analog PID Controller & ADC Telemetry AFE:**
   * **Source File:** `SIM-ANALOG-021.asc` (`SIM-ANALOG-021_Buck-PID-AFE-System_TopLevel_FINAL.asc`)
   * **Scope:** Logic LDO `LT1761-5` (`+5_LOG`), precision voltage reference `LT1021-5` ($5.000\text{ V}$), differential error amplifier `LT1007` ($0.01\%$ matched $10\text{ k}\Omega$ resistor network), power-up sequencer (`LT1713` + RC network) and active soft-start clamp (`LT1007` + `ADG1201`), discrete PID loop (`LT1007` for P-stage and weighted summer, `AD795` + `ADG1201` + `1N4148` for I-stage with anti-windup, `LT1122` for D-stage), $100\text{ kHz}$ sawtooth oscillator (`LT1007` + `2N3906` + `2N2222` + `LT1713`), PWM comparator (`LT1713`), half-bridge gate driver `LTC4449` ($12\text{ V}$), synchronous Buck power stage (`Si7336ADP`, `MBR745` Schottky diode, $L_1 = 68\ \mu\text{H}$, $C_{out} = 220\ \mu\text{F}$, $10\text{ m}\Omega$ shunt), and 7 telemetry conditioning channels with 2nd-order MFB active filters (`LT1498`, `LTC6240`) and charge-bucket networks ($33\ \Omega$ + $680\text{ pF}$).
   * **BOM Revision Note:** Exclude ideal power/load stimulus sources (`V_BUS1`, `V_DRV1`, `VCC1`, `VEE1`, `I1`) and replace the behavioral voltage source `B1` in the `ADC_IOUT` channel ($G = 100$) with a physical current-sense amplifier IC.

*(Note: `SIM-ANALOG-022.asc` and `SIM-ANALOG-023.asc` are small-signal AC parameter sweep and transient crosstalk/S&H stress testbenches containing averaged behavioral models and virtual noise injectors not intended for the physical BOM).*

## 2. Engineering Documentation Guide (`DOC-ANALOG-001` to `DOC-ANALOG-012`)

Recommended descriptive naming convention and technical scope for all 12 design documents corresponding to the project phases:

| Original ID | Technical Scope & Engineering Content |
| :--- | :--- |
| `DOC-ANALOG-001` | Top-level electrical specifications ($V_{in} = 24\text{ V}$, $V_{out} = 5\text{ V}$, $I_{out} = 2\text{ A}$, $f_{sw} = 100\text{ kHz}$), block diagram, and power budget. |
| `DOC-ANALOG-002` | Inductor ($68\ \mu\text{H}$) and output capacitor ($220\ \mu\text{F}$) sizing, current/voltage ripple calculations, MOSFET (`Si7336ADP`) loss analysis, and `LTC4449` gate driver design. |
| `DOC-ANALOG-003` | `LTC4364-2` UV ($14\text{ V}$), OV ($60\text{ V}$), output clamp ($28.1\text{ V}$), and $5\text{ A}$ current limit ($10\text{ m}\Omega$) calculations, plus $1170\ \mu\text{F}$ hold-up autonomy analysis. |
| `DOC-ANALOG-004` | Hybrid switching + ultra-low-noise LDO architecture (`LT8610` + `LT3045` for $+15\text{ V}$; `LTC7149` + `LT3094` for $-15\text{ V}$) and intermediate LC filter attenuation. |
| `DOC-ANALOG-005` | State-space averaged Buck plant transfer function, ESR zero analysis, and baseline Type-III compensation evaluation (`ADA4610`). |
| `DOC-ANALOG-006` | Parallel PID transfer function derivation, pole/zero placement, crossover frequency, Phase Margin (PM), and Gain Margin (GM) tuning. |
| `DOC-ANALOG-007` | Op-amp selection (`LT1007`, `AD795`, `LT1122`), $100\text{ kHz}$ sawtooth ramp generator, analog switch reset (`ADG1201`), and `1N4148` anti-windup clamping. |
| `DOC-ANALOG-008` | RC + `LT1713` power-up sequencing logic and active `LT1007` error-voltage soft-start clamping to prevent output overshoot. |
| `DOC-ANALOG-009` | Signal level-shifting to `3V_REF`, 2nd-order Multiple Feedback (MFB) active low-pass filter design (`LT1498`/`LTC6240`), and $33\ \Omega$ / $680\text{ pF}$ charge-bucket sizing. |
| `DOC-ANALOG-010` | Statistical Monte Carlo sensitivity analysis ($0.01\%$ differential resistor matching) and `AD795` temperature-dependent leakage / PCB guard-ring requirements. |
| `DOC-ANALOG-011` | High-$di/dt$ power loop routing, SPI digital crosstalk mitigation on high-impedance PID nodes, ADC S&H kickback isolation, and guard-ring layout rules. |
| `DOC-ANALOG-012` | Simulation verification sign-off matrix (`.ac`, `.tran`, `.dc`, `.mc`) and consolidated master BOM release notes. |

## 3. LTspice Simulation Suite Guide (`SIM-ANALOG-001` to `SIM-ANALOG-023`)

Complete chronological index of all 23 simulation schematics with recommended descriptive filenames:

### Phase A: Power Plant Modeling & Preliminary Compensation

* **`SIM-ANALOG-001.asc`** 
  * Initial open-loop transient verification of the output LC filter ($68\ \mu\text{H}$ / $220\ \mu\text{F}$) at $100\text{ kHz}$ switching frequency.
* **`SIM-ANALOG-002.asc`** 
  * Small-signal AC frequency response (Bode magnitude and phase) of the ideal Buck power stage.
* **`SIM-ANALOG-003.asc`** 
  * Refined averaged AC model incorporating inductor and capacitor ESR ($R_{ser} = 25\text{ m}\Omega$) and nominal $2.5\ \Omega$ load.
* **`SIM-ANALOG-004.asc`** 
  * Steady-state operating point validation ($24\text{ V} \to 5\text{ V}$, duty cycle $D \approx 20.83\%$) and output voltage ripple verification.
* **`SIM-ANALOG-005.asc`** 
  * Frequency characterization of a baseline Type-III compensation network using `ADA4610` prior to migrating to a discrete PID architecture.
* **`SIM-ANALOG-006.asc`** 
  * Preliminary closed-loop stability margin evaluation with Type-III compensation.

### Phase B: Input Protection & Bipolar Auxiliary Power Rails

* **`SIM-ANALOG-007.asc`** 
  * Transient simulation of controlled startup, UV ($14\text{ V}$) / OV ($60\text{ V}$) thresholds, $5\text{ A}$ current limiting, overvoltage clamping ($28.1\text{ V}$), and $1170\ \mu\text{F}$ hold-up discharge.
* **`SIM-ANALOG-008.asc`** 
  * Verification of the positive $+15\text{ V}$ supply chain: `LT8610` ($+18\text{ V}$) pre-regulator, LC filter ($2.2\ \mu\text{H}$), and `LT3045` ultra-low-noise LDO.
* **`SIM-ANALOG-009.asc`** 
  * Verification of the negative $-15\text{ V}$ supply chain: `LTC7149` ($-18\text{ V}$) inverting regulator, LC filter, and `LT3094` negative LDO.
* **`SIM-ANALOG-010.asc`** 
  * **[MASTER AUXILIARY POWER SCHEMATIC]** Full integration of the `LTC4364-2` input protection stage and both regulated $\pm 15\text{ V}$ rails under line and load transients.

### Phase C: Analog PID Controller Blocks, PWM Modulator & Buck Power Stage

* **`SIM-ANALOG-011.asc`** 
  * Standalone testbench of the FET-input integrator stage (`AD795`) with `ADG1201` analog reset/enable switches.
* **`SIM-ANALOG-012.asc`** 
  * Frequency (`.ac`) and transient (`.tran`) response of the band-limited derivative stage (`LT1122` with $R_d = 1\text{ k}\Omega$, $C_d = 1\text{ nF}$, $R_{fd} = 10\text{ k}\Omega$, $C_{fd} = 100\text{ pF}$).
* **`SIM-ANALOG-013.asc`** 
  * DC sweep ($4.5\text{ V}$ to $5.5\text{ V}$) of the `LT1021-5` precision reference and `LT1007` differential error amplifier.
* **`SIM-ANALOG-014.asc`** 
  * Integration of the P, I, and D branches into the `LT1007` inverting summer and verification of the control signal `V_CTRL`.
* **`SIM-ANALOG-015.asc`** 
  * Closed-loop AC stability analysis using final tuned PID resistor values ($R_{in} = 8.06\text{ k}\Omega$, $R_{in2} = 10\text{ k}\Omega$, $R_{in3} = 3.01\text{ k}\Omega$, $R_{in4} = 7.32\text{ k}\Omega$).
* **`SIM-ANALOG-016.asc`** 
  * Full switched transient model: $100\text{ kHz}$ sawtooth generator, `LT1713` PWM comparator, `LTC4449` half-bridge driver, `Si7336ADP` synchronous MOSFETs, `1N4148` anti-windup diodes, and load step ($0.2\text{ A} \to 2.0\text{ A}$).

### Phase D: Robustness, Tolerances, Sequencing & AFE Telemetry

* **`SIM-ANALOG-017.asc`** 
  * $35\text{ s}$ drift simulation modeling exponential temperature leakage current and stepping PCB surface insulation resistance (`10Meg`, `1G`, `1T`) to validate guard-ring requirements.
* **`SIM-ANALOG-018.asc`** 
  * 100-run Monte Carlo tolerance analysis ($1\%$ resistors, $5\%$ capacitors, $0.01\%$ matched differential network on `LT1007`) measuring crossover frequency $f_c$, Phase Margin (`PM`), and Gain Margin (`GM`).
* **`SIM-ANALOG-019.asc`** 
  * Verification of the RC + `LT1713` startup sequencer and active `LT1007` soft-start clamp limiting `V_ERROR` during power-up.
* **`SIM-ANALOG-020.asc`** 
  * AC frequency characterization of all 7 conditioning channels (`LT1498` / `LTC6240`) biased to `3V_REF`, verifying attenuation at $102\text{ kHz}$ and charge-bucket response ($33\ \Omega$ + $680\text{ pF}$).
* **`SIM-ANALOG-021.asc`** 
  * **[MASTER BUCK, CONTROL & AFE SCHEMATIC]** Full top-level transient simulation combining startup sequencing, soft-start, $100\text{ kHz}$ switched PID loop, Buck power stage, and all 7 ADC telemetry channels.
* **`SIM-ANALOG-022.asc`** 
  * Small-signal AC loop analysis loaded by all 7 AFE channels, including stray trace capacitances (`Cw_p = 25 pF`, `Cw_d = 25 pF`) and parametric sweeps of proportional/derivative gains (`Rp_var`, `Rd_var`).
* **`SIM-ANALOG-023.asc`** 
  * Signal-integrity transient stress test adding $10\text{ MHz}$ SPI clock capacitive crosstalk (`SPI_SIM` via `C_iso = 1 pF` onto `OUT_D`) and periodic $20\text{ kHz}$ ADC sample-and-hold capacitor switching (`C8 = 5 pF` on `ADC_VCTRL`).
