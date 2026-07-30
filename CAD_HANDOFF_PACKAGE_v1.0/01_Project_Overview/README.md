# Foldable Car Sunshade
## Project Repository

---

## What This Project Is

Design and bring to market a **manually deployable, foldable car sunshade** optimized for hot-climate markets (GCC primary), manufactured at the lowest viable cost, with a genuine differentiation strategy based on wind reliability rather than price alone.

This is not an invention of a new product category. Manual umbrella-style car sunshades exist globally at $45–400. The project's thesis is that current products share a documented, systemic failure mode (wind-detachment of the fabric from the frame) and that solving that failure mode — not merely offering lower cost — is the viable competitive angle.

---

## Current Status

**Stage 1A — Evidence Validation Sprint (Not Yet Started)**

Gate 0 passed. Gate 1 passed with conditions. A 12-work-package validation sprint is defined and ready to execute. Architecture and engineering are locked until the sprint closes.

See `PROJECT_STATUS.md` for the full open task list and risk register.

---

## Stage Gate Summary

| Gate | Decision | Confidence |
|---|---|---|
| Stage 0 — Project Definition | ✅ GO to Stage 1 | 90% |
| Stage 1 — Discovery & Feasibility | ✅ GO WITH CONDITIONS | 78% |
| Stage 1 Committee Assessment | ✅ GO WITH CONDITIONS | Moderate |
| Stage 1A Gate | 🔴 CLOSED — Sprint required before Stage 2 | — |

---

## Product Vision

A foldable manual car canopy that:
- Deploys in under 10 seconds by one person
- Requires no drilling, no permanent installation, no electronics
- Survives real GCC climate conditions (UV, heat, wind)
- Fits most sedans and SUVs universally
- Can be manufactured at a gross margin above 50%
- Targets export to GCC, Egypt, North Africa, Australia, and Texas

---

## Key Engineering Constraints

- No electronics, motors, or batteries
- No spring-assist or auto-erect mechanisms (patent risk zone)
- Standard profiles and fasteners only
- Minimal machining and welding
- Manufacturing processes: tube cutting/bending, sewing, injection molding, simple assembly

---

## The Core Problem Being Solved

From Stage 1 committee research (FACT, multiple independent sources):

> "The single most consistent customer complaint across all brands: fabric separates from the ribs in wind above ~15 mph, despite marketing claims of 25–30 mph resistance."

Several manufacturers market this detachment as an intentional safety feature. Customers experience it as the product's primary failure. Solving this — not reducing cost — is the differentiation opportunity.

---

## Repository Structure

```
Foldable-Car-Sunshade/
├── README.md                    ← You are here
├── PROJECT_INDEX.md             ← Full document and image registry
├── PROJECT_STATUS.md            ← Current stage, open tasks, risks
├── DECISION_LOG.md              ← All key decisions extracted from documents
├── CHANGE_LOG.md                ← Repository history
│
├── 00_Project_Admin/            ← PMO admin, meeting notes, correspondence
├── 01_Project_Governance/       ← Stage gate documents
│   ├── Stage_0_Project_Definition.md
│   ├── Stage_1_Discovery.md
│   └── Stage_1_Committee_Assessment.md
├── 02_Validation/               ← Validation planning and execution
│   ├── Stage_1A_Validation_Plan.md
│   └── Stage_1A/
│       └── Stage_1A_Work_Packages.md
├── 03_Research/                 ← Market and technical research
│   ├── Competitors/             ← 7 competitor reference images
│   ├── Patents/                 ← Patent search results (pending)
│   └── Customer_Research/       ← VoC, user studies (pending)
├── 04_Evidence/                 ← Physical test evidence (all pending)
│   ├── Photos/
│   ├── Videos/
│   ├── BOM/
│   ├── RFQs/
│   ├── Wind_Test/
│   ├── Heat_Test/
│   └── UV_Test/
├── 05_Architecture/             ← LOCKED until Stage 1A passes
├── 06_Engineering/              ← LOCKED until Stage 1A passes
├── 07_Prototype/                ← LOCKED until Stage 1A passes
├── 08_Manufacturing/            ← LOCKED until Stage 1A passes
└── 09_Final/                    ← LOCKED
```

---

## Next Actions

1. **Immediate:** Make two PMO decisions — UV testing (outsource vs. DIY) and target production volume
2. **Week 1:** Source real GCC parked-vehicle surface temperature data (unlocks WP-07)
3. **Week 1:** Place WP-01 competitor purchase orders (gates the entire sprint)
4. **Parallel:** Engage patent search firm for WP-10 Phase A (fully independent of hardware delivery)
5. **Separate workstream:** Commission GCC market demand research (not covered by WP-01–12)

---

## Critical Unknowns (All blocking Stage 2)

1. Wind-detachment root cause — strap-tensioning vs. frame vs. fabric joint (WP-05)
2. GCC market demand at viable scale (separate workstream)
3. Patent freedom-to-operate for manual non-spring design (WP-10)
4. Whether <10-second deployment is achievable alongside safe strap tensioning (WP-11)
5. Fabric/plastic survivability under Gulf heat and UV (WP-06, WP-07)
6. Local manufacturing feasibility — full BOM vs. assembly only (WP-08, WP-09)
7. Target production volume — a PMO decision, not a research finding

---

## References (from Stage 1)

- Emergen Research — Car Sun Shades Market (8–10% CAGR projection)
- Dataintelo — Global Car Sun Shades Market Report
- Amazon/eBay/AliExpress — Price band data ($45–400 across manual/semi-auto/automatic tiers)
- Lanmodo — Market leader, Kickstarter 2017, current retail $270–400
- Reddit r/carIndia, r/Business_in_China — Customer complaint primary sources
- US Patent US7509967B2 — Spring/hinge-actuated umbrella-tent frame mechanism (status unverified)
- Shaoxing umbrella manufacturing cluster (Alibaba supplier listings) — China manufacturing base
