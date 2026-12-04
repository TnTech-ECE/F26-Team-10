# Detailed Design: Subsystem B — Supervisory Computer and Optimization Software
**Project:** Automated Combustion Commissioning and Optimization for the Lochinvar Hellcat Combustion System  
**Customer:** Lochinvar Corporation | **Supervisor:** Ben Putnam | **Instructor:** Christopher Johnson  
**Primary Owner:** Charles Lutz  
**Course:** ECE 4961 Capstone Design 1  

---

## 1. Function of the Subsystem
Subsystem B is the computational and decision-making core of the prototype. It coordinates the overall commissioning test sequence, enforces hard command and envelope bounds, executes the bounded local optimization algorithm, manages stabilization timing (`SW-06`), monitors communication watchdogs, and routes fault events to a deterministic safe state (`Stop/Fault`).

To satisfy industrial reliability requirements while preserving rapid algorithm development, Subsystem B employs a **two-tier control architecture**:
1. **Supervisory Compute Tier (Raspberry Pi 4B/5 — Python):** Executes the explicit finite state machine (`SW-01`), bounded local neighborhood search (`SW-03`), objective function scoring (`SW-04`), deterministic dataset replay (`SW-10`), and logging coordination.
2. **Deterministic Field Control Tier (Siemens SIMATIC S7-1200 CPU 1212C DC/DC/DC):** Executes deterministic scan-cycle I/O control, scales `4–20 mA` commands to the `SQM40` actuators, generates hardware PWM (`Q0.0`) for the blower, captures tachometer pulse periods via 100 kHz High-Speed Counter (`HSC1`), reads analog feedback (`AI0–AI3`), and monitors the hardware E-Stop interlock (`I0.1`).

---

## 2. Specifications and Constraints

### 2.1 Subsystem Specifications

| ID | Specification | Target / Verification Basis |
|:---|:---|:---|
| **SW-01** | The application **shall** implement an explicit state machine with `Initialization`, `Pre-Check`, `Ready`, `Baseline`, `Command`, `Stabilization`, `Measurement`, `Evaluation`, `Stop/Fault`, and `Review` states. | Deterministic state transitions; any critical fault or stop immediately enters `Stop/Fault` (`V-04`). |
| **SW-02** | The application **shall** validate all configuration values, units, bounds, and required fields before a run. | Schema validation blocks startup and logs clear errors if parameters are missing or out of bounds (`V-01`). |
| **SW-03** | The optimization routine **shall** search only within a finite, configured set of allowed candidate values. | Bounded local coordinate-pattern / Nelder-Mead search initialized from `Table A.1` ($\le 25$ evaluations per operating point; `SS-11`). |
| **SW-04** | The routine **shall** apply hard safety and validity constraints before comparing objective scores. | Hard guardrails reject out-of-bounds actuator/blower commands or $\text{CO} > \text{CO}_{\text{limit}}$ prior to computing $J$ (`V-02`). |
| **SW-05** | The routine **shall** not select a candidate when required measurements are missing, stale, implausible, or outside their configured valid range. | Rejects candidate or enters `Stop/Fault` if timestamp age $> 1.0\text{ s}$, value is `NaN`, or analog feedback falls outside valid span (`V-06`). |
| **SW-06** | The application **shall** use a configurable stabilization criterion and timeout. | Waits for actuator/blower settling within tolerance for `2.0 s` dwell; routes to `Stop/Fault` if `30 s` timeout expires (`V-04`). |
| **SW-07** | On a stop request, communication timeout, or invalid critical feedback, the application **shall** stop issuing new optimization commands and invoke the documented stop behavior. | Bidirectional `250 ms` heartbeat (`500 ms` watchdog timeout) zeroes blower PWM and holds `SQM40` positions on loss of comms (`V-04`, `V-05`). |
| **SW-08** | The application **shall not** autonomously change safety-critical factory controller settings. | Prototype operates strictly as an isolated auxiliary bench tool (`R-10`). |
| **SW-09** | The application **shall** separate measured physical values, simulated values, and replayed values in storage and reports. | Typed telemetry objects enforce `{value, unit, timestamp, source}` tags across all software modules (`DA-01`). |
| **SW-10** | The application **shall** support deterministic replay of a saved test dataset so that algorithm changes can be compared against identical inputs. | Replaying a saved CSV log with identical config reproduces exact candidate trajectories and decisions (`V-07`). |
| **SW-11** | The application **shall** log the objective-function version, configured constraints, software version, and candidate sequence. | Git SHA, config hash, and objective weights written to run log (`R-12`). |
| **SW-12** | The application **shall** be tested with unit tests for limit enforcement, timeouts, missing data, invalid sensor values, and stop behavior before physical motion tests. | Automated `pytest` suite passing 100% before powered bench integration. |

