# BASELINE CERTIFICATE
## Foldable Car Sunshade Repository

```
╔═══════════════════════════════════════════════════════════════════════════╗
║                                                                           ║
║             BASELINE v1.0 — FORMALLY APPROVED AND FROZEN                 ║
║                                                                           ║
║             Foldable Car Sunshade Project Repository                      ║
║                                                                           ║
╚═══════════════════════════════════════════════════════════════════════════╝
```

---

## Certificate Details

| Field | Value |
|---|---|
| **Repository Version** | 1.0 |
| **Approval Date** | 2026-07-30 |
| **Approved By** | PMO Director |
| **Audit Authority** | PMO Director / Repository Architect / Configuration Manager / Documentation Governance Lead |
| **Baseline Status** | ✅ APPROVED AND FROZEN |
| **Git Repository** | Not initialized — no SHA available |
| **Composite File Hash** | `3e81090a77930fea68f9939b260ccd2f` (MD5 of all non-system repository files, sorted by path, generated 2026-07-30) |
| **Sprint Authorization** | ✅ GRANTED — See EXECUTION_AUTHORIZATION.md |

---

## Scope of This Baseline

This certificate covers the complete pre-execution governance baseline, comprising:

- All completed stage-gate documents through Stage 1A planning
- All control documents (README, INDEX, STATUS, DECISION_LOG, CHANGE_LOG)
- All competitor reference images (7 files)
- All supporting repository structure (folders 00–09)

This baseline does **not** cover and does **not** authorize:
- Product architecture, engineering, CAD, or design
- Prototype, manufacturing, or tooling decisions
- Any document or activity gated behind the Stage 1A sprint closure

---

## Frozen Documents

| # | Document | Path | Gate Status | Version |
|---|---|---|---|---|
| 1 | Stage_0_Project_Definition.md | `01_Project_Governance/` | ✅ PASSED — GO to Stage 1 (90%) | 1.0 |
| 2 | Stage_1_Discovery.md | `01_Project_Governance/` | 🟡 GO WITH CONDITIONS (78%) | 1.0 |
| 3 | Stage_1_Committee_Assessment.md | `01_Project_Governance/` | 🟡 GO WITH CONDITIONS (Moderate) | 1.0 |
| 4 | Stage_1A_Validation_Plan.md | `02_Validation/` | 🔴 CLOSED — Sprint Required | 1.0 |
| 5 | Stage_1A_Work_Packages.md | `02_Validation/Stage_1A/` | 🟡 ACTIVE — Not started | 1.0 |
| 6 | README.md | Root | Control | 1.0 |
| 7 | PROJECT_INDEX.md | Root | Control | 1.0 |
| 8 | PROJECT_STATUS.md | Root | Control | 1.0 |
| 9 | DECISION_LOG.md | Root | Control | 1.0 |
| 10 | CHANGE_LOG.md | Root | Control | 1.0 |
| 11 | REPOSITORY_READINESS_REPORT.md | Root | Governance | 1.0 |
| 12 | BASELINE_v1.0_RELEASE_NOTES.md | Root | Governance | 1.0 |
| 13 | BASELINE_CERTIFICATE.md | Root | Governance | 1.0 |
| 14 | EXECUTION_AUTHORIZATION.md | Root | Governance | 1.0 |
| 15 | FINAL_REPOSITORY_AUDIT.md | Root | Governance | 1.0 |

**Reference Images (frozen):**

| File | Location | Status |
|---|---|---|
| Competitor_01.jpg | `03_Research/Competitors/` | ✅ Present |
| Competitor_02.jpg | `03_Research/Competitors/` | ✅ Present |
| Competitor_03.jpg | `03_Research/Competitors/` | ✅ Present |
| Competitor_04.jpg | `03_Research/Competitors/` | ✅ Present |
| Competitor_05.jpg | `03_Research/Competitors/` | ✅ Present |
| Competitor_06.jpg | `03_Research/Competitors/` | ✅ Present (restored 2026-07-30) |
| Competitor_07.jpg | `03_Research/Competitors/` | ✅ Present (restored 2026-07-30) |

