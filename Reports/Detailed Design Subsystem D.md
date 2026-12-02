# Detailed Design: Subsystem D — Blower Command and Tachometer Interface
**Project:** Automated Combustion Commissioning and Optimization for the Lochinvar Hellcat Combustion System  
**Customer:** Lochinvar Corporation | **Supervisor:** Ben Putnam | **Instructor:** Christopher Johnson  
**Primary Owner:** Daniel Craig  
**Course:** ECE 4961 Capstone Design 1  

---

## 1. Function of the Subsystem
Subsystem D controls the rotational speed of the sponsor-supplied **A. O. Smith 8.9-inch combustion blower assembly** (`P/N 100144909`, rated `120 VAC`, `50/60 Hz`, operating across `3,013–7,323 RPM` per Sponsor `Table A.1`) and measures its actual speed via tachometer pulse feedback.

Using the **Siemens SIMATIC S7-1200 CPU 1212C DC/DC/DC**, Subsystem D generates a deterministic hardware PWM speed command from transistor output `Q0.0` (isolated and level-shifted to the blower's low-voltage control connector) and captures tachometer pulse periods on `I0.0` using the PLC's onboard 100 kHz **High-Speed Counter (`HSC1`)**.

---

## 2. Specifications and Constraints

### 2.1 Subsystem Specifications

| ID | Specification | Target / Verification Basis |
|:---|:---|:---|
| **BL-01** | The team **shall** verify the exact blower model/revision, connector pinout, line-power requirements, control-signal voltage, PWM frequency/duty requirements, tachometer signal levels, and pulses per revolution. | Confirmed for A. O. Smith `P/N 100144909` during Gate 1 using DMM, oscilloscope, and handheld optical tachometer (`R-18`). |
| **BL-02** | The low-voltage controller **shall not** directly switch the blower's AC line input unless a specifically rated and approved switching interface is designed for that purpose. | `120 VAC` blower power is switched exclusively through safety contactor `K1` gated by the `24 VDC` Hardware E-Stop (`NFPA 70`). |
| **BL-03** | The interface **shall** use appropriate isolation, protection, and signal conditioning based on verified documentation. | High-speed optocoupler isolates `24 VDC` PLC PWM output from blower control logic; Schmitt-trigger buffer conditions tachometer pulses (`R-14`). |
| **BL-04** | The software **shall** convert tachometer pulses to speed only after the pulses-per-revolution scaling is verified. | `PPR` constant (`2 PPR` nominal) is locked in S7-1200 `HSC1` scaling block only after verification against a handheld laser tachometer (`V-03`). |
| **BL-05** | The software **shall** detect loss of tachometer feedback and flag it instead of treating missing pulses as a valid speed measurement. | PLC edge-timeout watchdog raises `FLT-TACH-LOSS` if pulse period exceeds `100 ms` (`< 300 RPM`) while commanded duty $> 0\%$ (`R-07`). |
| **BL-06** | The team **shall** test command-to-speed response and repeatability under a gas-free bench setup. | $\ge 10$-repetition bench sweep across `Table A.1` speeds (`3,013–7,323 RPM`), logging mean $\mu$, std. dev. $\sigma$, and handheld tach error (`SS-06`, `V-08`). |
| **BL-07** | The system **shall** enforce verified speed-command bounds and **shall** stop new optimization commands when feedback is invalid. | PLC clamps PWM duty cycle to verified RPM bounds (`SS-03` target $\pm 2\%$) and transitions to `Stop/Fault` on `FLT-TACH-LOSS` (`V-02`). |
| **BL-08** | Any blower operating limits used in software **shall** come from the blower documentation and supervisor-approved test plan. | Max RPM (`7,350 RPM`) and `120 VAC` current draw verified against nameplate and branch breaker rating prior to testing. |

### 2.2 Subsystem Constraints & Rationale
1. **Physics & Measurement Resolution Constraint (`Tachometer Frequency`):** At `2 pulses/revolution` (`PPR = 2`), the `3,000–7,300 RPM` operating range in `Table A.1` yields a tachometer frequency of:

$$f_{\text{tach}} = \frac{\text{RPM} \times \text{PPR}}{60} = \frac{3000 \times 2}{60} \text{ to } \frac{7300 \times 2}{60} = 100.0\text{ Hz to } 243.3\text{ Hz}$$

Counting pulses over a 1-second gate at `100 Hz` gives only `±1%` quantization resolution (`100 ± 1` counts). Measuring **pulse period ($\Delta t$)** via the S7-1200's microsecond hardware timer (`HSC1` frequency/period mode) achieves `< 0.05%` resolution, easily satisfying `SS-03` (`±2%` target RPM).
2. **Mechanical & Health/Safety Constraint (`H1` / `IEC 60204-1`):** Operating an 8.9-inch impeller up to `7,300 RPM` on an open lab bench poses severe laceration and debris ingestion hazards. Perforated metal/acrylic **inlet and outlet safety guards** are mandatory before energizing `120 VAC` power (`V-04`, `V-08`).
3. **Electrical Separation Constraint (`NFPA 70`):** The blower's `120 VAC` line input must remain physically and electrically segregated from the low-voltage PWM/tachometer harness (`BL-02`), with its `120 VAC` steady-state and inrush current draw verified against the bench circuit breaker.

---

## 3. Overview of Proposed Solution
* **Hardware PWM Speed Drive (`S7-1200 Q0.0`):** The `CPU 1212C DC/DC/DC` transistor output `Q0.0` generates a hardware-timed PWM waveform (`1–5 kHz` carrier, `0–100%` duty cycle). A DIN-rail high-speed optocoupler / level-shifter module (`U_OPT1`) converts the `24 VDC` PLC pulse into an optically isolated `0–5 VDC` (or `0–10 VDC` per Gate 1 pinout confirmation) PWM drive signal for the A. O. Smith blower control connector.
* **Tachometer Pulse Conditioning (`S7-1200 I0.0 / HSC1`):** The blower's open-collector tachometer output is pulled up to `24 VDC` through a current-limiting resistor and buffered through a DIN-rail high-speed optocoupler/Schmitt-trigger module (`U_OPT2`) into `S7-1200` high-speed input `I0.0` (`HSC1`), configured for hardware pulse-period measurement.
* **Safety Power Interlock & Guarding:** `120 VAC` blower power passes through a dedicated thermal-magnetic breaker (`CB2`) and the `IEC 60204-1` Hardware E-Stop contactor (`K1`), while perforated inlet/outlet guards enclose the impeller openings.

---

## 4. Interface with Other Subsystems

| Connected Subsystem | Direction | Communication / Wiring Method | Data / Signals Transferred |
|:---|:---|:---|:---|
| **Subsystem B** (Supervisory & PLC Control) | Bidirectional | S7-1200 Internal Process Image + Ethernet Modbus TCP | **SW → BLOW:** Target speed (`RPM` / PWM duty `%`).<br>**BLOW → SW:** Measured `RPM`, raw pulse period ($\mu\text{s}$), `FLT-TACH-LOSS`, and `FLT-BLOW-MISMATCH`. |
| **Subsystem C** (Actuators & Shared E-Stop) | Shared Safety Power | `120 VAC` switched via shared `IEC 60204-1` Safety Contactor `K1` | Opening Hardware E-Stop `PB1` cuts `120 VAC` to both the blower and `SQM40` actuators simultaneously. |
| **Subsystem E** (Sensor & Data Input) | Output to DAQ | S7-1200 `HSC1` Register | Continuous `[PHYSICAL]` blower `RPM` readings timestamped at `>= 1 Hz` (`SS-04`). |
| **Subsystem F** (Logging & Reporting) | Indirect via SW/DAQ | Logged via S7-1200 telemetry registers | Commanded vs. measured `RPM`, step response, and 10-run repeatability ($\mu, \sigma$) validated against handheld tachometer (`V-03`, `V-08`). |

---

## 5. 3D Model of Custom Mechanical Components
* **Status Statement:** **Still in development.** 3D CAD models for the perforated **blower inlet and outlet mechanical safety guards** and the extruded-aluminum bench mounting bracket for A. O. Smith `P/N 100144909` are still in development because exact bolt-circle and shroud dimensions from the physical blower housing were not finalized by the end of Capstone 1. Multi-view CAD drawings will be completed in Capstone 2 prior to powered blower testing.

---

## 6. Buildable Schematic

### 6.1 Blower PWM, Tachometer & 120 VAC Safety Schematic (Conceptual / Gate 1 Draft)

```
  [120 VAC Breaker CB2 (10A)] ──► [Safety Contactor K1 (NO)] ──► [A. O. Smith 8.9" Blower P/N 100144909]
                                         ▲                        (L / N / PE — Guarded Inlet/Outlet)
                                         │
                                  [Hardware E-Stop PB1 (NC)]

  === NFPA 70 PHYSICAL & GALVANIC ISOLATION BARRIER ===

  [S7-1200 Q0.0 (24V Hardware PWM)] ──► [Opto Level-Shifter U_OPT1] ──( 0–5V/10V PWM )──► Blower PWM Pin
  [S7-1200 I0.0 (HSC1 100kHz Input)] ◄── [Opto Schmitt Buffer U_OPT2] ◄──( 0–5V Tach )───── Blower Tach Pin
                                                                                           Blower GND / +V
```

* **Status Statement (Full Buildable Schematic):** **Still in development.** A complete buildable electrical schematic specifying exact blower connector pin numbers, pull-up resistor values, and verified PWM voltage levels (`5 V` vs. `10 V`) is still in development because exact connector pinout verification on the sponsor-supplied blower revision was not completed by the end of Capstone 1.

---

## 7. Printed Circuit Board Layout
* **Not Applicable:** Subsystem D utilizes DIN-rail optocoupler/level-shifter modules (`U_OPT1`, `U_OPT2`) wired directly to the Siemens S7-1200 terminal blocks, avoiding custom PCB manufacturing.

---

## 8. Operational Flowchart

```mermaid
flowchart TD
    A([PLC Receives Target Blower RPM]) --> B{Preconditions Met &<br/>E-Stop Closed? BL-02}
    B -- No --> F1[Set PWM = 0% & Flag Interlock Open]
    B -- Yes --> C{Target RPM Within Verified<br/>Bounds 3000–7350? BL-07}
    C -- No --> F2[Clamp / Reject Command & Log Bound Violation]
    C -- Yes --> D[Map Target RPM to Hardware PWM Duty Cycle on Q0.0]
    D --> E[Capture Tachometer Pulse Period via S7-1200 HSC1]
    E --> G{Pulse Period < 100 ms<br/>While PWM > 0%? BL-05}
    G -- No Tach Loss --> F3[Raise FLT-TACH-LOSS, Zero PWM, Route to Stop/Fault]
    G -- Yes --> H[Compute RPM = 60 / Period_s * PPR BL-04]
    H --> I{Tracking Error Within<br/>±2% Target? SS-03}
    I -- Mismatch Timeout --> F3
    I -- Within Tolerance --> J([Report Valid Measured RPM to Optimizer])
```

---

## 9. Bill of Materials (BOM) — Subsystem D

*Note: The A. O. Smith 8.9-inch blower (`P/N 100144909`, ref. value `$497`) is provided in-kind by Lochinvar and listed at `$0` cash purchase.*

| Schematic Ref | Component Description | Manufacturer | Manufacturer P/N | Distributor | Distributor P/N | Qty | Unit Price | Extended Price | Purchasing URL |
|:---|:---|:---|:---|:---|:---|---:|---:|---:|:---|
| **BLOW1** | 8.9-Inch Combustion Blower (`120 VAC`, `50/60 Hz`, PWM/Tach) | A. O. Smith | 100144909 | Lochinvar (Sponsor) | In-Kind Loan | 1 | $0.00 | $0.00 | Sponsor-Supplied Hardware |
| **U_OPT1** | DIN-Rail High-Speed Optocoupler Level Shifter (`24 VDC` in → `5 V/12 V` out, up to `100 kHz`) | Phoenix Contact | PLC-OSC-24DC/5DC/100KHZ | DigiKey | 277-15517-ND | 1 | $46.00 | $46.00 | https://www.digikey.com/en/products/detail/phoenix-contact/2902964/4291326 |
| **U_OPT2** | DIN-Rail High-Speed Optocoupler Input Conditioner (`5 VDC` tach in → `24 VDC` PLC `HSC1` out) | Phoenix Contact | PLC-OSC-5DC/24DC/100KHZ | DigiKey | 277-15516-ND | 1 | $46.00 | $46.00 | https://www.digikey.com/en/products/detail/phoenix-contact/2902963/4291325 |
| **CB2** | DIN-Rail Thermal-Magnetic Miniature Circuit Breaker (`1-Pole`, `10 A`, `120 VAC`) | Phoenix Contact | TMC 71B 10A | DigiKey | 277-17256-ND | 1 | $22.00 | $22.00 | https://www.digikey.com/en/products/detail/phoenix-contact/1019969/10293563 |
| **GRD1** | Perforated Aluminum Sheet (`12"x24"`, `0.063"` thick) + Mounting Standoffs for Blower Inlet/Outlet Guards | McMaster-Carr | 92725T51 | McMaster-Carr | 92725T51 | 1 | $38.50 | $38.50 | https://www.mcmaster.com/92725T51/ |
| **TACH1** | Digital Non-Contact Laser/Photo Tachometer (`2.5–99,999 RPM`, `±0.05%` accuracy) | Extech | 461895 | DigiKey | 461895-ND | 1 | $89.00 | $89.00 | https://www.digikey.com/en/products/detail/extech-instruments/461895/4810212 |
| **MET1** | Digital Clamp Multimeter (`AC Current` & Voltage verification) | Klein Tools | CL120 | Amazon / Grainger | CL120 | 1 | $54.00 | $54.00 | https://www.grainger.com/product/KLEIN-TOOLS-Clamp-Meter-Digital-55JK89 |
| **TOTAL** | **Subsystem D Estimated Total** | | | | | | | **$295.50** | |

---

## 10. Analysis of Crucial Design Decisions
1. **Pulse-Period Measurement on `S7-1200 HSC1` vs. 1-Second Pulse Counting:** At `3,000 RPM` and `2 PPR`, the tachometer outputs `100 Hz` (`10.0 ms` period). Counting integer edges over `1.0 s` introduces `±1.0%` quantization error before accounting for analog/speed ripple. Using the S7-1200 `HSC1` hardware frequency/period measurement captures pulse period down to microsecond precision (`< 0.05%` quantization error), ensuring the `±2%` RPM specification (`SS-03`) is easily met and verified against `TACH1` (`V-03`, `V-08`).
2. **High-Speed (`100 kHz`) Optocouplers (`U_OPT1`, `U_OPT2`):** Standard mechanical or low-speed opto-relays distort PWM duty cycles above `500 Hz`. Using dedicated `100 kHz` solid-state optocouplers preserves PWM edge fidelity while protecting the S7-1200 from blower motor EMI and ground loops (`BL-03`).
3. **Physical Guarding & Current Verification (`H1`, `BL-08`):** Adding perforated inlet/outlet guards (`GRD1`) and verifying `120 VAC` running/inrush current with clamp meter `MET1` prevents mechanical injury at `7,300 RPM` and prevents nuisance breaker trips.

---

## 11. References
1. A. O. Smith / Lochinvar. *8.9-Inch Combustion Blower Assembly Drawings & Specifications* (`P/N 100144909` / `100347594`).
2. Siemens AG. *SIMATIC S7-1200 Programmable Controller System Manual — High-Speed Counters (HSC) & Pulse Width Modulation (PWM)*.
3. Lochinvar Corporation. *Hellcat Service Manual & Sponsor 1,000,000 BTU/h Operating Curve Table (`Table A.1`)*.
4. International Electrotechnical Commission (IEC). *IEC 60204-1: Safety of Machinery — Electrical Equipment of Machines*.
