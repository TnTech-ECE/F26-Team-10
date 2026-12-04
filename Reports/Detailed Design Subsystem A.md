# Detailed Design: Subsystem A — Operator Interface and Workflow
**Project:** Automated Combustion Commissioning and Optimization for the Lochinvar Hellcat Combustion System  
**Customer:** Lochinvar Corporation | **Supervisor:** Ben Putnam | **Instructor:** Christopher Johnson  
**Primary Owner:** Ethan Davenport  
**Course:** ECE 4961 Capstone Design 1  

---

## 1. Function of the Subsystem
Subsystem A provides the graphical user interface (UI) and guided operator workflow within the overall Automated Combustion Commissioning and Optimization prototype. Running locally on the Raspberry Pi supervisory computer, Subsystem A allows a field technician or student engineer to select the operating mode (`BENCH HARDWARE` or `SIMULATION/REPLAY`), verify physical safety preconditions before energizing equipment, start or immediately halt a test run, monitor live actuator/blower telemetry and simulated combustion values, inspect fault diagnostics, and execute the mandatory manual approval step (`R-17`) prior to exporting test records.

Within the broader two-tier control architecture (Raspberry Pi supervisory computer paired with a Siemens SIMATIC S7-1200 PLC), Subsystem A serves strictly as the human-machine interface layer. It has **no direct electrical connection** to 120 VAC blower/actuator power or 24 VDC field I/O; all physical commands, hardware interlocks, and emergency stops are isolated behind Subsystem B and the S7-1200 PLC.

---

## 2. Specifications and Constraints

### 2.1 Subsystem Specifications

| ID | Specification | Target / Verification Basis |
|:---|:---|:---|
| **UI-01** | The interface **shall** display the selected mode as `BENCH HARDWARE` or `SIMULATION/REPLAY`. | Persistent high-contrast header banner locked during active runs; verified by inspection (`V-01`). |
| **UI-02** | The interface **shall** require confirmation of the gas-isolated, burner-disabled test preconditions before each physical run. | Mandatory modal checklist (fuel disconnected, mechanical guards installed, hardware E-Stop released) logged prior to enabling `Start`. |
| **UI-03** | The interface **shall** provide a persistent stop control during a run. | Fixed red `STOP TEST` button accessible on all active screens (`R-08`), supplementing the physical hardware E-Stop (`V-04`). |
| **UI-04** | The interface **shall** display commanded and measured actuator positions and blower speed where available, with units and signal-source labels. | Real-time readouts for Air Damper (`°`), Gas Damper (`°`), and Blower Speed (`RPM`) with tracking delta ($\Delta$) and `[PHYSICAL]` source tags. |
| **UI-05** | The interface **shall** display stale or invalid data as invalid rather than retaining it as if current. | Telemetry older than `1.0 s` or flagged invalid by the S7-1200 immediately switches to `INVALID / STALE` (`R-07`, `V-05`, `V-06`). |
| **UI-06** | The interface **shall** identify every simulated or replayed sensor value. | All $\text{O}_2$ (`%`) and $\text{CO}$ (`ppm`) readouts display explicit `[SIMULATED - POT]`, `[SIMULATED - MODEL]`, or `[REPLAYED]` badges (`DA-04`). |
| **UI-07** | The interface **shall** require operator review before a candidate is marked accepted. | Enforces `R-17`: candidate settings remain `PENDING APPROVAL` until an operator explicitly clicks `APPROVE` or `REJECT`. |
| **UI-08** | The interface **shall** show fault cause, timestamp, and required recovery action when known. | Dedicated fault banner/modal showing fault code (e.g., `FLT-ESTOP`, `FLT-ACT-MISMATCH`, `FLT-TACH-LOSS`), timestamp, and recovery steps. |
| **UI-09** | The interface **shall** prevent the user from configuring limits outside the verified hardware envelope without an explicit engineering configuration change. | UI spinboxes enforce clamped bounds from the locked engineering envelope file (`envelope.json`). |
| **UI-10** | The interface **shall** support exporting a report and raw data in a documented format such as CSV and PDF/HTML. | One-click export generating timestamped `.csv` raw logs and `.pdf`/`.html` commissioning reports (`V-09`). |

