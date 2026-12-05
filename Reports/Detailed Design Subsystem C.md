# Detailed Design: Subsystem C — Actuator Command and Feedback Interface
**Project:** Automated Combustion Commissioning and Optimization for the Lochinvar Hellcat Combustion System  
**Customer:** Lochinvar Corporation | **Supervisor:** Ben Putnam | **Instructor:** Christopher Johnson  
**Subsystem Lead:** Daniel Craig  
**Course:** ECE 4961 Capstone Design 1  

---

## 1. Function of the Subsystem
Subsystem C provides verified, independently addressable proportional command and continuous position feedback paths for both the **Air Damper Actuator** and **Gas Damper Actuator** mounted on the Lochinvar/A. O. Smith intake assembly (`P/N 100303976` / `1001303976`).

During Midterm review, it was identified that the stock `SQM33.550A9` stepper actuators require a proprietary Siemens LMV2/LMV3 controller bus and provide only endpoint switches rather than continuous analog angle feedback—preventing verification of `SS-02` ($\pm 0.1^\circ$) and `ACT-05` (position mismatch). To resolve this while maintaining exact mechanical compatibility with the Hellcat intake housing, Subsystem C replaces the two stepper actuators with drop-in **Siemens SQM40.255R11** (or `SQM40.244R11`) PLC-controlled rotary actuators driven by a **Siemens S7-1200 SM 1232 Analog Output Module (`4–20 mA`)** and monitored via the **S7-1200 CPU 1212C** analog inputs (`AI0`, `AI1`).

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

![Subsystem_C_Flowchart](Detailed_Design_Images/Subsystem_C_Flowchart.jpg)

---

## 9. Bill of Materials (BOM) — Subsystem C


| Schematic Ref | Component Description | Manufacturer | Manufacturer P/N | Distributor | Qty | Unit Price | Extended Price | Purchasing URL |
|:---|:---|:---|:---|:---|---:|---:|---:|:---|
| **M1, M2** | Rotary Damper Actuator (`120 VAC`, `4–20 mA`, `25 s`, `10 mm` D-shaft, CCW, `135 Ω` feedback pot) | Siemens | SQM40.255R11 | SupplyHouse / HVAC Distributors | 2 | $626.14 | $1,252.28 | https://shoprelevant.com/siemens-sqm40-255r11-control-valve-actuator-346862?srsltid=AY6E961rdb-k4S6f7YX3raz2MjfGxJ0WWzd83cWUJQOnaFUHq6q9JM68 |
| **AO1** | SIMATIC S7-1200 SM 1232 Analog Output Module (2-Ch, `±10 V` / `0–20 mA`, 14-bit) | Siemens | 6ES7232-4HD50-0XB | DigiKey | 1 | $241.50 | $241.50 | https://www.digikey.com/en/products/detail/siemens/6ES72324HD500XB0/26517294?s=N4IgTCBcDaIGwFEDKB2MBmMBaALACQBEBWABixIA0AhEAXQF8g |
| **PB1** | Emergency Stop Switch DPST-NO/NC Panel Mount, Front | IDEC | HW1B-V4F11-R | DigiKey | 1 | $56.39 | $56.39 | https://www.digikey.com/en/products/detail/idec/HW1B-V4F11-R/18702832?s=N4IgTCBcDa5gtvABAUwM4BcD2AHEBdAXyA |
| **K1** | Safety-Rated Power Contactor (`24 VDC` Coil, `3-Pole NO`, `120 VAC` load switching) | Schneider Electric | LC1D09BD | DigiKey | 1 | $128.43 | $128.43 | https://www.digikey.com/en/products/detail/schneider-electric/LC1D09BD/22023323?s=N4IgTCBcDaIDIGECMARADATgEIpAXQF8g |
| **CB1** | DIN-Rail Thermal-Magnetic Miniature Circuit Breaker (`1-Pole`, `5 A`, `120 VAC`) | Phoenix Contact | 1019912 | DigiKey | 1 | $17.26 | $17.26 | https://www.digikey.com/en/products/detail/phoenix-contact/1019912/9656026?s=N4IgTCBcDaICoFkDCACA7ARgEIoAwFYBBEAXQF8g |
| **TOTAL** | **Subsystem C Estimated Total** | | | | | | **$1,695.86** | |

---

## 10. Analysis of Crucial Design Decisions
1. **Replacing `SQM33.550A9` with Drop-In `SQM40.255R11` Actuators:** Attempting to reverse-engineer the proprietary Siemens LMV3 stepper/optical-encoder bus on the `SQM33` introduces major schedule risk (`Risk Register`) and still lacks an independent analog feedback signal for `ACT-06`. Switching to `SQM40.255R11` preserves the exact `10 mm` D-shaft and `ASK33.1` mounting geometry while providing industry-standard `4–20 mA` control and an internal feedback potentiometer.
2. **Resolution & Accuracy Analysis (`SS-02` Target $\pm 0.1^\circ$):** The `SM 1232` 14-bit DAC (`16,384` steps over `90°`) provides a command resolution of $90^\circ / 16384 \approx 0.0055^\circ$ per count, and the `CPU 1212C` 12-bit ADC (`4,096` steps over `90°`) provides a feedback resolution of $90^\circ / 4096 \approx 0.022^\circ$ per count—both well within the `0.1°` target (`SS-02`), leaving overall mechanical accuracy governed solely by `SQM40` gear backlash and potentiometer linearity (to be quantified across 10 runs in `V-08`).

---

## 11. References
1. Siemens Building Technologies. *Actuators SQM40 / SQM41 Technical Instructions* (Document N7817).
2. Siemens AG. *SIMATIC S7-1200 Programmable Controller System Manual — SM 1232 Analog Output Specifications*.
3. National Fire Protection Association (NFPA). *NFPA 70: National Electrical Code* — Separation of Class 1 (`120 VAC`) and Class 2 (`24 VDC` / `4–20 mA`) circuits.
4. International Electrotechnical Commission (IEC). *IEC 60204-1: Safety of Machinery — Electrical Equipment of Machines* (Stop Category 0).
5. Lochinvar Corporation. *Hellcat Service Manual* (Docs 100343237 / 2000600598, Rev. C).
