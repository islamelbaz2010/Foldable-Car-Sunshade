# ASSUMPTIONS LOG
## Foldable Manual Car Sunshade — Reference Mechanical Design V0

---

| Field | Value |
|---|---|
| Document | Assumptions Log |
| Number | AL-001 |
| Revision | 0 |
| Date | 2026-07-30 |
| Branch | feature/reference-cad-v1 |

---

## 1. Product Architecture Assumptions

| ID | Assumption | Evidence / Source | Confidence | Resolution Path |
|---|---|---|---|---|
| A-001 | Reference product uses a 6-rib umbrella frame | Competitor_01/02/04/05.jpg all show 6-panel/6-rib structure | High | WP-02 teardown to confirm arm count |
| A-002 | Reference product is a full-vehicle canopy 4000 x 2100 mm | Competitor_02/04.jpg top-view dimensions 157.48" x 82.67" | High | Physical measurement WP-02 |
| A-003 | No central support shaft is used; hub is supported by attachment straps/ropes | Wireframe in Competitor_01.jpg shows hub and straps only; no shaft visible in any photo | High | WP-02 teardown of hub area |
| A-004 | Canopy has 6 fabric panels: 2 central (front/rear) and 4 triangular side panels | Panel diagram in Competitor_04.jpg | High | Pattern development by factory |
| A-005 | Hub is located at the geometric center of the deployed canopy | Assumed for V0 symmetry | Medium | Vehicle measurement study (WP-11) |
| A-006 | Ribs are solid round fiberglass rods | RFQ_v0/03_BOM.csv and market listings; visible as thin black rods in Competitor_01/04.jpg | Medium | WP-03 material ID |
| A-007 | Ribs fold via one mid-rib hinge (2 sections) | RFQ_v0 and folded bundle in Competitor_01/04.jpg | Low | WP-02 teardown to count joints |
| A-008 | Hub and runner use standard umbrella spreader-arm mechanism | RFQ_v0 assembly sequence and general umbrella practice | Medium | WP-02 teardown |
| A-009 | Two primary attachment straps and six windproof tension ropes are used | Competitor_04.jpg shows 2 main straps; Competitor_01.jpg text "6 Windproof rope design" and wireframe | Medium | WP-02 teardown and WP-05 test |

---

## 2. Dimensional Assumptions

| ID | Assumption | Default Source | Confidence | Resolution Path |
|---|---|---|---|---|
| A-010 | Hub OD 70 mm, height 50 mm | Standard umbrella hub proportions (RFQ_v0) | Low | Factory catalog or WP-02 caliper |
| A-011 | Runner travel 80 mm | Typical manual umbrella runner travel; OI-002 | Low | Physical measurement WP-02 |
| A-012 | Rib OD 8 mm | RFQ_v0 and standard pultruded FRP rod sizes | Medium | Supplier spec / WP-02 |
| A-013 | Front/rear rib length = CANOPY_LENGTH/2 (2000 mm); corner rib length = sqrt((CANOPY_WIDTH/2)² + (CANOPY_LENGTH/2)²) (2250 mm) | Derived from 4000 x 2100 top view and rectangular rib layout | Low | WP-02 direct measurement |
| A-014 | Each rib is split into two 1000 mm sections by a mid-rib hinge | RFQ_v0 tube cutting list scaled to full-vehicle size | Low | WP-02 disassembly |
| A-015 | Spreader arm length ~1000 mm | Proportional to rib length and standard umbrella geometry | Low | WP-02 measurement |
| A-016 | Canopy fabric overhang beyond rib tip = 50 mm | Dashboard Defender public spec | Low | Physical pattern check |
| A-017 | Folded bundle 800 x 160 mm (length x diameter) | Visual estimate from Competitor_01/04.jpg storage images | Low | WP-02 measurement of folded unit |

---

## 3. Material and Process Assumptions

| ID | Assumption | Evidence / Source | Confidence | Resolution Path |
|---|---|---|---|---|
| A-018 | Hub: PA6 (preferred) or ABS; injection molded | RFQ_v0 and high-temperature requirement | Medium | WP-07 heat test / factory quote |
| A-019 | Runner: POM for low friction; injection molded | RFQ_v0 | Medium | Factory quote / WP-02 |
| A-020 | Rib hinge joint: PP or PA6; injection molded | RFQ_v0 | Low | WP-03 material test |
| A-021 | Rib tip cap: TPE / rubber; injection or compression molded | RFQ_v0 and anti-scratch requirement | Medium | WP-02 visual ID |
| A-022 | Spreader arms: zinc-plated low-carbon steel wire | RFQ_v0 and standard umbrella practice | Low | WP-03 material ID |
| A-023 | Pivot pins: zinc-plated or stainless steel, cold headed / wire cut | RFQ_v0 and standard umbrella hardware | Low | WP-03 corrosion review (OI-011) |
| A-024 | Canopy fabric: 190T or 210D polyester with 5-layer UV/silver coating | RFQ_v0 and Amazon listings (verified) | Medium | WP-06 UV test / factory cert |
| A-025 | Straps and windproof ropes: nylon webbing / cord, 25 mm / 4 mm | RFQ_v0 and Competitor_04.jpg | Low | WP-02 visual ID |

---

## 4. Exclusions and Deviations from RFQ_v0

| Item | RFQ_v0 Assumption | V0 Treatment | Rationale |
|---|---|---|---|
| Rib count | 8 | 6 | Photographic evidence overrides market estimate |
| Canopy coverage | ~1500 x 1000 mm | 4000 x 2100 mm | Photographic evidence (full-vehicle canopy) |
| Central shaft | Optional (SA-05) | Omitted | No visual evidence of shaft; straps provide support |
| Door + mirror hooks | 2 door straps + 2 mirror hooks | 2 primary straps + 2 mirror hook straps + 6 windproof ropes | Evidence of 6 windproof ropes in Competitor_01.jpg and 2 main straps in Competitor_04.jpg |
| Storage bag closure | Zipper | Drawstring assumed (Competitor_04.jpg shows drawstring bag) | Photo evidence |

---

## 5. Open Assumptions Requiring Factory / Validation Input

| ID | Item | Impact |
|---|---|---|
| A-026 | Exact hub arm geometry and pivot spacing | Determines all spreader and rib angles |
| A-027 | Runner travel and latch notch position | Determines deployment force and locked geometry |
| A-028 | Number of rib sections and hinge location | Determines folded length and bag size |
| A-029 | Panel flat pattern and seam allowances | Determines fabric nesting and cost |
| A-030 | Strap and windproof rope routing / lengths | Determines vehicle compatibility and wind resistance |
| A-031 | Mirror hook and door anchor geometry | Determines fit on target vehicle models |

---

_End of Assumptions Log — AL-001 Rev 0_
