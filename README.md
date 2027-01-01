# Pure Analog Control Computer & Synchronous Buck Converter

A continuous-time analog control computer governing a **24 V → 5.0 V / 2.0 A (10 W)** industrial synchronous Buck converter in Continuous Conduction Mode (CCM). Unlike microcontroller- or DSP-based power loops constrained by ADC latency, quantization noise, and PWM refresh delays, this architecture solves the **orthogonal PID control law** directly in the analog domain over ultra-low-noise **±15.0 V rails**, paired with an isolated supervisory ATE interface for non-invasive telemetry, hardware-bounded tuning, and autonomous fail-safe startup.

> **Project Status — `v1.0.0` Design Freeze (Pre-Manufacturing):**  
> Closed at **frozen schematic, 6-layer PCB, manufacturing package, and full LTspice verification**. All quantitative performance metrics below come from **SPICE simulation and datasheet-backed analytical audits** (including Middlebrook AC sweeps, switched transients, and 100-run Monte Carlo analysis). Physical PCB fabrication, bench measurements, STM32 firmware, and desktop GUI are intentionally excluded — see [Project Closure & Scope Decision](#project-closure--scope-decision).

---

## Hardware Overview (6-Layer PCB)

Designed in **KiCad 10.0.1** across **31 hierarchical schematic sheets** on a **160 × 95 mm** 6-layer mixed-signal board with continuous internal ground planes (`In1.Cu`, `In3.Cu`), an isolated USB ground island (`IC1` `ADUM3160BRWZ-RL`), and functional block placement separating power, analog control, and supervisory domains:

![PCB 3D Top Overview](Docs/Assets/pcb_3d_top.png)

---

### Layout Partitioning & Board Details

| Functional Partitioning (Top 2D) | PCB 3D Bottom View |
| :---: | :---: |
| ![PCB Top Partitioning](Docs/Assets/pcb_layout_overview.png) | ![PCB 3D Bottom View](Docs/Assets/pcb_3d_bottom.png) |
| *Functional zones: input protection, ±15 V BPS, 24→5 V Buck, analog PID core, isolated USB/STM32 ATE domain, and electronic load.* | *Backside routing and continuous copper distribution across the 160 × 95 mm board.* |

*(Optional: swap the right slot for a 2D zoom of the Buck power stage around `Q5`/`Q6`, `L6`, `C86`, and `U24`.)*

---

## Simulation & Robustness Verification

Below are the core closed-loop frequency- and time-domain results executed in **LTspice** (`DOC-ANALOG-009` through `DOC-ANALOG-012`), verifying unconditional stability under component spread, parasitic leakage, and fast load steps:

| 100-Run Monte Carlo Bode (`±1% R`, `±5% C`) | Load-Step Transient (`0.2 A → 2.0 A`) |
| :---: | :---: |
| ![Monte Carlo Bode](Docs/Assets/sim_montecarlo_bode.png) | ![Load Step Transient](Docs/Assets/sim_load_step.png) |
| *Closed-loop Middlebrook return ratio `T(s)`: `Φm` stays within `+69.22°` to `+75.60°` across all 100 runs (`Am > 30 dB`).* | *Switched CCM transient response with bumpless PID recovery and pure continuous inductor conduction down to `0.2 A`.* |

### Summary of Verified Simulation Metrics

| Parameter / Verification Campaign | Requirement | Simulated Result | Source Doc |
| :--- | :--- | :--- | :--- |
| Plant DC Gain / Resonance (`L=68 µH`, `C=220 µF`) | Model correlation | `27.518 dB` (`0.00%` err) / `1.300 kHz` (`Q = 3.22`) | `DOC-ANALOG-003` |
| Uncompensated Open-Loop Output (`Vout_avg`) | Baseline audit | `4.634 V` (`−7.32%` drop from `MBR745` + DCR) | `DOC-ANALOG-004` |
| Input Surge Clamp / Reverse Block (`LTC4364-2`) | `+80 V` / `−30 V` | `28.125 V` clamp (`D ≈ 0.145%`) / `< 0.35 µs` block | `DOC-ANALOG-007` |
| Input π-Filter Middlebrook Stability | `\|Zout\| ≪ \|Rin,buck\|` | `0.67 Ω ≪ 53.3 Ω` (`> 38 dB` margin) | `DOC-ANALOG-007/008` |
| Symmetrical Rails (`LT3045` / `LT3094`) | `±15.0 V ± 0.1%` | `+15.002 V` / `−15.001 V`; `< 12 µVp-p` calc. noise* | `DOC-ANALOG-008` |
| Baseline Type III Compensator (`ADA4610-1`) | Prior iteration | `fc = 9.76 kHz`, `Φm = +56.19°`, `Am = 33.65 dB` | `DOC-ANALOG-006` |
| Orthogonal PID — Crossover & Stability | `Φm ≥ +45°` (`≥ 60°` obj.) | `fc = 10.47 kHz`, `Φm = +71.70°`, `Am > 30.0 dB` | `DOC-ANALOG-009` |
| Switched Closed-Loop `fsw` / DC Regulation | `100 kHz ±5%` / `5 V ±0.2%` | `102.6 kHz` / `4.997 V` (`< 3 mV` error) | `DOC-ANALOG-010` |
| Full-Load Ripple (`2.0 A`) / Peak Current | `≤ 20 mVp-p` / `< 3.0 A` | `13.0 mVp-p` / `2.68 A` step (`2.30 A` steady) | `DOC-ANALOG-010` |
| Load-Step Recovery (`0.2 A → 2.0 A`) | `≤ 150 µs` (`±50 mV`) | `≈ 140 µs` (`+26 mV` overshoot), pure CCM | `DOC-ANALOG-010` |
| **Monte Carlo (100 runs, `±1% R`, `±5% C`)** | `Φm ≥ +45°`, `Am ≥ 10 dB` | `fc = 10.22–11.19 kHz`, **`Φm = +69.22°`–`+75.60°`** | `DOC-ANALOG-011` |
| Hot Thermal Corner (`+85 °C`) + PWM Lag | Unconditional stability | `Φm,net > +40.9°`, `Am > 28 dB` (`ESR = 13 mΩ`) | `DOC-ANALOG-011` |
| Telemetry Phase Margin Loading (`ΔΦm`) | `< 0.05°` | `0.002°` (`72.34°` loaded); `−90 dB` @ `102.6 kHz` | `DOC-ANALOG-012` |
| Autonomous `V_SEQ` Startup (MCU unpowered) | `12–15 ms` monotonic | `11.8 ms`, overshoot-free soft-start | `DOC-ANALOG-012` |
| On-Board Load-Step Exciter (`0.2 → 2.0 A`) | `< 500 µs` | `< 400 µs` recovery (`≈ 110 mV` droop) | `DOC-ANALOG-012` |

*\*Residual noise floor on `±15.0 V` derives from datasheet PSRR characterization at `1.0 MHz` (`≥ 76 dB` / `≥ 74 dB`) combined with transient pre-regulator ripple (`≈ 75 mVp-p`). Note: although `DOC-ANALOG-010` uses the phrase "experimental verification results" in its intro, all reported data in its tables are LTspice simulations.*

---

## Key Engineering Features

- **Orthogonal Continuous-Time Analog PID Core (`±15.0 V`):**
  - Migrated from a monolithic Type III compensator (`ADA4610-1`) to independent P, I, and D stages feeding a weighted inverting summer (`LT1007`, `AD795`, `LT1122`, buried-Zener `LT1021-5` reference, and `LT5400-1` 0.01% matched resistor array), maximizing dynamic headroom and decoupling gain tuning from pole-zero placement.
  - Hardware anti-windup clamping diodes (`D11`, `D12` — `1N4148W`) connected anti-parallel between the low-impedance output of the `AD795` (`/OUTPUT_I`, pin 6 of `U15`) and `GND` so reverse diode leakage never enters the summing junction.
- **Leakage Physics & Dielectric Segregation (`DOC-ANALOG-011`):**
  - Quantified `HOLD`-state integrator drift across temperature (`202 pA` at `25 °C` → `−20.2 mV/s` up to `−456.2 mV/s` at `70 °C`) and PCB surface leakage sensitivity (`Riso` sweep: `1.0 TΩ` gives ideal `161.9 dB` integration, whereas unguarded `10.0 MΩ` collapses to `−2.07 mV`).
  - Strict dielectric assignment in the design spec: **Polypropylene (PP)** film (`< 0.02%` dielectric absorption) for `Cfi1` and `Css`; **C0G/NP0** ceramic (`0 ± 30 ppm/°C`) for `Cd1`, `Cfd1`, and `Cramp`.
- **Industrial Input Conditioning & Ultra-Low-Noise Power Rails (`DOC-ANALOG-007/008`):**
  - Back-to-back active surge stopper & ideal diode (`LTC4364-2`), SOA thermal auto-retry timer, `1.17 mF` hold-up bank (`≥ 13.6 ms` ride-through), and Middlebrook-damped π-filter.
  - `1.0 MHz` synchronous pre-regulators (`LT8610` `+18 V`, `LTC7149` inverting `−18 V`) feeding `LT3045` / `LT3094` LDO post-regulators.
- **Autonomous Fail-Safe Interlock & Isolated ATE Supervision (`DOC-ANALOG-012` & As-Built PCB):**
  - Passive RC + Schmitt-trigger sequencer guarantees deterministic `IC → HOLD → RUN` bumpless startup even with the supervisory `STM32G474RBTx` completely unpowered.
  - Non-invasive sensing channels, `AD5293` digital rheostats hardware-bounded on the P and D paths (leaving the integral path purely passive), USB isolation (`ADUM3160BRWZ-RL`), I²C diagnostics (`INA226`, dual `TMP117`, `24LC256`), and an integrated active electronic load (`OPA2188AID` + `IRFP250N`).

---

## System Architecture

```text
+--------------------+     +---------------------------+     +---------------------------+
|  24 VDC Industrial | --> | Active Protection &       | --> | ±18 V Pre-Regulators      |
|  Raw Power Bus     |     | Middlebrook Pi-Filter     |     | (LT8610 / LTC7149 @ 1MHz) |
| (+80V / -30V Risk) |     | (LTC4364-2 + 1.17 mF Hold)|     |   -> ±15 V LDOs           |
+--------------------+     +---------------------------+     | (LT3045 / LT3094)         |
                                       |                     +-------------+-------------+
                                       v                                   | (±15V, +5V, +12V,
                           +---------------------------+                   |  LT1021-5 5.000V)
                           | Synchronous Buck Stage    |                   v
                           | (LTC4449, L=68uH, 220uF)  |     +---------------------------+
                           |  Vout = 5.0 V @ 2.0 A     | --> | Orthogonal Analog PID     |
                           +-------------+-------------+     | (Error Amp + P / I / D    |
                                         ^                   |  + Anti-Windup Clamping   |
                                         | PWM (102.6 kHz)   |  + Weighted Summer)       |
                           +-------------+-------------+     +-------------+-------------+
                           | Sawtooth PWM Modulator    | <-----------------+
                           | (LT1007 + 2N3906/2N2222   |     V_CTRL
                           |  + Dual LT1713)           |
                           +---------------------------+

+----------------------------------------------------------------------------------------+
| Isolated Supervisory / ATE Layer (Non-Invasive, Failsafe Independent)                  |
|  STM32G474RBTx | ADUM3160 USB Isolation | INA180A3 / INA226 / 2x TMP117 / 24LC256     |
|  AD5293 Bounded P/D Tuning (SPI) | Autonomous V_SEQ Interlock | Active Load (IRFP250N) |
+----------------------------------------------------------------------------------------+
```

---

## Tech Stack & Tools

- **ECAD & PCB Layout:** KiCad `10.0.1` (31 hierarchical schematic sheets, 6-layer PCB `160 × 95 mm`, Gerbers, Excellon drills, IPC netlist, BOM & CPL).
- **Simulation & Analysis:** LTspice (Vorperian averaged PWM model, Middlebrook AC loop injection, switched transient analysis, 100-run Monte Carlo, leakage & `Riso` sweeps).
- **Key Analog & Power Silicon:** `LTC4364-2`, `LT8610`, `LTC7149`, `LT3045`, `LT3094`, `LTC4449`, `LT1021-5`, `LT5400-1`, `LT1007`, `AD795`, `LT1122`, `LT1713`, `AD5293`.
- **Supervisory / ATE Domain:** `STM32G474RBTx`, `ADUM3160BRWZ-RL`, `INA180A3`, `INA226`, `TMP117`, `24LC256`, `OPA2188AID`, `IRFP250N`.

---

## Project Closure & Scope Decision

This repository is closed at **`v1.0.0-design-freeze`** without physical PCB manufacturing or STM32/desktop software development based on three concrete engineering criteria:

1. **Sequential-Lamination PCB Cost:** The `160 × 95 mm` 6-layer board uses **`754` PTH holes**, **`4` NPTH mounting holes**, and **`867` blind vias across four separate lamination pairs** (`1→2`: `479`, `1→3`: `110`, `1→4`: `102`, `1→5`: `176`). In low-volume prototyping, that stackup multiplies fabrication cost beyond what makes sense for a portfolio build.
2. **BOM Stock Fragmentation:** In the audited LCSC BOM (`135` unique lines / `380` total parts), **`8` lines (`13` parts)** are listed as `NoStock` (`ADG1210` ×3, `LT1122ACN8`, `LTC4449EDCB`, `LT1498CS8TR` ×4, `LTC6240HVHS8`, `LTC7149IUFD_TRPBF`, `LT1761-5`, and `LT3060EDC#TRPBF`), requiring multi-distributor sourcing or footprint substitutions before assembly.
3. **No Unvalidated Firmware / GUI:** Embedded telemetry, MCU real-time control, and desktop PyQt/monitoring tooling are already demonstrated on physical hardware in sibling portfolio projects (such as the STM32 HIL 6DoF Flight Simulator). Writing STM32 firmware or a desktop GUI here without a physical board to verify ADC noise, SPI polarity, and thermal behavior would add untested code rather than validated engineering evidence.

### Architectural Decisions & Design Freeze Baseline (`v1.0.0`)

The frozen `v1.0.0` schematic, PCB, and BOM formalize the final mixed-signal implementation relative to earlier architectural drafts (`DOC-ANALOG-009` through `DOC-ANALOG-012`):

- **Unified Reference Planes over Split Grounds (`In1.Cu`, `In3.Cu`):**  
  Rather than splitting the internal planes into `AGND`/`PGND` islands tied at a single bridge (which introduces slot-crossing return-path inductance if any control or telemetry trace crosses the boundary), `v1.0.0` uses **continuous solid `GND` planes** across `In1.Cu` and `In3.Cu` combined with **geometric floorplanning**. High-`di/dt` Buck switching components (`Q5`, `Q6`, `L6`, `D14`, `U24`) sit **55–61 mm** from the analog PID integrator/differentiator (`U15`, `U17`), while the digital MCU (`U31`) and USB interface (`IC1`) sit **102–123 mm** away. Galvanic plane separation is applied specifically at the external cable entry, isolating the USB ground island (`T-(IC1-GND1_1)` for `IC1` `ADUM3160BRWZ-RL`, `J5`, `U33`, `C138`–`C141`, and `R143`–`R144`) in `In1.Cu` to break external ground loops.
- **Standard Solder-Mask Baseline & Active-Node Protection (`U15`, `U17`):**  
  Anti-windup clamping diodes (`D11`, `D12` — `1N4148W`) are wired anti-parallel directly between the low-impedance output `/OUTPUT_I` (pin 6 of `U15`) and `GND`, keeping reverse diode leakage off the inverting summing node. For `v1.0.0`, exposed solder-mask-relieved guard rings around `U15` and an internal plane cutout under `U17` are intentionally excluded from the PCB baseline to avoid bare-copper contamination/corrosion risk on uncoated prototypes (flux residue and ambient humidity degrade surface resistance unless paired with controlled post-reflow cleaning and conformal coating) and to preserve uninterrupted return-plane continuity beneath the differentiator routing.
- **Consolidated Supervisory/ATE Silicon & Fail-Safe Local Feedback (`U16`–`U19`):**  
  Transitioning from the preliminary `DOC-ANALOG-012` part shortlist (`OPA4140`/`OPA140`, `TMUX1208`, `LT1999-50`, `ISO7741`) to the finalized KiCad schematic consolidates the board around dedicated single/dual op-amp sensing channels (`LT1498CS8TR` ×4, `LTC6240HVHS8`), an integrated shunt monitor (`INA180A3`), an isolated USB interface (`ADUM3160BRWZ-RL`, `USBLC6-2SC6`), local LDO regulation (`ADP151AUJZ-3.3-R7`), an active load (`OPA2188AID` + `IRFP250N`), and an I²C diagnostics cluster (`INA226`, dual `TMP117xxDRV`, `24LC256`).  
  On the P and D stages (`U19`, `U17`), the `AD5293` digital rheostats (`U18`, `U16`) are placed inside the local feedback network alongside `R50`/`R48` (`6.65 kΩ`) and `R148`/`R147` (`4.99 kΩ`). With zero MCU intervention, the `AD5293` power-up mid-scale default (`0x200`, code `512`) sets `Rfb = 9.980 kΩ` (`−0.20%` vs. the `10.0 kΩ` nominal gain ratio), while full-scale hardware limits bound the adjustment asymmetrically between `6.650 kΩ` (`−33.50%`) and `10.644 kΩ` (`+6.44%`) — preventing runaway gain increases from software faults.
- **BOM & Export Alignment Notes:**  
  `bom.csv` lists `ADG1210` (`U11`, `U13`, `U14`) where `DOC-ANALOG-009`–`011` reference `ADG1201`; full pin-compatibility and off-state leakage verification against the datasheet is part of the pre-fab release gate below. Likewise, `R147`/`R148` appear in the frozen schematic (`Buck-Converter-V1.pdf`), `bom.csv`, and `positions.csv` as part of the parallel feedback network, requiring a synchronized Gerber/IPC re-export before sending the package to fabrication.

### Production Release Gates (`v1.1` — Only If Transitioning to Fabrication)

Because `v1.0.0` is intentionally scoped as a design-freeze milestone rather than a fab-released PCB, advancing to physical manufacturing follows a structured four-gate bring-up plan:

1. **DFM Cost Optimization (Sequential → Through-Hole):** Consolidate the 6-layer stackup onto through-hole vias (replacing the `867` blind vias across four sequential lamination pairs) to meet low-volume prototyping budgets without degrading functional routing.
2. **Pre-Fab Package & Supply-Chain Sign-Off:** Re-export synchronized Gerbers and `netlist.ipc` so `R147`/`R148` are fully reflected in the fabrication archive, resolve alternate sourcing for the `8` `NoStock` IC lines (`13` parts in `bom.csv`), and verify `ADG1210` vs. `ADG1201` part numbering/leakage specs.
3. **Environmental Protection Decision:** Before field or long-duration `HOLD`-mode operation, evaluate whether conformal coating + wash qualification justifies adding solder-mask-relieved guard rings around `U15` and testing stray capacitance margins under `U17` on physical hardware.
4. **Staged Bench Bring-Up & Software Integration:** Current-limited rail check → MCU-off `V_SEQ` monotonic startup → `102.6 kHz` PWM / dead-time capture → `0.2 → 2.0 A` load-step & FRA Bode validation → STM32 supervisory firmware and desktop telemetry tooling validated directly against real silicon.

---

## Project Structure

```text
├── Docs/
│   ├── Assets/                      # PCB 3D renders, layout overview & LTspice plots
│   ├── Datasheets/                  # Main components Datasheets
│   ├── Spice/                       # Simulation testbenches & macromodel libraries
│   ├── DOC-ANALOG-001.pdf           # Architecture & plant sizing
│   ├── DOC-ANALOG-002.pdf           # Small-signal plant model (DCR & ESR)
│   ├── DOC-ANALOG-003.pdf           # Vorperian AC validation vs. theory
│   ├── DOC-ANALOG-004.pdf           # Open-loop transient & Type II/III rationale
│   ├── DOC-ANALOG-005.pdf           # Error op-amp trade study (ADA4610-1)
│   ├── DOC-ANALOG-006.pdf           # Type III closed-loop verification
│   ├── DOC-ANALOG-007.pdf           # Input surge protection & Middlebrook filter
│   ├── DOC-ANALOG-008.pdf           # ±15 V bipolar supply & startup sequencing
│   ├── DOC-ANALOG-009.pdf           # Orthogonal PID core synthesis
│   ├── DOC-ANALOG-010.pdf           # Switched PWM integration & layout rules
│   ├── DOC-ANALOG-011.pdf           # Leakage audit, Riso sweep & Monte Carlo
│   └── DOC-ANALOG-012.pdf           # Supervisory ATE & bounded tuning
│
├── Hardware/
    └── Buck-Converter-V1/           # KiCad 10.0.1 project, 31-sheet schematic & PCB
        └── production/              # Buck-Converter-V1.pdf & PCB_Layers.pdf, Frozen v1.0.0 Gerbers, drills, BOM, CPL & IPC netlist

```

## Inspecting the Design Files

1. **Schematics & PCB:** Open the `.kicad_pro` file under `Hardware/KiCad/` using **KiCad 10.0.1** (or inspect `Buck-Converter-V1.pdf` and `PCB_Layers.pdf` directly without installing KiCad).
2. **Manufacturing Package:** Download the frozen Gerbers (`Buck-Converter-V1.zip`), `bom.csv`, `positions.csv`, `designators.csv`, and `netlist.ipc` from `Hardware/Manufacturing/` or the **`v1.0.0-design-freeze`** GitHub Release.
3. **Engineering Reports:** Read `DOC-ANALOG-001` through `DOC-ANALOG-012` for chronological derivations and `DOC-ANALOG-013` for the complete closure audit.

## License

Distributed under the MIT License. See **LICENSE** for more information.
