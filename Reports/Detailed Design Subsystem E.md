# Detailed Design: Subsystem E — Sensor, Simulation, and Data-Input Subsystem
**Project:** Automated Combustion Commissioning and Optimization for the Lochinvar Hellcat Combustion System  
**Primary Owner:** Alex Marquez  
**Hardware / Software Platform:** **Siemens S7-1200 SM 1231** (`AI2`, `AI3` Panel Potentiometers) + Raspberry Pi Python Simulation/Replay Engine  

---

## 1. Subsystem Function & Architectural Role
Subsystem E supplies unified, timestamped, unit-labeled, and source-tagged measurement streams (`[PHYSICAL]`, `[SIMULATED]`, or `[REPLAYED]`) to the Subsystem B optimization engine and Subsystem F logger.

Because the capstone project is strictly **gas-free (`R-09`)**, live flue-gas $\text{O}_2$ and $\text{CO}$ measurements are unavailable. Subsystem E supports three complementary input pathways:
1. **Physical Bench Feedback (`[PHYSICAL]`):** Real-time Air/Gas Damper positions (`AI0`, `AI1`) and Blower RPM (`HSC1`) acquired from the Siemens S7-1200 PLC.
2. **Hardware Panel Potentiometers (`[SIMULATED - POT]`):** Two physical $10\text{ k}\Omega$ linear panel potentiometers wired through precision voltage dividers into **Siemens SM 1231 Analog Inputs (`AI2` = Simulated $\text{O}_2$, `AI3` = Simulated $\text{CO}$)** on the S7-1200. These allow live manual disturbance injection and fault-threshold testing (`V-06`) directly from the control box during bench demonstrations.
3. **Mathematical Combustion Model & Deterministic Replay (`[SIMULATED]` / `[REPLAYED]`):**
   * **Replay Mode:** Replays recorded commissioning datasets (requested from Lochinvar or generated reference logs) from CSV files (`SW-10`, `DA-03`).
   * **Physics-Based Simulation Model:** When recorded data is not used, computes simulated flue-gas $\text{O}_2$ (`%`) and $\text{CO}$ (`ppm`) from normalized air flow (driven by measured Air Damper angle and Blower RPM) and normalized fuel flow (driven by measured Gas Damper angle), anchored to the combustion reference point where **~3.0% flue-gas $\text{O}_2$ corresponds to ~15% excess air**, with simulated $\text{CO}$ rising nonlinearly when excess air drops below stoichiometric/safe thresholds.

---

## 2. Inputs, Outputs, and Interfaces

### 2.1 Inputs
* **S7-1200 PLC Telemetry:**
  * `AI0` (`0–10 VDC`): Air Damper angle (`[PHYSICAL]`).
  * `AI1` (`0–10 VDC`): Gas Damper angle (`[PHYSICAL]`).
  * `HSC1` (`Hz` / $\mu\text{s}$): Blower speed (`[PHYSICAL]`).
  * `AI2` (`0–10 VDC`): Panel $\text{O}_2$ potentiometer (`[SIMULATED]`, active span `1.0–9.0 VDC` = `0.0%–10.0% O₂`).
  * `AI3` (`0–10 VDC`): Panel $\text{CO}$ potentiometer (`[SIMULATED]`, active span `1.0–9.0 VDC` = `0–500 ppm CO`).
* **Replay Files:** Structured `.csv` files containing time-indexed damper, blower, $\text{O}_2$, $\text{CO}$, $\text{CO}_2$, temperature, pressure, and modulation columns.
* **Simulation Configuration:** Mode switch (`POT_INPUT` vs. `FLOW_MODEL` vs. `CSV_REPLAY`), target $\text{O}_2$ curve, and noise/fault injection settings.

### 2.2 Outputs
* **Unified Telemetry Packet (to Subsystems A, B, and F):** Standardized data structure containing `{channel_name, value, unit, timestamp, source_tag, valid_flag}` for every variable.
* **Plausibility & Freshness Alerts:** `ERR-SENSOR-RANGE` (voltage $< 0.5\text{ V}$ or $> 9.5\text{ V}$ indicating open/shorted pot), `ERR-STALE-DATA` (age $> 1.0\text{ s}$), or `ERR-NAN`.

### 2.3 Interfaces
* **Analog Potentiometer Circuit:** $10\text{ k}\Omega$ panel potentiometers fed from the `24 VDC` control rail via $14\text{ k}\Omega$ series drop-down resistors so full wiper travel produces `0–10 VDC` into **Siemens SM 1231** (`6ES7231-4HD32-0XB0`).
* **Software Data Bus:** Python `DataProvider` abstraction layer on the Raspberry Pi delivering identical schema objects regardless of whether the source is PLC hardware, potentiometer simulation, mathematical flow model, or CSV replay.

---

## 3. Atomic Specifications

| ID | Specification | Detailed Implementation & Verification Basis |
|:---|:---|:---|
| **DA-01** | Each data field **shall** include a name, unit, timestamp, and source identifier (`physical`, `simulated`, or `replayed`). | Enforced at the `DataProvider` schema level before any packet reaches the UI, optimizer, or logger (`SW-09`). |
| **DA-02** | The system **shall** validate data type, range, timestamp, and freshness before using a value in optimization. | Rejects `NaN`/non-numeric values, out-of-span pot voltages (`< 0.5 V` or `> 9.5 V`), and stale timestamps (`> 1.0 s`) (`SW-05`, `V-06`). |
| **DA-03** | The system **shall** support replaying the same dataset repeatedly for regression testing. | Deterministic CSV replay feeder steps through saved test records identically across runs (`SW-10`, `V-07`). |
| **DA-04** | Simulated combustion data **shall** be clearly marked in the user interface, stored record, and report. | All $\text{O}_2$ and $\text{CO}$ values carry `source="simulated"` (or `"replayed"`) in UI badges (`UI-06`), CSV columns, and report tables (`LOG-04`). |
| **DA-05** | The software **shall not** claim that simulated $\text{O}_2$ or $\text{CO}$ values demonstrate actual combustion performance. | Hardcoded disclaimer banner in UI and report limitations section (`R-11`, `LOG-05`). |
| **DA-06** | If a physical sensor is added, its range, accuracy, calibration interval, response time, output format, and interface **shall** be recorded before integration. | Channel metadata manifest (`channels.json`) must be populated and validated (`SS-05`) before enabling any new S7-1200 analog input. |
| **DA-07** | Missing or invalid critical data **shall** cause candidate rejection and may cause the run to stop according to the approved test configuration. | Invalid `physical` actuator/tach feedback triggers immediate `Stop/Fault` (`R-07`); invalid `simulated` input rejects the active candidate or halts per run policy (`V-06`). |
| **DA-08** | Time alignment between commands and measurements **shall** be sufficient to identify which feedback belongs to each candidate; the exact sampling rate **shall** be established during bench characterization. | Monotonic NTP/system timestamps synchronized with the `250 ms` S7-1200 polling loop and `>= 1 Hz` logging rate (`SS-04`). |
