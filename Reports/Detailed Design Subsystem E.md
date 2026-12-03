# Detailed Design: Subsystem E — Sensor, Simulation, and Data-Input Subsystem
**Project:** Automated Combustion Commissioning and Optimization for the Lochinvar Hellcat Combustion System  
**Customer:** Lochinvar Corporation | **Supervisor:** Ben Putnam | **Instructor:** Christopher Johnson  
**Primary Owner:** Alex Marquez  
**Course:** ECE 4961 Capstone Design 1  

---

## 1. Function of the Subsystem
Subsystem E acquires all physical bench measurements from the Siemens S7-1200 PLC and supplies simulated or replayed combustion variables ($\text{O}_2$, $\text{CO}$, $\text{CO}_2$, temperature, pressure, and modulation) to the Subsystem B optimizer, Subsystem A user interface, and Subsystem F data logger.

Because the project is strictly **gas-free (`R-09`)**, live flue-gas sensors cannot be operated. Subsystem E unifies three distinct data pathways under a strict source-labeling schema (`DA-01`):
1. **Physical Bench Telemetry (`[PHYSICAL]`):** Real-time `SQM40` Air/Gas damper angles (`AI0`, `AI1`) and A. O. Smith blower speed (`HSC1`) acquired from the Siemens S7-1200 PLC.
2. **Hardware Panel Potentiometers (`[SIMULATED - POT]`):** Two physical $10\text{ k}\Omega$ linear panel potentiometers wired through precision voltage-divider networks into a **Siemens S7-1200 SM 1231 4-Channel Analog Input Module (`AI2` = Simulated $\text{O}_2$, `AI3` = Simulated $\text{CO}$)**. Turning the knobs on the control enclosure allows live disturbance injection and out-of-range fault demonstrations (`V-06`) during bench runs.
3. **Physics-Based Combustion Simulation Model & Deterministic CSV Replay (`[SIMULATED - MODEL]` / `[REPLAYED]`):**
   * **CSV Replay Mode:** Replays recorded commissioning datasets (requested from Lochinvar or saved benchmark runs) deterministically (`SW-10`, `DA-03`).
   * **Combustion Simulation Model:** When recorded data is unavailable, computes simulated flue-gas $\text{O}_2$ (`%`) and $\text{CO}$ (`ppm`) from normalized air flow (driven by measured Air Damper angle and Blower RPM) and fuel flow (driven by measured Gas Damper angle), anchored to the reference relationship where **~3.0% flue-gas $\text{O}_2$ corresponds to ~15% excess air**, with simulated $\text{CO}$ rising exponentially as excess air approaches fuel-rich conditions.

---

## 2. Specifications and Constraints

### 2.1 Subsystem Specifications

| ID | Specification | Target / Verification Basis |
|:---|:---|:---|
| **DA-01** | Each data field **shall** include a name, unit, timestamp, and source identifier (`physical`, `simulated`, or `replayed`). | Enforced by Python `TelemetryPoint` dataclass schema across all channels (`SW-09`). |
| **DA-02** | The system **shall** validate data type, range, timestamp, and freshness before using a value in optimization. |Rejects NaN, stale timestamps `(> 1.0 s)`, or potentiometer voltages outside the calibrated `1.0–9.0` VDC operating span. Values below `0.5 V` or above `9.5 V` are classified as extreme-range faults `(V-06)`; intermediate out-of-span values are also invalid. Voltage alone cannot uniquely diagnose an open or short circuit. |
| **DA-03** | The system **shall** support replaying the same dataset repeatedly for regression testing. | Deterministic CSV replay provider reproduces exact sequences across repeated runs (`V-07`). |
| **DA-04** | Simulated combustion data **shall** be clearly marked in the user interface, stored record, and report. | All simulated/replayed channels carry explicit source tags in UI badges (`UI-06`), CSV columns, and report tables (`LOG-04`). |
| **DA-05** | The software **shall not** claim that simulated $\text{O}_2$ or $\text{CO}$ values demonstrate actual combustion performance. | Hardcoded scope disclaimer in UI and report limitations section (`R-11`, `LOG-05`). |
| **DA-06** | If a physical sensor is added, its range, accuracy, calibration interval, response time, output format, and interface **shall** be recorded before integration. | Channel manifest (`channels.json`) validated at startup (`SS-05`). |
| **DA-07** | Missing or invalid critical data **shall** cause candidate rejection and may cause the run to stop according to the approved test configuration. | Invalid `[PHYSICAL]` feedback triggers `Stop/Fault` (`R-07`); invalid `[SIMULATED]` input rejects the active candidate or halts per configuration (`V-06`). |
| **DA-08** | Time alignment between commands and measurements **shall** be sufficient to identify which feedback belongs to each candidate; the exact sampling rate **shall** be established during bench characterization. | Monotonic timestamps aligned with the `250 ms` (`4 Hz`) S7-1200 polling cycle and `>= 1 Hz` logging rate (`SS-04`). |

