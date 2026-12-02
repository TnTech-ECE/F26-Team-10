# Detailed Design: Subsystem F — Data Logging, Reporting, and Validation
**Project:** Automated Combustion Commissioning and Optimization for the Lochinvar Hellcat Combustion System  
**Customer:** Lochinvar Corporation | **Supervisor:** Ben Putnam | **Instructor:** Christopher Johnson  
**Primary Owner:** Ethan Davenport (with Alex Marquez for Validation Metrics)  
**Course:** ECE 4961 Capstone Design 1  

---

## 1. Function of the Subsystem
Subsystem F preserves a complete, auditable, tamper-evident record of every commissioning run and automates the generation of commissioning-style summary reports and statistical validation metrics.

Operating on the Raspberry Pi supervisory computer, Subsystem F records run metadata, software/configuration versions, precondition confirmations (`UI-02`), S7-1200 physical telemetry (`SQM40` angles and A. O. Smith blower speed), source-tagged simulated/replayed $\text{O}_2$ and $\text{CO}$ inputs, candidate evaluation histories, objective scores ($J$), fault events, and manual operator approvals (`R-17`). It also executes statistical repeatability calculations across $\ge 10$ bench runs (`V-08`) and workflow duration comparisons (`V-10`) against a documented manual baseline.

---

## 2. Specifications and Constraints

### 2.1 Subsystem Specifications

| ID | Specification | Target / Verification Basis |
|:---|:---|:---|
| **LOG-01** | Every run **shall** receive a unique test identifier. | Auto-generated ID (`HC-YYYYMMDD-HHMMSS-<4hex>`) created at `Initialization` (`R-12`). |
| **LOG-02** | The log **shall** contain timestamps, commands, available feedback, data-source labels, candidate scores, accept/reject decisions, and faults. | Structured RFC-4180 `.csv` log recorded at `>= 1 Hz` (`SS-04`) plus append-only `.jsonl` event audit log. |
| **LOG-03** | The report **shall** list the configured limits and the source used to establish them. | Dedicated *Operating Envelope & Constraint Sources* table citing Lochinvar Hellcat manual, `Table A.1`, `SQM40` datasheet, and blower limits (`R-13`). |
| **LOG-04** | The report **shall** state whether data were physical, simulated, or replayed. | Per-channel source table and summary banner distinguishing `[PHYSICAL]` S7-1200 measurements from `[SIMULATED]`/`[REPLAYED]` channels (`DA-04`). |
| **LOG-05** | The report **shall** include a limitations section and **shall not** label a gas-free test as a successful combustion commissioning. | Mandatory **Scope & Limitations** section explicitly disclosing gas-free bench boundaries (`R-09`, `R-11`). |
| **LOG-06** | Raw data **shall** be retained in a format that can be independently analyzed. | Self-contained `.csv` files with units in column headers (`e.g., air_damper_fb_deg`, `blower_fb_rpm`) for external Python/MATLAB/Excel analysis. |
| **LOG-07** | The team **shall** compare manual-baseline and automated workflow time, command/feedback tracking error, repeated-run variation, data completeness, and fault-response behavior. | Automated validation script computes $\ge 10$-run mean ($\mu$) and standard deviation ($\sigma$) (`V-08`) and manual vs. automated execution time in seconds (`V-10`, targeting $\ge 20\%$ reduction under `SS-07`). |
| **LOG-08** | Acceptance thresholds **shall** be agreed with the project supervisor before final testing and documented in the test plan. | Loaded from `acceptance_criteria.json` and printed in every report header (`SS-02`, `SS-03`, `SS-06`, `SS-11`). |
| **LOG-09** | The logger **shall** preserve fault records when a run stops unexpectedly. | Unbuffered line writes with immediate `fsync()` on every state change or S7-1200/E-Stop fault trigger (`V-04`, `V-05`). |
| **LOG-10** | The software **shall not** silently overwrite prior test results. | Unique directory per `test_id` opened with exclusive write-once flags (`os.O_CREAT | os.O_EXCL`). |

