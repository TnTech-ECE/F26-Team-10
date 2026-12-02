# Detailed Design: Subsystem F — Data Logging, Reporting, and Validation
**Project:** Automated Combustion Commissioning and Optimization for the Lochinvar Hellcat Combustion System  
**Primary Owner:** Ethan Davenport (with Alex Marquez for Validation Metrics)  
**Platform:** Raspberry Pi Local NVMe/SD Storage + Automated CSV & PDF/HTML Report Generator  

---

## 1. Subsystem Function & Architectural Role
Subsystem F preserves a complete, tamper-evident, auditable record of every commissioning run—capturing configuration versions, hardware bounds, S7-1200 telemetry, simulated/replayed inputs, candidate evaluation histories, fault events, and manual operator approvals (`R-17`). It also generates human-readable commissioning reports (`ASHRAE Standard 202` structure) and computes statistical repeatability and workflow-efficiency metrics (`V-08`, `V-09`, `V-10`).

---

## 2. Inputs, Outputs, and Interfaces

### 2.1 Inputs
* **Run Metadata & Preconditions (from Subsystems A & B):** Unique `test_id` (UUID + timestamp), operator name, selected mode (`BENCH HARDWARE` / `SIMULATION/REPLAY`), precondition checklist timestamps (`UI-02`), software Git hash, and configuration checksum (`SW-11`).
* **Time-Series Telemetry & Events (at `>= 1 Hz`):** Commanded vs. measured `SQM40` Air/Gas damper angles (`°`), A. O. Smith blower speed (`RPM`), simulated/replayed $\text{O}_2$ (`%`) and $\text{CO}$ (`ppm`), explicit source tags (`physical`, `simulated`, `replayed`), objective scores ($J$), candidate accept/reject decisions, and S7-1200 / E-Stop fault transitions.
* **Operator Approval Record (from Subsystem A):** Final manual approval/rejection timestamp and operator sign-off (`UI-07`, `R-17`).

### 2.2 Outputs
* **Raw Time-Series Log (`.csv`):** Complete `>= 1 Hz` machine-readable dataset for independent verification and `Subsystem E` deterministic replay (`LOG-06`).
* **Event & Fault Audit Log (`.jsonl`):** Append-only event stream flushed immediately on disk (`fsync`) so unexpected power loss or E-Stop triggers never lose fault history (`LOG-09`).
* **Commissioning Summary Report (`.pdf` / `.html` / `.md`):** Structured report modeled on **ASHRAE Standard 202**, detailing tested modulation points, configured bounds and sources, optimal candidate settings, data-source breakdown, statistical repeatability metrics, and mandatory gas-free limitations (`LOG-03`–`LOG-05`).

### 2.3 Interfaces
* **Internal Logging API:** Thread-safe Python `RunLogger` service on the Raspberry Pi writing to `/var/log/hellcat_commissioning/<test_id>/`.
* **Export Interface:** USB flash drive mount and local download via Subsystem A (`UI-10`).

---

## 3. Atomic Specifications

| ID | Specification | Detailed Implementation & Verification Basis |
|:---|:---|:---|
| **LOG-01** | Every run **shall** receive a unique test identifier. | Auto-generated ID format `HC-YYYYMMDD-HHMMSS-<4hex>` assigned at `Initialization` (`R-12`). |
| **LOG-02** | The log **shall** contain timestamps, commands, available feedback, data-source labels, candidate scores, accept/reject decisions, and faults. | Structured CSV header with explicit `<channel>_val` and `<channel>_src` columns logged at `>= 1 Hz` (`SS-04`). |
| **LOG-03** | The report **shall** list the configured limits and the source used to establish them. | Dedicated *Operating Envelope & Constraint Sources* table citing Lochinvar Hellcat manual, `Table A.1`, `SQM40` datasheet, and blower limits (`R-13`). |
| **LOG-04** | The report **shall** state whether data were physical, simulated, or replayed. | Explicit per-channel source table and summary banner distinguishing `[PHYSICAL]` S7-1200 measurements from `[SIMULATED]`/`[REPLAYED]` $\text{O}_2$/$\text{CO}$ inputs (`DA-04`). |
| **LOG-05** | The report **shall** include a limitations section and **shall not** label a gas-free test as a successful combustion commissioning. | Mandatory **Scope & Limitations** section stating that no fuel was burned and live combustion performance remains unvalidated (`R-09`, `R-11`). |
| **LOG-06** | Raw data **shall** be retained in a format that can be independently analyzed. | Standard RFC-4180 `.csv` files with explicit units in column headers (`e.g., air_damper_fb_deg`, `blower_fb_rpm`). |
| **LOG-07** | The team **shall** compare manual-baseline and automated workflow time, command/feedback tracking error, repeated-run variation, data completeness, and fault-response behavior. | Automated analysis script generates comparison tables for `V-08` ($\ge 10$ repetitions per test point reporting mean $\mu$ and standard deviation $\sigma$) and `V-10` (execution time in seconds vs. manual baseline, targeting $\ge 20\%$ reduction under `SS-07`). |
| **LOG-08** | Acceptance thresholds **shall** be agreed with the project supervisor before final testing and documented in the test plan. | Stored in `acceptance_criteria.json` and embedded into each generated report header (`SS-02`, `SS-03`, `SS-06`, `SS-11`). |
| **LOG-09** | The logger **shall** preserve fault records when a run stops unexpectedly. | Unbuffered/immediate disk flush on every state change or S7-1200 fault/E-Stop event (`V-04`, `V-05`). |
| **LOG-10** | The software **shall not** silently overwrite prior test results. | Unique directory per `test_id` with write-once file flags (`os.O_CREAT | os.O_EXCL`) preventing accidental overwrites. |

---

## 4. Verification & Statistical Validation Support (`V-08`, `V-09`, `V-10`)
* **Repeatability Statistics (`SS-06` / `V-08`):** For Detailed Design bench validation, Subsystem F aggregates **$\ge 10$ repeated runs per test condition** for `SQM40` actuator positioning and A. O. Smith blower speed, automatically computing **mean ($\mu$), standard deviation ($\sigma$), and maximum tracking error** against calibrated reference instruments (digital inclinometer and handheld laser tachometer).
* **Report Integrity Audit (`V-09` / `ASHRAE Standard 202`):** An automated verification script cross-checks every summary value, unit, source tag, limit, and fault timestamp in the generated report against the raw `.csv` and `.jsonl` logs to confirm 100% agreement.