### 2.2 Subsystem Constraints & Rationale
1. **Ethical & Engineering Integrity Constraint (`IEEE Code of Ethics` / `R-11`, `DA-04`, `DA-05`):** Presenting simulated $\text{O}_2$ or $\text{CO}$ values as validated combustion performance would mislead the sponsor and violate professional ethics. Every data structure must bind the `source` tag (`physical`, `simulated`, or `replayed`) directly to the numerical value.
2. **Hardware Input Span Constraint (`Siemens SM 1231`):** Configure the voltage inputs for ±10 V. The nominal 24 V / 14 kΩ / 10 kΩ divider produces 10 V at full travel, but resistor and potentiometer tolerances can raise this to 10.62 V at exactly 24 V. The existing divider is therefore provisional: specify and verify a regulated/limited excitation or revised divider before connecting to the PLC. Calibration and fault thresholds must be verified against the final circuit.
3. **Sponsor Data Dependency (`Feasibility`):** Realistic replay testing depends on receiving recorded commissioning logs ($\text{O}_2$ and $\text{CO}$ paired with damper/fan positions) from Lochinvar; until received, the excess-air ($\text{O}_2$ and $\text{CO}$) simulation model and panel potentiometers provide repeatable closed-loop testing.

---

## 3. Overview of Proposed Solution
* **Hardware Expansion (`Siemens SM 1231 4-Ch AI`):** Because the `CPU 1212C` onboard analog inputs (`AI0`, `AI1`) are dedicated to the two `SQM40` actuator feedback transmitters, a **Siemens SM 1231 (`6ES7231-4HD32-0XB0`)** 4-channel `±10 V input` / `0-20 mA /4–20 mA` analog input module is added to read the panel potentiometers (`AI2` = Simulated $\text{O}_2$, `AI3` = Simulated $\text{CO}$) with 2 spare channels (`AI4`, `AI5`) for future temperature/pressure simulation. These are clarified as logic channel names rather than physical terminal numbers.
* **Potentiometer Voltage-Divider Circuit:** POT1 and POT2 are Bourns 3852A-202-103AL `(10 kΩ linear, ±10%, 2 W, 6.35 mm shaft)`. R1/R2 are YAGEO MFR-25FBF52-14K `(14 kΩ, ±1%, 0.25 W)`. C1/C2 are TDK FG28X7R1H104KNT06 `(100 nF, 50 V, X7R, ±10%)`. The nominal wiper span is `0–10 V`; final excitation protection and calibration are required. Map the validated `1–9 V` operating span to `0–10%` simulated O₂ and `0–500 ppm` simulated CO, subject to sponsor approval.
- **Excess-Air Simulation Model (`FLOW_MODEL` mode):** Computes excess air λ − 1 from normalized air flow V̇<sub>air</sub>(θ<sub>air</sub>, RPM) and fuel flow V̇<sub>fuel</sub>(θ<sub>gas</sub>), mapping `15%` excess air to `3.0%` dry flue-gas O₂ and generating a steep CO penalty curve as excess air drops below `5%`.
---

## 4. Interface with Other Subsystems

| Connected Subsystem | Direction | Communication / Wiring Method | Data / Signals Transferred |
|:---|:---|:---|:---|
| **Subsystem B** (Supervisory & Optimization) | Bidirectional | Ethernet Modbus TCP (`S7-1200 ↔ Pi`) & Python `DataProvider` API | **SW → DAQ:** Active data-source mode (`POT_INPUT`, `FLOW_MODEL`, `CSV_REPLAY`).<br>**DAQ → SW:** Validated, source-tagged `{value, unit, timestamp, source}` packets for all channels. |
| **Subsystem A** (Operator Interface) | Output to UI | Local Python Telemetry Bus (`4 Hz`) | Supplies live values, units, `[PHYSICAL]`/`[SIMULATED]`/`[REPLAYED]` badges, and `STALE`/`INVALID` flags. |
| **Subsystems C & D** (Actuators & Blower) | Input from PLC | S7-1200 Internal Process Image (`AI0`, `AI1`, `HSC1`) | Acquires physical Air/Gas angles (`°`) and Blower `RPM` for logging and simulation model inputs. |
| **Subsystem F** (Logging & Reporting) | Output to Logger | Python `RunLogger` API (`>= 1 Hz`) | Streams timestamped values and source identifiers into `.csv` and `.pdf`/`.html` reports (`LOG-02`, `LOG-04`). |

