# DECISION LOG
## Foldable Car Sunshade

_Extracted from all project documents. Chronological order (earliest stage first)._
_All stage decisions were migrated to the repository on 2026-07-29 and formally confirmed as part of the v1.0 baseline on 2026-07-30._

---

## Stage 0 Decisions

### DEC-001 · No Electronics
**Date:** 2026-07-29 (Stage 0 — recorded at repository creation)
**Approved By:** PMO Director
**Authority:** Product Development Committee
**Decision:** Product shall have no electronics, no motors, no batteries, no custom electronics.
**Rationale:** Removes the most expensive and most patent-exposed subsystem class. Reduces manufacturing complexity. Keeps the product exportable and repairable.
**Status:** Approved ✅

---

### DEC-002 · Manual Deployment
**Date:** 2026-07-29 (Stage 0 — recorded at repository creation)
**Approved By:** PMO Director
**Authority:** Product Development Committee
**Decision:** Product shall be manually deployed and retracted with no automated actuation.
**Rationale:** Simplifies mechanism, reduces cost, eliminates electronics.
**Status:** Approved ✅

---

### DEC-003 · Universal Fit (Not Vehicle-Specific)
**Date:** 2026-07-29 (Stage 0 — recorded at repository creation)
**Approved By:** PMO Director
**Authority:** Product Development Committee
**Decision:** Product shall target universal fit across sedan and SUV categories. No custom-fit variants in initial scope.
**Rationale:** Broader market, simpler inventory, easier logistics.
**Status:** Approved ✅

---

### DEC-004 · Mass Production Focus
**Date:** 2026-07-29 (Stage 0 — recorded at repository creation)
**Approved By:** PMO Director
**Authority:** Product Development Committee
**Decision:** Product shall be designed for mass production, not one-off manufacture.
**Rationale:** Cost reduction through volume; competitive positioning requires manufacturable-at-scale design.
**Status:** Approved ✅

---

### DEC-005 · Middle East / Hot Climate Optimization
**Date:** 2026-07-29 (Stage 0 — recorded at repository creation)
**Approved By:** PMO Director
**Authority:** Product Development Committee
**Decision:** Primary market is hot-climate / GCC; product performance targets (UV resistance, heat tolerance, wind stability) shall reflect this.
**Rationale:** Market proximity, climate alignment, local manufacturing opportunity.
**Status:** Approved ✅

---

## Stage 1 Decisions

### DEC-006 · Reframe Value Proposition
**Date:** 2026-07-29 (Stage 1 Committee Assessment — recorded at repository creation)
**Approved By:** PMO Director
**Authority:** Product Development Committee
**Decision:** Core value proposition shall shift from "cheaper and simpler" (not a real gap) to "reliable under real wind and heat conditions" (evidenced customer pain point).
**Rationale:** "Cheap + simple + manual" already exists in the market at $45–100. Wind-detachment failure (fabric separating from ribs in moderate wind) is the single most consistent, sourced customer complaint across all brands including the market leader. Competing on cost alone is a low-margin, low-defensibility position against Chinese OEMs with amortized tooling and MOQ=1 sourcing.
**Status:** Approved — condition for Stage 2 entry ✅

---

### DEC-007 · Exclude Spring-Assist / Automatic Mechanisms
**Date:** 2026-07-29 (Stage 1 Committee Assessment — recorded at repository creation)
**Approved By:** PMO Director
**Authority:** Product Development Committee
**Decision:** Spring-loaded self-erecting mechanisms are excluded from scope. Manual push-pull only.
**Rationale:** Patent exposure (US7509967B2 covers spring/hinge-actuated umbrella-tent frame mechanisms); cost driver; not clearly necessary per complaint data. A purely manual push-pull mechanism sits in centuries-old prior art.
**Status:** Approved ✅

---

### DEC-008 · Attachment System Identified as Highest-Leverage Area
**Date:** 2026-07-29 (Stage 1 Committee Assessment — recorded at repository creation)
**Approved By:** PMO Director
**Authority:** Product Development Committee
**Decision:** The friction-strap vehicle-attachment system is the primary design area requiring differentiation. Architecture phase shall not inherit the reference-image strap system by default.
**Rationale:** Stage 1 inference (Moderate-High confidence): the friction-strap-to-mirror/door attachment is the probable root mechanism behind the wind-detachment complaints. An under-tensioned or over-flexed strap system directly explains "fabric separates from ribs in mild wind." This must be confirmed by WP-05 wind testing before architecture commits.
**Status:** Inference — pending WP-04/WP-05 confirmation 🟡

---

### DEC-009 · Stage 1A Validation Sprint Before Architecture
**Date:** 2026-07-29 (Stage 1A Validation Plan — recorded at repository creation)
**Approved By:** PMO Director
**Authority:** Product Development Committee / PMO
**Decision:** Product Architecture (Stage 2) shall not begin until all 7 High-priority validation items are resolved. A 10–11 week validation sprint (WP-01 through WP-12) is the required next step.
**Rationale:** Seven critical unknowns remain unresolved (wind-detachment root cause, GCC demand, patent FTO, open/close time vs. wind-safety tradeoff, material UV/heat durability, local manufacturing feasibility, target production volume). Committing engineering resources before these are resolved risks investing in an unvalidated direction.
**Status:** Approved ✅ — Sprint not yet started 🟡

---

### DEC-010 · Phased Patent FTO Approach
**Date:** 2026-07-29 (Stage 1A Work Packages and Validation Plan — recorded at repository creation)
**Approved By:** PMO Director
**Authority:** Patent Engineer / PMO
**Decision:** Patent FTO shall follow a two-phase approach: Phase A (scoped search, $1,000–$3,000, committed) followed by Phase B (full legal FTO opinion, $10,000–$30,000+) only if Phase A surfaces a credible overlapping claim.
**Rationale:** Full FTO opinions are expensive; a scoped Phase A search answers "is there a real risk signal here worth paying for a full opinion?" at controlled cost. Skipping Phase A and assuming clean is exactly the unvalidated assumption the sprint exists to eliminate.
**Status:** Approved ✅ — Not yet executed 🟡

---

## Open Decisions (Not Yet Made)

| # | Decision Required | Owner | Blocking |
|---|---|---|---|
| OPEN-001 | Target production volume — specific committed number required | PMO Director | All tooling and cost decisions |
| OPEN-002 | WP-06 UV testing: outsource (fast, $800–3,000) vs. DIY outdoor rig (slow, $100–300) | PMO Director | Gate A, WP-06 schedule |
| OPEN-003 | Full local manufacture vs. local assembly of imported parts — depends on local supplier survey results | PMO Director | Manufacturing strategy |
| OPEN-004 | GCC market demand validation — requires a separate PMO-owned research workstream (not covered by WP-01 through WP-12) | PMO Director | Stage 2 investment justification |
