# Detailed Design: Subsystem D — Blower Command and Tachometer Interface
**Project:** Automated Combustion Commissioning and Optimization for the Lochinvar Hellcat Combustion System  
**Primary Owner:** Daniel Craig  
**Blower Hardware:** Sponsor-Supplied **A. O. Smith 8.9-inch Blower Assembly** (`P/N 100144909`)  
**PLC I/O Hardware:** **Siemens SIMATIC S7-1200 CPU 1212C DC/DC/DC** (`Q0.0` Hardware PWM + `I0.0` High-Speed Counter `HSC1`) + Opto-Isolated Level Shifter  

---

## 1. Subsystem Function & Architectural Role
Subsystem D commands the rotational speed of the sponsor-supplied **A. O. Smith 8.9-inch combustion blower** (`P/N 100144909`, `3,000–7,300 RPM` operating range per `Table A.1`) and measures its actual speed via tachometer pulse feedback.

### 1.1 Key Detailed Design Engineering Decisions
* **Hardware PWM via S7-1200 Transistor Output (`Q0.0`):** Because the `CPU 1212C DC/DC/DC` features onboard 24 VDC transistor pulse outputs (up to `100 kHz`), it generates a deterministic hardware PWM signal without Linux scheduling jitter. A high-speed opto-isolator / level-shifter board translates the `24 VDC` PLC PWM output to the exact logic voltage (`5 V` or `10 V` / open-collector) verified on the blower control connector (`BL-01`).
* **Pulse-Period Tachometer Measurement (`HSC1`):** At `2 pulses/revolution` across `3,000–7,300 RPM`, the tachometer frequency is:

$$f_{\text{tach}} = \frac{\text{RPM} \times \text{PPR}}{60} = \frac{3000 \times 2}{60} \text{ to } \frac{7300 \times 2}{60} = 100\text{ Hz to } 243.3\text{ Hz}$$

Counting pulses over a 1-second window at `100 Hz` yields only `±1%` quantization resolution. Therefore, the S7-1200 High-Speed Counter (`HSC1` on `I0.0`) is configured in **frequency / pulse-period measurement mode** (measuring pulse period $\Delta t$ with microsecond hardware timer resolution) to comfortably meet the **`±2%` target (`SS-03`)**.
* **Mechanical Guarding & 120 VAC Isolation:** Because the impeller spins up to `7,300 RPM` on an open bench, perforated metal/acrylic **inlet and outlet safety guards** are mounted to the assembly, and **120 VAC line power** is routed exclusively through the **IEC 60204-1 Hardware E-Stop Power Contactor** (`BL-02`).

---

## 2. Inputs, Outputs, and Interfaces

### 2.1 Inputs
* **PLC Speed Command (from Subsystem B):** Target blower speed (`RPM` or `0.0–100.0%` PWM duty cycle).
* **Tachometer Pulse Signal (from Blower):** Open-collector / `0–5 VDC` pulse train from the blower low-voltage harness.
* **Power Supplies:** Switched **120 VAC, 50/60 Hz** blower line power (via E-Stop contactor) and **24 VDC** control supply.

### 2.2 Outputs
* **Conditioned PWM Speed Command (to Blower):** Opto-isolated PWM control signal at verified frequency and duty cycle.
* **Calculated Speed & Validity Status (to Subsystem B / PLC DB):** Filtered `RPM` reading, raw pulse period ($\mu\text{s}$), and `TACH_VALID` boolean flag.
* **Fault Flags:** `FLT-TACH-LOSS` (zero pulses detected while PWM $> 0\%$) and `FLT-BLOW-MISMATCH` ($|\text{RPM}_{\text{meas}} - \text{RPM}_{\text{cmd}}| > \text{tolerance}$).

### 2.3 Signal & Wiring Interface Map

| Signal / Rail | Origin | Electrical Rating | Destination | Protection / Isolation |
|:---|:---|:---|:---|:---|
| **Blower PWM Cmd** | S7-1200 `Q0.0` (`24 VDC` PWM) | Opto-isolated `0–5 V` / `0–10 V` PWM | Blower Control Pin (PWM) | High-speed optocoupler + series current limit |
| **Blower Tach FB** | Blower Control Pin (Tach) | `0–5 VDC` square wave (`100–243 Hz`) | Level shifter → S7-1200 `I0.0` (`HSC1`) | Schmitt-trigger buffer + pull-up resistor |
| **Blower Line Power** | 120 VAC Dedicated Breaker | `120 VAC`, 1-Phase, 50/60 Hz | E-Stop Contactor → Blower AC Plug | Physically segregated (`NFPA 70`); current verified |
| **Guard / E-Stop Interlock** | 22 mm Mushroom NC E-Stop | `24 VDC` safety loop | Safety Contactor Coil + PLC `I0.1` | Cuts 120 VAC line immediately on E-Stop (`V-04`) |

---

## 3. Atomic Specifications

| ID | Specification | Detailed Implementation & Verification Basis |
|:---|:---|:---|
| **BL-01** | The team **shall** verify the exact blower model/revision, connector pinout, line-power requirements, control-signal voltage, PWM frequency/duty requirements, tachometer signal levels, and pulses per revolution. | Confirmed for A. O. Smith `P/N 100144909` (`120 VAC`, 50/60 Hz) during Gate 1 using multimeter, oscilloscope, and handheld optical tachometer (`R-18`). |
| **BL-02** | The low-voltage controller **shall not** directly switch the blower's AC line input unless a specifically rated and approved switching interface is designed for that purpose. | 120 VAC blower power is switched exclusively via a safety-rated mechanical contactor gated by the 24 VDC hardware E-Stop circuit (`NFPA 70`, `IEC 60204-1`). |
| **BL-03** | The interface **shall** use appropriate isolation, protection, and signal conditioning based on verified documentation. | Opto-isolated PWM driver and Schmitt-trigger tachometer conditioner isolate the S7-1200 from blower motor switching noise (`R-14`). |
| **BL-04** | The software **shall** convert tachometer pulses to speed only after the pulses-per-revolution scaling is verified. | `PPR` scaling constant (e.g., `2 PPR`) is locked in the S7-1200 HSC calculation block only after calibration against a handheld laser tachometer (`V-03`). |
| **BL-05** | The software **shall** detect loss of tachometer feedback and flag it instead of treating missing pulses as a valid speed measurement. | Watchdog timer in PLC resets every rising tach edge; if period exceeds `100 ms` (`< 300 RPM`) while commanded duty $> 0\%$, raises `FLT-TACH-LOSS` and halts commands (`R-07`). |
| **BL-06** | The team **shall** test command-to-speed response and repeatability under a gas-free bench setup. | 10-repetition bench sweep across `Table A.1` speeds (`3,013–7,323 RPM`), recording mean, standard deviation, and handheld tach comparison (`SS-03`, `SS-06`, `V-08`). |
| **BL-07** | The system **shall** enforce verified speed-command bounds and **shall** stop new optimization commands when feedback is invalid. | PLC clamps PWM duty cycle to verified min/max RPM bounds (`R-06`) and transitions to `Stop/Fault` if `FLT-TACH-LOSS` or mismatch occurs. |
| **BL-08** | Any blower operating limits used in software **shall** come from the blower documentation and supervisor-approved test plan. | Operating envelope (`3,000–7,350 RPM`) and 120 VAC current draw limits verified against nameplate/breaker rating before bench runs. |