### 2.2 Subsystem Constraints & Rationale
1. **Commissioning Documentation Standard (`ASHRAE Standard 202` / `H2`, `H3`):** To ensure generated records align with industry commissioning practices, report structure, issue/fault tracking, precondition checklists, and sign-off blocks follow **ASHRAE Standard 202** and are audited against a required-field checklist in verification test **`V-09`**.
2. **Ethical & Regulatory Non-Misrepresentation (`IEEE Code of Ethics` / `R-11`, `LOG-05`):** Claiming fuel savings, emissions reductions, or commercial boiler readiness from a gas-free prototype is strictly prohibited. Reports must prominently display a gas-free limitations block and prohibit unsupported financial or combustion claims (`J2`).
3. **Statistical Repeatability Requirement (`Detailed Design Review` / `SS-06`, `V-08`):** Three repetitions are insufficient to establish variance. Subsystem F's validation analyzer requires **$\ge 10$ repeated runs per test condition** for `SQM40` actuator positioning and A. O. Smith blower speed, reporting sample mean ($\mu$), standard deviation ($\sigma$), and error against calibrated reference instruments (digital inclinometer and handheld laser tachometer).

---

## 3. Overview of Proposed Solution
* **Crash-Safe Dual-Format Logger (`RunLogger`):**
  * **`telemetry.csv` (`>= 1 Hz`):** Captures synchronized timestamps, `test_id`, active state, commanded vs. measured `SQM40` Air/Gas angles (`°`), blower `RPM`, $\text{O}_2$ (`%`), $\text{CO}$ (`ppm`), explicit `_source` columns (`physical`, `simulated`, `replayed`), objective score $J$, and candidate status.
  * **`audit_events.jsonl` (Event-Driven with `fsync`):** Immediately flushes discrete events (precondition sign-offs, bound rejections, `SW-06` stabilization timeouts, `FLT-ESTOP` / `FLT-TACH-LOSS` / `FLT-ACT-MISMATCH` faults, and manual `R-17` operator approvals) to disk so sudden power removal never corrupts fault history (`LOG-09`).
* **Automated Commissioning Report Generator (`WeasyPrint` / `Jinja2`):** Compiles run metadata, `ASHRAE Standard 202` verification tables, bound-source citations (`LOG-03`), source-labeled summary tables (`LOG-04`), and mandatory gas-free limitations (`LOG-05`) into a formatted `.pdf` and `.html` report.
* **Statistical Validation & Baseline Comparison Script (`validate_runs.py`):** Processes batches of $\ge 10$ repeated bench runs (`V-08`) and paired manual-vs-automated timing logs (`V-10`), computing $\mu$, $\sigma$, tracking error, and percentage time savings.

---

## 4. Interface with Other Subsystems

| Connected Subsystem | Direction | Communication Method | Data / Signals Transferred |
|:---|:---|:---|:---|
| **Subsystem A** (Operator Interface) | Bidirectional | Local Python API & File System | Receives operator ID, precondition sign-off, manual approval (`R-17`), and export trigger; returns report file paths and export status. |
| **Subsystem B** (Supervisory & Optimization) | Input to Logger | Thread-Safe Python `RunLogger` Queue | Receives state transitions, config/Git hashes, candidate evaluations, objective scores ($J$), and fault events. |
| **Subsystem E** (Sensor, Simulation & Replay) | Bidirectional | Python `TelemetryPoint` Objects & `.csv` Files | **DAQ → LOG:** Timestamped, source-tagged values (`physical`, `simulated`, `replayed`).<br>**LOG → DAQ:** Saved `.csv` logs re-ingested by Subsystem E for deterministic regression replay (`DA-03`, `V-07`). |
| **Subsystems C & D** (Actuators & Blower) | Indirect via PLC/DAQ | Recorded via S7-1200 telemetry registers | Captures `SQM40` tracking error, `HSC1` blower `RPM` stability, and `IEC 60204-1` E-Stop response logs (`V-04`, `V-08`). |

---

## 5. 3D Model of Custom Mechanical Components
* **Not Applicable:** Subsystem F is an entirely software-based logging, reporting, and statistical validation subsystem running on the Raspberry Pi.

---

## 6. Buildable Schematic
* **Not Applicable:** Subsystem F requires no external discrete electrical wiring or custom hardware interface beyond the Raspberry Pi local storage and USB export port covered in Subsystem A.

---

## 7. Printed Circuit Board Layout
* **Not Applicable:** Subsystem F is implemented in Python on the Raspberry Pi 4B/5 and requires no custom PCB.

