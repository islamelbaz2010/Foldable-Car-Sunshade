# CHANGE LOG
## Foldable Car Sunshade

---

## v0.1.0 — Repository Initialization
**Date:** 2026-07-29
**Author:** PMO Configuration Engineer (automated)
**Type:** Repository creation

### Changes
- Created full repository directory structure (00_Project_Admin through 09_Final)
- Migrated Stage 0 document → `01_Project_Governance/Stage_0_Project_Definition.md`
- Migrated Stage 1 document → `01_Project_Governance/Stage_1_Discovery.md`
- Migrated committee assessment → `01_Project_Governance/Stage_1_Committee_Assessment.md`
- Migrated validation plan → `02_Validation/Stage_1A_Validation_Plan.md`
- Migrated work packages → `02_Validation/Stage_1A/Stage_1A_Work_Packages.md`
- Migrated and renamed 7 competitor reference images → `03_Research/Competitors/Competitor_01.jpg` through `Competitor_07.jpg`
- Generated `PROJECT_INDEX.md`
- Generated `PROJECT_STATUS.md`
- Generated `DECISION_LOG.md`
- Generated `CHANGE_LOG.md`
- Generated `README.md`

### Source Files (originals retained in ~/Downloads as backup)
| Original | Canonical Name |
|---|---|
| `~/Downloads/Stage 0.md` | `Stage_0_Project_Definition.md` |
| `~/Downloads/Stage 1.md` | `Stage_1_Discovery.md` |
| `~/Downloads/car-sunshade-committee-assessment.md` | `Stage_1_Committee_Assessment.md` |
| `~/Downloads/car-sunshade-validation-plan.md` | `Stage_1A_Validation_Plan.md` |
| `~/Downloads/stage-1a-validation-work-packages.md` | `Stage_1A_Work_Packages.md` |
| `~/Downloads/car-sunshade 01.jpg` | `Competitor_01.jpg` |
| `~/Downloads/car-sunshade 02.jpg` | `Competitor_02.jpg` |
| `~/Downloads/car-sunshade 03.jpg` | `Competitor_03.jpg` |
| `~/Downloads/car-sunshade 04.jpg` | `Competitor_04.jpg` |
| `~/Downloads/car-sunshade 05.jpg` | `Competitor_05.jpg` |
| `~/Downloads/Islam/شماسة/Sunshade01 - Print.jpg` | `Competitor_06.jpg` |
| `~/Downloads/Islam/شماسة/Sunshade02 - Print.jpg` | `Competitor_07.jpg` |

---

## v1.0.4 — RFQ Package Version 0
**Date:** 2026-07-30
**Author:** Senior Mechanical Product Development Engineer
**Type:** Reference manufacturing package — for factory quotation

### Changes
- Created `00_Project_Admin/RFQ_v0/` — Reference Manufacturing Package for factory RFQ engagement
- `01_General_Assembly.md` — General assembly: key dimensions, sub-assembly breakdown, assembly sequence, interfaces, design constraints (GA-001 Rev 0)
- `02_Exploded_View.md` — Full parts tree (35 components across 7 sub-assemblies), explosion order, part count (133 pieces assembled), assembly reference (EV-001 Rev 0)
- `03_BOM.csv` — Complete BOM: 35 parts, all with material spec, manufacturing process, quantity, estimated weight, confidence %, and engineering notes
- `04_Tube_Cutting_List.csv` — 12 tube/rod/wire/pin items with OD, ID, wall, length, finish, tolerance, confidence %
- `05_Fabric_Cutting_Drawing.md` — Canopy panel geometry, 5-layer material spec, hem, hub collar, tip loops, grommets, total fabric area ~3.36 m² gross (FCD-001 Rev 0)
- `06_Plastic_Parts_List.csv` — 12 injection-molded and die-cast parts with geometry estimates, critical function notes, failure risk, and factory instructions
- `07_RFQ_Specification.md` — Complete RFQ: 3 quotation quantity tiers, 22-item tooling questionnaire, 23 factory questions, inspection requirements, certification requirements (RFQ-2026-001)
- `08_Open_Issues.md` — 15 open issues; includes CRITICAL CORRECTION: US7509967B2 is a canopy tent patent, NOT a vehicle sunshade patent — FTO Scope Brief must be updated (OI-001 Rev 0)

