# MANUFACTURING DRAWINGS
## Foldable Manual Car Sunshade — Reference Mechanical Design V0

---

| Field | Value |
|---|---|
| Document | Manufacturing Drawings |
| Number | MD-001 |
| Revision | 0 |
| Date | 2026-07-30 |
| Branch | feature/reference-cad-v1 |

---

> **Note:** These are CAD-ready manufacturing drawings in tabular form. Dimensions are given as parameter names from `03_Parameter_Register.csv` so they remain editable. No 2D PDF prints are produced because no CAD engine is available.

---

## Drawing Index

| Drawing | Part No | Description | Status |
|---|---|---|---|
| DWG-001 | P-001 | Hub body / crown | CAD-ready spec |
| DWG-002 | P-002 | Runner / ferrule | CAD-ready spec |
| DWG-003 | P-003 | Latch / lock button | CAD-ready spec |
| DWG-004 | P-004 | Latch return spring | CAD-ready spec |
| DWG-005 | P-010A/B | Main rib (short / long) | CAD-ready spec |
| DWG-006 | P-011 | Inner rib extension | CAD-ready spec |
| DWG-007 | P-012 | Mid-rib hinge joint | CAD-ready spec |
| DWG-008 | P-013/P-014 | Upper / lower spreader arm | CAD-ready spec |
| DWG-009 | P-015 | Rib tip cap | CAD-ready spec |
| DWG-010 | P-016–P-020 | Pivot pins | CAD-ready spec |
| DWG-011 | P-030A–F | Canopy panels | CAD-ready spec |
| DWG-012 | P-031 | Hub collar | CAD-ready spec |
| DWG-013 | P-032 | Hem binding | CAD-ready spec |
| DWG-014 | P-033 | Rib tip loop | CAD-ready spec |
| DWG-015 | P-034 | Attachment grommet | CAD-ready spec |
| DWG-016 | P-040A/B | Primary / mirror straps | CAD-ready spec |
| DWG-017 | P-041 | Mirror hook | CAD-ready spec |
| DWG-018 | P-042 | Buckle adjuster | CAD-ready spec |
| DWG-019 | P-043 | Anchor ring | CAD-ready spec |
| DWG-020 | P-044/P-045 | Windproof rope / adjuster | CAD-ready spec |
| DWG-021 | P-060–P-062 | Storage bag | CAD-ready spec |

---

## DWG-001 — Hub Body (P-001)

| Item | Dimension / Parameter | Tolerance | Material | Process |
|---|---|---|---|---|
| Part number | P-001 | — | — | — |
| Revision | 0 | — | — | — |
| Description | Hub body / crown | — | HUB_MATERIAL | Injection molding |
| Overall OD | `HUB_OD` | ±0.3 mm | — | — |
| Overall height | `HUB_HEIGHT` | ±0.3 mm | — | — |
| Central bore | `HUB_BORE_DIAMETER` | H7/f7 fit | — | — |
| Arm count | `HUB_ARM_COUNT` | — | — | — |
| Arm spacing | 360° / `HUB_ARM_COUNT` | ±0.5° | — | — |
| Arm length | `HUB_ARM_LENGTH` | ±0.5 mm | — | — |
| Arm wall / thickness | `HUB_ARM_THICKNESS` | ±0.2 mm | — | — |
| Main rib pivot hole | `PIVOT_DIA_RIB_HUB` | H7 | — | — |
| Upper spreader pivot hole | `PIVOT_DIA_HUB_UPPER` | H7 | — | — |
| Draft angle | `HUB_DRAFT_ANGLE` | ±0.2° | — | — |
| Min wall thickness | `HUB_WALL_THICKNESS` | — | — | — |
| Surface finish | `HUB_FINISH` | — | — | — |
| Color | Black | — | — | — |

**Engineering notes**
- All pivot holes must be perpendicular to the rib/spreader plane within ±0.3°.
- Latch pocket / button slot must allow smooth latch stroke.
- Gate and parting line must be placed on non-visible surfaces.

---

## DWG-002 — Runner / Ferrule (P-002)

