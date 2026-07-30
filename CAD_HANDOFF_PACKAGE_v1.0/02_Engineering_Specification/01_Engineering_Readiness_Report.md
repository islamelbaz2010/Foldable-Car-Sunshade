# ENGINEERING READINESS REPORT
## Foldable Manual Car Sunshade — Reference Mechanical Design V0

---

| Field | Value |
|---|---|
| Document | Engineering Readiness Report |
| Number | ERT-001 |
| Revision | 0 |
| Date | 2026-07-30 |
| Branch | feature/reference-cad-v1 |

---

## Phase 0 Review Summary

| Input | Status | Notes |
|---|---|---|
| RFQ package (00_Project_Admin/RFQ_v0) | Reviewed | 8 documents; based on 8-rib windshield-only estimates and open issues |
| BOM (RFQ_v0/03_BOM.csv) | Reviewed | 35 parts; confidence mostly ESTIMATED; assumes 8 ribs and optional shaft |
| Tube/rod cutting list | Reviewed | 12 items; all lengths and ODs estimated |
| Fabric cutting drawing | Reviewed | 8-panel circular canopy assumption; no verified pattern |
| Open issues | Reviewed | 15 open issues; OI-012 resolved; physical evidence missing for OI-001–OI-007 |
| Reference photos | Reviewed | 5 competitor images found in `03_Research/Competitors/`; direct visual evidence of 6-rib full-car canopy, 6 windproof ropes, no visible central shaft, rectangular deployed shape |
| Exploded views | Reviewed | Only text/ASCII exploded view exists (RFQ_v0/02_Exploded_View.md); no CAD or photo-based exploded view |
| Assembly information | Reviewed | Conceptual 20-step assembly; no verified sequence from physical unit |

---

## Phase 0 Questions

### 1. Is there enough information to begin a reference CAD model?

**Yes — for a parameterized, CAD-ready skeleton only.**

The 5 reference photographs provide sufficient architecture-level evidence to begin a V0 reference model:

- 6-rib umbrella frame (not 8)
- 6-panel canopy, rectangular deployed shape
- 6 windproof tension ropes
- 2 primary door/mirror straps
- No visible central support shaft
- Hub-and-runner umbrella mechanism

No dimension is sufficiently verified for a production release. Every uncertain value is therefore captured as an editable parameter in the Parameter Register. The V0 package is a reference framework for factory quotation and DFM review, not a final design.

### 2. Which dimensions remain unknown?

| Category | Unknown / Unverified |
|---|---|
| Hub | exact OD, arm count geometry, arm length, pivot bore, wall thickness, runner bore, latch pocket, material grade |
| Runner | travel distance, OD/ID, latch notch, arm geometry |
| Ribs | actual count per axis, cross-section, wall/OD, length per rib, number of fold sections, hinge joint geometry, tip fitting |
| Spreader arms | length, wire diameter, bend radius, pivot eye geometry |
| Canopy | exact flat pattern, seam allowance, rib sleeve width, hem width, hub collar attachment, grommet positions |
| Attachment | strap length, windproof rope length and end fittings, hook geometry, buckle type, anchor ring size |
| Storage bag | exact folded bundle size, bag dimensions, closure type |

### 3. Which components require parameterization?

All custom and semi-custom components:

- Hub body (P-001)
- Runner / ferrule (P-002)
- Latch button and spring (P-003, P-004)
- All rib sections and hinge joint (P-010–P-012)
- Upper and lower spreader arms (P-013, P-014)
- Rib tip cap (P-015)
- All pivot pins (P-016–P-020)
- Canopy panels, hub collar, hem, tip loops, grommets (P-030–P-034)
- Door/mirror straps, windproof ropes, hooks, buckles, anchor rings (P-040–P-044)
- Storage bag (P-060–P-062)

---

## Blockers for Production-Ready CAD

The following are **not** blockers for the V0 reference skeleton, but are blockers for a finalized, tooled CAD model:

| Blocker | Impact | Resolution Path |
|---|---|---|
| No physical teardown (WP-02 not started) | Cannot verify hub/rib/strap dimensions | WP-02 teardown of purchased units |
| No measured reference unit | All dimensions remain estimated | Parameter Register captures uncertainty; factory to propose from catalog |
| No wind/UV/heat test data | Cannot size ribs/straps for load | WP-05, WP-06, WP-07 |
| RFQ_v0 assumed 8-rib windshield canopy; photos show 6-rib full-car canopy | Architecture conflict | V0 defaults to 6-rib full-car per strongest evidence; `RIB_COUNT` is editable |

**Conclusion:** V0 engineering package can proceed as a parameterized, CAD-ready specification. No stop condition is triggered at Phase 0.

---

_End of Engineering Readiness Report — ERT-001 Rev 0_