### 2.2 Subsystem Constraints & Rationale
1. **Ethical & Professional Constraint — Honest Reporting & Human Oversight (IEEE Code of Ethics / `R-11`, `R-17`):** Because the prototype operates without gas or live flame (`R-09`), presenting simulated $\text{O}_2$/$\text{CO}$ values as live combustion proof would violate engineering ethics. Therefore, the UI must visually separate `[PHYSICAL]` measurements from `[SIMULATED]`/`[REPLAYED]` data and require manual technician approval (`UI-07`) before accepting any setting.
2. **Safety Standard Constraint — Independent Hardware Stop (`IEC 60204-1` / `R-08`):** A software touchscreen button alone cannot serve as an emergency stop due to potential OS or network latency. The touchscreen `STOP TEST` button (`UI-03`) is paired with a physical 22 mm mushroom NC Hardware E-Stop (`IEC 60204-1` Stop Category 0) mounted on the enclosure door.
3. **Socio-Economic & Usability Constraint — Technician Training & Automation Bias (`J1`, `J2`):** Field technicians risk over-relying on automated recommendations or facing steep learning curves with proprietary PLC software. Hosting a clean, plain-language Python GUI on a local touchscreen eliminates proprietary PLC programming tools during commissioning while displaying explicit fault explanations (`UI-08`).

---

## 3. Overview of Proposed Solution
Subsystem A is implemented as a responsive Python desktop/web-kiosk application (using `PySide6` or local `FastAPI` + Chromium kiosk mode) running on a **Raspberry Pi 4B/5** paired with a **7-inch HDMI capacitive touchscreen** mounted on the control cabinet door.

* **Precondition & Mode Lock (`UI-01`, `UI-02`):** Before starting a `BENCH HARDWARE` run, the UI blocks execution until the operator checks off physical safety items (gas isolated, blower guards secured, E-Stop reset) and the Raspberry Pi confirms an active Modbus TCP heartbeat with the Siemens S7-1200 PLC.
* **Live Telemetry & Source Tagging (`UI-04`–`UI-06`):** During execution across the 9 modulation points (`Table A.1`), the UI renders side-by-side gauges and trend plots showing `SQM40` Air/Gas damper angles (`°`), A. O. Smith blower speed (`RPM`), and simulated $\text{O}_2$ and CO levels, with color-coded source pills and automatic `STALE` masking if packet age exceeds `1.0 s`.
* **Approval & Export Gate (`UI-07`, `UI-10`):** At the end of a run (or after fault recovery), the UI transitions to the `Review` screen, summarizing baseline vs. optimized settings, known gas-free limitations, and one-click export to CSV and PDF/HTML.

---

## 4. Interface with Other Subsystems

| Connected Subsystem | Direction | Communication Method | Data / Signals Transferred |
|:---|:---|:---|:---|
| **Subsystem B** (Supervisory & Optimization Software) | Bidirectional | Local Python IPC / WebSocket (`localhost`) at `4 Hz` (`250 ms`) | **UI → SW:** Mode selection, profile config, precondition sign-off, Start/Stop/Reset requests, manual Approve/Reject.<br>**SW → UI:** State-machine state, candidate values, objective scores ($J$), fault codes, S7-1200 heartbeat status. |
| **Subsystem E** (Sensor, Simulation & Data-Input) | Input to UI | Local Python Telemetry Bus (`4 Hz`) | Timestamped values, units, validity flags, and source tags (`physical`, `simulated`, `replayed`) for Air/Gas angle (`°`), Blower speed (`RPM`), $\text{O}_2$ (`%`), and CO (`ppm`). |
| **Subsystem F** (Logging, Reporting & Validation) | Bidirectional | Local Python Function Calls / File System | **UI → LOG:** Operator ID, precondition confirmation timestamps, manual approval decision, export trigger.<br>**LOG → UI:** Generated report preview path and export confirmation status. |
| **Subsystems C & D** (Actuators & Blower via S7-1200) | Indirect / Isolated | No direct connection (isolated via Subsystem B & S7-1200 Ethernet) | Physical status displayed indirectly via Subsystem B; physical 22 mm E-Stop sits adjacent to UI screen. |

