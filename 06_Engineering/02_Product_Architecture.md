# PRODUCT ARCHITECTURE
## Foldable Manual Car Sunshade — Reference Mechanical Design V0

---

| Field | Value |
|---|---|
| Document | Product Architecture |
| Number | PA-001 |
| Revision | 0 |
| Date | 2026-07-30 |
| Branch | feature/reference-cad-v1 |

---

## 1. Architecture Evidence

The reference architecture is derived from the following evidence:

| Source | Finding | Confidence |
|---|---|---|
| `03_Research/Competitors/Competitor_01.jpg` | 6-rib frame, 6 windproof ropes, hub at center, no visible shaft, folded bundle | High |
| `03_Research/Competitors/Competitor_02.jpg` | Deployed top view 4000 x 2100 mm, 6-panel top surface, rectangular coverage | High |
| `03_Research/Competitors/Competitor_04.jpg` | 6-panel layout (2 central rectangular, 4 side triangular), hub/rib close-up, 2 main straps with buckles | High |
| `03_Research/Competitors/Competitor_05.jpg` | Real-world deployed state on sedan and SUV | High |
| `00_Project_Admin/RFQ_v0/01_General_Assembly.md` | Manual umbrella mechanism, hub/runner/latch, assembly sequence | Medium |
| `00_Project_Admin/RFQ_v0/02_Exploded_View.md` | Part tree, part numbers, conceptual exploded order | Medium |

**Important divergence from RFQ_v0:** RFQ_v0 assumes 8 ribs and an optional central shaft. The reference photographs consistently show a 6-rib, full-vehicle canopy with no visible shaft. V0 therefore uses a 6-rib architecture and omits the central shaft assembly. `RIB_COUNT` remains editable in the Parameter Register.

---

## 2. Sub-Assembly Tree

```
FOLDABLE MANUAL CAR SUNSHADE — COMPLETE PRODUCT
│
├── SA-01 HUB ASSEMBLY
│   ├── P-001  Hub body / crown
│   ├── P-002  Runner / ferrule (sliding collar)
│   ├── P-003  Latch / lock button
│   └── P-004  Latch return spring
│
├── SA-02 RIB ASSEMBLY (× 6 identical mechanisms, 2 rib lengths)
│   ├── P-010A  Main rib — front / rear section (short rib, 2x per unit)
│   ├── P-010B  Main rib — corner section (long rib, 4x per unit)
│   ├── P-011   Inner rib extension (per rib, if 2-section construction)
│   ├── P-012   Mid-rib hinge joint body
│   ├── P-013   Upper spreader arm
│   ├── P-014   Lower spreader arm (runner rib)
│   ├── P-015   Rib tip cap / anti-scratch ferrule
│   ├── P-016   Pivot pin — hub arm to upper spreader
│   ├── P-017   Pivot pin — runner arm to lower spreader
│   ├── P-018   Pivot pin — upper spreader to rib
│   ├── P-019   Pivot pin — lower spreader to rib
│   └── P-020   Pivot pin — rib to hub crown
│
├── SA-03 CANOPY ASSEMBLY
│   ├── P-030A  Canopy panel — front central (trapezoidal)
│   ├── P-030B  Canopy panel — rear central (trapezoidal)
│   ├── P-030C  Canopy panel — front-left triangular
│   ├── P-030D  Canopy panel — front-right triangular
│   ├── P-030E  Canopy panel — rear-left triangular
│   ├── P-030F  Canopy panel — rear-right triangular
│   ├── P-031   Hub collar / canopy crown cap
│   ├── P-032   Canopy hem binding / edge tape
│   ├── P-033   Rib tip loop / eyelet reinforcement patch (× 6)
│   └── P-034   Attachment grommet (× 4 primary, plus windproof rope eyes × 6)
│
├── SA-04 ATTACHMENT ASSEMBLY
│   ├── P-040A  Door / primary attachment strap (× 2)
│   ├── P-040B  Mirror hook strap (× 2)
│   ├── P-041   Mirror hook / padded hook (× 2)
│   ├── P-042   Buckle adjuster / webbing slide (× 4)
│   ├── P-043   Strap anchor ring / D-ring (× 4)
│   ├── P-044   Windproof rope with hook (× 6)
│   └── P-045   Windproof rope adjuster / tension lock (× 6)
│
├── SA-05 SHAFT ASSEMBLY
│   └── OMITTED FROM V0 — no evidence of central shaft in reference photos
│
├── SA-06 STORAGE BAG
│   ├── P-060  Bag body
│   ├── P-061  Drawstring / closure (or zipper)
│   └── P-062  Carry handle / loop
│
└── SA-07 RETAIL PACKAGING
    ├── P-070  Retail box / carton
    ├── P-071  Inner tray or insert (optional)
    ├── P-072  Instruction sheet
    └── P-073  Brand label / sticker
```