### Data Sources (Public — Used for Dimension Derivation)
- Dashboard Defender SB-7100: 57"×35" canopy, 47"×27" frame, 10 ribs, 13" folded — strombergbrand.com (VERIFIED)
- Amazon product data: 52"–57" × 27"–35" range, 360–450g, 10 ribs, fiberglass construction, 5-layer coating (VERIFIED)
- Made-in-China / Alibaba: fiberglass solid rods 4–12mm OD available for umbrella ribs (VERIFIED)
- Lanmodo Pro exterior: 4.8m × 2.3m, 6kg, fiberglass frame (VERIFIED)
- US7509967B2: patents.google.com — CONFIRMED this is a canopy tent patent, NOT vehicle sunshade (VERIFIED — CRITICAL CORRECTION)

---

## v1.0.3 — Reverse Engineering Sprint — Evidence Infrastructure
**Date:** 2026-07-30
**Author:** Lead Reverse Engineering Engineer
**Type:** Sprint execution — evidence infrastructure and data capture templates

### Changes
- Populated `00_Project_Admin/Sprint_01/01_Purchase_List.md` — search execution guidance for all 5 units (B1/B2/M1/P1/R1): platform priority, search queries, selection criteria, mechanism confirmation scripts, manufacturer differentiation tactics, Lanmodo model guidance
- Created `04_Evidence/` unit subfolders inside all categories: Photos, Videos, Measurements, BOM, Materials, Failure, Assembly, Cost — for B1, B2, M1, P1, R1
- Created `04_Evidence/Photos/Listings/` — destination for pre-order listing archives
- Created `04_Evidence/Competitor_Engineering_Matrix.csv` — 50-column engineering comparison matrix, one row per unit, all engineering parameters
- Created `04_Evidence/Component_Master_List.csv` — 28-column master component list, 28 pre-populated component types across all competitor units
- Created `04_Evidence/Manufacturing_Process_List.csv` — 22-column manufacturing process list, 22 pre-populated process types with tooling and cost guidance
- Created `04_Evidence/Material_Master_List.csv` — 20-column material master, 20 pre-populated materials with identification methods and failure modes
- Created `04_Evidence/Failure_Mode_List.csv` — 14-column failure mode list, 17 pre-populated failure hypotheses with root causes, severity, and evidence guidance
- Created `04_Evidence/Measurements/Measurements_Master.csv` — 58 measurement parameters for all units (M-001 through M-058)
- Created `04_Evidence/Cost/Cost_Estimates.csv` — 20 cost line items per unit with commodity/custom classification

### Notes
All CSV files are structured templates. Column headers are final. Data cells are empty pending physical receipt and teardown of competitor units. Failure_Mode_List includes 17 pre-identified failure hypotheses based on Stage 1 research — to be confirmed or refuted during WP-02 and WP-05.

---

## v1.0.2 — WP-10 FTO Scope Brief
**Date:** 2026-07-30
**Author:** Chief Patent Strategy Committee
**Type:** Patent strategy document

### Changes
- Created `03_Research/Patents/FTO_Scope_Brief.md` — formal FTO scope brief (FTO-BRIEF-001) for delivery to retained patent search firm
- Scope covers 18 technology areas, 6 mandatory jurisdictions + GCC/CN utility models, US7509967B2 dedicated review, 20 specific attorney questions, risk matrix, 8 mandatory deliverables, acceptance criteria, and Phase A/B/C search phasing
- Sprint Backlog Task T-09 (Draft FTO scope brief) — Definition of Done: MET

---

## v1.0.1 — Sprint 01 Execution Assets
**Date:** 2026-07-30
**Author:** Execution Director
**Type:** Sprint execution asset creation