| Item | Dimension / Parameter | Tolerance | Material | Process |
|---|---|---|---|---|
| Part number | P-002 | — | — | — |
| Revision | 0 | — | — | — |
| Description | Runner / sliding collar | — | RUNNER_MATERIAL | Injection molding |
| Outer OD | `RUNNER_OD` | ±0.3 mm | — | — |
| Inner bore | `RUNNER_ID` | H7 | — | — |
| Height | `RUNNER_HEIGHT` | ±0.3 mm | — | — |
| Arm count | `RUNNER_ARM_COUNT` | — | — | — |
| Arm spacing | 360° / `RUNNER_ARM_COUNT` | ±0.5° | — | — |
| Lower spreader pivot hole | `PIVOT_DIA_RUNNER_LOWER` | H7 | — | — |
| Latch notch depth | `RUNNER_LATCH_NOTCH_DEPTH` | ±0.1 mm | — | — |
| Bore clearance | `RUNNER_BORE_CLEARANCE` | — | — | — |
| Surface finish | Smooth bore, matte exterior | — | — | — |
| Color | Black | — | — | — |

**Engineering notes**
- Bore must be free of mold flash to ensure low-friction sliding.
- Travel distance `RUNNER_TRAVEL` must be verified with mechanism motion study.

---

## DWG-003 — Latch / Lock Button (P-003)

| Item | Dimension / Parameter | Tolerance | Material | Process |
|---|---|---|---|---|
| Part number | P-003 | — | — | — |
| Revision | 0 | — | — | — |
| Description | Latch / lock button | — | ABS | Injection molding |
| Button diameter | 15–25 mm (parameterize) | ±0.2 mm | — | — |
| Button depth | 12–18 mm (parameterize) | ±0.2 mm | — | — |
| Latch tip engagement | `RUNNER_LATCH_NOTCH_DEPTH` | ±0.1 mm | — | — |
| Wall thickness | 2–3 mm | ±0.2 mm | — | — |
| Color | Black | — | — | — |

**Engineering notes**
- Must not bind in hub slot under vibration.
- Contact surface with runner should be radiused to reduce wear.

---

## DWG-004 — Latch Return Spring (P-004)

| Item | Dimension / Parameter | Tolerance | Material | Process |
|---|---|---|---|---|
| Part number | P-004 | — | — | — |
| Revision | 0 | — | — | — |
| Description | Latch return spring | — | Stainless steel wire 0.8–1.2 mm | Wire forming |
| Wire diameter | 0.8–1.2 mm (parameterize) | ±0.05 mm | — | — |
| Free length | Pocket-dependent | ±1 mm | — | — |
| Spring OD | Must clear pocket | ±0.2 mm | — | — |
| Finish | None or light oil | — | — | — |

**Engineering notes**
- Pre-load must keep button engaged under normal vibration but allow easy manual release.
- Use stainless steel for GCC coastal conditions (OI-011).

---

## DWG-005 — Main Rib, Short / Long (P-010A / P-010B)

| Item | Dimension / Parameter | Tolerance | Material | Process |
|---|---|---|---|---|
| Part number | P-010A (short) / P-010B (long) | — | — | — |
| Revision | 0 | — | — | — |
| Description | Main structural rib | — | RIB_MATERIAL | Pultrusion / cut |
| Outer diameter | `RIB_OD` | ±0.2 mm | — | — |
| Cross-section | `RIB_CROSS_SECTION` | — | — | — |
| Short rib length | `RIB_SHORT_LENGTH` | ±2 mm | — | — |
| Long rib length | `RIB_LONG_LENGTH` | ±2 mm | — | — |
| Section 1 length | `RIB_SECTION_1_LENGTH` | ±2 mm | — | — |
| Section 2 length | `RIB_SECTION_2_LENGTH` | ±2 mm | — | — |
| Surface | Natural or black dyed, no burrs | — | — | — |

**Engineering notes**
- If one-piece rib, omit section split and hinge.
- Pivot hole at hub end: pre-drilled or factory-drilled to `PIVOT_DIA_RIB_HUB`.
- Spreader hole at mid-length: `PIVOT_DIA_SPREADER_RIB`.

---

## DWG-006 — Inner Rib Extension (P-011)

| Item | Dimension / Parameter | Tolerance | Material | Process |
|---|---|---|---|---|
| Part number | P-011 | — | — | — |
| Revision | 0 | — | — | — |
| Description | Inner rib extension | — | RIB_MATERIAL | Pultrusion / cut |
| Outer diameter | `RIB_OD` or `RIB_OD – 1 mm` | ±0.2 mm | — | — |
| Length | `RIB_SECTION_2_LENGTH` | ±2 mm | — | — |
| Surface | Same as P-010 | — | — | — |

**Engineering notes**
- Diameter may be equal to or slightly smaller than outer rib for telescoping fit.
- Tip end accepts tip cap `P-015`.