---

## 5. 3D Model of Custom Mechanical Components
* **Status Statement:** **Still in development.** The custom control-box front-panel cutout bezel/mounting plate for the 7-inch touchscreen and adjacent 22 mm mushroom Hardware E-Stop is still in development because final enclosure dimensions and exact connector/harness clearances from the sponsor-supplied hardware were not finalized by the end of Capstone 1. Final CAD views (`STEP`/drawings) will be completed in Capstone 2 once the control enclosure and actuator harnesses are physically measured.

---

## 6. Buildable Schematic
Subsystem A is a pure software and standard peripheral subsystem (Raspberry Pi 4B/5 powered via 5 VDC DIN-rail supply, connected via standard HDMI and USB cables to the 7-inch touchscreen). No custom discrete circuit schematic is required for Subsystem A itself.

* **Status Statement (Enclosure Door Wiring Layout):** **Still in development.** The physical panel-door wiring diagram showing the 5 VDC Raspberry Pi supply feed and adjacent 24 VDC NC Hardware E-Stop loop routing is still in development as final sponsor hardware interface details and enclosure terminal layouts were not completed by the end of Capstone 1.

---

## 7. Printed Circuit Board Layout
* **Not Applicable:** Subsystem A utilizes off-the-shelf computing and display hardware (Raspberry Pi 4B/5 and 7-inch HDMI touchscreen) and does not require a custom Printed Circuit Board (PCB).

---

## 8. Operational Flowchart

```mermaid
flowchart TD
    A([Start UI Application]) --> B[Load Profile & Hardware Envelope UI-09]
    B --> C[Select Mode: BENCH HARDWARE or SIMULATION/REPLAY UI-01]
    C --> D{Mode == BENCH HARDWARE?}
    D -- Yes --> E[Display Gas-Isolated & Guarding Precondition Checklist UI-02]
    E --> F{All Preconditions Confirmed & S7-1200 Online?}
    F -- No --> E
    F -- Yes --> G[Enable START Button]
    D -- No --> G
    G --> H[Operator Clicks START]
    H --> I[Display Live Telemetry, Source Badges & Persistent STOP UI-03..UI-06]
    I --> J{Persistent STOP Clicked or Fault Received?}
    J -- Yes --> K[Display Fault Cause, Timestamp & Recovery Steps UI-08]
    K --> L{Operator Acknowledges & Resets?}
    L -- No --> K
    L -- Yes --> M[Transition to Review Screen]
    J -- No --> N{Run Completed?}
    N -- No --> I
    N -- Yes --> M
    M --> O[Operator Reviews Results & Limitations: APPROVE or REJECT UI-07 / R-17]
    O --> P[Export CSV Raw Log & PDF/HTML Report UI-10]
    P --> Q([End Session])
```

---

## 9. Bill of Materials (BOM) — Subsystem A

*Note: Exact enclosure-mount touchscreen bezel hardware is still in development pending final control-box sizing in Capstone 2.*

