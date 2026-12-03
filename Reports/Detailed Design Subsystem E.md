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
| **DA-02** | The system **shall** validate data type, range, timestamp, and freshness before using a value in optimization. | Rejects `NaN`, stale timestamps (`> 1.0 s`), or potentiometer voltages outside the `1.0–9.0 VDC` active span (`< 0.5 V` / `> 9.5 V` triggers open/short fault; `V-06`). |
| **DA-03** | The system **shall** support replaying the same dataset repeatedly for regression testing. | Deterministic CSV replay provider reproduces exact sequences across repeated runs (`V-07`). |
| **DA-04** | Simulated combustion data **shall** be clearly marked in the user interface, stored record, and report. | All simulated/replayed channels carry explicit source tags in UI badges (`UI-06`), CSV columns, and report tables (`LOG-04`). |
| **DA-05** | The software **shall not** claim that simulated $\text{O}_2$ or $\text{CO}$ values demonstrate actual combustion performance. | Hardcoded scope disclaimer in UI and report limitations section (`R-11`, `LOG-05`). |
| **DA-06** | If a physical sensor is added, its range, accuracy, calibration interval, response time, output format, and interface **shall** be recorded before integration. | Channel manifest (`channels.json`) validated at startup (`SS-05`). |
| **DA-07** | Missing or invalid critical data **shall** cause candidate rejection and may cause the run to stop according to the approved test configuration. | Invalid `[PHYSICAL]` feedback triggers `Stop/Fault` (`R-07`); invalid `[SIMULATED]` input rejects the active candidate or halts per configuration (`V-06`). |
| **DA-08** | Time alignment between commands and measurements **shall** be sufficient to identify which feedback belongs to each candidate; the exact sampling rate **shall** be established during bench characterization. | Monotonic timestamps aligned with the `250 ms` (`4 Hz`) S7-1200 polling cycle and `>= 1 Hz` logging rate (`SS-04`). |

### 2.2 Subsystem Constraints & Rationale
1. **Ethical & Engineering Integrity Constraint (`IEEE Code of Ethics` / `R-11`, `DA-04`, `DA-05`):** Presenting simulated $\text{O}_2$ or $\text{CO}$ values as validated combustion performance would mislead the sponsor and violate professional ethics. Every data structure must bind the `source` tag (`physical`, `simulated`, or `replayed`) directly to the numerical value.
2. **Hardware Input Span Constraint (`Siemens SM 1231`):** The S7-1200 analog input modules measure `0–10 VDC` (not passive resistance). Feeding a potentiometer directly from the `24 VDC` PLC supply would exceed the `10 VDC` input span; therefore, a fixed series drop-down resistor ($14\text{ k}\Omega$ in series with a $10\text{ k}\Omega$ potentiometer) scales the wiper sweep to `0–10 VDC` (`1.0–9.0 VDC` active span for live wire-break detection).
3. **Sponsor Data Dependency (`Feasibility`):** Realistic replay testing depends on receiving recorded commissioning logs ($\text{O}_2$ and $\text{CO}$ paired with damper/fan positions) from Lochinvar; until received, the excess-air ($\text{O}_2$ and $\text{CO}$) simulation model and panel potentiometers provide repeatable closed-loop testing.

---

