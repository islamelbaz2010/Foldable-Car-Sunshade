# PROJECT INDEX
## Foldable Car Sunshade

_Auto-generated 2026-07-29. Last updated 2026-07-30 — RFQ_v0 reference manufacturing package added._

---

## Document Registry

| # | Document Name | Stage | Version | Purpose | Location | Dependencies | Status |
|---|---|---|---|---|---|---|---|
| 1 | Stage_0_Project_Definition | Stage 0 | 1.0 | Define product vision, requirements, constraints, risks, and initial decisions | `01_Project_Governance/Stage_0_Project_Definition.md` | None | ✅ CLOSED — PASSED (90% confidence) |
| 2 | Stage_1_Discovery | Stage 1 | 1.0 | Global market research, competitor analysis, patent landscape, manufacturing feasibility, investment memo | `01_Project_Governance/Stage_1_Discovery.md` | Stage_0_Project_Definition | ✅ CLOSED — GO WITH CONDITIONS (78% confidence) |
| 3 | Stage_1_Committee_Assessment | Stage 1 | 1.0 | Independent product development committee deep-dive: market intelligence, reverse engineering, patent risk, manufacturing feasibility, cost analysis, SWOT, PMO decision | `01_Project_Governance/Stage_1_Committee_Assessment.md` | Stage_1_Discovery | ✅ CLOSED — GO WITH CONDITIONS (Moderate confidence) |
| 4 | Stage_1A_Validation_Plan | Stage 1A | 1.0 | Defines how to obtain evidence for every high-priority unknown before architecture begins; 10 ranked assumptions, competitor purchase plan, teardown protocol, failure analysis, user testing, cost validation, exit gate | `02_Validation/Stage_1A_Validation_Plan.md` | Stage_1_Committee_Assessment | 🟡 ACTIVE — Gate CLOSED, validation sprint not yet started |
| 5 | Stage_1A_Work_Packages | Stage 1A | 1.0 | Execution-ready work packages (WP-01 through WP-12): procurement, teardown, BOM analysis, failure analysis, wind testing, UV testing, heat testing, manufacturing RFQs, supplier validation, patent FTO, customer validation, cost validation | `02_Validation/Stage_1A/Stage_1A_Work_Packages.md` | Stage_1A_Validation_Plan | 🟡 ACTIVE — Not started |
| 6 | REPOSITORY_READINESS_REPORT | Governance | 1.0 | Full repository governance audit — structure, consistency, traceability, completeness, and baseline recommendation (APPROVE WITH CONDITIONS) | `REPOSITORY_READINESS_REPORT.md` | All documents | ✅ ISSUED 2026-07-30 |
| 7 | BASELINE_v1.0_RELEASE_NOTES | Governance | 1.0 | v1.0 baseline release notes — scope, included documents, decisions, limitations, next stage, and freeze confirmation | `BASELINE_v1.0_RELEASE_NOTES.md` | REPOSITORY_READINESS_REPORT | ✅ APPROVED — Freeze confirmed 2026-07-30 |
| 8 | BASELINE_CERTIFICATE | Governance | 1.0 | Formal baseline certificate — repository version, approval date, composite hash, frozen documents, decision summary, freeze statement | `BASELINE_CERTIFICATE.md` | BASELINE_v1.0_RELEASE_NOTES | ✅ ISSUED 2026-07-30 |
| 9 | EXECUTION_AUTHORIZATION | Governance | 1.0 | Stage 1A sprint execution authorization — authorized WPs, immediate PMO actions, open decisions, budget authorization, architecture lock confirmation | `EXECUTION_AUTHORIZATION.md` | BASELINE_CERTIFICATE | ✅ ISSUED 2026-07-30 |
| 10 | FINAL_REPOSITORY_AUDIT | Governance | 1.0 | Post-correction verification audit — before/after comparison, all corrections closed, final scores (94/100), final readiness verdict | `FINAL_REPOSITORY_AUDIT.md` | All governance documents | ✅ ISSUED 2026-07-30 |

---

## Sprint 01 Execution Assets

