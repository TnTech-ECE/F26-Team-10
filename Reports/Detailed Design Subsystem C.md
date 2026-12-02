# Detailed Design: Subsystem C — Actuator Command and Feedback Interface
**Project:** Automated Combustion Commissioning and Optimization for the Lochinvar Hellcat Combustion System  
**Primary Owner:** Daniel Craig  
**Actuator Hardware:** 2x **Siemens SQM40.255R11** (or `SQM40.244R11`) Rotary Damper Actuators  
**PLC I/O Hardware:** **Siemens SIMATIC S7-1200 SM 1232** (`4–20 mA` AO) + **CPU 1212C** (`0–10 VDC` AI) + DIN-Rail Potentiometer Transmitters  

---

## 1. Subsystem Function & Architectural Role
Subsystem C provides verified, independently addressable command and continuous position feedback paths for both the **Air Damper Actuator** and **Gas Damper Actuator** mounted on the Lochinvar/A. O. Smith intake assembly (`P/N 100303976` / `1001303976`).

### 1.1 Resolution of Open Actuator Interface (`SQM33` → `SQM40` Drop-In Replacement)
During Midterm review, it was identified that the stock `SQM33.550A9` actuators require a proprietary Siemens LMV2/LMV3 stepper/optical-encoder bus and lack standard analog position feedback, preventing verification of `SS-02` ($\pm 0.1^\circ$) and `ACT-05` (position mismatch).

To resolve this cleanly for PLC control while preserving exact mechanical fitment:
* **Mechanical Drop-In Match:** Both actuators are replaced with **Siemens SQM40.255R11** (or `SQM40.244R11`) industrial rotary actuators, which share the exact same **`ASK33.1` / `AGA93.1` mounting bracket pattern**, **10 mm D-shaft** profile, and **CCW** rotation direction as the `SQM33.550A9`.
* **Standardized PLC Analog Control & Feedback:** Each `SQM40` accepts an optically isolated **`4–20 mA`** PLC command (`0°–90°` proportional positioning) and includes an internal **`135 Ω` (or `1000 Ω`) feedback potentiometer** coupled directly to the output shaft.
* **Electrical Isolation & Hardware Stop:** The `SQM40` motors are powered by **120 VAC (50/60 Hz)** routed through the **IEC 60204-1 Hardware E-Stop Power Contactor**, keeping 120 VAC power physically separated (`NFPA 70`) from the S7-1200's 24 VDC / `4–20 mA` / `0–10 VDC` control wiring.

---

## 2. Inputs, Outputs, and Interfaces

### 2.1 Inputs
* **PLC Command Setpoints (from S7-1200 CPU):** Digital integer counts (`0–27648`) representing `0.0°–90.0°` target angles for Air and Gas dampers.
* **Actuator Potentiometer Feedback:** Raw resistance (`0–135 Ω` or `0–1000 Ω`) from each `SQM40` internal position potentiometer.
* **Power & Safety Interlock:** Switched **120 VAC** motor supply (gated by the Hardware E-Stop contactor) and **24 VDC** DIN-rail transmitter supply.

### 2.2 Outputs
* **Actuator Control Loops:** Two independent **`4–20 mA`** current loops from **Siemens SM 1232** (`AQ0` = Air Actuator, `AQ1` = Gas Actuator).
* **Conditioned Position Feedback:** Two **`0–10 VDC`** analog voltage signals from DIN-rail potentiometer-to-voltage transmitters fed into **S7-1200 CPU 1212C** onboard analog inputs (`AI0` = Air Position FB, `AI1` = Gas Position FB).
* **Mismatch / Fault Flags:** PLC diagnostic bits raised if $|\theta_{\text{cmd}} - \theta_{\text{fb}}|$ exceeds tolerance after stroke settling time (`25 s` nominal for `SQM40.255R11`, or `12.5 s` for `SQM40.155R11`).

### 2.3 Signal & Wiring Interface Map

