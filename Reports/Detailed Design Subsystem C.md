# Detailed Design: Subsystem C — Actuator Command and Feedback Interface
**Project:** Automated Combustion Commissioning and Optimization for the Lochinvar Hellcat Combustion System  
**Customer:** Lochinvar Corporation | **Supervisor:** Ben Putnam | **Instructor:** Christopher Johnson  
**Primary Owner:** Daniel Craig  
**Course:** ECE 4961 Capstone Design 1  

---

## 1. Function of the Subsystem
Subsystem C provides verified, independently addressable proportional command and continuous position feedback paths for both the **Air Damper Actuator** and **Gas Damper Actuator** mounted on the Lochinvar/A. O. Smith intake assembly (`P/N 100303976` / `1001303976`).

During Midterm review, it was identified that the stock `SQM33.550A9` stepper actuators require a proprietary Siemens LMV2/LMV3 controller bus and provide only endpoint switches rather than continuous analog angle feedback—preventing verification of `SS-02` ($\pm 0.1^\circ$) and `ACT-05` (position mismatch). To resolve this while maintaining exact mechanical compatibility with the Hellcat intake housing, Subsystem C replaces the two stepper actuators with drop-in **Siemens SQM40.255R11** (or `SQM40.244R11`) PLC-controlled rotary actuators driven by a **Siemens S7-1200 SM 1232 Analog Output Module (`4–20 mA`)** and monitored via DIN-rail potentiometer-to-`0–10 VDC` transmitters into the **S7-1200 CPU 1212C** analog inputs (`AI0`, `AI1`).

---

## 2. Specifications and Constraints

### 2.1 Subsystem Specifications

| ID | Specification | Target / Verification Basis |
|:---|:---|:---|
| **ACT-01** | The team **shall** identify the exact pinout, supply voltage, maximum current, command method, travel limits, and feedback method for each supplied actuator before energizing it. | Documented in Gate 1 wiring schematic using Siemens `SQM40` Technical Instructions (`N7817`) prior to energization (`R-18`). |
| **ACT-02** | The interface **shall** support separate commands for air and gas actuators if both are included in the selected test configuration. | Independent `4–20 mA` channels `AQ0` (Air) and `AQ1` (Gas) on Siemens `SM 1232` (`R-03`). |
| **ACT-03** | The interface **shall** condition signals to prevent a component's voltage levels from exceeding the controller's electrical ratings. | 3-way isolated potentiometer transmitters clamp feedback to `0–10 VDC`, protecting S7-1200 inputs and isolating 120 VAC motor power (`R-14`). |
| **ACT-04** | The system **shall** enforce software travel/command limits based on verified mechanical endpoints and manufacturer documentation. | S7-1200 clamps `AQ0`/`AQ1` to verified mechanical bounds (`5°–90°` per `Table A.1`) plus internal `SQM40` mechanical end-switches (`R-06`, `V-02`). |
| **ACT-05** | The system **shall** compare requested movement with available feedback and flag a mismatch that exceeds a configured tolerance or timeout. | PLC comparator monitors $|\theta_{\text{cmd}} - \theta_{\text{fb}}|$ and raises `FLT-ACT-MISMATCH` if error persists past the `25 s` stroke timeout. |
| **ACT-06** | The system **shall not** infer actual valve position solely from the commanded percentage. | Stabilization (`SW-06`) and logging (`LOG-02`) read physical `AI0`/`AI1` potentiometer feedback rather than echoing `AQ0`/`AQ1`. |
| **ACT-07** | The system **shall** prevent commands when feedback is invalid or the physical test preconditions are not satisfied. | PLC inhibits `AQ` updates if `AI0`/`AI1` falls outside `0.2–10.2 VDC` (open/shorted pot) or if `UI-02` preconditions are unconfirmed (`R-07`). |
| **ACT-08** | The stop response and unpowered behavior **shall** be documented for each actuator before the first powered test. | `SQM40` is non-spring-return: upon `IEC 60204-1` Category 0 E-Stop (120 VAC power removal), the synchronous gear train locks at its current shaft angle without coasting (`V-04`). |
| **ACT-09** | Position feedback **shall** be calibrated against verified reference points where the actuator provides suitable feedback. | Two-point linear calibration (`0°` closed and `90°` open) verified with a digital inclinometer/protractor (`V-03`). |
| **ACT-10** | The team **shall** verify motion direction, travel range, repeatability, and endpoint behavior using a gas-isolated bench setup. | Verified via $\ge 10$-repetition bench sweep (`SS-06`, `V-08`) confirming CCW opening rotation and zero mechanical binding. |

