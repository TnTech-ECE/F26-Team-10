# Detailed Design: Subsystem B — Supervisory Computer and Optimization Software
**Project:** Automated Combustion Commissioning and Optimization for the Lochinvar Hellcat Combustion System  
**Primary Owner:** Charles Lutz  
**Hardware Platform:** Raspberry Pi 4B/5 (Supervisory Logic) + Siemens SIMATIC S7-1200 CPU 1212C DC/DC/DC (Deterministic Field Controller)  

---

## 1. Subsystem Function & Architectural Role
Subsystem B coordinates the automated commissioning workflow, enforces hard command and safety bounds, executes the bounded local optimization search, manages stabilization timeouts, and handles fault transitions.

In the Detailed Design architecture, control responsibilities are split cleanly across two tiers:
1. **Supervisory Tier (Raspberry Pi — Python):** Executes the high-level state machine (`SW-01`), bounded candidate search (`SW-03`), objective function evaluation (`SW-04`), deterministic dataset replay (`SW-10`), and logging/reporting coordination.
2. **Deterministic Field Control Tier (Siemens SIMATIC S7-1200 CPU 1212C):** Executes real-time analog output scaling (`4–20 mA` to `SQM40` actuators), hardware PWM generation (`Q0.0` to blower), 100 kHz High-Speed Counter tachometer period measurement (`HSC1`), analog input acquisition (`AI0–AI3`), and local hardware interlock monitoring (`I0.1` E-Stop status).

---

## 2. Inputs, Outputs, and Interfaces

### 2.1 Inputs
* **Operator Configuration & Commands (from Subsystem A):** Mode selection, modulation point setpoints (initialized from `Table A.1`), step sizes, $\text{O}_{2,\text{target}}$, $\text{CO}_{\text{limit}}$, stabilization timeout (`SW-06`), and Start/Stop/Reset commands.
* **PLC Field Telemetry (from S7-1200 via Ethernet):** Measured Air Damper angle (`°`), Gas Damper angle (`°`), Blower speed (`RPM`), simulated $\text{O}_2$/$\text{CO}$ potentiometer voltages (`0–10 VDC`), E-Stop hardware status bit, and actuator/tachometer fault flags.
* **Simulation / Replay Data (from Subsystem E):** Mathematical excess-air/$\text{O}_2$/$\text{CO}$ model outputs or replayed CSV datasets.

### 2.2 Outputs
* **Bounded Setpoint Commands (to S7-1200 via Ethernet):** Validated target Air Damper position (`0.0°–90.0°`), Gas Damper position (`0.0°–90.0°`), Blower speed (`RPM` / PWM duty `%`), and run-enable watchdog heartbeat.
* **State & Evaluation Decisions (to Subsystems A & F):** Current state, candidate objective scores, accept/reject flags with reasons, and structured log records.

### 2.3 Interfaces
* **Raspberry Pi ↔ Siemens S7-1200 PLC:** Shielded Cat6 Ethernet cable using **Modbus TCP** (S7-1200 configured as Modbus TCP Server via `MB_SERVER` block) or **Snap7** (`python-snap7` DB read/write) with a `250 ms` bidirectional watchdog heartbeat.
* **Internal Software Modules:** Versioned Python package (`config_validator.py`, `state_machine.py`, `optimizer.py`, `plc_bridge.py`, `safety_monitor.py`).

---

## 3. Atomic Specifications

