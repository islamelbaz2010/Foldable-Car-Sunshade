# SPRINT 01 — KANBAN BOARD
## Competitor Physical Validation

_Sprint 01 · Updated daily by Sprint Lead_
_Move tasks left-to-right as they progress. Never skip a column._

---

## Board

### BACKLOG
_Tasks not yet ready to start — dependencies unmet_

| Task ID | Title | WP | Owner Role | Waiting For |
|---|---|---|---|---|
| T-00 | PMO: Decide UV testing outsource vs. DIY | PMO | PMO Director | PMO decision |
| T-01 | PMO: Source GCC parked-vehicle surface temperature | PMO | PMO Director | PMO action |
| T-02 | Confirm mechanism type — B1 (seller contact) | WP-01 | Supply Chain Engineer | Listing review |
| T-03 | Confirm mechanism type — B2 (seller contact) | WP-01 | Supply Chain Engineer | Listing review |
| T-04 | Confirm B1 and B2 are different manufacturers | WP-01 | Supply Chain Engineer | T-02, T-03 |
| T-05 | Archive listing pages before ordering | WP-01 | Supply Chain Engineer | T-02, T-03 |
| T-06 | Place orders — B1, B2, M1, P1, R1 | WP-01 | Supply Chain Engineer | T-02, T-03, T-05 |
| T-07 | Update Purchase List with tracking numbers | WP-01 | Supply Chain Engineer | T-06 |
| T-08 | Receive and log all 5 units | WP-01 | Supply Chain Engineer | T-06 |
| T-09 | Draft FTO scope brief | WP-10 | Patent Engineer | Nothing |
| T-10 | Engage patent search firm | WP-10 | Patent Engineer | T-09 |
| T-11 | Receive Phase A patent report | WP-10 | Patent Engineer | T-10 |
| T-12 | PMO decision: Clear / Escalate Phase B | WP-10 | PMO Director | T-11 |
| T-13 | Set up teardown workspace | WP-02 | Rev. Eng. Specialist | T-08 |
| T-14 | Inspection — Unit B1 | WP-02 | Rev. Eng. Specialist | T-13 |
| T-15 | Inspection — Unit B2 | WP-02 | Rev. Eng. Specialist | T-13 |
| T-16 | Inspection — Unit M1 | WP-02 | Rev. Eng. Specialist | T-13 |
| T-17 | Inspection — Unit P1 | WP-02 | Rev. Eng. Specialist | T-13 |
| T-18 | 10-cycle test — B1 | WP-02 | Rev. Eng. Specialist | T-14 |
| T-19 | 10-cycle test — B2 | WP-02 | Rev. Eng. Specialist | T-15 |
| T-20 | 10-cycle test — M1 | WP-02 | Rev. Eng. Specialist | T-16 |
| T-21 | 10-cycle test — P1 | WP-02 | Rev. Eng. Specialist | T-17 |
| T-22 | Full teardown — B1 | WP-02 | Rev. Eng. Specialist | T-18 |
| T-23 | Full teardown — B2 | WP-02 | Rev. Eng. Specialist | T-19 |
| T-24 | Full teardown — M1 | WP-02 | Rev. Eng. Specialist | T-20 |
| T-25 | Full teardown — P1 | WP-02 | Rev. Eng. Specialist | T-21 |
| T-26 | Reassembly attempt — 1 unit | WP-02 | Rev. Eng. Specialist | T-22 |
| T-27 | Photo archive complete — all 4 units | WP-02 | Rev. Eng. Specialist | T-22–T-25 |
| T-28 | Macro photography — all joints / seams | WP-04 | Mech. Failure Analyst | T-22–T-25 |
| T-29 | UV-light inspection — all 4 units | WP-04 | Mech. Failure Analyst | T-22–T-25 |
| T-30 | Rank failure-point hypothesis | WP-04 | Mech. Failure Analyst | T-28, T-29 |
| T-31 | Document vs. Stage 1 assumptions | WP-04 | Mech. Failure Analyst | T-30 |
| T-32 | Populate BOM Template — all 4 units | WP-03 | Cost Engineer | T-22–T-25 |
| T-33 | Material identification — burn/hardness tests | WP-03 | Cost Engineer | T-32 |
| T-34 | Commodity cost cross-reference | WP-03 | Cost Engineer | T-32 |
| T-35 | Flag custom components for WP-08 RFQ | WP-03 | Cost Engineer | T-32 |
| T-36 | Build wind test rig | WP-05 | Mech. Failure Analyst | T-08 (R1) |
| T-37 | Calibrate anemometer at test location | WP-05 | Mech. Failure Analyst | T-36 |
| T-38 | Wind test — R1, correctly tensioned | WP-05 | Mech. Failure Analyst | T-36, T-37, T-30 |
| T-39 | Wind test — R1, under-tensioned sensitivity run | WP-05 | Mech. Failure Analyst | T-38 |
| T-40 | Update failure hypothesis — post wind test | WP-05 | Mech. Failure Analyst | T-38, T-39 |
| T-41 | Gate A review | Gate A | PMO Director | T-00, T-01, T-06, T-08 |
| T-42 | Gate B review | Gate B | PMO Director | T-38–T-40 |

---

### READY
_Dependencies met — can start immediately_

| Task ID | Title | WP | Owner Role |
|---|---|---|---|
| T-10 | Engage patent search firm | WP-10 | Patent Engineer |

---

### DOING
_Currently in progress_

| Task ID | Title | WP | Owner Role | Started |
|---|---|---|---|---|
| | | | | |

---

### BLOCKED
_Started but cannot continue_

| Task ID | Title | WP | Owner Role | Blocked By | Since |
|---|---|---|---|---|---|
| | | | | | |

---

### DONE
_Completed and evidence filed_

| Task ID | Title | WP | Completed Date | Evidence Filed |
|---|---|---|---|---|
| T-09 | Draft FTO scope brief | WP-10 | 2026-07-30 | `03_Research/Patents/FTO_Scope_Brief.md` |

---

## Board Instructions

**Moving a task to READY:** confirm all dependency Task IDs are in DONE column first.

**Moving a task to DONE:** confirm Definition of Done is met AND evidence is filed in `04_Evidence/` before moving.

**Adding a task to BLOCKED:** document the blocker immediately in `09_Daily_Log.md` the same day.

**Task T-09 is the only task that can move to READY on Day 1.** All others wait for either units (T-08) or workspace setup (T-13).
