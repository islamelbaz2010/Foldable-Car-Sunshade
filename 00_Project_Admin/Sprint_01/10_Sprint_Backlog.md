# SPRINT 01 — SPRINT BACKLOG
## Competitor Physical Validation

_Sprint 01 · Owner: Sprint Lead / PMO Director_
_Critical path: WP-01 → WP-02 → WP-03 → WP-04 → WP-05 | Parallel: WP-10 (patent) — start immediately_

---

## Task Table

| Task ID | WP | Title | Priority | Owner Role | Depends On | Status | Definition of Done | Evidence Required |
|---|---|---|---|---|---|---|---|---|
| **PRE-SPRINT** | | | | | | | | |
| T-00 | PMO | PMO: Decide UV testing outsource vs. DIY (OPEN-002) | 🔴 Critical | PMO Director | Nothing | ⬜ Backlog | Written decision documented in Daily Log | Daily Log entry with decision + rationale |
| T-01 | PMO | PMO: Source real GCC parked-vehicle surface temperature data | 🔴 Critical | PMO Director | Nothing | ⬜ Backlog | Temperature figure from a published meteorological or automotive source, cited | Citation + value entered in 09_Daily_Log.md |
| **WP-01 — COMPETITOR PURCHASE** | | | | | | | | |
| T-02 | WP-01 | Confirm mechanism type (manual vs. spring) for B1 candidate with seller | 🔴 Critical | Supply Chain Engineer | Nothing | ⬜ Backlog | Seller response on record confirming no spring-assist | Screenshot or email saved to 04_Evidence/Photos/Listings/ |
| T-03 | WP-01 | Confirm mechanism type for B2 candidate (different manufacturer) with seller | 🔴 Critical | Supply Chain Engineer | Nothing | ⬜ Backlog | Seller response on record | Screenshot or email saved |
| T-04 | WP-01 | Confirm B1 and B2 are from different manufacturers | 🔴 Critical | Supply Chain Engineer | T-02, T-03 | ⬜ Backlog | Different manufacturer names confirmed | Listing screenshots show different brand/OEM |
| T-05 | WP-01 | Archive listing pages (PDF / screenshot) before placing orders | 🔴 Critical | Supply Chain Engineer | T-02, T-03 | ⬜ Backlog | 5 listing archives saved | Files in 04_Evidence/Photos/Listings/ |
| T-06 | WP-01 | Place orders — B1, B2, M1, P1, R1 | 🔴 Critical | Supply Chain Engineer | T-02, T-03, T-05 | ⬜ Backlog | All 5 orders placed with receipts filed | 5 receipts in Purchase List |
| T-07 | WP-01 | Update Purchase List with order references and tracking numbers | High | Supply Chain Engineer | T-06 | ⬜ Backlog | Purchase List rows complete through "Tracking No." column | 01_Purchase_List.md updated |
| T-08 | WP-01 | Receive and log all 5 units — as-received condition noted | 🔴 Critical | Supply Chain Engineer | T-06 | ⬜ Backlog | All 5 units physically in hand, Purchase List "Received Date" and "As-Received Condition" filled | Purchase List complete |
| **WP-10 — PATENT FTO (PARALLEL — START DAY 1)** | | | | | | | | |
| T-09 | WP-10 | Draft FTO scope brief — defines exactly what is being searched | 🔴 Critical | Patent Engineer | Nothing | ⬜ Backlog | Written scope brief covering: US7509967B2 status, spring/auto-erect mechanisms, wind-release mechanisms, GCC/China utility models | Scope brief document |
| T-10 | WP-10 | Engage patent search firm / patent agent | 🔴 Critical | Patent Engineer | T-09 | ⬜ Backlog | Firm engaged, scope brief submitted, timeline agreed | Engagement confirmation |
| T-11 | WP-10 | Receive Phase A patent search report | High | Patent Engineer | T-10 | ⬜ Backlog | Written Phase A report received and reviewed | Phase A report filed |
| T-12 | WP-10 | PMO decision: Go Clear / Escalate to Phase B | 🔴 Critical (Gate C) | PMO Director | T-11 | ⬜ Backlog | Written PMO decision logged in DECISION_LOG | Daily Log + DECISION_LOG updated |
| **WP-02 — COMPETITOR TEARDOWN (starts after T-08)** | | | | | | | | |
| T-13 | WP-02 | Set up teardown workspace — tools, scale, calipers, camera, lighting, labels | High | Reverse Engineering Specialist | T-08 | ⬜ Backlog | All tools per 03_Teardown_Checklist.md Section "Required Equipment" physically present and calibrated | Workspace photo |
| T-14 | WP-02 | As-received inspection — Unit B1 | 🔴 Critical | Reverse Engineering Specialist | T-13 | ⬜ Backlog | 02_Inspection_Checklist.md complete for B1, all 12 sections signed off | Completed checklist, photos |
| T-15 | WP-02 | As-received inspection — Unit B2 | 🔴 Critical | Reverse Engineering Specialist | T-13 | ⬜ Backlog | 02_Inspection_Checklist.md complete for B2 | Completed checklist, photos |
| T-16 | WP-02 | As-received inspection — Unit M1 | High | Reverse Engineering Specialist | T-13 | ⬜ Backlog | 02_Inspection_Checklist.md complete for M1 | Completed checklist, photos |
| T-17 | WP-02 | As-received inspection — Unit P1 | High | Reverse Engineering Specialist | T-13 | ⬜ Backlog | 02_Inspection_Checklist.md complete for P1 | Completed checklist, photos |
| T-18 | WP-02 | 10-cycle functional test — Unit B1 | 🔴 Critical | Reverse Engineering Specialist | T-14 | ⬜ Backlog | 10 cycles logged in Test Log with times | 07_Test_Log.csv entries, video VID_003 |
| T-19 | WP-02 | 10-cycle functional test — Unit B2 | 🔴 Critical | Reverse Engineering Specialist | T-15 | ⬜ Backlog | 10 cycles logged | 07_Test_Log.csv entries |
| T-20 | WP-02 | 10-cycle functional test — Unit M1 | High | Reverse Engineering Specialist | T-16 | ⬜ Backlog | 10 cycles logged | 07_Test_Log.csv entries |
| T-21 | WP-02 | 10-cycle functional test — Unit P1 | High | Reverse Engineering Specialist | T-17 | ⬜ Backlog | 10 cycles logged | 07_Test_Log.csv entries |
| T-22 | WP-02 | Full teardown — Unit B1 | 🔴 Critical | Reverse Engineering Specialist | T-18 | ⬜ Backlog | 03_Teardown_Checklist.md complete — all components labeled, bagged, photographed, weighed | Completed checklist + full photo set + teardown log |
| T-23 | WP-02 | Full teardown — Unit B2 | 🔴 Critical | Reverse Engineering Specialist | T-19 | ⬜ Backlog | 03_Teardown_Checklist.md complete for B2 | Completed checklist + photos |
| T-24 | WP-02 | Full teardown — Unit M1 | High | Reverse Engineering Specialist | T-20 | ⬜ Backlog | 03_Teardown_Checklist.md complete for M1 | Completed checklist + photos |
| T-25 | WP-02 | Full teardown — Unit P1 | High | Reverse Engineering Specialist | T-21 | ⬜ Backlog | 03_Teardown_Checklist.md complete for P1 | Completed checklist + photos |
| T-26 | WP-02 | Reassembly attempt — minimum 1 unit | Medium | Reverse Engineering Specialist | T-22 | ⬜ Backlog | Reassembly timed and documented per 03_Teardown_Checklist.md Section D | Teardown checklist Section D complete |
| T-27 | WP-02 | Photo archive — all units, all stages complete | 🔴 Critical | Reverse Engineering Specialist | T-22, T-23, T-24, T-25 | ⬜ Backlog | All mandatory shots in 06_Photography_Checklist.md checked off for all 4 units | Completed 06_Photography_Checklist.md |
| **WP-04 — FAILURE ANALYSIS (concurrent with WP-02)** | | | | | | | | |
| T-28 | WP-04 | Macro photography of all joints and seams — all 4 units | 🔴 Critical | Mechanical Failure Analyst | T-22, T-23, T-24, T-25 | ⬜ Backlog | All MCR and UV shots in 06_Photography_Checklist.md Stage 10 complete | Photo set MCR_001–008 per unit |
| T-29 | WP-04 | UV-light inspection of fabric and plastic — all 4 units | High | Mechanical Failure Analyst | T-22, T-23, T-24, T-25 | ⬜ Backlog | UV inspection shots complete, findings logged | UV_001–003 per unit + Findings Log entries |
| T-30 | WP-04 | Rank failure-point hypothesis — post teardown | 🔴 Critical | Mechanical Failure Analyst | T-28, T-29 | ⬜ Backlog | Written ranked hypothesis in 08_Findings_Log.md "Failure Hypothesis Tracking" table | 08_Findings_Log.md updated |
| T-31 | WP-04 | Document hypothesis vs. Stage 1 assumptions — confirm / contradict / inconclusive | 🔴 Critical | Mechanical Failure Analyst | T-30 | ⬜ Backlog | "Divergence From Expectations" table in 08_Findings_Log.md completed | 08_Findings_Log.md updated |
| **WP-03 — BOM ANALYSIS (after WP-02)** | | | | | | | | |
| T-32 | WP-03 | Populate BOM Template — all components from all 4 teardown logs | 🔴 Critical | Cost Engineer | T-22, T-23, T-24, T-25 | ⬜ Backlog | 04_BOM_Template.csv complete — all rows populated, no blanks except where explicitly marked "requires RFQ" | 04_BOM_Template.csv |
| T-33 | WP-03 | Material identification — burn tests and hardness tests on ambiguous materials | High | Cost Engineer + Materials Engineer | T-32 | ⬜ Backlog | All critical ambiguous materials tested and marked Confirmed (not Inferred) in BOM | Test results logged in 07_Test_Log.csv |
| T-34 | WP-03 | Commodity cost cross-reference — Alibaba/1688 for commodity components | High | Cost Engineer | T-32 | ⬜ Backlog | Cost column populated for all commodity items with source note | BOM cost column + source screenshots |
| T-35 | WP-03 | Flag all custom-tooled components for WP-08 RFQ | 🔴 Critical | Cost Engineer | T-32 | ⬜ Backlog | All "Custom" items in BOM explicitly routed to WP-08, not estimated | BOM "Supplier_Type = Custom" + Notes column |
| **WP-05 — WIND TEST (after WP-02 — uses R1 reserved unit)** | | | | | | | | |
| T-36 | WP-05 | Build wind test rig — vehicle roofline mockup fixture | High | Mechanical Failure Analyst | T-08 (R1 received) | ⬜ Backlog | Fixture built, blower mounted, anemometer calibrated at test-article location (not fan outlet) | Fixture photos + calibration log |
| T-37 | WP-05 | Calibrate anemometer at test-article location | 🔴 Critical | Mechanical Failure Analyst | T-36 | ⬜ Backlog | Anemometer reading verified at article location at minimum 3 speed steps | Calibration log |
| T-38 | WP-05 | Wind test — Unit R1, correctly tensioned — stepped protocol | 🔴 Critical | Mechanical Failure Analyst | T-36, T-37, T-30 | ⬜ Backlog | Failure speed or "survived to rig max" logged for R1, failure subsystem identified and photographed, failure-moment video captured | 07_Test_Log.csv entries + failure video |
| T-39 | WP-05 | Wind test — Unit R1, under-tensioned by 20% — sensitivity run | 🔴 Critical | Mechanical Failure Analyst | T-38 | ⬜ Backlog | Failure speed logged for under-tensioned condition, compared to T-38 result | 07_Test_Log.csv entries |
| T-40 | WP-05 | Update failure hypothesis — post wind test | 🔴 Critical | Mechanical Failure Analyst | T-38, T-39 | ⬜ Backlog | Failure Hypothesis Tracking table updated with "After WP-05 wind test" row | 08_Findings_Log.md |
| **GATE A (Target: Week 2)** | | | | | | | | |
| T-41 | Gate A | Gate A review — all 4 items checked | 🔴 Critical | PMO Director | T-00, T-01, T-06, T-08 | ⬜ Backlog | Gate A section in 09_Daily_Log.md completed and signed | 09_Daily_Log.md Gate A block |
| **GATE B (Target: Week 5)** | | | | | | | | |
| T-42 | Gate B | Gate B review — wind test results reviewed by PMO | 🔴 Critical | PMO Director | T-38, T-39, T-40 | ⬜ Backlog | Gate B section in 09_Daily_Log.md signed. PMO decision on #1 unknown recorded | 09_Daily_Log.md Gate B block |

---

## Task Count Summary

| WP / Category | Task Count | Priority Breakdown |
|---|---|---|
| Pre-sprint PMO decisions | 2 | 2 Critical |
| WP-01 Competitor Purchase | 7 | 5 Critical, 2 High |
| WP-10 Patent FTO | 4 | 3 Critical, 1 High |
| WP-02 Teardown | 15 | 9 Critical, 4 High, 2 Medium |
| WP-04 Failure Analysis | 4 | 3 Critical, 1 High |
| WP-03 BOM Analysis | 4 | 3 Critical, 1 High |
| WP-05 Wind Test | 5 | 4 Critical, 1 High |
| Gates A and B | 2 | 2 Critical |
| **Total** | **43** | **31 Critical, 10 High, 2 Medium** |