| Schematic Ref | Component Description | Manufacturer | Manufacturer P/N | Distributor | Qty | Unit Price | Extended Price | Purchasing URL |
|:---|:---|:---|:---|:---|---:|---:|---:|:---|
| **U1** | Raspberry Pi 4 Model B (4 GB RAM) | Raspberry Pi | SC0194 | DigiKey | 1 | $100.00 | $100.00 | https://www.digikey.com/en/products/detail/raspberry-pi/SC0194/10258781 |
| **DISP1** | RASPBERRY PI TOUCH DISPLAY 2 | Raspberry Pi | 7inch HDMI LCD (C) | DigiKey | 1 | $60.00 | $60.00 | https://www.digikey.com/en/products/detail/raspberry-pi/SC1635/25323450?gclsrc=aw.ds&gad_source=1&gad_campaignid=20228387720&gbraid=0AAAAADrbLlj8TQnhfznLHpMHASdrBPRHs&gclid=Cj0KCQiAw8TYBhCLARIsAORGCx588oSPzXd0YCJ2OQrgvDpvd52PILFe07Klrf9xb04TJxFOuLUZqsUaAhypEALw_wcB |
| **MEM1** | 64 GB Industrial High-Endurance microSD Card | SanDisk | SDSQQNR-064G-GN6IA 28461906 | Amazon | 1 | $25.99 | $25.99 | https://www.amazon.com/SanDisk-Endurance-microSDXC-Adapter-Monitoring/dp/B07P3D6Y5B/ref=sr_1_3?dib=eyJ2IjoiMSJ9.CSqDHFJxPhMNRf7tWYcS7h1ofWjwg0r5dZghhfaZrm_iOCKRizNXDWXV-Pih32rJ2wyW5BkEEWP5xEaE8LYjCUybLtM4qCLR8uZMtj5FzeqnWcpEUCr8JeCWLsIm9Z7OeME0g9zjjEYZzFbqOO5re94D4MmaRXnsTE0tcamaiQN-AmIcRO8KshraLHJbk6gm5NuOgOxXHSpqEuIhmDgtH0_y1x6v9Nj1C7f60FmiaYk.lnP0-0RUIXeFrpKOo_0qiZyKZBI8lhowcKBaDtlU96A&dib_tag=se&keywords=64gb%2Bhigh%2Bendurance%2Bmicro%2Bsd%2Bcard&qid=1796357669&sr=8-3&th=1 |
| **PS1** | DIN-Rail 5 VDC, 3 A Power Supply (for Raspberry Pi) | MEAN WELL | HDR-30-5 | DigiKey | 1 | $15.40 | $15.40 | https://www.digikey.com/en/products/detail/mean-well-usa-inc/HDR-30-5/7703801?gclsrc=aw.ds&gad_source=1&gad_campaignid=20232005509&gbraid=0AAAAADrbLliFIoOMNFCOzonmhk94XFtbi&gclid=Cj0KCQiAw8TYBhCLARIsAORGCx4oeq_R8iyr4NmEoj5G3AIZrm6z_R53p4HDjn6-XmSqxxZ_F51__uYaAr05EALw_wcB |
| **TOTAL** | **Subsystem A Estimated Total** | | | | | | | **$201.39** | |

---

## 10. Analysis of Crucial Design Decisions
1. **Dedicated Touchscreen GUI vs. PLC HMI Panel:** A standard industrial PLC HMI (such as a Siemens SIMATIC Basic Panel) costs $450–$900 and requires proprietary WinCC screen engineering while offering limited support for custom PDF/HTML report formatting and deterministic CSV replay. Hosting Subsystem A on a Raspberry Pi 4 with a 7-inch HDMI touchscreen cuts cost by >65%, leverages standard Python UI libraries, and integrates directly with Subsystem B's optimization and Subsystem F's report generator.
2. **Mandatory Precondition Gate (`UI-02`) & Manual Approval Gate (`UI-07`):** Because the prototype runs gas-free (`R-09`), there is no flame safeguard verifying combustion quality. Requiring explicit checkbox confirmation of physical safety preconditions prior to starting and requiring human sign-off (`R-17`) before marking any candidate `ACCEPTED` directly mitigates automation bias (`J2`) and prevents unverified settings from being misconstrued as commissioned boiler parameters.
3. **Visual Separation of Simulated vs. Physical Data (`UI-05`, `UI-06`):** Enforcing `1.0 s` stale-data timeouts and explicit `[SIMULATED]`/`[REPLAYED]` badges prevents a technician from mistaking simulated potentiometer $\text{O}_2$/$\text{CO}$ readings for live flue-gas measurements.

---

## 11. References
1. Lochinvar Corporation. *Crest Condensing Boiler with Hellcat Combustion Technology & Hellcat Service Manual* (Docs 100343237 / 2000600598, Rev. C).
2. International Electrotechnical Commission (IEC). *IEC 60204-1: Safety of Machinery — Electrical Equipment of Machines — Part 1: General Requirements*.
3. American Society of Heating, Refrigerating and Air-Conditioning Engineers (ASHRAE). *ANSI/ASHRAE Standard 202: The Commissioning Process*.
4. Institute of Electrical and Electronics Engineers (IEEE). *IEEE Code of Ethics*.
5. Raspberry Pi Ltd. *Raspberry Pi 4 Model B Datasheet*.