### Changes
- Created `00_Project_Admin/Sprint_01/` directory
- Created `01_Purchase_List.md` — unit register (B1–R2), budget table, listing archive log, receipt log, exit criteria
- Created `02_Inspection_Checklist.md` — 12-section per-unit inspection protocol (packaging through sign-off)
- Created `03_Teardown_Checklist.md` — pre-teardown photography, disassembly sequence, reassembly, sign-off
- Created `04_BOM_Template.csv` — 22-column BOM template with 29 pre-populated component rows
- Created `05_Component_Numbering.md` — component ID system, unit ID table, category codes, labeling rules
- Created `06_Photography_Checklist.md` — 19 shot codes, 12 photography stages, ~50–60 mandatory photos per unit
- Created `07_Test_Log.csv` — pre-populated rows for functional, wind, UV, heat, water, and failure-note tests
- Created `08_Findings_Log.md` — findings table, critical findings register, failure hypothesis tracking, divergence log
- Created `09_Daily_Log.md` — daily log template, Day 1–2 entries, Gate A and Gate B log blocks, issues register
- Created `10_Sprint_Backlog.md` — 43 tasks (T-00 through T-42), 8 WP sections, definitions of done and evidence required
- Created `11_Sprint_Kanban.md` — Kanban board (Backlog/Ready/Doing/Blocked/Done); T-09 is the only Day-1 ready task
- Created `12_Sprint_Report_Template.md` — sprint close report template: header, unit register, task completion, findings, budget actuals, evidence summary, gate status, PMO recommendation

### Notes
All 12 files are execution-only assets. No planning documents, architecture, or engineering content created. Repository baseline remains frozen at v1.0.

---

## v1.0 — FINAL Baseline Release ✅
**Date:** 2026-07-30
**Author:** PMO Director / Repository Governance Audit
**Type:** Baseline freeze — all governance conditions closed

### Changes
- C1 ✅ Restored `03_Research/Competitors/Competitor_06.jpg` from `~/Downloads/Islam/شماسة/Sunshade01 - Print.jpg`
- C1 ✅ Restored `03_Research/Competitors/Competitor_07.jpg` from `~/Downloads/Islam/شماسة/Sunshade02 - Print.jpg`
- C2 ✅ Added duration supersession notice to `02_Validation/Stage_1A_Validation_Plan.md` Section 11
- C3 ✅ Added Gate Approval Record to `01_Project_Governance/Stage_0_Project_Definition.md`
- C3 ✅ Added Gate Approval Record to `01_Project_Governance/Stage_1_Discovery.md`
- C3 ✅ Added Gate Approval Record to `01_Project_Governance/Stage_1_Committee_Assessment.md`
- C3 ✅ Added Gate Approval Record to `02_Validation/Stage_1A_Validation_Plan.md`
- C3 ✅ Updated all DECISION_LOG entries with calendar dates and Approved By field
- C4 ✅ Added WP-05/WP-11 unit allocation conflict to `PROJECT_STATUS.md` Blocked Tasks
- C5 ✅ Added VoC ranking supersession notice to `01_Project_Governance/Stage_1_Discovery.md` Section 2
- Updated `BASELINE_v1.0_RELEASE_NOTES.md` — PROVISIONAL removed, APPROVED and FROZEN confirmed
- Updated `PROJECT_STATUS.md` — Repository Baseline Status block added
- Added `BASELINE_CERTIFICATE.md` — formal baseline certificate
- Added `EXECUTION_AUTHORIZATION.md` — Stage 1A sprint execution authorization
- Added `FINAL_REPOSITORY_AUDIT.md` — before/after audit with all corrections closed

### Post-Correction Audit Result
All 1 Critical, 5 Major, and 5 Minor issues from the provisional audit are closed.
Repository Health Score: **94/100** (up from 82/100).
No remaining governance actions required before sprint execution.

---

## v1.0-PROVISIONAL — Governance Audit & Baseline Release
**Date:** 2026-07-30
**Author:** PMO Director / Repository Governance Audit
**Type:** Governance audit + conditional baseline release

### Changes
- Added `REPOSITORY_READINESS_REPORT.md` — full repository governance audit (1 Critical, 5 Major, 5 Minor, 4 Observations)
- Added `BASELINE_v1.0_RELEASE_NOTES.md` — conditional baseline release notes with freeze notice
- **Audit finding (Critical):** Competitor_06.jpg and Competitor_07.jpg are referenced throughout the repository but are physically absent from `03_Research/Competitors/`. Originals recorded in v0.1.0 CHANGE_LOG as `~/Downloads/Islam/شماسة/Sunshade01 - Print.jpg` and `Sunshade02 - Print.jpg`. Recovery or delisting required to close Correction 1.
- **Status:** Repository is PROVISIONALLY APPROVED. Five corrections required before v1.0 baseline is formally frozen. See `REPOSITORY_READINESS_REPORT.md` Section 8 and `BASELINE_v1.0_RELEASE_NOTES.md` Freeze Notice.

---

_Future entries: add one block per significant document change, decision, or repository restructure._
