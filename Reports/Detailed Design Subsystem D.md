# Detailed Design: Subsystem D — Blower Command and Tachometer Interface

**Project:** Automated Combustion Commissioning and Optimization for the Lochinvar Hellcat Combustion System

**Customer:** Lochinvar Corporation | **Supervisor:** Ben Putnam | **Instructor:** Christopher Johnson

**Primary Owner:** Daniel Craig

**Course:** ECE 4961 Capstone Design 1

## 1. Function of the Subsystem

Subsystem D controls the rotational speed of the sponsor-supplied **A. O. Smith 8.9-inch combustion blower assembly** (`P/N 100144909`, rated `120 VAC`, `50/60 Hz`, `13.0 A` continuous current draw, operating across `3,013–7,323 RPM` per Sponsor `Table A.1`) and measures its actual speed using the blower's integrated tachometer output signal.

Using the **Siemens SIMATIC S7-1200 CPU 1212C DC/DC/DC**, Subsystem D generates a deterministic hardware PWM speed command from transistor output `Q0.0` (isolated via a WAGO 859-796 optocoupler module to the blower's low-voltage control connector) and captures tachometer pulse periods from the blower's tachometer pin on `I0.0` using the PLC's onboard 100 kHz **High-Speed Counter (`HSC1`)**.

## 2. Specifications and Constraints

### 2.1 Subsystem Specifications

| ID | Specification | Target / Verification Basis | 
| ----- | ----- | ----- | 
| **BL-01** | The team **shall** verify the exact blower model/revision, connector pinout, line-power requirements, control-signal voltage, PWM frequency/duty requirements, tachometer signal levels, and pulses per revolution. | Confirmed for A. O. Smith `P/N 100144909` during Gate 1 using blower documentation and bench signal checks (`R-18`). | 
| **BL-02** | The low-voltage controller **shall** not directly switch the blower's AC line input unless a specifically rated and approved switching interface is designed for that purpose. | `120 VAC` blower power is protected by a dedicated `20 A` DIN-rail breaker (`CB2`) and switched through the shared `IEC 60204-1` safety contactor path gated by the `24 VDC` Hardware E-Stop (`NFPA 70`). | 
| **BL-03** | The interface **shall** use appropriate isolation, protection, and signal conditioning based on verified documentation. | WAGO `859-796` DIN-rail optocoupler modules isolate the blower control and tachometer lines from S7-1200 I/O (`R-14`). | 
| **BL-04** | The software **shall** convert tachometer pulses to speed only after the pulses-per-revolution scaling is verified. | `PPR` constant (`2 PPR` nominal) is locked in S7-1200 `HSC1` scaling block after confirming pulses per revolution from the blower documentation/signal (`V-03`). | 
| **BL-05** | The software **shall** detect loss of tachometer feedback and flag it instead of treating missing pulses as a valid speed measurement. | PLC edge-timeout watchdog raises `FLT-TACH-LOSS` if tachometer pulse period exceeds `100 ms` (`< 300 RPM`) while commanded duty $> 0\%$ (`R-07`). | 
| **BL-06** | The team **shall** test command-to-speed response and repeatability under a gas-free bench setup. | Multi-run bench sweep across `Table A.1` speeds (`3,013–7,323 RPM`), logging mean $\mu$, std. dev. $\sigma$, and tachometer tracking error (`SS-06`, `V-08`). | 
| **BL-07** | The system **shall** enforce verified speed-command bounds and **shall** stop new optimization commands when feedback is invalid. | PLC clamps PWM duty cycle to verified RPM bounds (`SS-03` target $\pm 2\%$) and transitions to `Stop/Fault` on `FLT-TACH-LOSS` (`V-02`). | 
| **BL-08** | Any blower operating limits used in software **shall** come from the blower documentation and supervisor-approved test plan. | Max RPM (`7,350 RPM`) and `120 VAC`, `13.0 A` continuous operating limits verified against blower documentation prior to testing. | 

### 2.2 Subsystem Constraints & Rationale

1. **Continuous Load Overcurrent Sizing (`NFPA 70` / `CB2`):** For a `13.0 A` continuous `120 VAC` blower load, applying the `125%` continuous-load factor under **NFPA 70** gives `13.0 A × 1.25 = 16.25 A`, requiring a **20 A** DIN-rail thermal-magnetic circuit breaker (`CB2`) and appropriately rated supply conductors (`12 AWG` or larger per `NFPA 70` ampacity tables and final wire sizing).

2. **Physics & Measurement Resolution Constraint (`Tachometer Frequency`):** At `2 pulses/revolution` (`PPR = 2`), the `3,000–7,300 RPM` operating range in `Table A.1` yields a blower tachometer frequency of:

$$
f_{\text{tach}} = \frac{\text{RPM} \times \text{PPR}}{60} = \frac{3000 \times 2}{60} \text{ to } \frac{7300 \times 2}{60} = 100.0\text{ Hz to } 243.3\text{ Hz}
$$

Counting pulses over a 1-second gate at `100 Hz` gives only `±1%` quantization resolution (`100 ± 1` counts). Measuring **pulse period (**$\Delta t$**)** directly from the blower's tachometer signal via the S7-1200's microsecond hardware timer (`HSC1` frequency/period mode) achieves high resolution well within the `±2%` RPM target (`SS-03`).
3. **Mechanical Housing & Assembly Constraint (`H1` / `IEC 60204-1`):** The Lochinvar intake and blower assembly comes pre-assembled on the sponsor fixture, so separate sheet-metal guarding and a standalone handheld tachometer or clamp meter are not needed for the new purchase list. Standard shop/lab safety practices and E-Stop interlocks govern bench operation (`V-04`, `V-08`).
4. **Electrical Separation Constraint (`NFPA 70`):** The blower's `120 VAC` line input must remain physically and electrically segregated from the low-voltage PWM/tachometer harness (`BL-02`).

## 3. Overview of Proposed Solution

* **Overcurrent Protection (`CB2`):** A **20 A** DIN-rail thermal-magnetic circuit breaker (`E-T-A 4230-T120-K0BE-20A`) protects the `120 VAC` blower branch circuit against sustained overloads (`13.0 A` continuous rating) and short circuits while providing a resettable disconnect/trip mechanism (`NFPA 70`).

* **Hardware PWM Speed Drive (`S7-1200 Q0.0`):** The `CPU 1212C DC/DC/DC` transistor output `Q0.0` generates a hardware-timed PWM waveform (`0–100%` duty cycle). A DIN-rail **WAGO 859-796** optocoupler module (`U_OPT1`) provides galvanic isolation between the `24 VDC` PLC output and the A. O. Smith blower's PWM control pin.

* **Tachometer Signal Capture (`S7-1200 I0.0 / HSC1`):** The blower's integrated tachometer pulse output is routed through a second **WAGO 859-796** optocoupler module (`U_OPT2`) into `S7-1200` high-speed input `I0.0` (`HSC1`), configured for hardware pulse-period measurement.

* **Safety Power Interlock:** `120 VAC` blower power routed through `CB2` is switched via the shared `IEC 60204-1` Hardware E-Stop contactor path (`K1`) so pressing the physical E-Stop removes power independently of software (`V-04`).

## 4. Interface with Other Subsystems

| Connected Subsystem | Direction | Communication / Wiring Method | Data / Signals Transferred | 
| ----- | ----- | ----- | ----- | 
| **Subsystem B** (Supervisory & PLC Control) | Bidirectional | S7-1200 Internal Process Image + Ethernet Modbus TCP | **SW → BLOW:** Target speed (`RPM` / PWM duty `%`).  **BLOW → SW:** Measured `RPM` from blower tachometer, pulse period ($\mu\text{s}$), `FLT-TACH-LOSS`, and `FLT-BLOW-MISMATCH`. | 
| **Subsystem C** (Actuators & Shared E-Stop) | Shared Safety Power | `120 VAC` (`CB2` protected) switched via shared `IEC 60204-1` Safety Contactor `K1` | Opening Hardware E-Stop cuts `120 VAC` to both the blower and `SQM40` actuators simultaneously. | 
| **Subsystem E** (Sensor & Data Input) | Output to DAQ | S7-1200 `HSC1` Register | Continuous `[PHYSICAL]` blower `RPM` readings from the blower tachometer timestamped at `>= 1 Hz` (`SS-04`). | 
| **Subsystem F** (Logging & Reporting) | Indirect via SW/DAQ | Logged via S7-1200 telemetry registers | Commanded vs. measured `RPM`, step response, and repeatability ($\mu, \sigma$) from the blower tachometer signal (`V-03`, `V-08`). | 

## 5. 3D Model of Custom Mechanical Components

* **Not Applicable:** The blower assembly and mounting frame are supplied assembled by Lochinvar, so no custom mechanical parts or standalone guard sheets are fabricated in Subsystem D.

## 6. Buildable Schematic

### 6.1 Blower PWM, Tachometer & 120 VAC Safety Schematic (Gate 1 Draft)

```
  [120 VAC Line Supply] ──► [CB2: 20A Thermal-Magnetic Breaker] ──► [Safety Contactor K1 (NO)] ──► [A. O. Smith 8.9" Blower P/N 100144909]
                                                                            ▲                        (L / N / PE, 13.0A Continuous)
                                                                            │
                                                                     [Hardware E-Stop (NC)]

  === NFPA 70 PHYSICAL & GALVANIC ISOLATION BARRIER ===

  [S7-1200 Q0.0 (24V PWM)] ──► [WAGO 859-796 U_OPT1] ──► Blower PWM Pin
  [S7-1200 I0.0 (HSC1)]     ◄── [WAGO 859-796 U_OPT2] ◄── Blower Tachometer Pin
                                                             Blower GND / Supply

```

* **Status Statement (Full Buildable Schematic):** **Still in development.** A complete buildable electrical schematic specifying exact blower connector pin numbers, any required pull-up resistor values, and verified PWM/tachometer voltage levels is still in development because exact connector pinout verification on the sponsor-supplied blower revision was not completed by the end of Capstone 1.

## 7. Printed Circuit Board Layout

* **Not Applicable:** Subsystem D uses DIN-rail **WAGO 859-796** optocoupler modules and a DIN-rail circuit breaker (`CB2`) wired to terminal blocks, avoiding custom PCB manufacturing.

## 8. Operational Flowchart

```
flowchart TD
    A([PLC Receives Target Blower RPM]) --> B{Preconditions Met, CB2 Closed<br/>& E-Stop Closed? BL-02}
    B -- No --> F1[Set PWM = 0% & Flag Interlock Open]
    B -- Yes --> C{Target RPM Within Verified<br/>Bounds 3000–7350? BL-07}
    C -- No --> F2[Clamp / Reject Command & Log Bound Violation]
    C -- Yes --> D[Map Target RPM to Hardware PWM Duty Cycle on Q0.0]
    D --> E[Capture Blower Tachometer Pulse Period via S7-1200 HSC1]
    E --> G{Pulse Period < 100 ms<br/>While PWM > 0%? BL-05}
    G -- No Tach Loss --> F3[Raise FLT-TACH-LOSS, Zero PWM, Route to Stop/Fault]
    G -- Yes --> H[Compute RPM = 60 / Period_s * PPR BL-04]
    H --> I{Tracking Error Within<br/>±2% Target? SS-03}
    I -- Mismatch Timeout --> F3
    I -- Within Tolerance --> J([Report Valid Measured RPM to Optimizer])

```

## 9. Bill of Materials (BOM) — Subsystem D

*Note: The A. O. Smith 8.9-inch blower (`P/N 100144909`, `13.0 A` continuous, ref. value `$497`) and assembled Lochinvar frame are provided in-kind by Lochinvar and listed at `$0` cash purchase.*

| Schematic Ref | Component Description | Manufacturer | Manufacturer P/N | Distributor | Distributor P/N | Qty | Unit Price | Extended Price | Purchasing URL | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| **BLOW1** | 8.9-Inch Combustion Blower (`120 VAC`, `50/60 Hz`, `13.0 A` continuous, PWM/Tach) | A. O. Smith | 100144909 | Lochinvar (Sponsor) | In-Kind Loan | 1 | \$0.00 | \$0.00 | Sponsor-Supplied Hardware | 
| **CB2** | DIN-Rail Thermal-Magnetic Circuit Breaker (`20 A`, `480 VAC / 125 VDC`, lever) | E-T-A | 4230-T120-K0BE-20A | DigiKey | 4230-T120-K0BE-20A-ND | 1 | \$30.94 | \$30.94 | https://www.digikey.com/en/products/detail/e-t-a/4230-T120-K0BE-20A/7930105 | 
| **U_OPT1, U_OPT2** | 6 mm DIN-Rail Optocoupler Module (`24 VDC` nominal input, `3–30 VDC` / `0.1 A` output, `10 kHz`) | WAGO | 859-796 | DigiKey | 286-859-796-ND | 2 | \$24.50 | \$49.00 | https://www.digikey.com/en/products/detail/wago-corporation/859-796/2414394 | 
| **TOTAL** | **Subsystem D Estimated Total** |  |  |  |  |  |  | **\$79.94** |  | 

## 10. Analysis of Crucial Design Decisions

1. **20 A Thermal-Magnetic Breaker (`CB2`) for `13.0 A` Continuous Load:** Sizing `CB2` at `20 A` satisfies the `125%` continuous-load margin (`16.25 A` required) under **NFPA 70** and accommodates startup surge without nuisance tripping while providing reliable overload and short-circuit protection (`BL-02`).

2. **Pulse-Period Measurement on `S7-1200 HSC1` Using Blower Tachometer Signal:** Using the blower's built-in tachometer output and measuring pulse period ($\Delta t$) in the S7-1200 `HSC1` hardware counter avoids separate handheld tachometer hardware while capturing speed cleanly across `3,000–7,300 RPM` (`SS-03`, `BL-04`).

3. **WAGO 859-796 Optocoupler Isolation (`U_OPT1`, `U_OPT2`):** Using standard 6 mm DIN-rail WAGO `859-796` optocouplers provides clean galvanic isolation on both the PWM command and tachometer feedback lines while fitting neatly on the control panel DIN rail (`BL-03`, `R-14`).

## 11. References

1. A. O. Smith / Lochinvar. *8.9-Inch Combustion Blower Assembly Drawings & Specifications* (`P/N 100144909` / `100347594`).

2. E-T-A Elektrotechnische Apparate GmbH. *4230-T Series Thermal-Magnetic DIN-Rail Circuit Breaker Datasheet* (`4230-T120-K0BE-20A`).

3. WAGO GmbH & Co. KG. *859-796 Optocoupler Module Datasheet*.

4. Siemens AG. *SIMATIC S7-1200 Programmable Controller System Manual — High-Speed Counters (HSC) & Pulse Width Modulation (PWM)*.

5. National Fire Protection Association (NFPA). *NFPA 70: National Electrical Code* & International Electrotechnical Commission (IEC). *IEC 60204-1*.