### 2.2 Subsystem Constraints & Rationale
1. **Electrical Safety & Separation Standard (`NFPA 70` / `IEC 60204-1` / `R-14`):** Unlike the 24 V `SQM33`, standard North American `SQM40.255R11` actuators operate on **120 VAC (50/60 Hz)** motor power while accepting isolated low-voltage `4–20 mA` control signals. `NFPA 70` mandates physical and electrical separation between 120 VAC line conductors and 24 VDC / `4–20 mA` / `0–10 VDC` control wiring using grounded enclosures, physical barrier dividers, and isolated signal conditioners.
2. **Hardware Stop Standard (`IEC 60204-1` Stop Category 0 / `R-08`):** Pressing the physical 22 mm NC Hardware E-Stop must remove actuator power independently of the Raspberry Pi and PLC. Routing the 120 VAC actuator feed through the E-Stop safety contactor immediately halts motor rotation (`ACT-08`), which is verified in `V-04`.
3. **Mechanical Drop-In Constraint:** The actuators must mate directly to the sponsor-supplied Lochinvar/A. O. Smith intake assembly (`10 mm` D-shaft, `ASK33.1` / `AGA93.1` mounting pattern, CCW rotation) without custom machining of the valve bodies.

---

## 3. Overview of Proposed Solution
* **Drop-In PLC Actuators:** Two **Siemens SQM40.255R11** actuators (`120 VAC`, `4–20 mA` proportional input, `25 s` 90° stroke time, `10 mm` D-shaft, CCW rotation, internal `135 Ω` feedback potentiometer) mount directly onto the Air and Gas valve brackets (`ASK33.1`).
* **Analog Command Path:** A **Siemens SM 1232 Analog Output Module (`6ES7232-4HA30-0XB0`)** snapped onto the `S7-1200 CPU 1212C` outputs two optically isolated `4–20 mA` current loops (`AQ0` = Air Damper, `AQ1` = Gas Damper) scaled linearly from `0.0°` (`4.0 mA`) to `90.0°` (`20.0 mA`).
* **Continuous Position Feedback Path:** Because the `S7-1200 CPU 1212C` onboard analog inputs (`AI0`, `AI1`) accept `0–10 VDC` rather than passive resistance, each `SQM40` internal potentiometer (`a–b–c` terminals) wires into a **DIN-rail 3-way isolated potentiometer-to-`0–10 VDC` signal transmitter**, providing noise-immune `0–10 VDC` angle feedback (`0°–90°`) to `AI0` and `AI1`.
* **First-Power & Bench Guarding Procedure:** Before full energization, each actuator is powered through a fused `120 VAC` bench supply (`~10 VA` expected draw), stroked across `4–20 mA` in `10%` increments with pinch guards installed, and calibrated against a digital protractor (`ACT-09`).

---

## 4. Interface with Other Subsystems

| Connected Subsystem | Direction | Communication / Wiring Method | Data / Signals Transferred |
|:---|:---|:---|:---|
| **Subsystem B** (Supervisory & PLC Control) | Bidirectional | S7-1200 Backplane (`SM 1232` & `CPU 1212C`) + Modbus TCP | **SW → ACT:** Target Air & Gas damper angles (`0.0°–90.0°`).<br>**ACT → SW:** Measured shaft angles (`°`), `FLT-ACT-MISMATCH`, and `FLT-ACT-OPENWIRE` bits. |
| **Subsystem D** (Blower & Safety Contactor) | Shared Power Interlock | `120 VAC` switched via shared `IEC 60204-1` Safety Contactor | Hardware E-Stop cuts `120 VAC` to both `SQM40` actuators and the A. O. Smith blower simultaneously. |
| **Subsystem E** (Sensor & Data Input) | Output to DAQ | S7-1200 `AI0` & `AI1` (`0–10 VDC`) | Continuous `[PHYSICAL]` Air and Gas damper position readings (`°`) timestamped at `>= 1 Hz`. |
| **Subsystem F** (Logging & Reporting) | Indirect via SW/DAQ | Logged via S7-1200 telemetry registers | Commanded vs. measured angles, settling times, and 10-run repeatability statistics (`V-08`). |

---

