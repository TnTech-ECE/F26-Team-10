# Detailed Design: Subsystem A — Operator Interface and Workflow
**Project:** Automated Combustion Commissioning and Optimization for the Lochinvar Hellcat Combustion System  
**Primary Owner:** Ethan Davenport  
**Hardware Platform:** Raspberry Pi 4B/5 (Supervisory Compute) + 7" Local HDMI Touchscreen  
**Operating Modes:** `BENCH HARDWARE` | `SIMULATION/REPLAY`  

---

## 1. Subsystem Function & Architectural Role
Subsystem A provides the graphical operator interface (UI) and guided test workflow running on the Raspberry Pi supervisory computer. It enables field technicians and project engineers to configure commissioning runs, confirm safety preconditions, monitor live hardware/simulated telemetry, trigger an immediate software stop, review candidate optimization results, and perform mandatory manual approval (`R-17`) before any setting is accepted.

Subsystem A has **zero direct electrical connection** to 120 VAC blower/actuator power or 24 VDC field I/O; all physical control commands and hardware interlocks pass through Subsystem B and the **Siemens SIMATIC S7-1200 PLC**.

---

## 2. Inputs, Outputs, and Interfaces

### 2.1 Inputs
* **Operator Actions:** Mode selection (`BENCH HARDWARE` vs. `SIMULATION/REPLAY`), test profile selection, precondition checklist confirmations, Start/Stop commands, fault reset acknowledgments, and final candidate Accept/Reject sign-off.
* **Supervisory Telemetry (from Subsystem B):** Current state-machine state (`Initialization`, `Baseline`, `Optimization`, `Stabilization`, `Measurement`, `Evaluation`, `Stop/Fault`, `Review`), live actuator positions (`0°–90°`), blower speed (`RPM`), simulated/replayed $\text{O}_2$ and $\text{CO}$ values, validity/freshness flags, objective scores, and fault diagnostics.
* **Configuration & Envelope Bounds:** Verified hardware limits (`0°–90°` damper travel, verified blower RPM bounds, $\text{CO}_{\text{limit}}$, $\text{O}_{2,\text{target}}$) loaded from versioned JSON/YAML configuration files.

### 2.2 Outputs
* **Workflow Requests (to Subsystem B):** Run initialization, test start, persistent software stop request, fault reset request, and manual candidate approval/rejection decisions.
* **Visual Status & Alerts:** Real-time dashboard displaying commanded vs. measured values, signal-source badges (`[PHYSICAL]`, `[SIMULATED]`, `[REPLAYED]`), hardware E-Stop status, and plain-language fault recovery prompts.
* **Export Requests (to Subsystem F):** User-triggered generation and export of time-series CSV logs and formatted PDF/HTML/Markdown commissioning reports.

### 2.3 Interfaces
* **Internal IPC / Local API:** Python local API (e.g., WebSocket/REST or in-process event queue) linking the UI frontend to the Subsystem B state machine on the Raspberry Pi.
* **Operator Peripherals:** Local 7" touchscreen display and USB keyboard/mouse mounted on the control enclosure door.
* **Physical Isolation Boundary:** Strictly isolated from 120 VAC and 24 VDC field circuits; a physical 22 mm mushroom **Hardware E-Stop** (`IEC 60204-1` Stop Category 0) is mounted adjacent to the screen to cut 120 VAC actuator/blower power independently of the UI.

---

## 3. Atomic Specifications

| ID | Specification | Detailed Implementation & Verification Basis |
|:---|:---|:---|
| **UI-01** | The interface **shall** display the selected mode as `BENCH HARDWARE` or `SIMULATION/REPLAY`. | Persistent high-contrast header banner locked once a run starts; mode switching inhibited while active. |
| **UI-02** | The interface **shall** require confirmation of the gas-isolated, burner-disabled test preconditions before each physical run. | Interactive pre-run checklist modal requiring explicit operator sign-off (gas supply disconnected, mechanical guards installed, E-Stop released) logged to `Subsystem F` before `Ready` state is enabled. |
| **UI-03** | The interface **shall** provide a persistent stop control during a run. | Fixed red `STOP TEST` button visible on all active screens (`R-08`), complementing the physical hardware E-Stop. |
| **UI-04** | The interface **shall** display commanded and measured actuator positions and blower speed where available, with units and signal-source labels. | Side-by-side numeric readouts for Air Damper (`°`), Gas Damper (`°`), and Blower Speed (`RPM`) with tracking error (`Δ`) and `[PHYSICAL]` tags. |
| **UI-05** | The interface **shall** display stale or invalid data as invalid rather than retaining it as if current. | Fields exceeding freshness threshold (`> 1.0 s`) or failing S7-1200 range checks immediately turn amber/red and display `INVALID / STALE` (`R-07`). |
| **UI-06** | The interface **shall** identify every simulated or replayed sensor value. | All $\text{O}_2$ (`%`), $\text{CO}$ (`ppm`), and secondary process channels display explicit `[SIMULATED - POT]` or `[REPLAYED]` badges (`DA-01`, `DA-04`). |
| **UI-07** | The interface **shall** require operator review before a candidate is marked accepted. | Enforces `R-17`: candidate settings remain `PENDING APPROVAL` until an authenticated technician reviews the summary table and clicks `APPROVE` or `REJECT`. |
| **UI-08** | The interface **shall** show fault cause, timestamp, and required recovery action when known. | Dedicated Fault Banner / Modal displaying fault code (e.g., `FLT-ESTOP`, `FLT-ACT-MISMATCH`, `FLT-TACH-LOSS`, `FLT-STAB-TIMEOUT`), ISO-8601 timestamp, and step-by-step recovery checklist. |
| **UI-09** | The interface **shall** prevent the user from configuring limits outside the verified hardware envelope without an explicit engineering configuration change. | UI input spinboxes clamp entries to the locked engineering envelope (`envelope.json`); modifying master limits requires elevated engineering file access. |
| **UI-10** | The interface **shall** support exporting a report and raw data in a documented format such as CSV and PDF/HTML. | One-click export button writing timestamped `.csv` raw logs and `.pdf`/`.html` commissioning summary reports to local storage or USB drive. |

---

## 4. Major Functional Sequence & Screen Flow

```mermaid
flowchart LR
    S1[1. Mode & Profile Load] --> S2[2. Precondition Checklist UI-02]
    S2 --> S3[3. S7-1200 Self-Check]
    S3 --> S4[4. Ready / Start Run]
    S4 --> S5[5. Live Monitoring & Persistent Stop UI-03]
    S5 --> S6[6. Fault Review or Run Complete]
    S6 --> S7[7. Manual Approval Gate UI-07 / R-17]
    S7 --> S8[8. Export CSV & Report UI-10]
```

1. **Profile & Mode Selection:** Operator selects `BENCH HARDWARE` or `SIMULATION/REPLAY` and loads the 9-point commissioning table (`Table A.1`).
2. **Precondition Gate (`UI-02`):** Operator confirms gas isolation, mechanical blower/actuator guarding, and S7-1200 E-Stop readiness.
3. **Self-Check & Start:** UI verifies live Modbus TCP / Snap7 heartbeat with the Siemens S7-1200 before enabling `START`.
4. **Live Execution (`UI-03`–`UI-06`):** Displays real-time progress across modulation points (`1–9`), actuator position tracking, blower RPM, and simulated $\text{O}_2$/$\text{CO}$ potentiometer/model values.
5. **Review & Manual Sign-Off (`UI-07`):** Upon completion (or fault recovery), the operator inspects optimal candidate settings, warnings, and limitations before approving and exporting records (`UI-10`).