---

## 3. Component Inventory

| Part No | Sub-Assembly | Description | Qty | Material (default) | Process | Critical Function |
|---|---|---|---|---|---|---|
| P-001 | SA-01 | Hub body / crown | 1 | PA6 or ABS | Injection molding | Central pivot block for all ribs and spreaders |
| P-002 | SA-01 | Runner / ferrule | 1 | POM or PA6 | Injection molding | Sliding collar that drives lower spreaders |
| P-003 | SA-01 | Latch / lock button | 1 | ABS | Injection molding | Locks runner in deployed position |
| P-004 | SA-01 | Latch return spring | 1 | Stainless steel wire | Wire forming | Biases latch into engaged position |
| P-010A | SA-02 | Main rib — front/rear (short) | 2 | Solid FRP rod Ø8 mm | Pultrusion / cut | Primary front/rear structural rib |
| P-010B | SA-02 | Main rib — corner (long) | 4 | Solid FRP rod Ø8 mm | Pultrusion / cut | Primary corner structural rib |
| P-011 | SA-02 | Inner rib extension | 6 | Solid FRP rod Ø8 mm (or smaller) | Pultrusion / cut | Folding extension of each rib |
| P-012 | SA-02 | Mid-rib hinge joint | 6 | PP or PA6 | Injection molding | Allows rib to fold for storage |
| P-013 | SA-02 | Upper spreader arm | 12 | Steel wire Ø3.5–4.5 mm | Wire forming / bending | Transmits hub force to rib mid-point (2 per rib) |
| P-014 | SA-02 | Lower spreader arm | 12 | Steel wire Ø3.5–4.5 mm | Wire forming / bending | Transmits runner force to rib mid-point (2 per rib) |
| P-015 | SA-02 | Rib tip cap | 6 | TPE / rubber | Injection / compression molding | Anti-scratch, retention, canopy tip loop anchor |
| P-016 | SA-02 | Pivot pin — hub to upper spreader | 6 | Zinc-plated steel | Cold heading / cut | Pivot at hub arm |
| P-017 | SA-02 | Pivot pin — runner to lower spreader | 6 | Zinc-plated steel | Cold heading / cut | Pivot at runner arm |
| P-018 | SA-02 | Pivot pin — upper spreader to rib | 12 | Zinc-plated steel | Cold heading / cut | Pivot on rib body |
| P-019 | SA-02 | Pivot pin — lower spreader to rib | 12 | Zinc-plated steel | Cold heading / cut | Pivot on rib body |
| P-020 | SA-02 | Pivot pin — rib to hub | 6 | Zinc-plated steel | Cold heading / cut | Main rib pivot |
| P-030A–F | SA-03 | Canopy panel (6 unique) | 1 each | 190T/210D coated polyester | Die cut + sewing | UV/heat protection, wind load transfer to ribs |
| P-031 | SA-03 | Hub collar | 1 | Same as canopy fabric | Die cut + sewing | Covers hub, retains canopy center |
| P-032 | SA-03 | Hem binding | 1 set | Polyester webbing 20 mm | Sewing / heat seal | Edge finish, grommet reinforcement |
| P-033 | SA-03 | Rib tip loop | 6 | Nylon webbing 20 mm | Sewing | Retains canopy at rib tip |
| P-034 | SA-03 | Attachment grommet | 4+6 | Brass / steel eyelet | Eyelet press | Primary and windproof rope attachment |
| P-040A | SA-04 | Primary door strap | 2 | Nylon webbing 25 mm | Cut + sew + buckle | Main anchor to vehicle |
| P-040B | SA-04 | Mirror hook strap | 2 | Nylon webbing 25 mm | Cut + sew + hook | Anchor to side mirror |
| P-041 | SA-04 | Mirror hook | 2 | ABS or zinc die cast | Injection / die cast | Engages mirror body |
| P-042 | SA-04 | Buckle adjuster | 4 | PP | Injection molding | Strap length adjustment |
| P-043 | SA-04 | Anchor ring / D-ring | 4 | Steel wire, zinc plated | Wire forming + weld | Interface between strap and grommet |
| P-044 | SA-04 | Windproof rope with hook | 6 | Nylon cord / rope + hook | Cut + crimp / sew | Tension down each rib tip |
| P-045 | SA-04 | Windproof rope adjuster | 6 | PP or spring toggle | Injection molding | Tension adjustment |
| P-060 | SA-06 | Storage bag body | 1 | 190D polyester | Sewing | Folded product containment |
| P-061 | SA-06 | Drawstring / closure | 1 | Nylon cord | Cut + crimp | Bag closure |
| P-062 | SA-06 | Carry handle | 1 | Nylon webbing | Sewing | Carry loop |
| P-070–073 | SA-07 | Retail packaging | 1 set | Cardboard / paper | Die cut / print | Sales packaging |