## 5. 3D Model of Custom Mechanical Components
* **Status Statement:** **Still in development.** Mechanical adapter/guarding CAD models (verifying `ASK33.1` bracket alignment between the sponsor intake assembly and `SQM40` housing, plus acrylic pinch guards over the rotating damper linkages) are still in development because exact physical clearance measurements on the sponsor-supplied intake assembly were not completed by the end of Capstone 1. Multi-view CAD drawings will be finalized during Gate 2 in Capstone 2.

---

## 6. Buildable Schematic

### 6.1 Actuator Command, Feedback & Safety Power Schematic (Conceptual / Gate 1 Draft)

```
  [120 VAC Breaker (5A)] 
         │
         ├───► [Safety Contactor K1 (NO Contacts)] ───┬───► Air SQM40.255R11 (L / N / PE)
         │            ▲                               └───► Gas SQM40.255R11 (L / N / PE)
         │            │ (24 VDC Coil via NC E-Stop)
         │     [Hardware E-Stop PB1 (NC)] ◄── +24 VDC (PS2)
         │
  === NFPA 70 PHYSICAL & GALVANIC ISOLATION BARRIER ===

  [S7-1200 SM 1232 AO]
     AQ0+ / AQ0-  ────( 4–20 mA Loop 1 )────► Air SQM40 Terminals (Y / M)
     AQ1+ / AQ1-  ────( 4–20 mA Loop 2 )────► Gas SQM40 Terminals (Y / M)

  [Air SQM40 Pot (a,b,c)] ───► [Pot-to-0-10V Transmitter TX1] ───( 0–10 VDC )───► S7-1200 AI0 / 2M
  [Gas SQM40 Pot (a,b,c)] ───► [Pot-to-0-10V Transmitter TX2] ───( 0–10 VDC )───► S7-1200 AI1 / 2M
```

* **Status Statement (Full Buildable Schematic):** **Still in development.** A complete CAD electrical schematic with exact terminal block numbers, wire gauges, ferrule labels, and verified `SQM40` internal terminal pinouts is still in development as final sponsor intake hardware measurements and Gate 1 pinout sign-off were not completed by the end of Capstone 1.

---

## 7. Printed Circuit Board Layout
* **Not Applicable:** Subsystem C uses DIN-rail industrial modules (`Siemens SM 1232` and isolated potentiometer transmitters) rather than a custom PCB, ensuring `NFPA 70` / `UL 508A` compliance and rapid maintainability.

---

## 8. Operational Flowchart

```mermaid
flowchart TD
    A([PLC Receives Target Air & Gas Angles]) --> B{Preconditions Met &<br/>E-Stop Closed? ACT-07}
    B -- No --> F1[Hold Outputs & Set Fault Bit]
    B -- Yes --> C{Targets Within Verified<br/>Travel Envelope? ACT-04}
    C -- No --> F2[Clamp / Reject Command & Log Violation]
    C -- Yes --> D[Scale Angles to 4–20 mA Counts on SM 1232 AQ0/AQ1]
    D --> E[Read AI0/AI1 Potentiometer Transmitters 0–10 VDC]
    E --> G{Feedback Within Valid<br/>0.2–10.2 V Span? ACT-07}
    G -- No Open/Short Pot --> F1
    G -- Yes --> H[Convert Voltage to Measured Degrees via Calibration ACT-09]
    H --> I{Error <= Tolerance Within<br/>25 s Stroke Timeout? ACT-05}
    I -- Timeout Exceeded --> F3[Raise FLT-ACT-MISMATCH & Route to Stop/Fault]
    I -- Settled --> J([Report Valid Measured Angles to Optimizer])
```

---

## 9. Bill of Materials (BOM) — Subsystem C

*Note: Confirm whether the sponsor-supplied intake assembly already includes the `ASK33.1` mounting bracket before ordering `BRK1`.*