### 2.2 Subsystem Constraints & Rationale
1. **Safety & Machinery Standard Constraint (`IEC 60204-1` / `R-06`–`R-08`):** Industrial actuators and a `7,300 RPM` blower cannot rely on non-deterministic Linux user-space scheduling for safety interlocks. Offloading real-time I/O and watchdog fault handling to the **Siemens S7-1200 PLC** guarantees deterministic safe-state execution even if the Raspberry Pi software hangs.
2. **Feasibility & Test-Time Constraint (`C1`):** An exhaustive 3-variable, 10-level grid search ($1,000$ candidates/point $\times 9$ points $= 9,000$ candidates) at `30 s` settling per step would require ~75 hours. Starting from Sponsor `Table A.1` and restricting search to a bounded local neighborhood ($\le 25$ evaluations/point) reduces total test duration to a practical bench window while targeting a $\ge 20\%$ time savings over manual tuning (`SS-07`).
3. **Ethical & Scope Constraint (`R-09`, `R-11`):** Because no gas is burned, optimization logic must explicitly prohibit claiming live combustion certification and enforce `CO` ceilings and hardware bounds at all times.

---

## 3. Overview of Proposed Solution

### 3.1 Two-Tier Software & PLC Execution Architecture
* **Raspberry Pi Supervisory Application (Python 3.11+):**
  * **State Machine (`state_machine.py`):** Governs transitions across all 10 states (`SW-01`). Any `Stop` signal, S7-1200 fault bit, or stabilization timeout routes immediately to `Stop/Fault`.
  * **Bounded Local Optimizer (`optimizer.py`):** Initializes at the piecewise-linear interpolation of **Sponsor Table A.1** for each modulation point (`1–9`) and performs a bounded coordinate-pattern search within $\pm \Delta \theta_{\text{air}}, \pm \Delta \theta_{\text{gas}}, \pm \Delta \text{RPM}$.
  * **Objective Function:** Minimizes the weighted multi-objective cost:

$$J = w_{\text{O}_2}\left(\text{O}_2 - \text{O}_{2,\text{target}}\right)^2 + w_{\text{CO}}\,\max\left(0, \text{CO} - \text{CO}_{\text{limit}}\right)^2 + w_{\text{move}}\left\|\mathbf{u}_k - \mathbf{u}_{k-1}\right\|_2^2$$

  where $\text{O}_{2,\text{target}} \approx 3.0\%$ (~15% excess air reference), $\text{CO}_{\text{limit}}$ is enforced as a hard rejection boundary (`SW-04`), and $w_{\text{move}}$ penalizes excessive actuator travel.
* **Siemens SIMATIC S7-1200 PLC Program (TIA Portal / Ladder & SCL):**
  * Hosts a **Modbus TCP Server (`MB_SERVER`)** over onboard Ethernet (`PN/IE`), exchanging a 16-word Holding Register map (`Commands`, `Setpoints`, `Heartbeat`) and 16-word Input Register map (`Measured Angles`, `Tach RPM`, `O2/CO Pot Voltages`, `Fault Word`) every `250 ms`.
  * Executes hardware-level range clamping (`LIMIT` blocks) on `AQ0`, `AQ1`, and `Q0.0` PWM duty cycle as a secondary defense-in-depth barrier beneath the Raspberry Pi's software checks.

---

## 4. Interface with Other Subsystems

| Connected Subsystem | Direction | Communication Method | Data / Signals Transferred |
|:---|:---|:---|:---|
| **Subsystem A** (Operator Interface) | Bidirectional | Local Python IPC / WebSocket (`4 Hz`) | Receives Start/Stop/Reset, mode, config, and manual approval; sends state, scores, and fault diagnostics. |
| **Subsystem C** (Actuator Interface via S7-1200) | Bidirectional | Ethernet Modbus TCP (`Pi ↔ S7-1200`) → `4–20 mA` AO / `0–10 VDC` AI | Sends target Air/Gas angles (`0.0°–90.0°`); reads measured potentiometer angles (`°`) and mismatch/open-wire fault bits. |
| **Subsystem D** (Blower Interface via S7-1200) | Bidirectional | Ethernet Modbus TCP (`Pi ↔ S7-1200`) → `Q0.0` PWM / `HSC1` | Sends target blower speed (`RPM` / duty `%`); reads measured tach `RPM` and `FLT-TACH-LOSS` flag. |
| **Subsystem E** (Sensor, Simulation & Replay) | Input to SW | Python `DataProvider` API & S7-1200 `AI2`/`AI3` | Receives unified `{value, unit, timestamp, source}` packets for physical feedback, pot-simulated $\text{O}_2$/$\text{CO}$, or CSV replay rows. |
| **Subsystem F** (Logging & Reporting) | Output from SW | Thread-Safe Python `RunLogger` API | Streams configuration hashes, state transitions, candidate evaluations, objective scores, and fault triggers. |