---

## DWG-007 — Mid-Rib Hinge Joint (P-012)

| Item | Dimension / Parameter | Tolerance | Material | Process |
|---|---|---|---|---|
| Part number | P-012 | — | — | — |
| Revision | 0 | — | — | — |
| Description | Mid-rib hinge joint body | — | PP or PA6 | Injection molding |
| Joint body length | 18–28 mm (parameterize) | ±0.3 mm | — | — |
| Bore for rib section 1 | `RIB_OD` + 0.1 mm | H7 | — | — |
| Bore for rib section 2 | `RIB_OD` or `RIB_OD – 1 mm` + 0.1 mm | H7 | — | — |
| Hinge pin bore | 3–4 mm | H7 | — | — |
| Stop angle | `RIB_HINGE_ANGLE` | ±1° | — | — |
| Fold angle | `RIB_FOLDED_ANGLE` | — | — | — |
| Color | Black | — | — | — |

**Engineering notes**
- Must lock straight in deployed position.
- Repeated flex and UV exposure risk — use UV-stabilized PA6 if possible.

---

## DWG-008 — Upper / Lower Spreader Arm (P-013 / P-014)

| Item | Dimension / Parameter | Tolerance | Material | Process |
|---|---|---|---|---|
| Part number | P-013 (upper) / P-014 (lower) | — | — | — |
| Revision | 0 | — | — | — |
| Description | Spreader arm | — | SPREADER_MATERIAL | Wire forming |
| Wire diameter | `SPREADER_WIRE_DIA` | ±0.1 mm | — | — |
| Upper length | `SPREADER_UPPER_LENGTH` | ±3 mm | — | — |
| Lower length | `SPREADER_LOWER_LENGTH` | ±3 mm | — | — |
| Eye inside diameter | `SPREADER_EYE_DIA` | ±0.1 mm | — | — |
| Bend radius | `SPREADER_BEND_RADIUS` | ±1 mm | — | — |
| Finish | Zinc plate or bright wire | — | — | — |

**Engineering notes**
- Developed length (pre-bend) will differ from centerline length; factory to calculate.
- Verify no interference with adjacent ribs through full runner travel.

---

## DWG-009 — Rib Tip Cap (P-015)

| Item | Dimension / Parameter | Tolerance | Material | Process |
|---|---|---|---|---|
| Part number | P-015 | — | — | — |
| Revision | 0 | — | — | — |
| Description | Rib tip cap / anti-scratch ferrule | — | TPE / rubber | Injection molding |
| Bore diameter | `RIB_OD` + 0.2 mm | ±0.1 mm | — | — |
| Outside diameter | `RIB_TIP_CAP_OD` | ±0.2 mm | — | — |
| Cap length | `RIB_TIP_CAP_LENGTH` | ±0.5 mm | — | — |
| Wall thickness | 2–3 mm | ±0.2 mm | — | — |
| Shore A | 50–70 | ±5 | — | — |
| Color | Black | — | — | — |

**Engineering notes**
- Must achieve minimum 20 N pull-off retention (RFQ_v0).
- Soft outer surface must not scratch vehicle glass or paint.

---

## DWG-010 — Pivot Pins (P-016–P-020)

| Pin | Diameter | Length | Tolerance | Material | Process |
|---|---|---|---|---|---|
| P-016 hub→upper spreader | `PIVOT_DIA_HUB_UPPER` | boss width + `2 × PIVOT_LENGTH_PEEN_ALLOWANCE` | ±0.5 mm / ±0.1 mm OD | Zinc-plated steel | Cold heading / wire cut |
| P-017 runner→lower spreader | `PIVOT_DIA_RUNNER_LOWER` | boss width + `2 × PIVOT_LENGTH_PEEN_ALLOWANCE` | ±0.5 mm / ±0.1 mm OD | Zinc-plated steel | Cold heading / wire cut |
| P-018 upper spreader→rib | `PIVOT_DIA_SPREADER_RIB` | boss width + `2 × PIVOT_LENGTH_PEEN_ALLOWANCE` | ±0.5 mm / ±0.1 mm OD | Zinc-plated steel | Cold heading / wire cut |
| P-019 lower spreader→rib | `PIVOT_DIA_SPREADER_RIB` | boss width + `2 × PIVOT_LENGTH_PEEN_ALLOWANCE` | ±0.5 mm / ±0.1 mm OD | Zinc-plated steel | Cold heading / wire cut |
| P-020 rib→hub | `PIVOT_DIA_RIB_HUB` | boss width + `2 × PIVOT_LENGTH_PEEN_ALLOWANCE` | ±0.5 mm / ±0.15 mm OD | Zinc-plated steel | Cold heading / wire cut |