| Channel | Source Device | Signal Type & Span | Destination Device | Isolation / Protection |
|:---|:---|:---|:---|:---|
| **Air Damper Cmd** | S7-1200 SM 1232 (`AQ0`) | `4–20 mA` DC (2-wire) | Air `SQM40` Terminals `Y` / `M` | Galvanically isolated AO module |
| **Gas Damper Cmd** | S7-1200 SM 1232 (`AQ1`) | `4–20 mA` DC (2-wire) | Gas `SQM40` Terminals `Y` / `M` | Galvanically isolated AO module |
| **Air Position FB** | Air `SQM40` Pot (`a–b–c`) → DIN Transmitter | `0–10 VDC` (`0°–90°`) | S7-1200 CPU `AI0` (`2M`) | Isolated 3-way signal conditioner |
| **Gas Position FB** | Gas `SQM40` Pot (`a–b–c`) → DIN Transmitter | `0–10 VDC` (`0°–90°`) | S7-1200 CPU `AI1` (`2M`) | Isolated 3-way signal conditioner |
| **Actuator AC Power** | 120 VAC Breaker → E-Stop Contactor | `120 VAC`, 50/60 Hz (`~10 VA` each) | Air & Gas `SQM40` (`L` / `N` / `PE`) | Physical barrier + `IEC 60204-1` E-Stop cut |

---

## 3. Atomic Specifications

| ID | Specification | Detailed Implementation & Verification Basis |
|:---|:---|:---|
| **ACT-01** | The team **shall** identify the exact pinout, supply voltage, maximum current, command method, travel limits, and feedback method for each supplied actuator before energizing it. | Documented in Gate 1 wiring schematic using Siemens `SQM40` datasheet (`N7817`) and verified via current-limited/fused bench check (`R-18`). |
| **ACT-02** | The interface **shall** support separate commands for air and gas actuators if both are included in the selected test configuration. | Dedicated `SM 1232` analog output channels (`AQ0` and `AQ1`) allow independent positioning of air and gas dampers (`R-03`). |
| **ACT-03** | The interface **shall** condition signals to prevent a component's voltage levels from exceeding the controller's electrical ratings. | DIN-rail potentiometer transmitters clamp feedback strictly to `0–10 VDC`, protecting S7-1200 analog inputs (`35 V` max surge rating) and isolating 120 VAC motor power (`R-14`). |
| **ACT-04** | The system **shall** enforce software travel/command limits based on verified mechanical endpoints and manufacturer documentation. | S7-1200 PLC limits block clamps `AQ0`/`AQ1` outputs to verified mechanical bounds (e.g., `5°–90°` per Table A.1) and mechanical end-switches are set inside `SQM40` (`R-06`). |
| **ACT-05** | The system **shall** compare requested movement with available feedback and flag a mismatch that exceeds a configured tolerance or timeout. | PLC comparator monitors $|\theta_{\text{cmd}} - \theta_{\text{fb}}|$ and raises `FLT-ACT-MISMATCH` if error persists beyond stroke timeout (`25 s`). |
| **ACT-06** | The system **shall not** infer actual valve position solely from the commanded percentage. | Logged position and stabilization checks (`SW-06`) read physical `AI0`/`AI1` potentiometer voltages rather than echoing `AQ0`/`AQ1`. |
| **ACT-07** | The system **shall** prevent commands when feedback is invalid or the physical test preconditions are not satisfied. | S7-1200 inhibits `AQ` updates if `AI0`/`AI1` falls outside `0.2–10.2 VDC` (open/shorted pot detection) or if `UI-02` preconditions are unconfirmed. |
| **ACT-08** | The stop response and unpowered behavior **shall** be documented for each actuator before the first powered test. | `SQM40` is non-spring-return: on `IEC 60204-1` Category 0 E-Stop (120 VAC power removal), the synchronous gear train locks and **holds its last mechanical angle** without coasting (`V-04`). |
| **ACT-09** | Position feedback **shall** be calibrated against verified reference points where the actuator provides suitable feedback. | Two-point linear calibration (`0°` closed endpoint and `90°` full-open endpoint) verified with a digital inclinometer/protractor and logged in `V-03`. |
| **ACT-10** | The team **shall** verify motion direction, travel range, repeatability, and endpoint behavior using a gas-isolated bench setup. | Verified via 10-repetition bench sweep (`SS-06`, `V-08`) confirming CCW opening rotation and zero mechanical binding on the Hellcat intake body. |
