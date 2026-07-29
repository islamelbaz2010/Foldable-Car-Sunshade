# EXPLODED VIEW
## Reference Manufacturing Package — Version 0

---

> **Export to PDF before sending to manufacturer.**
> This document is the source content for `02_Exploded_View.pdf`.

---

## Title Block

| Field | Value |
|---|---|
| Project | Foldable Manual Car Sunshade |
| Document | Exploded View — Reference Product V0 |
| Document Number | EV-001 |
| Revision | 0 |
| Date | 2026-07-30 |
| Purpose | RFQ Reference Only — Not for Commercial Production |

---

## Exploded Assembly Tree

The following tree shows every part in its sub-assembly and the order in which it is assembled. Part numbers correspond to all other documents in this RFQ package.

```
FOLDABLE CAR SUNSHADE — COMPLETE PRODUCT
│
├── SA-01 HUB ASSEMBLY
│   ├── P-001  Hub body, crown (top section)
│   ├── P-002  Runner / ferrule (sliding lower piece)
│   ├── P-003  Latch / lock button
│   └── P-004  Latch return spring
│
├── SA-02 RIB ASSEMBLY (× 8 identical sets)
│   ├── P-010  Outer rib tube / rod (main section)
│   ├── P-011  Inner rib extension (folding section)
│   ├── P-012  Mid-rib hinge joint body
│   ├── P-013  Upper spreader arm
│   ├── P-014  Lower spreader arm (runner rib)
│   ├── P-015  Rib tip cap / anti-scratch ferrule
│   ├── P-016  Pivot pin — P-001 hub arm to P-013 upper spreader
│   ├── P-017  Pivot pin — P-002 runner arm to P-014 lower spreader
│   ├── P-018  Pivot pin — P-013 upper spreader to P-010 rib
│   ├── P-019  Pivot pin — P-014 lower spreader to P-010 rib
│   └── P-020  Pivot pin — P-010 rib to P-001 hub crown
│
├── SA-03 CANOPY ASSEMBLY
│   ├── P-030  Canopy panel (× 8 identical panels)
│   ├── P-031  Hub collar — canopy crown cap (circular)
│   ├── P-032  Canopy hem binding / edge tape (perimeter)
│   ├── P-033  Tip loop / eyelet reinforcement patch (× 8)
│   └── P-034  Attachment grommet (× 4 — where straps connect)
│
├── SA-04 ATTACHMENT ASSEMBLY
│   ├── P-040  Door attachment strap (× 2)
│   ├── P-041  Mirror hook (× 2)
│   ├── P-042  Buckle adjuster / slide (× 4)
│   └── P-043  Strap-to-canopy anchor ring or loop (× 4)
│
├── SA-05 SHAFT ASSEMBLY [OPTIONAL / UNKNOWN — see Open Issues]
│   ├── P-050  Shaft outer tube
│   ├── P-051  Shaft inner tube (telescoping)
│   ├── P-052  Shaft extension lock
│   └── P-053  Handle grip / base cap
│
├── SA-06 STORAGE BAG
│   ├── P-060  Bag body (sewn textile)
│   ├── P-061  Zipper (coil or tooth)
│   └── P-062  Zipper pull
│
└── SA-07 RETAIL PACKAGING
    ├── P-070  Retail box / carton
    ├── P-071  Inner tray or insert (if applicable)
    ├── P-072  Instruction sheet / user manual
    └── P-073  Brand label / sticker
```

---

## Part Callout Descriptions — Explosion Order

The following describes each part's position relative to the sub-assembly during explosion. These descriptions substitute for an actual CAD exploded view drawing.

### SA-01 — Hub Assembly

```
             P-001 HUB CROWN
               ┌──────┐
               │  ○   │  ← latch button slot (P-003 inserts from outside)
               │  8×  │  ← 8 pivot arms, spaced 45° apart, for upper spreader (P-013)
               └──┬───┘
                  │ ← hub body bore (accepts shaft P-050 if used)
             P-002 RUNNER / FERRULE
               ┌──────┐
               │  8×  │  ← 8 pivot arms for lower spreader (P-014)
               └──────┘
                  ↑ P-002 slides UP on hub body / shaft to deploy, DOWN to close
                  
P-003 latch button — inserts laterally into P-001 hub body slot
P-004 latch spring — retained inside P-001, pushes P-003 outward to lock P-002
```

| Part | Explosion Direction | Distance from Assembled | Notes |
|---|---|---|---|
| P-001 | Base position | 0 | Hub crown stays fixed — everything else explodes from here |
| P-002 | Below P-001 on hub axis | 30–50 mm | Slides axially on hub body |
| P-003 | Laterally outward from P-001 | 20 mm | Button projects outward when assembled |
| P-004 | Axially into P-001 pocket | 15 mm | Spring seated inside hub |