| Schematic Ref | Component Description | Manufacturer | Manufacturer P/N | Distributor | Distributor P/N | Qty | Unit Price | Extended Price | Purchasing URL |
|:---|:---|:---|:---|:---|:---|---:|---:|---:|:---|
| **M1, M2** | Rotary Damper Actuator (`120 VAC`, `4–20 mA`, `25 s`, `10 mm` D-shaft, CCW, `135 Ω` feedback pot) | Siemens | SQM40.255R11 | SupplyHouse / HVAC Distributors | SQM40.255R11 | 2 | $672.00 | $1,344.00 | https://www.supplyhouse.com/Siemens-SQM40-255R11-Actuator-25-Sec-Timing-120V-4-20mA |
| **AO1** | SIMATIC S7-1200 SM 1232 Analog Output Module (2-Ch, `±10 V` / `0–20 mA`, 14-bit) | Siemens | 6ES7232-4HA30-0XB0 | Automation24 / DigiKey | 6ES7232-4HA30-0XB0 | 1 | $202.00 | $202.00 | https://www.automation24.com/analog-output-module-siemens-simatic-s7-1200-sm-1232-6es7232-4ha30-0xb0 |
| **TX1, TX2** | DIN-Rail Potentiometer-to-`0–10 VDC` Isolated Signal Conditioner (`24 VDC` powered) | Phoenix Contact | MINI MCR-SL-R-UI | DigiKey | 277-2142-ND | 2 | $118.00 | $236.00 | https://www.digikey.com/en/products/detail/phoenix-contact/2864095/1627051 |
| **BRK1** | Mounting Kit / Adapter Bracket (`SQM33`/`SQM40` to damper valve, if needed) | Siemens | ASK33.1 | SupplyHouse | ASK33.1 | 2 | $38.00 | $76.00 | https://www.supplyhouse.com/Siemens-ASK33-1-Mounting-Kit |
| **PB1** | 22 mm Mushroom Emergency Stop Push-Button (`1 NC + 1 NO`, Twist-to-Release) | Schneider Electric | XB4BS8442 | DigiKey | 2714-XB4BS8442-ND | 1 | $36.00 | $36.00 | https://www.digikey.com/en/products/detail/schneider-electric/XB4BS8442/5176389 |
| **K1** | Safety-Rated Power Contactor (`24 VDC` Coil, `3-Pole NO`, `120 VAC` load switching) | Schneider Electric | LC1D09BD | DigiKey | 2714-LC1D09BD-ND | 1 | $48.00 | $48.00 | https://www.digikey.com/en/products/detail/schneider-electric/LC1D09BD/5176651 |
| **CB1** | DIN-Rail Thermal-Magnetic Miniature Circuit Breaker (`1-Pole`, `5 A`, `120 VAC`) | Phoenix Contact | TMC 71B 05A | DigiKey | 277-17254-ND | 1 | $22.00 | $22.00 | https://www.digikey.com/en/products/detail/phoenix-contact/1019967/10293561 |
| **TOTAL** | **Subsystem C Estimated Total** | | | | | | | **$1,964.00** | |

---

## 10. Analysis of Crucial Design Decisions
1. **Replacing `SQM33.550A9` with Drop-In `SQM40.255R11` Actuators:** Attempting to reverse-engineer the proprietary Siemens LMV3 stepper/optical-encoder bus on the `SQM33` introduces major schedule risk (`Risk Register`) and still lacks an independent analog feedback signal for `ACT-06`. Switching to `SQM40.255R11` preserves the exact `10 mm` D-shaft and `ASK33.1` mounting geometry while providing industry-standard `4–20 mA` control and an internal feedback potentiometer.
2. **Resolution & Accuracy Analysis (`SS-02` Target $\pm 0.1^\circ$):** The `SM 1232` 14-bit DAC (`16,384` steps over `90°`) provides a command resolution of $90^\circ / 16384 \approx 0.0055^\circ$ per count, and the `CPU 1212C` 12-bit ADC (`4,096` steps over `90°`) provides a feedback resolution of $90^\circ / 4096 \approx 0.022^\circ$ per count—both well within the `0.1°` target (`SS-02`), leaving overall mechanical accuracy governed solely by `SQM40` gear backlash and potentiometer linearity (to be quantified across 10 runs in `V-08`).
3. **3-Way Isolated Potentiometer Transmitters (`TX1`, `TX2`):** Using dedicated isolated transmitters rather than a raw resistor divider across the `135 Ω` potentiometer avoids loading errors and prevents any `120 VAC` fault inside the actuator from reaching the S7-1200 analog inputs (`R-14`).

---

## 11. References
1. Siemens Building Technologies. *Actuators SQM40 / SQM41 Technical Instructions* (Document N7817).
2. Siemens AG. *SIMATIC S7-1200 Programmable Controller System Manual — SM 1232 Analog Output Specifications*.
3. National Fire Protection Association (NFPA). *NFPA 70: National Electrical Code* — Separation of Class 1 (`120 VAC`) and Class 2 (`24 VDC` / `4–20 mA`) circuits.
4. International Electrotechnical Commission (IEC). *IEC 60204-1: Safety of Machinery — Electrical Equipment of Machines* (Stop Category 0).
5. Lochinvar Corporation. *Hellcat Service Manual* (Docs 100343237 / 2000600598, Rev. C).
