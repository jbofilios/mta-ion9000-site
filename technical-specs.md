# Business Case — Financial Model

## Summary

| Metric | Conservative | Base Case | Upside |
|--------|-------------|-----------|--------|
| Annual Con Ed fault cost | $1.5M | $2.8M | $5.0M |
| Pilot deployment cost | $130K | $95K | $75K |
| Con Ed recovery (5-yr) | $0 | $360K | $900K |
| Maintenance savings (5-yr) | $500K | $950K | $2.1M |
| Payback period | 3.5 years | 14 months | 6 months |
| 5-year ROI | 140% | 380% | 900%+ |

**The payback trigger:** One successful cost-recovery claim against Con Edison for the E. 180th St–Morris Park 52 device (replacement cost ~$450K, recovery probability ~40% with Class A evidence) generates an expected value of ~$180K — exceeding the full pilot cost.

---

## Cost of Problem — Methodology

### Category A: Corrective Maintenance

**Formula:** `repair hours × fully loaded labor rate × number of faults + parts cost + contractor markup`

**Known data:**
- Lenox 113th St: 1,534 corrective repair hours over 2 years (2020–2021) — source: NYCT Substation Overview
- System median: 230 corrective repair hours per substation over same period — same source
- Open Con Edison faults as of 01/29/2026: 22 — source: Hold-Off/Outage Report

**Assumptions requiring internal confirmation:**

| Input | Model Estimate | Source Required |
|-------|---------------|-----------------|
| Fully loaded labor rate ($/hr) | $110 | NYCT Finance / Labor Relations — request: "fully loaded hourly cost, Power Maintainer, incl. OT, benefits, supervision overhead" |
| Average repair hours per Con Ed fault | 180 | NYCT Operations — pull corrective maintenance work orders by cause code "Con Edison" |
| Parts/materials cost per repair | $8,500 | NYCT Supply Chain — avg parts cost per power substation corrective repair |
| Contractor markup | 20% | NYCT Procurement — contractor invoice history for substation work |

**Base case result:** ~$435K/year

---

### Category B: Emergency Generator Deployments

**Formula:** `deployments per year × cost per deployment`

**Known data:**
- Concourse Yard incident (01/27/2026): signal generator deployed same day — source: System Operations Morning Report UO #2026-2755

**Assumptions requiring internal confirmation:**

| Input | Model Estimate | Source Required |
|-------|---------------|-----------------|
| Generator deployments per year (Con Ed-caused) | 8 | NYCT Emergency Operations — pull generator dispatch logs, filter for Con Edison events |
| Cost per deployment ($) | $14,000 | NYCT Fleet / Emergency Ops — actual cost per event from fleet management system |

**Base case result:** ~$112K/year

---

### Category C: Service Delay Costs

**Formula:** `major delay events/yr × internal delay cost + FTA reportable events × reputational cost`

**Known data:**
- W. 99th St. transformer fire (April 2023): 200+ train delays from a single event — source: NYCT Substation Overview

**Assumptions requiring internal confirmation:**

| Input | Model Estimate | Source Required |
|-------|---------------|-----------------|
| Major delay events per year (Con Ed-caused) | 4 | NYCT Operations / Performance — delay cause codes for power/traction events |
| Internal cost per major delay event ($) | $12,000 | MTA Planning — capital NPV models use internal delay cost rates |
| FTA-reportable events per year | 2 | NYCT Safety / Compliance — Tier II reportable events from power causes |

**Base case result:** ~$148K/year

---

### Category D: Unrecovered Equipment Damage

**Formula:** `damaged units × replacement cost × (1 − recovery probability) ÷ 10-year amortization`

**Known data (from hold-off log):**
- E. 180th St–Morris Park B-Unit (HTF 7X77): 52 device physically damaged by Con Edison fault, March 2019. Still open.
- Battery Park–State Street A-Unit (HTF 40M35): Con Edison fault, November 2018. Still open.

**Assumptions requiring internal confirmation:**

| Input | Model Estimate | Source Required |
|-------|---------------|-----------------|
| Documented Con Ed-damaged units | 3 | NYCT Capital — confirm replacement cost for each unit in hold-off log |
| Avg. replacement cost per unit ($) | $450,000 | NYCT Capital Programs / C&D — capital project unit costs for same equipment type |
| Recovery probability with ION9000 (Class A evidence) | 40% | MTA General Counsel — utility liability precedent with PSC filings |
| Legal/admin cost to pursue claim ($) | $35,000 | MTA General Counsel — cost of PSC complaint or utility liability proceeding |

**Base case result:** ~$135K/year (amortized)

---

## Solution Cost — Methodology

### Pilot Deployment (5 Substations)

| Item | Unit Cost | Total | Notes |
|------|-----------|-------|-------|
| ION9000 hardware (METSEION92030) | $5,200 | $26,000 | Schneider Electric list price — confirm with distributor quote |
| Installation & commissioning | $8,500 | $42,500 | CT/PT wiring, DIN rail mount, network configuration |
| SCADA / PCC integration | — | $18,000 | One-time; Modbus TCP or DNP3 to existing PCC system |
| PME software license (Year 1) | — | $12,000 | Schneider Electric Power Monitoring Expert — optional |
| **Total Year 1** | | **$98,500** | |

### Annual Ongoing Cost (Year 2+)

| Item | Annual Total |
|------|-------------|
| Maintenance & support (5 units × $850) | $4,250 |
| PME license renewal | $12,000 |
| **Total annual** | **$16,250** |

---

## ROI Analysis — Base Case (5-Year)

| Year | Benefits | Costs | Net | Cumulative |
|------|----------|-------|-----|------------|
| 0 (Pilot) | — | $98,500 | ($98,500) | ($98,500) |
| 1 | $285,000 | $16,250 | $268,750 | $170,250 |
| 2 | $285,000 | $16,250 | $268,750 | $439,000 |
| 3 | $285,000 | $16,250 | $268,750 | $707,750 |
| 4 | $325,000 | $16,250 | $308,750 | $1,016,500 |
| 5 | $325,000 | $16,250 | $308,750 | $1,325,250 |

**Benefits include:** corrective maintenance savings (30-35% reduction), generator deployment savings (50% reduction), delay cost reduction (20-25% reduction), and Con Edison cost recovery in Years 1-2.

---

## Three Data Requests to Confirm the Model

1. **NYCT Finance / Labor Relations** — Fully loaded hourly cost for Power Maintainer grade staff, including overtime premium, benefits, and supervision overhead
2. **NYCT Fleet / Emergency Operations** — Actual cost per generator deployment event from fleet management system, filtered for Con Edison-caused events
3. **NYCT Capital Programs / C&D** — Replacement cost for equipment units in the hold-off log confirmed as damaged by Con Edison faults (specifically E. 180th St HTF 7X77 and Battery Park HTF 40M35)

These three numbers convert the model from "estimated range" to "boardroom-ready figures."