---

## Approved Decisions (Baseline-Confirmed)

| Decision | Summary | Status |
|---|---|---|
| DEC-001 | No electronics, no motors, no batteries | ✅ Approved |
| DEC-002 | Manual deployment and retraction only | ✅ Approved |
| DEC-003 | Universal fit — sedans and SUVs | ✅ Approved |
| DEC-004 | Mass production focus | ✅ Approved |
| DEC-005 | GCC / hot-climate primary market | ✅ Approved |
| DEC-006 | Value proposition = wind reliability, not cost | ✅ Approved |
| DEC-007 | Spring-assist / automatic mechanisms excluded | ✅ Approved |
| DEC-008 | Attachment system is highest-leverage design area | 🟡 Inference — WP-04/05 confirmation pending |
| DEC-009 | Stage 1A validation sprint required before architecture | ✅ Approved |
| DEC-010 | Phased FTO: Phase A committed, Phase B contingent | ✅ Approved |

**Open Decisions (not resolved by this baseline — PMO action required during sprint):**

| # | Decision | Owner | Blocking |
|---|---|---|---|
| OPEN-001 | Target production volume | PMO Director | All tooling and cost decisions |
| OPEN-002 | WP-06 UV testing: outsource vs. DIY | PMO Director | Gate A, WP-06 schedule |
| OPEN-003 | Full local manufacture vs. local assembly | PMO Director | Manufacturing strategy |
| OPEN-004 | GCC market demand validation workstream | PMO Director | Stage 2 investment justification |

---

## Known Baseline Limitations

The following gaps are acknowledged at baseline and are the explicit purpose of the sprint:

1. No physical evidence exists — all 04_Evidence subfolders are empty by design
2. Seven critical unknowns remain unresolved — documented in Stage_1A_Validation_Plan.md Section 10
3. GCC market demand has no assigned work package — requires a separate PMO workstream running in parallel
4. DEC-008 (attachment system) is an inference, not confirmed — WP-04 and WP-05 will confirm or correct
5. Sprint duration is 10–11 weeks critical path (authoritative) — not 4–6 weeks as originally estimated in Validation Plan Section 11 (superseded)
6. Repository is not under git version control — composite file hash is provided as a surrogate integrity check

---

## Next Stage

**Stage 1A — Evidence Validation Sprint**

Execution is authorized. The sprint is formally initiated upon PMO Director's placement of WP-01 purchase orders and commitment of WP-10 Phase A patent search engagement.

The following internal sprint gates must be passed before architecture begins:

| Gate | Target Week | Key Milestone |
|---|---|---|
| Gate A | Week 2 | WP-06 outsource/DIY decided; WP-07 temperature sourced; reserved units purchased |
| Gate B | Week 5 | WP-05 wind test results — #1-ranked critical unknown resolved |
| Gate C | Week 8–9 | WP-10 Phase A patent report — PMO Go/Escalate/Clear decision |
| Gate D | Week 10–11 | WP-12 final cost model — full sprint synthesis, PMO Investment Committee review |

After Gate D, a **second, separate gate review** is required before Stage 2 (Architecture) may begin. That review is not pre-authorized by this certificate.

---

## Freeze Statement

> This repository is formally frozen at Baseline v1.0 as of 2026-07-30. No governance documents may be modified, added, or deleted until the Stage 1A sprint closes and the Stage 2 gate review is conducted — except for the designated evidence capture folders (04_Evidence and its subfolders) which are actively populated during sprint execution, and PROJECT_STATUS.md which is maintained as a live dashboard throughout the sprint.

---

_BASELINE_CERTIFICATE.md — Foldable Car Sunshade — Issued 2026-07-30 — PMO Director_
