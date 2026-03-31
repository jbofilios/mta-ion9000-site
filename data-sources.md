# Technical Specifications — PowerLogic ION9000

## Device Overview

| Field | Value |
|-------|-------|
| Product name | PowerLogic ION9000 |
| Model number | METSEION92030 |
| Form factor | DIN mount, no display, HW kit |
| Manufacturer | Schneider Electric |
| Availability | Stock — normally stocked in distribution |
| Warranty | 18 months |
| Weight | 3.3 lb (1.5 kg) |
| Dimensions | 6.3" × 5.3" × 6.3" (W × D × H) |

---

## Measurement Capabilities

### Power Quality Analysis
- EN 50160 compliance checking
- IEEE 519 harmonic limit and compliance reporting
- **IEC 61000-4-30 Class A compliance reporting** ← legal-grade standard
- Waveform capture
- Total demand distortion (TDD)
- Total harmonic distortion (THD)
- Harmonics up to 63rd (127th with software)
- **Disturbance direction detection** ← upstream vs. downstream origin
- Voltage dip, swell, and transient detection
- Half-cycle data acquisition
- **Transient detection: 20µs** ← microsecond timestamping

### Type of Measurement
- Voltage sags and swells
- Current sags and swells
- Voltage, current, frequency
- Active and reactive power (total and per phase)
- Apparent power (total and per phase)
- Power factor (total and per phase)
- Active and reactive energy
- Apparent energy
- Harmonic distortion (I THD & U THD)

### Accuracy
| Parameter | Accuracy | Standard |
|-----------|----------|----------|
| Voltage | ±0.1% | IEC 61557-12 |
| Current | ±0.1% | IEC 61557-12 |
| Active energy | Class 0.1S | IEC 62053-22 |
| Active energy | Class 0.1 | ANSI C12.20 |
| Reactive energy | Class 0.5S | IEC 62053-24 |
| Power factor | Class 0.5 | IEC 61557-12 |

---

## Communications — SCADA Integration

### Supported Protocols
| Protocol | Interface | Speed |
|----------|-----------|-------|
| Modbus TCP | Ethernet | 10/100 Mbit/s |
| DNP3 TCP | Ethernet | 10/100 Mbit/s |
| IEC 61850 | Ethernet | 10/100 Mbit/s |
| Modbus RTU | RS485 | 2400–115200 bps |
| DNP3 | RS485 | 2400–115200 bps |
| ION | RS485 / Ethernet | — |

### Physical Ports
- 2× RJ45 Ethernet (10/100BASE-TX) — supports daisy chain
- 2× RS485 removable screw terminal block
- Ethernet/serial gateway functionality

### Time Synchronization
- GPS
- IRIG-B
- NTP / SNTP
- PTP (IEEE 1588)

### NYCT Integration Path
The ION9000 is compatible with existing PCC SCADA infrastructure via Modbus TCP or DNP3. No proprietary gateway required. Integration effort estimated at 1–2 days per substation for network configuration and point mapping.

---

## Data Logging

| Feature | Specification |
|---------|---------------|
| Memory | 2 GB onboard |
| Logging modes | Continuous or snapshot |
| Log types | Event logs, alarm logs, data logs, power outage logs, config change logs, user login/logout |
| Sequence of events | Yes — timestamped to GPS/NTP |
| Min/max logging | Instantaneous values |
| Trending | Yes — with forecasting |

---

## Cybersecurity

- Syslog protocol support
- Robust security logs
- Port hardening
- Enable/disable individual communication ports
- **Hardware metrology lock** — tamper-proof settings protected by sealable cover
- TLS 1.2 for web services

The hardware metrology lock ensures data integrity for use in legal or regulatory proceedings. Once sealed, no configuration changes can be made without physical access and documentation.

---

## Web Services

- Web page and captured waveform viewing
- IEEE 519 pass/fail reports
- EN 50160 pass/fail reports
- ITIC (CBEMA) curve
- NEMA motor derating curve
- Alarm notification by email (SMTP)
- Push historical data via email
- SNMP support
- EcoStruxure Power Events Analysis integration

---

## Environmental

| Parameter | Specification |
|-----------|---------------|
| Operating temperature | -13°F to 158°F (-25°C to 70°C) |
| Storage temperature | -40°F to 185°F (-40°C to 85°C) |
| Relative humidity | 5–95% |
| IP protection (front) | IP65 |
| IP protection (rear) | IP30 |
| Operating altitude | 0–9,842 ft (0–3,000 m) |
| Installation category | III |

---

## Standards Compliance

ANSI C12.20 · ANSI C37.90.1 · IEC 61000-4-15 · **IEC 61000-4-30** · IEC 61010-1 · IEC 61326-1 · IEC 61557-12 · **IEC 61850** · IEC 62052-11 · IEC 62052-31 · IEC 62053-22 · IEC 62053-23 · IEC 62053-24 · IEC 62586 · UL 61010-1

Quality certifications: ISO 9001 · ISO 14000

---

## Installation at NYCT Substations

### Mounting
DIN rail mount — installs inside existing substation panel enclosures. Dimensions (6.3" × 6.3" footprint) are compatible with standard substation panel DIN rail configurations.

### Input Connections
- Voltage inputs via Potential Transformers (PTs) — scales high voltage to 57–400V AC at meter terminals
- Current inputs via Current Transformers (CTs) — scales to 1A or 5A secondary; up to 5 external CT inputs
- 8 digital inputs (30V AC / 60V DC)
- 4 digital outputs + 2 Form C relays

### Power Supply
- 90–480V AC, 45–66 Hz (±10%)
- 38 VA typical, 80 VA maximum at 480V AC
- Ride-through: 100ms at 120V, 400ms at 240V, 1,200ms at 480V

### Recommended Placement
Main panel, between HT switchgear (52 device) output and substation bus — this position provides full upstream and downstream visibility at the utility/MTA boundary.