## 3. Overview of Proposed Solution
* **Hardware Expansion (`Siemens SM 1231 4-Ch AI`):** Because the `CPU 1212C` onboard analog inputs (`AI0`, `AI1`) are dedicated to the two `SQM40` actuator feedback transmitters, a **Siemens SM 1231 (`6ES7231-4HD32-0XB0`)** 4-channel `0–10 VDC` / `4–20 mA` analog input module is added to read the panel potentiometers (`AI2` = Simulated $\text{O}_2$, `AI3` = Simulated $\text{CO}$) with 2 spare channels (`AI4`, `AI5`) for future temperature/pressure simulation.
* **Potentiometer Voltage-Divider Circuit:** Two panel-mounted $10\text{ k}\Omega$ linear potentiometers (`POT1`, `POT2`) are wired in series with precision $14\text{ k}\Omega$ (`1%`) resistors across the regulated `24 VDC` rail (`PS2`), yielding a linear `0.0–10.0 VDC` wiper range mapped in the S7-1200 to `0.0%–10.0% O₂` and `0–500 ppm CO`.
* **Excess-Air Simulation Model (`FLOW_MODEL` mode):** Computes excess air $\lambda - 1$ from normalized air flow $\dot{V}_{\text{air}}(\theta_{\text{air}}, \text{RPM})$ and fuel flow $\dot{V}_{\text{fuel}}(\theta_{\text{gas}})$, mapping `15%` excess air to `3.0%` dry flue-gas $\text{O}_2$ and generating a steep $\text{CO}$ penalty curve as excess air drops below `5%`.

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
  +24 VDC (PS2) ────┬───────────────────────────────────┐
                    │                                   │
                 [ R1: 14.0 kΩ, 1%, 0.25W ]          [ R2: 14.0 kΩ, 1%, 0.25W ]
                    │ (V_top = 10.0 VDC)                │ (V_top = 10.0 VDC)
                    ├───► POT1 (10 kΩ Linear, O2)       ├───► POT2 (10 kΩ Linear, CO)
                    │      │ Wiper (0–10 VDC)           │      │ Wiper (0–10 VDC)
                    │      ├───[ C1: 0.1 µF ]───┐       │      ├───[ C2: 0.1 µF ]───┐
                    │      │                    │       │      │                    │
                    │      └──► SM 1231 AI2+    │       │      └──► SM 1231 AI3+    │
                    │           SM 1231 AI2- ───┼───────┤           SM 1231 AI3- ───┼───► 0V (M)
                    │                           │       │                           │
  0V Common (M) ────┴───────────────────────────┴───────┴───────────────────────────┘
```

* **Status Statement (Full Multi-Channel Wiring Diagram):** **Still in development.** The complete enclosure terminal block diagram integrating `SM 1231` channels `AI2–AI5` with the main S7-1200 backplane is still in development pending final enclosure layout in Capstone 2.

---

## 7. Printed Circuit Board Layout
* **Not Applicable:** Resistors `R1`/`R2` and filter capacitors `C1`/`C2` are mounted on DIN-rail component-holder terminal blocks inside the control enclosure, requiring no custom PCB fabrication.

---

## 8. Operational Flowchart

```mermaid
flowchart TD
    A([Start Data Acquisition Cycle 4 Hz]) --> B[Poll S7-1200 Physical Registers: AI0, AI1, HSC1]
    B --> C[Tag Physical Channels as source = 'physical' DA-01]
    C --> D{Selected Combustion Data Mode?}
    D -- POT_INPUT --> E[Read SM 1231 AI2 & AI3 Voltages 0–10 VDC]
    E --> F{Voltages Within Active<br/>0.5–9.5 V Span? DA-02}
    F -- No Open/Short Fault --> G[Flag ERR-SENSOR-RANGE & Invalidate Channel]
    F -- Yes --> H[Scale to O2 % & CO ppm; Tag source = 'simulated']
    D -- FLOW_MODEL --> I[Compute O2 & CO from Air/Gas/RPM Flow Model; Tag source = 'simulated']
    D -- CSV_REPLAY --> J[Read Next Row from Replay CSV; Tag source = 'replayed' DA-03]
    H --> K{Check Data Type, NaN &<br/>Timestamp Freshness <= 1.0 s? DA-02}
    I --> K
    J --> K
    K -- Invalid / Stale --> G
    K -- Valid --> L([Publish Unified Telemetry Packet to UI, Optimizer & Logger])