---

## 5. 3D Model of Custom Mechanical Components
* **Not Applicable:** Subsystem B consists of software modules running on the Raspberry Pi and Siemens S7-1200 PLC. Physical DIN-rail mounting and control-enclosure layout are addressed in the enclosure/wiring documentation (see Status Statement in Section 6).

---

## 6. Buildable Schematic
Subsystem B communicates over a standard shielded Cat6 Ethernet patch cable between the Raspberry Pi 4B/5 RJ45 port and the Siemens S7-1200 CPU 1212C (`X1 P1`) PROFINET/Ethernet port, with both devices powered from the 24 VDC / 5 VDC DIN-rail supplies.

* **Status Statement (Full Control-Box Interconnect Schematic):** **Still in development.** The complete point-to-point enclosure interconnect diagram (combining the S7-1200 CPU 1212C, SM 1232, SM 1231, 24 VDC PSU, and safety contactor coil wiring) is still in development because exact sponsor actuator/blower connector pinouts and final terminal assignments were not finalized by the end of Capstone 1.

---

## 7. Printed Circuit Board Layout
* **Not Applicable:** Subsystem B uses commercial off-the-shelf industrial PLC hardware (Siemens SIMATIC S7-1200) and a Raspberry Pi 4B/5, eliminating custom PCB fabrication for the core controller.

---

## 8. Operational Flowchart

```mermaid
flowchart TD
    A([Start]) --> B{Load & Validate Config<br/>& S7-1200 Heartbeat? SW-02 / R-18}
    B -- Fail / Timeout --> SF[Stop/Fault State<br/>Zero Blower PWM, Hold Actuators, Log Fault]
    B -- Pass --> C[Baseline State: Record Initial Positions & RPM]
    C --> D[Command State: Generate Bounded Candidate<br/>from Table A.1 Local Search SW-03]
    D --> E{Within Hard Bounds &<br/>No Stop Request? R-06}
    E -- Out of Bounds --> H[Reject Candidate & Log Violation]
    E -- Stop / E-Stop --> SF
    E -- Valid --> F[Send Setpoints to S7-1200 via Modbus TCP]
    F --> G[Stabilization State: Wait for Settling<br/>Within SW-06 Timeout 30 s]
    G -- Timeout / Fault / Stop --> SF
    G -- Stabilized --> I[Measurement State: Acquire Physical &<br/>Source-Tagged O2/CO Data SW-09]
    I --> J{Data Fresh, Valid &<br/>CO <= CO_limit? SW-04 / SW-05}
    J -- Critical / Stale Fault --> SF
    J -- CO Limit Exceeded --> H
    J -- Valid --> K[Evaluation State: Compute Objective Score J & Log]
    H --> L{More Candidates in Budget<br/>& No Stop? SS-11}
    K --> L
    L -- Yes --> D
    L -- No --> M[Review State: Present Best Candidate<br/>for Manual Approval R-17]
    M --> N([End])
    SF -. Operator Fault Review & Reset .-> A
```

---

## 9. Bill of Materials (BOM) — Subsystem B

*Note: TIA Portal STEP 7 Basic license is assumed available via Tennessee Tech University ECE/ME automation lab resources; if unavailable, a student/educational license will be added in Capstone 2.*