---

## 5. 3D Model of Custom Mechanical Components
* **Status Statement:** **Still in development.** The control-enclosure front-panel layout showing the mounting holes and dial markings (`0–10% O₂` and `0–500 ppm CO`) for the two panel potentiometers (`POT1`, `POT2`) is still in development pending final control-enclosure CAD layout in Capstone 2.

---

## 6. Buildable Schematic

### 6.1 Simulated $\text{O}_2$ & $\text{CO}$ Panel Potentiometer Voltage-Divider Schematic

```
<img width="700" height="592" alt="Subsystem_E_Schematic" src="https://github.com/user-attachments/assets/6bcd8758-c457-4283-b17c-64496f5ada41" />
```

* **Status Statement (Full Multi-Channel Wiring Diagram):** **Still in development.** The complete enclosure terminal block diagram integrating `SM 1231` channels `AI2–AI5` with the main S7-1200 backplane is still in development pending final enclosure layout in Capstone 2.

---

## 7. Printed Circuit Board Layout
* **Not Applicable:** Resistors `R1`/`R2` and filter capacitors `C1`/`C2` are mounted on DIN-rail component-holder terminal blocks inside the control enclosure, requiring no custom PCB fabrication.

---

## 8. Operational Flowchart

<img width="2147" height="3249" alt="image" src="https://github.com/user-attachments/assets/07d59223-2b0f-49c5-8bfa-b3a6a39cc5de" />


---

## 9. Bill of Materials (BOM) — Subsystem E

| Schematic Ref | Component Description | Manufacturer | Manufacturer P/N | Distributor | Distributor P/N | Qty | Unit Price | Extended Price | Purchasing URL |
|:---|:---|:---|:---|:---|:---|---:|---:|---:|:---|
| **AI1** | SIMATIC S7-1200 SM 1231 Analog Input Module (4-Ch, `±10 V` / `0–20 mA` / `4–20 mA`, 13-bit ADC, 24 VDC) | Siemens | 6ES7231-4HD32-0XB0 | PLC Direct | 6ES7231-4HD32-0XB0 | 1 | $288.74 | $288.74 | https://plc-direct.com/products/6es7231-4hd32-0xb0 |
| **POT1, POT2** | Panel-Mount `10 kΩ` Linear Potentiometer (`±10%`, `2 W`, `1/4"` shaft, solder lug terminals) | Bourns | 3852A-202-103AL | DigiKey | 3852A-202-103AL-ND | 2 | $12.87 | $25.74 | https://www.digikey.com/en/products/detail/bourns-inc/3852A-202-103AL/2178754 |
| **KNB1, KNB2** | Aluminum Instrument Control Knob with Indicator Line (`1/4"` shaft, matte black, 6-32 set screw) | Kilo International | OEJL-50-4-5 | DigiKey | 226-4088-ND | 2 | $11.26 | $22.52 | https://www.digikey.com/en/products/detail/kilo-international/OEJL-50-4-5/710642 |
| **R1, R2** | Precision Metal Film Resistor (`14.0 kΩ`, `±1%`, `0.25 W`,`1/4 W` Through Hole, axial) | YAGEO | MFR-25FBF52-14K | DigiKey | 14.0KXBK-ND | 2 | $0.10 | $0.20 | https://www.digikey.com/en/products/detail/yageo/MFR-25FBF52-14K/13246 |
| **C1, C2** | Ceramic Low-Pass Filter Capacitor (`0.1 µF`, `50 V`, `±10%`, X7R, through-hole) | TDK | FG28X7R1H104KNT06 | DigiKey | 445-173588-1-ND | 2 | $0.27 | $0.54 | https://www.digikey.com/en/products/detail/tdk/FG28X7R1H104KNT06/5803202 | |
| **TB1–TB4** | DIN-Rail Disconnect Terminal Block (UT 4-TG, screw connection) | Phoenix Contact | 3046142 | DigiKey | 277-3296-ND | 4 | $2.46 | $9.84 | https://www.digikey.com/en/products/detail/phoenix-contact/3046142/2426302 |
| **CH1–CH4** | Removable Component Holder Plug (for R1, R2, C1, C2 mounting) | Phoenix Contact | 3036796 | DigiKey | 277-3265-ND | 4 | $5.64 | $22.56 | https://www.digikey.com/en/products/detail/phoenix-contact/3036796/2528743 |https://www.digikey.com/en/products/detail/phoenix-contact/3035687/7557701 |
| **TOTAL** | **Subsystem E Estimated Total** | | | | | | | **$370.14** | |