---

## 4. Key Product Interfaces

| Interface | Components | Type | Notes |
|---|---|---|---|
| Hub to rib | P-001 ↔ P-010A/B | Pivot pin P-020 | 6 pivots, 2 short + 4 long |
| Hub to upper spreader | P-001 ↔ P-013 | Pivot pin P-016 | 6/12 pivots depending on paired arms |
| Runner to lower spreader | P-002 ↔ P-014 | Pivot pin P-017 | 6/12 pivots |
| Upper spreader to rib | P-013 ↔ P-010A/B | Pivot pin P-018 | 12 pivots (one per spreader end) |
| Lower spreader to rib | P-014 ↔ P-010A/B | Pivot pin P-019 | 12 pivots |
| Runner lock | P-002 ↔ P-003 | Detent | Engages when runner reaches deployed position |
| Rib to hinge | P-010A/B ↔ P-011 ↔ P-012 | Hinge pin | Allows rib to fold; optional if 2-section used |
| Canopy to rib | P-030 ↔ P-010A/B | Fabric sleeve | Panel seam forms pocket over rib |
| Canopy to hub | P-031 ↔ P-001 | Tie / loop / snap | Method unverified; parameter |
| Canopy to tip | P-033 ↔ P-015 | Loop around rib tip | Retains canopy under wind |
| Primary strap to canopy | P-040A/B ↔ P-034 | Grommet + anchor ring | 2–4 attachment points |
| Windproof rope to canopy | P-044 ↔ P-034 / P-033 | Hook + grommet/loop | 6 points, one per rib tip |

---

## 5. Deployment / Fold Configuration

- **Deployed:** Runner (P-002) is fully raised toward hub, locked by latch (P-003). Upper and lower spreaders extend ribs outward and slightly upward. Canopy is tensioned by 6 windproof ropes and 2 primary straps.
- **Folded (intermediate):** Runner is released and lowered. Ribs fold inward along hinge(s). Canopy collapses into a bundle above hub.
- **Stored:** Bundle is placed into storage bag (P-060). Folded target dimensions parameterized; not verified.

---

_End of Product Architecture — PA-001 Rev 0_