| Schematic Ref | Component Description | Manufacturer | Manufacturer P/N | Distributor | Qty | Unit Price | Extended Price | Purchasing URL |
|:---|:---|:---|:---|:---|---:|---:|---:|:---|
| **PLC1** | SIMATIC S7-1200 G2 CPU 1212C DC/DC/DC (8 DI, 6 DO transistor/PWM, 2 AI `0–10 V`, Ethernet) | Siemens | 6ES72121AG500XB0 | Digikey | 1 | $451.10 | $451.10 | https://www.digikey.com/en/products/detail/siemens/6ES72121AG500XB0/26517293 |
| **PS2** | DIN-Rail 24 VDC, 5 A (120 W) Industrial Power Supply (PLC, Sensors & Safety Relay) | MEAN WELL | NDR-120-24 | DigiKey | 1 | $30.00 | $30.00 | https://www.digikey.com/en/products/detail/mean-well-usa-inc/NDR-120-24/7705220?gclsrc=aw.ds&gad_source=1&gad_campaignid=20232005509&gbraid=0AAAAADrbLliFIoOMNFCOzonmhk94XFtbi&gclid=Cj0KCQiAw8TYBhCLARIsAORGCx5GVJCLfbmQzVtUyRyFPqRPPQqik29eWJoVJzz8EBhoZrqC3HRla70aAnwHEALw_wcB |
| **ETH1** | Shielded Cat6 Ethernet Patch Cable (1 m, Raspberry Pi to S7-1200) | C2G | C2G 00861 | Amazon | 1 | $6.95 | $6.95 | https://www.amazon.com/C2G-00861-Snagless-Shielded-Network/dp/B00ER7N52M/ref=sr_1_5?crid=2QDBA1EYRKYAI&dib=eyJ2IjoiMSJ9.0zJvH-7rUAo0fzI9_PCNwXuirYQK2USXxpQxbQjkya-zglruiA-c3tzW6qf1GQAkq23yL8phMzYf3DZnmlug6ZgBcxMo9eoabdIvTy8-5NTIia0LFyhoQeR2R191wW9urSIBINaZPBfbRrESKSYgEt3LCT4fe1pIjhT1alvSVcQ5wpDirr6ZlKUVINiiOYZdHFrENmLC32-kUT0PCJBbBWnYak__CxtMvs_UHz0M4JsgPEC-NzMWVGUbWtUFsv9vuW_k8lO3hr9iNeobQuZzTOZAldBD5qiyvhhQ-_3dupE.d7iZtE2gAxX3xDzqGP_umqH_m0pFpVR2Oe54x_3vZxU&dib_tag=se&keywords=Shielded%2BCat6%2BEthernet%2BPatch%2BCable&qid=1796359381&refinements=p_n_g-1003316711111%3A23949368011&rnid=23949337011&s=electronics&sprefix=shielded%2Bcat6%2Bethernet%2Bpatch%2Bcable%2Celectronics%2C137&sr=1-5&th=1 |
| **RAIL1** | 35 mm Slotted Steel DIN Rail (10 in length) | WAGO Corporation | 210-112 | DigiKey | 2 | $2.41 | $4.82 | https://www.digikey.com/en/products/detail/wago-corporation/210-112/27691821?s=N4IgjCBcoLQBxVAYygMwIYBsDOBTANCAPZQDaIATAJwAsAbCALoC%2BzhFZIAIgJYB2AAgBK6HpibMgA |
| **TOTAL** | **Subsystem B Estimated Total** | | | | | | | **$492.87** | |

---

## 10. Analysis of Crucial Design Decisions
1. **Raspberry Pi + Siemens S7-1200 Dual-Tier Architecture vs. Single-Board Computer Only:** Running Python directly on a Raspberry Pi with raw GPIO is non-deterministic under Linux scheduling and lacks industrial `4–20 mA` / `24 VDC` noise immunity. Pairing the Pi with the **Siemens S7-1200 CPU 1212C DC/DC/DC** isolates real-time hardware PWM, 100 kHz tachometer pulse counting, and analog clamping inside an industrial PLC while keeping Python optimization and UI code modular and easy to test (`SW-12`).
2. **Bounded Local Neighborhood Search vs. Exhaustive Grid Search (`C1`):** Evaluating a 3D grid of $10 \times 10 \times 10 = 1,000$ candidates per operating point across 9 points takes ~75 hours at `30 s` settling per candidate. Initializing at Sponsor `Table A.1` and running a bounded coordinate-pattern search ($\le 25$ evaluations/point) reduces a full 9-point benchmark run to ~15–20 minutes on the bench, directly supporting the $\ge 20\%$ commissioning time reduction target (`SS-07`).
3. **Bidirectional Watchdog & Secondary PLC Clamping (`SW-04`, `SW-07`):** Implementing `LIMIT` bounds inside the S7-1200 ladder logic ensures that even a software bug on the Raspberry Pi cannot command an actuator or blower outside verified mechanical/electrical limits, while the `500 ms` Modbus TCP watchdog automatically halts motion upon communication loss (`V-05`).

---

## 11. References
1. Siemens AG. *SIMATIC S7-1200 Programmable Controller System Manual* (Doc. A5E02486680-AP).
2. Lochinvar Corporation. *Hellcat Service Manual* (Docs 100343237 / 2000600598, Rev. C) & Sponsor Operating Curve Table (`Table A.1`).
3. Nocedal, J., & Wright, S. J. *Numerical Optimization* (2nd ed., Springer) — Coordinate-pattern and derivative-free local search methods.
4. U.S. Department of Energy (DOE). *Improving Process Heating System Performance: A Sourcebook for Industry* — Excess air, $\text{O}_2$, and $\text{CO}$ combustion relationships.
5. International Electrotechnical Commission (IEC). *IEC 60204-1: Safety of Machinery — Electrical Equipment of Machines*.