**Engineering notes**
- P-020 is highest-loaded pin; may use larger diameter or brass/stainless for corrosion (OI-011).
- Peen or clinch after assembly.

---

## DWG-011 — Canopy Panels (P-030A–F)

| Item | Dimension / Parameter | Tolerance | Material | Process |
|---|---|---|---|---|
| Part number | P-030A–F | — | — | — |
| Revision | 0 | — | — | — |
| Description | Canopy fabric panels | — | `FABRIC_WEIGHT_GSM` coated polyester | Die cut + sewing |
| Panel count | `PANEL_COUNT` | — | — | — |
| Central front panel | `PANEL_CENTRAL_FRONT_LENGTH` × `PANEL_CENTRAL_FRONT_WIDTH` | ±3 mm | — | — |
| Central rear panel | `PANEL_CENTRAL_REAR_LENGTH` × `PANEL_CENTRAL_REAR_WIDTH` | ±3 mm | — | — |
| Side triangle panels | base = `PANEL_SIDE_BASE`, height = `PANEL_SIDE_HEIGHT` | ±3 mm | — | — |
| Rib sleeve width | `RIB_SLEEVE_WIDTH` | ±1 mm | — | — |
| Seam allowance | `SEAM_ALLOWANCE` | ±1 mm | — | — |
| Hem allowance | `HEM_WIDTH` | ±1 mm | — | — |
| Fabric overhang | `FABRIC_OVERHANG` | ±5 mm | — | — |

**Engineering notes**
- Actual flat pattern requires factory-developed geodesic/dart correction.
- 5-layer coating (silver inner, UV outer) mandatory.

---

## DWG-012 — Hub Collar (P-031)

| Item | Dimension / Parameter | Tolerance | Material | Process |
|---|---|---|---|---|
| Part number | P-031 | — | — | — |
| Revision | 0 | — | — | — |
| Description | Hub collar / canopy crown cap | — | Same as canopy fabric | Die cut + sewing |
| Finished OD | `HUB_COLLAR_OD` | ±3 mm | — | — |
| Central opening | `HUB_COLLAR_OPENING` | ±2 mm | — | — |
| 6 radial slits | 5–10 mm beyond opening | ±2 mm | — | — |
| Attachment | TBD (tie/snap/Velcro) | — | — | — |

---

## DWG-013 — Hem Binding (P-032)

| Item | Dimension / Parameter | Tolerance | Material | Process |
|---|---|---|---|---|
| Part number | P-032 | — | — | — |
| Revision | 0 | — | — | — |
| Description | Canopy hem binding / edge tape | — | Polyester webbing `HEM_BINDING_WIDTH` | Sewing / heat seal |
| Width | `HEM_BINDING_WIDTH` | ±1 mm | — | — |
| Length | Perimeter of canopy + 5% | ±10 mm | — | — |

---

## DWG-014 — Rib Tip Loop (P-033)

| Item | Dimension / Parameter | Tolerance | Material | Process |
|---|---|---|---|---|
| Part number | P-033 | — | — | — |
| Revision | 0 | — | — | — |
| Description | Rib tip loop / reinforcement patch | — | Nylon webbing 20 mm | Sewing |
| Loop length | `TIP_LOOP_LENGTH` | ±3 mm | — | — |
| Web width | 20 mm | ±1 mm | — | — |
| Qty | `RIB_COUNT` | — | — | — |

**Engineering notes**
- Loop wraps around rib tip just inside tip cap.
- Reinforcement patch required behind high-stress points.

---

## DWG-015 — Attachment Grommet (P-034)

| Item | Dimension / Parameter | Tolerance | Material | Process |
|---|---|---|---|---|
| Part number | P-034 | — | — | — |
| Revision | 0 | — | — | — |
| Description | Attachment grommet / eyelet | — | Brass or steel | Eyelet press |
| Primary grommet ID | `PRIMARY_GROMMET_ID` | ±0.5 mm | — | — |
| Windproof rope eye ID | `WINDPROOF_GROMMET_ID` | ±0.5 mm | — | — |
| Qty | 4 primary + `RIB_COUNT` windproof | — | — | — |
| Finish | Polished brass or zinc plate | — | — | — |

