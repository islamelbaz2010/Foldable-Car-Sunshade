# FABRIC CUTTING DRAWING
## Reference Manufacturing Package — Version 0

---

> **Export to PDF before sending to manufacturer.**
> This document is the source content for `05_Fabric_Cutting_Drawing.pdf`.

---

## Title Block

| Field | Value |
|---|---|
| Project | Foldable Manual Car Sunshade |
| Document | Fabric Cutting Drawing — Reference Product V0 |
| Document Number | FCD-001 |
| Revision | 0 |
| Date | 2026-07-30 |
| Purpose | RFQ Reference Only — Not for Commercial Production |

> **CRITICAL NOTICE:** All fabric dimensions on this document are ESTIMATED from publicly available market research data. No pattern has been physically developed or tested. Factories must develop actual production patterns from these reference dimensions and submit their proposed patterns as part of their quotation response.

---

## 1. Canopy Overview

| Parameter | Value | Confidence |
|---|---|---|
| Canopy type | Radial sector panels sewn together | ESTIMATED |
| Panel count | 8 panels | ESTIMATED |
| Canopy shape (deployed) | Approximately circular; may be trimmed elliptical | ESTIMATED |
| Canopy coverage (deployed) | ~150 cm × ~100 cm | ESTIMATED |
| Canopy diameter (circular frame) | ~140 cm (rib tip-to-rib tip across) | ESTIMATED |
| Canopy overhang beyond rib tips | ~50–80 mm per side | ESTIMATED (derived from Dashboard Defender: 57"×35" canopy over 47"×27" frame — approx. 2.5" / 63mm overhang per side) |
| Rib count | 8 | ESTIMATED |
| Panel angle per panel | 45° (360° ÷ 8) | CALCULATED |
| Rib sleeve / pocket | Yes — fabric pocket sewn along each panel side seam, rib slides through | ESTIMATED |
| Hub collar | Yes — separate circular piece covering hub | ESTIMATED |
| Tip loop | Yes — fabric loop or eyelet at each panel tip where rib exits canopy | ESTIMATED |
| Attachment grommets | 4 positions on canopy hem | ESTIMATED |

---

## 2. Material Specification — Canopy Fabric

| Layer | Material | Specification | Confidence |
|---|---|---|---|
| Base fabric | 190T polyester woven plain weave | 190T = 90 threads/cm warp × 100 threads/cm weft (approx.) | ESTIMATED — from AliExpress product research |
| Alt base fabric | 210D Oxford polyester | Heavier and more durable — premium option | ESTIMATED |
| Inner surface coating (facing car) | Aluminized / silver metallic film | Heat-reflective; blocks solar radiation | VERIFIED — confirmed in Dashboard Defender (pongee + silver coating) and multiple Amazon products |
| UV protection coating (outer surface) | UV block coating — target UPF50 minimum | UPF50 blocks 98%+ UV radiation | VERIFIED — confirmed in Dashboard Defender spec and Amazon product listings |
| Total coating layers | 5 layers | Base fabric + inner silver + UV outer + bonding layers | VERIFIED — "5-layer coating" confirmed in multiple Amazon product listings |
| Fabric weight (gsm) | 90–130 gsm (ESTIMATED) | Depends on base + coating combination | ESTIMATED |

> **Factory instruction:** Please confirm your standard 5-layer UV/silver car sunshade fabric specification when submitting quotation. Include: base fabric gsm, number of coating layers, UV rating, and fabric cost per sqm.

---

## 3. Panel P-030 — Main Canopy Panel (×8)

```
PANEL SCHEMATIC — FLAT CUT (approximate, not to scale)

      HUB COLLAR EDGE (inner arc)
           ╭──────╮
          /          \
         /            \
        /              \
       /                \   ← SEW ALLOWANCE 10mm each side
      /     PANEL        \      (panel sides become rib sleeves when sewn to adjacent panels)
     /                    \
    /                      \
   /                        \
  ╰──────────────────────────╯
      TIP EDGE (outer arc)
        ↑
   TIP LOOP / EYELET position
   (centred on outer arc)
   
   ←──── PANEL WIDTH AT TIP ────→
   
   ←─── PANEL WIDTH AT HUB ──→
```

| Dimension | Value | Calculation Basis | Confidence |
|---|---|---|---|
| Panel length (hub to tip — along rib axis) | ~68–72 cm | Rib length (~70cm) minus hub radius (~3cm) plus tip overhang (~2cm) | ESTIMATED |
| Panel width at tip (outer arc chord) | ~54–60 cm | Chord for 45° arc at radius 70cm: 2×70×sin(22.5°) = 2×70×0.383 = 53.6cm; plus seam/hem = ~56cm | CALCULATED from ESTIMATED rib length |
| Panel width at hub (inner arc chord) | ~12–18 cm | Hub circumference (~200–235mm for 65–75mm OD hub) ÷ 8 panels = ~25–29mm per panel inner edge; add seam allowances; actual flat-cut width depends on hub collar geometry | ESTIMATED |
| Rib sleeve width (along seam) | 10–12 mm | Pocket for 8mm fiberglass rod plus clearance | ESTIMATED |
| Seam allowance each side | 10 mm | Standard industrial sewing allowance | ESTIMATED |
| Hem allowance (tip edge) | 15–20 mm | Folded and sewn hem with tip loop attachment | ESTIMATED |
| Hub collar attachment allowance | 15 mm | For sewing to hub collar piece | ESTIMATED |
| **TOTAL flat-cut panel length** | ~73–78 cm | Finished + seam allowances | ESTIMATED |
| **TOTAL flat-cut panel width at tip** | ~57–62 cm | Finished + seam allowances | ESTIMATED |
| Tip loop material | 20mm × 80mm nylon webbing loop | Forms closed loop around rib tip | ESTIMATED |

> **Note:** Panel dimensions above assume the rib slides THROUGH a sewn sleeve formed by the seam between adjacent panels. This is the most common construction method for umbrella canopies. Alt construction: rib attached to panel surface via loops sewn at intervals along panel edge. Factory to propose preferred construction.

> **Geodesic correction:** The flat-cut panel is slightly larger than the simple flat-trapezoid calculation above because the canopy has a slight dome curvature in the deployed state. Actual pattern must be developed with a 3D pattern correction or factory-developed dart allowance. This correction is UNKNOWN at this stage — factory pattern development is required.

---

## 4. Panel Seam and Rib Sleeve Detail

```
CROSS-SECTION — SEAM BETWEEN TWO ADJACENT PANELS

                Panel A (P-030)        Panel B (P-030)
                      │                      │
    ─ ─ ─ ─ ─ ─ ─ ─ ─ │ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ │ ─ ─ ─ ─ ─ ─
                    ┌──┤ seam ├──┐
                    │  ║       ║  │  ← rib sleeve pocket
                    │  ║  RIB  ║  │  (formed by turning seam allowances
                    │  ║       ║  │   inward and sewing)
                    └──┘       └──┘
                      ↑
                  10–12mm pocket width
                  for 8mm OD rib + clearance
```

**Seam type:** Double-folded French seam or flat-felled seam — forms closed pocket for rib
**Stitch:** Lockstitch, thread: nylon or polyester 40/2
**Stitch density:** 8–10 stitches per cm
**Seam strength:** Target >100N pull-out force at rib tip attachment — factory to confirm

---

## 5. Hub Collar — Part P-031

```
HUB COLLAR — TOP VIEW (flat cut)

        D_outer = Hub OD + 2× allowance
        ← ── ~95–105mm ──→
       ╭────────────────────╮
      /                      \
     /    D_inner = hub spike  \
    │         opening          │
    │     ╭──────────╮         │
    │    /            \        │
    │   │   OPENING   │        │
    │    \            /        │
    │     ╰──────────╯         │
     \   D_inner ~20–30mm     /
      \                      /
       ╰────────────────────╯
       
   8 radial slits or panels to allow draping over hub and 8 rib connections
   Fabric: Same 5-layer coated polyester as P-030
   Finished diameter: ~100–110mm (ESTIMATED — must cover hub body OD + small flare)
   Attachment: Tied to hub crown P-001 via sewn-in loop or Velcro — UNKNOWN method
```

| Dimension | Value | Confidence |
|---|---|---|
| Hub collar finished OD | ~100–110 mm | ESTIMATED |
| Hub collar opening (for hub crown top) | ~20–30 mm diameter | ESTIMATED |
| Fabric type | Same as canopy panels P-030 | ESTIMATED |
| Attachment to hub crown | Tie loop, snap, or Velcro — UNKNOWN | UNKNOWN |

---

## 6. Hem Binding — Part P-032

```
CANOPY PERIMETER HEM CROSS-SECTION

Panel edge ─→  ┌────────────────┐
               │  FOLDED HEM    │
               │   with binding │ ← 15–20mm wide when finished
               └────────────────┘
                     ↑
               Attachment grommet P-034 installed at 4 positions
```

| Parameter | Value | Confidence |
|---|---|---|
| Hem binding material | 20mm polyester webbing tape or folded self-fabric hem | ESTIMATED |
| Hem width, finished | 15–20 mm | ESTIMATED |
| Total perimeter length | ~440–460 cm (for ~140cm diameter canopy) | ESTIMATED — π × diameter |
| Grommet positions | 4 positions, evenly spaced around perimeter (at 12, 3, 6, 9 o'clock approximately) | ESTIMATED |
| Grommet type | Brass or steel; ID ~8–12mm | ESTIMATED |
| Grommet count | 4 per canopy | ESTIMATED |

---

## 7. Fabric Quantity Summary

| Part | Description | Qty | Estimated Fabric Area Per Piece (m²) | Total Fabric Area (m²) | Confidence |
|---|---|---|---|---|---|
| P-030 | Canopy panel | 8 | ~0.35 m² | ~2.80 m² | ESTIMATED |
| P-031 | Hub collar | 1 | ~0.01 m² | ~0.01 m² | ESTIMATED |
| P-032 | Hem binding | 1 set | ~0.09 m² (as tape) | ~0.09 m² | ESTIMATED |
| P-033 | Tip loop patches | 8 | ~0.003 m² | ~0.02 m² | ESTIMATED |
| P-060 | Storage bag body | 1 | ~0.30 m² (bag-specific fabric) | ~0.30 m² | ESTIMATED |
| **TOTAL canopy fabric** | | | | **~2.92 m²** | ESTIMATED |
| **Cut waste allowance (15%)** | | | | **+0.44 m²** | ESTIMATED |
| **GROSS canopy fabric required** | | | | **~3.36 m²** | ESTIMATED |

> **Factory instruction:** These fabric areas are estimated from canopy geometry calculations. Please quote fabric cost based on your proposed specification (fabric weight, coating system) and your optimized nesting/cutting layout. Provide: fabric cost per sqm, cutting waste %, and total fabric cost per unit.

---

## 8. Color and Coating Specification

| Element | Specification | Confidence |
|---|---|---|
| Canopy outer surface color | Black (standard market offering); custom colors possible | ESTIMATED |
| Canopy inner surface | Silver / metallic (aluminized coating) | VERIFIED — from market research |
| UV rating | UPF50 minimum; target UPF50+ | VERIFIED — from market research |
| Solar reflectivity (inner surface) | >85% (aluminized surface specification) | ESTIMATED |
| Waterproof rating | IPX3 minimum (splash resistant) | ESTIMATED |
| Temperature resistance | Fabric must withstand sustained 120°C surface temperature (GCC parked vehicle condition) | ESTIMATED |

---

_End of Fabric Cutting Drawing — FCD-001 Rev 0_