```

---

## 9. Bill of Materials (BOM) — Subsystem E

| Schematic Ref | Component Description | Manufacturer | Manufacturer P/N | Distributor | Distributor P/N | Qty | Unit Price | Extended Price | Purchasing URL |
|:---|:---|:---|:---|:---|:---|---:|---:|---:|:---|
| **AI1** | SIMATIC S7-1200 SM 1231 Analog Input Module (4-Ch, `±10 V` / `0–20 mA`, 13-bit) | Siemens | 6ES7231-4HD32-0XB0 | Automation24 / DigiKey | 6ES7231-4HD32-0XB0 | 1 | $234.00 | $234.00 | https://www.automation24.com/analog-input-module-siemens-simatic-s7-1200-sm-1231-6es7231-4hd32-0xb0 |
| **POT1, POT2** | Panel-Mount `10 kΩ` Linear Conductive Plastic Potentiometer (`1/4"` shaft) | Bourns | 91A1A-B28-B15L | DigiKey | 91A1A-B28-B15L-ND | 2 | $4.85 | $9.70 | https://www.digikey.com/en/products/detail/bourns-inc/91A1A-B28-B15L/1088233 |
| **KNB1, KNB2** | Aluminum Instrument Control Knob with Indicator Line (`1/4"` shaft) | Kilo International | OEJNI-63-4-7 | DigiKey | 226-1055-ND | 2 | $6.40 | $12.80 | https://www.digikey.com/en/products/detail/kilo-international/OEJNI-63-4-7/5970383 |
| **R1, R2** | Precision Metal Film Resistor (`14.0 kΩ`, `±1%`, `0.25 W`, axial) | YAGEO | MFR-25FBF52-14K | DigiKey | 14.0KXBK-ND | 2 | $0.15 | $0.30 | https://www.digikey.com/en/products/detail/yageo/MFR-25FBF52-14K/13246 |
| **C1, C2** | Ceramic Disc / Film Low-Pass Filter Capacitor (`0.1 µF`, `50 V`, X7R) | TDK | FG28X7R1H104KNT06 | DigiKey | 445-173578-1-ND | 2 | $0.35 | $0.70 | https://www.digikey.com/en/products/detail/tdk-corporation/FG28X7R1H104KNT06/5812247 |
| **TB1** | DIN-Rail Component-Holder Terminal Block (for `R1`/`R2`/`C1`/`C2` mounting) | Phoenix Contact | UKK 5-DIO/U-O | DigiKey | 277-1665-ND | 2 | $9.50 | $19.00 | https://www.digikey.com/en/products/detail/phoenix-contact/2791029/269322 |
| **TOTAL** | **Subsystem E Estimated Total** | | | | | | | **$276.50** | |

---

## 10. Analysis of Crucial Design Decisions
1. **Voltage-Divider Span & Live Fault-Injection Capability (`DA-02`, `V-06`):** With $R_{\text{series}} = 14.0\text{ k}\Omega$ and $R_{\text{pot}} = 10.0\text{ k}\Omega$ across `24.0 VDC`, the maximum wiper voltage is $24.0\text{ V} \times \frac{10.0}{14.0 + 10.0} = 10.00\text{ VDC}$, matching the `SM 1231` input range with `13-bit` resolution (`~1.22 mV` per count). Configuring software active bounds to `1.0–9.0 VDC` enables live demonstration of broken-wire (`0 V`) and shorted-supply (`10 V`) fault rejection (`V-06`) simply by rotating the knob to its mechanical stops.
2. **Low-Pass RC Filtering (`C1`, `C2`):** Combining the $10\text{ k}\Omega$ source impedance with $C = 0.1\text{ }\mu\text{F}$ creates a passive anti-aliasing filter with cutoff frequency $f_c = \frac{1}{2\pi R C} \approx 159\text{ Hz}$, attenuating high-frequency switching noise while passing manual potentiometer adjustments cleanly at the `4 Hz` PLC polling rate.
3. **Dual Simulation Options (`POT_INPUT` + `FLOW_MODEL`):** Providing both physical potentiometer knobs and a mathematical excess-air model (~3% $\text{O}_2$ at ~15% excess air) allows both hands-on fault testing and repeatable automated convergence testing (`SS-11`) even if Lochinvar recorded datasets are delayed.

---

## 11. References
1. Siemens AG. *SIMATIC S7-1200 Programmable Controller System Manual — SM 1231 Analog Input Module Specifications*.
2. American Society of Heating, Refrigerating and Air-Conditioning Engineers (ASHRAE). *ASHRAE Handbook — Fundamentals* (Chapter on Combustion and Fuels: Stoichiometry, Excess Air, $\text{O}_2$, and $\text{CO}$ Relationships).
3. Lochinvar Corporation. *Hellcat Service Manual & Sponsor 1,000,000 BTU/h Operating Curve Table (`Table A.1`)*.
4. Institute of Electrical and Electronics Engineers (IEEE). *IEEE Code of Ethics*.