---

## 8. Operational Flowchart

```mermaid
flowchart TD
    A([Run Initialized in Subsystem B]) --> B[Generate Unique test_id & Exclusive Run Directory LOG-01 / LOG-10]
    B --> C[Write Run Header: Git SHA, Config Hash, Limits & Sources LOG-03 / SW-11]
    C --> D[Log Operator Precondition Sign-Off UI-02]
    D --> E[Active Loop: Append >= 1 Hz Telemetry with Source Tags to telemetry.csv LOG-02 / LOG-04]
    E --> F{State Change, Fault,<br/>or E-Stop Event?}
    F -- Yes --> G[Write Event to audit_events.jsonl & Call fsync Immediately LOG-09]
    G --> H{Run Terminated or Complete?}
    F -- No --> H
    H -- No --> E
    H -- Yes --> I[Record Manual Operator Approval / Rejection Decision R-17]
    I --> J[Render ASHRAE 202 Commissioning Report PDF/HTML with Limitations LOG-05]
    J --> K[Run Integrity Cross-Check: Report vs. Raw CSV/JSONL V-09]
    K --> L([Export Files & Close Run])
```

---

## 9. Bill of Materials (BOM) — Subsystem F

*Note: Subsystem F executes on the Raspberry Pi 4B/5 and industrial microSD card accounted for in Subsystem A (`U1`, `MEM1`), requiring only a dedicated USB flash drive for physical report transfer and open-source Python libraries (`pandas`, `numpy`, `scipy`, `jinja2`, `weasyprint`).*

| Schematic Ref | Component Description | Manufacturer | Manufacturer P/N | Distributor | Distributor P/N | Qty | Unit Price | Extended Price | Purchasing URL |
|:---|:---|:---|:---|:---|:---|---:|---:|---:|:---|
| **USB1** | Industrial Metal USB 3.0 Flash Drive (`32 GB`, for offline report/CSV export `UI-10`) | Kingston | DTKN/32GB | DigiKey | 2418-DTKN/32GB-ND | 1 | $11.50 | $11.50 | https://www.digikey.com/en/products/detail/kingston/DTKN-32GB/16676891 |
| **SW_LIB** | Python Logging, Statistical Validation & PDF Reporting Stack (`pandas`, `numpy`, `jinja2`, `weasyprint`) | Open Source (PSF / BSD) | N/A | PyPI | N/A | 1 | $0.00 | $0.00 | https://pypi.org/ |
| **TOTAL** | **Subsystem F Estimated Total** | | | | | | | **$11.50** | *(Compute hardware shared with Subsystem A)* |

---

## 10. Analysis of Crucial Design Decisions
1. **Immediate `fsync()` Event Auditing (`LOG-09`):** During bench testing of `120 VAC` actuators and high-speed blowers, an unexpected power loss or `IEC 60204-1` E-Stop trip could interrupt standard buffered file writes. Separating high-rate `>= 1 Hz` CSV telemetry from an unbuffered, immediately flushed `.jsonl` event log guarantees that the exact fault cause and timestamp preceding an abrupt stop are preserved for post-test diagnostics (`V-04`, `V-05`).
2. **Exclusive Write-Once Directory Creation (`LOG-10`):** Using `os.O_CREAT | os.O_EXCL` on timestamped `HC-YYYYMMDD-HHMMSS-<hex>` directories makes silent overwriting of prior experimental data impossible at the OS filesystem level.
3. **Automated Statistical & Report-Integrity Auditing (`V-08`, `V-09`):** Embedding automated `mean`/`std-dev` calculation across $\ge 10$ bench runs and programmatic cross-checking of report values against raw CSV logs eliminates manual transcription errors and directly satisfies `ASHRAE Standard 202` verification rigor.

---

## 11. References
1. American Society of Heating, Refrigerating and Air-Conditioning Engineers (ASHRAE). *ANSI/ASHRAE Standard 202: The Commissioning Process*.
2. Internet Engineering Task Force (IETF). *RFC 4180: Common Format and MIME Type for Comma-Separated Values (CSV) Files*.
3. Lochinvar Corporation. *Hellcat Service Manual* (Docs 100343237 / 2000600598, Rev. C).
4. Institute of Electrical and Electronics Engineers (IEEE). *IEEE Code of Ethics*.