| ID | Specification | Detailed Implementation & Verification Basis |
|:---|:---|:---|
| **SW-01** | The application **shall** implement an explicit state machine with `Initialization`, `Pre-Check`, `Ready`, `Baseline`, `Command`, `Stabilization`, `Measurement`, `Evaluation`, `Stop/Fault`, and `Review` states. | Deterministic finite state machine; any critical fault or stop event transitions immediately from any active state to `Stop/Fault`. |
| **SW-02** | The application **shall** validate all configuration values, units, bounds, and required fields before a run. | Schema validation (`pydantic` / JSON schema) blocks run startup and logs errors if bounds, units, or scaling factors are missing or out of range (`V-01`). |
| **SW-03** | The optimization routine **shall** search only within a finite, configured set of allowed candidate values. | Bounded local neighborhood / coordinate-pattern search initialized from Sponsor `Table A.1` (capped at $\le 25$ evaluations per modulation point). |
| **SW-04** | The routine **shall** apply hard safety and validity constraints before comparing objective scores. | Hard guardrails reject any candidate exceeding actuator travel bounds, blower RPM limits, or $\text{CO} > \text{CO}_{\text{limit}}$ before computing $J$ (`V-02`). |
| **SW-05** | The routine **shall** not select a candidate when required measurements are missing, stale, implausible, or outside their configured valid range. | Rejects candidate or triggers `Stop/Fault` if timestamp age $> 1.0\text{ s}$, value is `NaN`, or sensor voltage falls outside `0.5–9.5 VDC` active span (`V-06`). |
| **SW-06** | The application **shall** use a configurable stabilization criterion and timeout. | Waits until $|\theta_{\text{meas}} - \theta_{\text{cmd}}| \le \epsilon_\theta$ and $|\text{RPM}_{\text{meas}} - \text{RPM}_{\text{cmd}}| \le \epsilon_{\text{RPM}}$ for a settling dwell (e.g., `2.0 s`), or routes to `Stop/Fault` if timeout (`30 s`) expires (`V-04`). |
| **SW-07** | On a stop request, communication timeout, or invalid critical feedback, the application **shall** stop issuing new optimization commands and invoke the documented stop behavior. | S7-1200 watchdog (`500 ms` timeout) zeroes blower PWM and holds `SQM40` outputs in documented safe state; Pi transitions to `Stop/Fault` (`V-04`, `V-05`). |
| **SW-08** | The application **shall not** autonomously change safety-critical factory controller settings. | No interface exists to modify factory burner-management firmware or safety lockouts (`R-10`). |
| **SW-09** | The application **shall** separate measured physical values, simulated values, and replayed values in storage and reports. | Every telemetry variable is encapsulated as a typed object `{value, unit, timestamp, source}` (`DA-01`). |
| **SW-10** | The application **shall** support deterministic replay of a saved test dataset so that algorithm changes can be compared against identical inputs. | Replaying a saved CSV log with identical config reproduces exact candidate trajectories and accept/reject decisions (`V-07`). |
| **SW-11** | The application **shall** log the objective-function version, configured constraints, software version, and candidate sequence. | Git commit hash, config SHA-256 checksum, and objective weights written to run header (`R-12`). |
| **SW-12** | The application **shall** be tested with unit tests for limit enforcement, timeouts, missing data, invalid sensor values, and stop behavior before physical motion tests. | Automated `pytest` suite covering `V-01`, `V-02`, `V-04`, `V-05`, `V-06`, and `V-07` executed prior to bench energization. |

---

## 4. Optimization Algorithm & Objective Function (`C1` / `Feasibility`)

### 4.1 Bounded Local Neighborhood Search
An exhaustive 10-level grid across 3 variables ($10^3 = 1,000$ candidates per operating point $\times 9$ points $= 9,000$ evaluations) would require ~75 hours at 30 seconds per step. Instead, Subsystem B uses a **Bounded Coordinate-Pattern / Nelder-Mead Local Search** initialized directly from the piecewise-linear interpolation of **Sponsor Table A.1**:
1. Initialize at baseline point $u_0 = [\text{Air}_{\text{Table A.1}}, \text{Gas}_{\text{Table A.1}}, \text{RPM}_{\text{Table A.1}}]$.
2. Probe bounded perturbations ($\pm \Delta \theta_{\text{air}}, \pm \Delta \theta_{\text{gas}}, \pm \Delta \text{RPM}$) strictly clamped inside verified mechanical/electrical limits.
3. Converge within **15–25 evaluations per operating point** once objective improvement falls below $\Delta J_{\min}$ or the evaluation budget is reached (`SS-11`).

### 4.2 Objective Function Definition
For each valid, stabilized candidate, Subsystem B minimizes:

$$J = w_{\text{O}_2}\left(\text{O}_2 - \text{O}_{2,\text{target}}\right)^2 + w_{\text{CO}}\,\max\left(0, \text{CO} - \text{CO}_{\text{limit}}\right)^2 + w_{\text{move}}\left\|\mathbf{u}_k - \mathbf{u}_{k-1}\right\|_2^2$$

* $\text{O}_{2,\text{target}}$: Configured oxygen setpoint (e.g., `3.0%` $\text{O}_2$, corresponding to ~15% excess air).
* $\text{CO}_{\text{limit}}$: Hard/penalized carbon monoxide threshold (candidates exceeding $\text{CO}_{\text{limit}}$ are rejected under `SW-04`).
* $w_{\text{move}}$: Smoothness weight discouraging abrupt damper or fan steps.