**Engineering notes**
- Minimum pull-through force 150 N for primary grommets.
- Reinforcement patch behind each grommet.

---

## DWG-016 — Primary / Mirror Straps (P-040A/B)

| Item | Dimension / Parameter | Tolerance | Material | Process |
|---|---|---|---|---|
| Part number | P-040A (primary) / P-040B (mirror) | — | — | — |
| Revision | 0 | — | — | — |
| Description | Attachment strap | — | Nylon webbing `PRIMARY_STRAP_WIDTH` | Cut + sew |
| Width | `PRIMARY_STRAP_WIDTH` | ±1 mm | — | — |
| Primary length | `PRIMARY_STRAP_LENGTH` | ±10 mm | — | — |
| Mirror strap length | `MIRROR_HOOK_STRAP_LENGTH` | ±10 mm | — | — |
| Color | Black | — | — | — |

---

## DWG-017 — Mirror Hook (P-041)

| Item | Dimension / Parameter | Tolerance | Material | Process |
|---|---|---|---|---|
| Part number | P-041 | — | — | — |
| Revision | 0 | — | — | — |
| Description | Mirror hook | — | ABS or PA6 or zinc die cast | Injection / die cast |
| Body length | `HOOK_BODY_LENGTH` | ±0.5 mm | — | — |
| Opening width | `HOOK_OPENING_WIDTH` | ±0.5 mm | — | — |
| Wall thickness | 3–4 mm | ±0.3 mm | — | — |
| Pad | EVA or rubber pad on contact surfaces | — | — | — |
| Color | Black or chrome | — | — | — |

**Engineering notes**
- Hook geometry must be verified against target vehicle mirror profiles (OI-007).
- Padded contact required to prevent scratching.

---

## DWG-018 — Buckle Adjuster (P-042)

| Item | Dimension / Parameter | Tolerance | Material | Process |
|---|---|---|---|---|
| Part number | P-042 | — | — | — |
| Revision | 0 | — | — | — |
| Description | Webbing buckle adjuster | — | PP | Injection molding |
| Slot width | `BUCKLE_SLOT_WIDTH` | ±0.3 mm | — | — |
| Body length | 35–45 mm | ±0.5 mm | — | — |
| Wall thickness | 2.5–3.5 mm | ±0.2 mm | — | — |
| Color | Black | — | — | — |

**Engineering notes**
- Commodity part; specify load rating ≥ 500 N.

---

## DWG-019 — Anchor Ring (P-043)

| Item | Dimension / Parameter | Tolerance | Material | Process |
|---|---|---|---|---|
| Part number | P-043 | — | — | — |
| Revision | 0 | — | — | — |
| Description | Strap anchor ring / D-ring | — | Zinc-plated steel wire | Wire forming + weld |
| Wire diameter | 3–4 mm | ±0.1 mm | — | — |
| Inside dimension | `ANCHOR_RING_ID` | ±0.5 mm | — | — |
| Finish | Zinc plate ≥ 5 µm | — | — | — |

---

## DWG-020 — Windproof Rope / Adjuster (P-044 / P-045)

| Item | Dimension / Parameter | Tolerance | Material | Process |
|---|---|---|---|---|
| Part number | P-044 (rope) / P-045 (adjuster) | — | — | — |
| Revision | 0 | — | — | — |
| Description | Windproof tension rope with adjuster | — | Nylon cord + PP toggle | Cut + crimp / injection |
| Rope diameter | `WINDPROOF_ROPE_DIA` | ±0.2 mm | — | — |
| Rope length | `WINDPROOF_ROPE_LENGTH` | ±10 mm | — | — |
| Qty | `WINDPROOF_ROPE_COUNT` | — | — | — |
| Hook / clip | S-hook or carabiner style | — | — | — |

---

## DWG-021 — Storage Bag (P-060–P-062)

| Item | Dimension / Parameter | Tolerance | Material | Process |
|---|---|---|---|---|
| Part number | P-060 | — | — | — |
| Revision | 0 | — | — | — |
| Description | Storage bag | — | `BAG_MATERIAL` | Sewing |
| Bag length | `BAG_LENGTH` | ±5 mm | — | — |
| Bag diameter | `BAG_DIAMETER` | ±5 mm | — | — |
| Drawstring | `P-061` | — | Nylon cord | Crimped ends |
| Carry handle | `P-062` | — | Nylon webbing | Sewing |

---

_End of Manufacturing Drawings — MD-001 Rev 0_
