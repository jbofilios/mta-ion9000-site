# Project Overview

## The Problem

The New York City Transit Authority operates 224 traction power substations that receive high-voltage AC power from Con Edison and convert it to 625V DC for the third rail. When a Con Edison fault occurs — a cable failure, a manhole fire, a transformer degradation — it doesn't just affect Con Edison's infrastructure. It cascades into NYCT equipment, causes service disruptions, and triggers costly emergency responses.

The structural problem is this: **the MTA has no independent data to challenge Con Edison's account of what happened.**

When a fault occurs, Con Edison diagnoses it, classifies the cause, and sets the return-to-service date. If that classification reads "Defective NYCT Equipment" — even when the fault originated upstream in Con Edison's network — the MTA has no objective evidence to dispute it. The burden of proof, and the full cost of the event, falls entirely on the MTA.

This is not a hypothetical risk. As of January 29, 2026, there are **22 open Con Edison-attributed faults** in the official NYCT hold-off log. Some have been open since 2018. None have resulted in a cost-recovery action against Con Edison. The reason: no independent, time-stamped, legally defensible evidence exists.

---

## The Accountability Gap — Documented

### Concourse Yard Incident (January 27, 2026)

A manhole fire at East 205th Street and Paul Avenue caused power loss throughout Concourse Yard at 08:47. The MTA's Power Control Center received its first AMI alert at 09:04 — **17 minutes after the event had already begun** — via Con Edison's own dashboard.

No independent substation data existed. No waveform capture. No MTA-owned timestamp. Con Edison diagnosed the fault (blown limiters), replaced them, and restored service at 16:34. The MTA absorbed the full operational cost and accepted Con Edison's account without independent corroboration.

### Long-Term Unresolved Faults

| Location | Division | Offline Since | Status |
|----------|----------|---------------|--------|
| Battery Park – State Street | IRT | November 2018 | Open 7+ years |
| E. 180th St – Morris Park | IRT | March 2019 | 52 device physically damaged by Con Ed fault |
| Village | IND | July 2025 | Con Edison outage, no ETR |
| Broadway – Cornelia Street | BMT | September 2025 | Con Edison fault, 4+ months open |

These are not edge cases. They represent the operational norm: faults that the MTA absorbs permanently because it lacks the evidence infrastructure to challenge, escalate, or recover costs.

---

## The Solution

The Schneider Electric PowerLogic ION9000, installed at the substation main panel, sits at the exact boundary between Con Edison's network and NYCT's traction power equipment. It provides:

1. **Independent event notification** — PCC receives alerts from NYCT's own instrumentation, not from Con Edison's AMI dashboard
2. **Disturbance direction detection** — determines whether each event originated upstream (Con Edison) or downstream (MTA equipment)
3. **20µs timestamped waveform capture** — irrefutable, microsecond-precision evidence of every voltage event
4. **IEC 61000-4-30 Class A compliance reports** — the legal-grade standard accepted in PSC filings and utility accountability proceedings

This transforms the MTA from a passive recipient of Con Edison's fault classifications into an independent, data-backed counterparty.

---

## Pilot Scope

The recommended initial deployment is **5 substations** selected from the highest-risk Con Edison fault locations in the current hold-off log. Lead candidates:

- E. 180th St – Morris Park (IRT) — documented equipment damage from Con Ed fault
- Battery Park – State Street (IRT) — oldest open fault, 7+ years
- Greenwich (IND) — recent Con Ed fault, 01/27/2026
- Bedford Park (IND) — recent Con Ed fault, 01/26/2026
- Stillwell Yard (BMT) — recent Con Ed fault, ETR unknown

**Total pilot cost: $75K – $150K all-in.** Full financial model: [`business-case.md`](business-case.md)

---

## Prepared By

Accenture / NYCT Power POC Team
January 2026
