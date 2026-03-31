# MTA NYCT — ION9000 Power Accountability Microsite

**Third Rail at Risk: Making the case for independent power quality monitoring at NYCT substations.**

This microsite presents the business case for deploying the Schneider Electric PowerLogic ION9000 at NYCT traction power substation main panels — closing the accountability gap between Con Edison and MTA for power quality faults.

---

## Live Demo

Deploy via GitHub Pages by enabling it on the `main` branch from `/` (root). The site is a single self-contained HTML file with no external dependencies beyond Google Fonts.

---

## What's Inside

```
mta-ion9000-site/
├── index.html          # Full microsite — single file, no build step
├── README.md           # This file
├── LICENSE             # MIT License
├── .gitignore          # Standard web project ignores
└── docs/
    ├── overview.md         # Project narrative and context
    ├── data-sources.md     # Source documents and data lineage
    ├── business-case.md    # Financial model assumptions & methodology
    └── technical-specs.md  # ION9000 specifications and integration notes
```

---

## Sections

| # | Section | Description |
|---|---------|-------------|
| Hero | Live fault ticker | Real-time Con Edison fault alerts from 01/28/2026 hold-off report |
| 01 | The Problem | Three-card narrative — 36% poor substations, 17-min blind spot, $0 recovered |
| 02 | The Solution | ION9000 capabilities translated into accountability language |
| 03 | Interactive Diagram | Clickable substation power flow — Con Edison → ION9000 → MTA traction |
| 04 | Complete Outage Log | All 22 Con Edison-attributed faults from official hold-off report, filterable |
| 05 | Before & After | What changes operationally and financially with the meter deployed |
| 06 | Business Case | Cost breakdown, pilot ROI, scenario analysis (Conservative / Base / Upside) |
| CTA | Act Now | Next steps for MTA leadership |

---

## Data Sources

All data is drawn from official NYCT operational documents:

- **System Operations Morning Report** — 01/28/2026 (unusual occurrences + power operations)
- **Hold-Off/Troubles Equipment Outages Report** — 01/29/2026 (22 Con Edison faults)
- **NYCT Substation Overview** — July 13, 2023 visit to Lenox/113th St. substation
- **Schneider Electric ION9000 Product Data Sheet** — METSEION92030, Dec 8, 2025
- **MTA POC Presentation** — SubstationION9000POC.pptx (Accenture / NYCT Power Team)

See [`docs/data-sources.md`](docs/data-sources.md) for full lineage.

---

## Key Narrative Anchors

- **Concourse Yard, 01/27/2026** — Manhole fire. PCC received AMI alert 17 minutes after the event started, via Con Edison's own dashboard. No independent substation data.
- **Battery Park–State Street** — Con Edison fault open since November 2018. 7+ years. No ETR. No cost recovery.
- **E. 180th St–Morris Park** — 52 device physically damaged by Con Edison fault in March 2019. Still open. Equipment replacement cost: ~$450K.
- **22 open faults systemwide** as of 01/29/2026 across all three divisions (BMT · IND · IRT).

---

## Financial Summary (Base Case)

| Metric | Value |
|--------|-------|
| Annual Con Edison fault cost (est.) | $830K – $2M+ |
| 5-substation pilot cost (all-in) | $75K – $150K |
| Payback period | ~14 months |
| 5-year ROI | 380% |
| Payback trigger | 1 cost-recovery claim vs. Con Edison |

Full model: [`docs/business-case.md`](docs/business-case.md)

---

## ION9000 — Why This Meter

The Schneider Electric PowerLogic ION9000 (METSEION92030) is the only meter in its class that provides:

- **Disturbance direction detection** — determines whether a fault originated upstream (Con Edison) or downstream (MTA equipment)
- **20µs transient detection** — microsecond-precision timestamping of every voltage event
- **IEC 61000-4-30 Class A compliance reporting** — the legal-grade standard accepted in utility accountability proceedings
- **SCADA-ready output** — Modbus TCP, DNP3, IEC 61850 — fully compatible with existing PCC infrastructure

See [`docs/technical-specs.md`](docs/technical-specs.md) for full specifications.

---

## Deployment

### GitHub Pages (recommended)

1. Fork or clone this repository
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)` folder
4. Site will be live at `https://[your-username].github.io/mta-ion9000-site/`

### Local

```bash
git clone https://github.com/[your-username]/mta-ion9000-site.git
cd mta-ion9000-site
open index.html
# or: python3 -m http.server 8080
```

No build step. No dependencies. No package.json. Just HTML.

---

## Prepared By

**Accenture / NYCT Power POC Team**
Schneider Electric PowerLogic ION9000 — METSEION92030

*Confidential / Restricted — MTA Internal Use*

---

## License

MIT License — see [`LICENSE`](LICENSE)