| # | File | Purpose | Location | Status |
|---|---|---|---|---|
| S01-01 | 01_Purchase_List.md | Unit register (B1–R2), budget table, listing archive log, receipt log, exit criteria | `00_Project_Admin/Sprint_01/01_Purchase_List.md` | ⬜ Ready — not started |
| S01-02 | 02_Inspection_Checklist.md | 12-section per-unit as-received inspection (packaging → deployment → sign-off) | `00_Project_Admin/Sprint_01/02_Inspection_Checklist.md` | ⬜ Ready — not started |
| S01-03 | 03_Teardown_Checklist.md | Pre-teardown photo protocol, disassembly sequence (B1–B7), reassembly, sign-off | `00_Project_Admin/Sprint_01/03_Teardown_Checklist.md` | ⬜ Ready — not started |
| S01-04 | 04_BOM_Template.csv | 22-column BOM with 29 pre-populated rows; custom components flagged for WP-08 RFQ | `00_Project_Admin/Sprint_01/04_BOM_Template.csv` | ⬜ Ready — not started |
| S01-05 | 05_Component_Numbering.md | Component ID system: [Unit-ID]-[Category]-[Sequence]; unit and category code tables | `00_Project_Admin/Sprint_01/05_Component_Numbering.md` | ⬜ Ready — not started |
| S01-06 | 06_Photography_Checklist.md | 19 shot codes, 12 stages, ~50–60 mandatory shots/unit, naming convention, storage path | `00_Project_Admin/Sprint_01/06_Photography_Checklist.md` | ⬜ Ready — not started |
| S01-07 | 07_Test_Log.csv | Pre-populated test rows: functional, wind (stepped), UV, heat, water, failure notes | `00_Project_Admin/Sprint_01/07_Test_Log.csv` | ⬜ Ready — not started |
| S01-08 | 08_Findings_Log.md | Findings table, critical findings register, failure hypothesis tracking, divergence log | `00_Project_Admin/Sprint_01/08_Findings_Log.md` | ⬜ Ready — not started |
| S01-09 | 09_Daily_Log.md | Daily log template, Day 1–2 entries pre-populated, Gate A and Gate B log blocks | `00_Project_Admin/Sprint_01/09_Daily_Log.md` | ⬜ Ready — not started |
| S01-10 | 10_Sprint_Backlog.md | 43 tasks (T-00–T-42), definitions of done, evidence required per task | `00_Project_Admin/Sprint_01/10_Sprint_Backlog.md` | ⬜ Ready — not started |
| S01-11 | 11_Sprint_Kanban.md | Kanban board (Backlog / Ready / Doing / Blocked / Done); T-09 only task ready Day 1 | `00_Project_Admin/Sprint_01/11_Sprint_Kanban.md` | ⬜ Ready — not started |
| S01-12 | 12_Sprint_Report_Template.md | Sprint close template: unit register, task completion, findings, budget actuals, gate status | `00_Project_Admin/Sprint_01/12_Sprint_Report_Template.md` | ⬜ Ready — fill at sprint close |

---

## Image Registry

| File | Description | Location |
|---|---|---|
| Competitor_01.jpg | Competitor product reference image 1 | `03_Research/Competitors/Competitor_01.jpg` |
| Competitor_02.jpg | Competitor product reference image 2 | `03_Research/Competitors/Competitor_02.jpg` |
| Competitor_03.jpg | Competitor product reference image 3 | `03_Research/Competitors/Competitor_03.jpg` |
| Competitor_04.jpg | Competitor product reference image 4 | `03_Research/Competitors/Competitor_04.jpg` |
| Competitor_05.jpg | Competitor product reference image 5 | `03_Research/Competitors/Competitor_05.jpg` |
| Competitor_06.jpg | Competitor product reference image 6 (print layout) | `03_Research/Competitors/Competitor_06.jpg` |
| Competitor_07.jpg | Competitor product reference image 7 (print layout) | `03_Research/Competitors/Competitor_07.jpg` |

---

## Folder Structure

```
Foldable-Car-Sunshade/
├── 00_Project_Admin/            — PMO admin, meeting notes, correspondence
│   ├── Sprint_01/               — Sprint 01 execution assets (12 files, all ready)
│   └── RFQ_v0/                  — Reference Manufacturing Package V0 (8 files — for factory quotation)
├── 01_Project_Governance/       — Stage gate documents (Stage 0, 1, Committee Assessment)
├── 02_Validation/               — Validation plan and work packages
│   └── Stage_1A/                — Stage 1A work package execution files
├── 03_Research/                 — Market and technical research
│   ├── Competitors/             — Competitor images and teardown data (7 images)
│   ├── Patents/                 — Patent search results and FTO documents
│   └── Customer_Research/       — VoC, user studies, review analysis
├── 04_Evidence/                 — Physical test evidence
│   ├── Photos/                  — Test and teardown photography
│   ├── Videos/                  — Deployment cycle and failure videos
│   ├── BOM/                     — Bill of Materials analysis outputs
│   ├── RFQs/                    — Supplier quotes
│   ├── Wind_Test/               — Wind test logs and data
│   ├── Heat_Test/               — Heat test logs and data
│   └── UV_Test/                 — UV degradation test logs and data
├── 05_Architecture/             — LOCKED — requires Stage 1A gate pass
├── 06_Engineering/              — LOCKED — requires Stage 1A gate pass
├── 07_Prototype/                — LOCKED — requires Stage 1A gate pass
├── 08_Manufacturing/            — LOCKED — requires Stage 1A gate pass
└── 09_Final/                    — LOCKED — final deliverables
```