### SA-02 — Rib Assembly (shown for one rib; × 8 total)

```
P-001 hub
  │
  ├─P-020─── P-010 outer rib ──── P-012 hinge ──── P-011 inner rib ──── P-015 tip cap
  │ (pin)         │                  (joint)              │
  │               │P-018 (pin)                        P-019 (pin)
  │               │                                        │
P-002 runner  P-013 upper spreader                    P-014 lower spreader
  │           (explodes upward/outward)                (explodes downward/outward)
  └─P-017─── P-014 lower spreader
    (pin)
```

| Part | Explosion Direction | Notes |
|---|---|---|
| P-010 | Radially outward from hub, horizontal | Main rib at full deployed angle |
| P-011 | Axially along rib, away from hub | Inner extension folds out from hinge |
| P-012 | Perpendicular to rib axis, at fold point | Hinge joint separates from both rib sections |
| P-013 | Diagonally upward from hub arm | Upper spreader connects hub arm to rib mid-point |
| P-014 | Diagonally downward from runner arm | Lower spreader connects runner to rib mid-point |
| P-015 | Axially outward from rib tip | Tip cap slides off rib end |
| P-016 through P-020 | Axially along pin bore | Pins pull axially from each pivot joint |

### SA-03 — Canopy Assembly

```
P-031 hub collar ─── P-030 panel 1 ─── P-030 panel 2 ─── ... × 8
                          │                   │
                       P-033 tip          P-033 tip
                       loop              loop
                          │
                    P-034 grommet
                    (at 4 positions on canopy perimeter)
                    
P-032 hem binding runs around full perimeter
```

| Part | Explosion Direction | Notes |
|---|---|---|
| P-030 (×8) | Radially outward, panels fold down | Each panel peels away from rib sleeve |
| P-031 | Axially up from hub | Hub collar slides off hub crown |
| P-032 | Perimeter — unrolls outward | Binding tape removed from hem |
| P-033 (×8) | Toward each rib tip | Tip loops at each rib end |
| P-034 (×4) | Outward at strap positions | Grommets at 4 canopy edge positions |

### SA-04 — Attachment Assembly

| Part | Position | Explosion Direction | Notes |
|---|---|---|---|
| P-040 (×2) | Door side — connect to P-034 grommets | Horizontally outward | Door straps pull away from canopy |
| P-041 (×2) | Mirror side — connect to P-034 grommets | Horizontally outward | Mirror hooks detach from canopy |
| P-042 (×4) | On strap bodies | Slide off strap webbing | Buckle adjusters |
| P-043 (×4) | At canopy grommet interface | Outward from grommet | Anchor rings |

---

## Part Count Summary

| Sub-Assembly | Unique Part Numbers | Total Piece Count (per product) |
|---|---|---|
| SA-01 Hub Assembly | 4 | 4 |
| SA-02 Rib Assembly (×8 sets) | 11 | 88 |
| SA-03 Canopy Assembly | 5 | 22 |
| SA-04 Attachment Assembly | 4 | 12 |
| SA-05 Shaft Assembly (optional) | 4 | 0–4 |
| SA-06 Storage Bag | 3 | 3 |
| SA-07 Retail Packaging | 4 | 4 |
| **TOTAL (without optional shaft)** | **31** | **133** |
| **TOTAL (with optional shaft)** | **35** | **137** |

> **Note:** Part count of 133 pieces is a reasonable baseline estimate for this class of product. Similar interior windshield sunshades with 10 ribs are known to use comparable part counts. The actual count depends heavily on hub design (whether pivot arms are molded integral or are separate pieces) and rib construction details. **Confidence: ESTIMATED.**

---

## Notes on Manufacturing References

The exploded assembly structure described in this document is based on:

1. **Publicly available competitor product analysis** — Dashboard Defender SB-7100 (Stromberg Brand) — 10 panels, 10 ribs, metal hex ribs, folded to 13". Source: strombergbrand.com (VERIFIED)
2. **Standard umbrella construction practice** — hub, runner, spreader arm, rib structure are standard elements of collapsible canopy products (VERIFIED — industry standard)
3. **Fiberglass umbrella rib suppliers** — solid fiberglass pultruded rods 4mm–12mm OD available from Made-in-China suppliers. Source: made-in-china.com and alibaba.com (VERIFIED)
4. **AliExpress 150cm car sunshade category** — provides product sizing context (ESTIMATED)

---

_End of Exploded View — EV-001 Rev 0_