---

## 10. Analysis of Crucial Design Decisions
1. **Voltage-Divider Span & Live Fault-Injection Capability (`DA-02`, `V-06`):** Nominal Vmax = 24 × 10/(14 + 10) = 10.00 V. With POT tolerance ±10% and R tolerance ±1%, at exactly 24 V the unloaded full-travel output ranges from 9.33 V to 10.62 V (supply variation adds further uncertainty). Nominal series current is 1 mA; resistor and potentiometer dissipation are approximately 14 mW and 10 mW, respectively. The SM 1231 has a 12-bit magnitude plus sign ADC; on the ±10 V range the ideal nominal step is approximately 2.44 mV, while the Siemens scaled data word uses 27648 counts at +10 V (0.362 mV per scaled count, not physical ADC resolution). Final excitation/limiting design and endpoint calibration are required; do not assume the existing divider is build-ready. Knob endpoints simulate out-of-range conditions, not proof of actual open/short detection.
2. **Low-Pass RC Filtering (`C1`, `C2`):** Combining the $10\text{ k}\Omega$ source impedance with $C = 0.1\text{ }\mu\text{F}$ creates a passive anti-aliasing filter with cutoff frequency 272.84 Hz, attenuating high-frequency switching noise while passing manual potentiometer adjustments cleanly at the `4 Hz` PLC polling rate.
3. **Dual Simulation Options (`POT_INPUT` + `FLOW_MODEL`):** Providing both physical potentiometer knobs and a mathematical excess-air model (~3% $\text{O}_2$ at ~15% excess air) allows both hands-on fault testing and repeatable automated convergence testing (`SS-11`) even if Lochinvar recorded datasets are delayed.

---
**Voltage-Divider Tolerance**

The selected Bourns potentiometer has a `±10%` resistance
tolerance, and the YAGEO resistor has a `±1%` tolerance.

| Condition | Maximum Wiper Voltage |
|:---|---:|
| Minimum component tolerance | 9.33 V |
| Nominal resistance | 10.00 V |
| Maximum component tolerance | 10.62 V |


$V_{\max} = 24\left(\frac{10,000}{14,000 + 10,000}\right) = 10.00\text{ V}$
These calculations assume an exact `24 VDC` supply.
 
**A regulated excitation or voltage-limiting solution is
still required to guarantee that the signal remains within
the intended measurement range.**

**Analog Input Resolution**

The Siemens SM 1231 module uses 12 bits plus a sign bit,
rather than 13 unsigned bits over a `0–10 V` span.

The corrected nominal ADC resolution is approximately:

$\frac{20}{2^{13}} = 2.44\text{ mV}$


**Low pass** 

$R_{\text{th}} = 10,000 \parallel 14,000$

$R_{\text{th}} = 5,833.33\ \Omega$

$f_c = \frac{1}{2\pi(5833.33)(0.1\times10^{-6})}$

$\boxed{f_c = 272.84\text{ Hz}}$

**Series Current Calculation:**

$I = \frac{24}{14,000 + 10,000} = 1\text{ mA}$


**Resistor Power Dissipation (R1 and R2):**

$P_{R1} = I^2R$

$P_{R1} = (0.001)^2(14,000)$

$P_{R1} = 0.014\text{ W} = 14\text{ mW}$

**Potentiometer Power Dissipation (POT1 and POT2):**

$P_{\text{POT}} = I^2R$

$P_{\text{POT}} = (0.001)^2(10,000)$

$P_{\text{POT}} = 0.010\text{ W} = 10\text{ mW}$
## 11. References
1. Siemens AG. *SIMATIC S7-1200 Programmable Controller System Manual — SM 1231 Analog Input Module Specifications*.
2. American Society of Heating, Refrigerating and Air-Conditioning Engineers (ASHRAE). *ASHRAE Handbook — Fundamentals* (Chapter on Combustion and Fuels: Stoichiometry, Excess Air, $\text{O}_2$, and $\text{CO}$ Relationships).
3. Lochinvar Corporation. *Hellcat Service Manual & Sponsor 1,000,000 BTU/h Operating Curve Table (`Table A.1`)*.
4. Institute of Electrical and Electronics Engineers (IEEE). *IEEE Code of Ethics*.