---

## Reference Manufacturing Package — RFQ_v0

| # | File | Purpose | Location | Status |
|---|---|---|---|---|
| RFQ-01 | 01_General_Assembly.md | Assembly overview: key dimensions (ESTIMATED), sub-assembly breakdown SA-01–SA-07, 20-step assembly sequence, component interfaces (GA-001 Rev 0) | `00_Project_Admin/RFQ_v0/01_General_Assembly.md` | ✅ ISSUED 2026-07-30 — Export to PDF before sending |
| RFQ-02 | 02_Exploded_View.md | Full parts tree: 35 parts across 7 sub-assemblies; explosion order and directions; 133 parts total assembled without shaft (EV-001 Rev 0) | `00_Project_Admin/RFQ_v0/02_Exploded_View.md` | ✅ ISSUED 2026-07-30 — Export to PDF before sending |
| RFQ-03 | 03_BOM.csv | Bill of materials: 35 parts, material spec, manufacturing process, weight, confidence %, engineering notes | `00_Project_Admin/RFQ_v0/03_BOM.csv` | ✅ ISSUED 2026-07-30 |
| RFQ-04 | 04_Tube_Cutting_List.csv | 12 tubular/rod/wire/pin items with OD, ID, wall, length, finish, tolerance, confidence % | `00_Project_Admin/RFQ_v0/04_Tube_Cutting_List.csv` | ✅ ISSUED 2026-07-30 |
| RFQ-05 | 05_Fabric_Cutting_Drawing.md | Canopy panel geometry, 5-layer coating spec (VERIFIED), hub collar, hem, tip loops, ~3.36 m² gross fabric (FCD-001 Rev 0) | `00_Project_Admin/RFQ_v0/05_Fabric_Cutting_Drawing.md` | ✅ ISSUED 2026-07-30 — Export to PDF before sending |
| RFQ-06 | 06_Plastic_Parts_List.csv | 12 injection-molded and die-cast parts: geometry estimates, critical function notes, failure risk, factory instructions | `00_Project_Admin/RFQ_v0/06_Plastic_Parts_List.csv` | ✅ ISSUED 2026-07-30 |
| RFQ-07 | 07_RFQ_Specification.md | Complete RFQ: 3 volume tiers, tooling questionnaire, 23 factory questions, inspection requirements, certifications (RFQ-2026-001) | `00_Project_Admin/RFQ_v0/07_RFQ_Specification.md` | ✅ ISSUED 2026-07-30 — Export to PDF before sending |
| RFQ-08 | 08_Open_Issues.md | 15 open issues; OI-012 URGENT: US7509967B2 is a tent patent — FTO Scope Brief must be corrected (OI-001 Rev 0) | `00_Project_Admin/RFQ_v0/08_Open_Issues.md` | ✅ ISSUED 2026-07-30 |

> **✅ OI-012 RESOLVED 2026-07-30:** FTO Scope Brief corrected to v1.1. US7509967B2 confirmed as "Tent and Frame for Automatic Umbrella Style Canopy Tent" — NOT a vehicle sunshade patent. Sections 1, 9.1, 10.1, and 11.1 corrected. Risk Area A downgraded from HIGH to LOW. Brief is now ready to deliver to patent firm.

---

## WP-10 Patent Documents

| # | Document | Purpose | Location | Status |
|---|---|---|---|---|
| P01 | FTO_Scope_Brief.md | Official Freedom-To-Operate scope brief for patent search firm — covers 18 technology areas, all jurisdictions, 20 specific attorney questions, risk areas, deliverables, acceptance criteria | `03_Research/Patents/FTO_Scope_Brief.md` | ✅ ISSUED v1.1 2026-07-30 — OI-012 corrected — Ready to deliver to patent firm |

---

## Missing Documents

| Document | Expected Location | Note |
|---|---|---|
| Stage_Gate_Review | `01_Project_Governance/Stage_Gate_Review.md` | Referenced in work packages; not yet created |
| GCC Market Research | `03_Research/Customer_Research/` | Explicitly flagged as open gap in Stage 1 and WP set |
| Patent FTO Phase A Report | `03_Research/Patents/` | WP-10 in progress — Phase A report expected at Gate C |
| Competitor BOM Tables | `04_Evidence/BOM/` | WP-03 not yet started |
| Wind Test Log | `04_Evidence/Wind_Test/` | WP-05 not yet started |
| UV Test Log | `04_Evidence/UV_Test/` | WP-06 not yet started |
| Heat Test Log | `04_Evidence/Heat_Test/` | WP-07 not yet started |
| Supplier RFQs | `04_Evidence/RFQs/` | WP-08 not yet started |
| Teardown Photos | `04_Evidence/Photos/` | WP-02 not yet started |
| Target Cost Model | `04_Evidence/` | WP-12 not yet started |
