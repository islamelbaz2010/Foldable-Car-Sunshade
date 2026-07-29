# GENERAL ASSEMBLY
## Reference Manufacturing Package — Version 0

---

> **Export to PDF before sending to manufacturer.**
> This document is the source content for `01_General_Assembly.pdf`.

---

## Title Block

| Field | Value |
|---|---|
| Project | Foldable Manual Car Sunshade |
| Document | General Assembly — Reference Product V0 |
| Document Number | GA-001 |
| Revision | 0 |
| Date | 2026-07-30 |
| Purpose | RFQ Reference Only — Not for Commercial Production |
| Prepared By | Senior Mechanical Product Development Engineer |
| Status | PRELIMINARY — For Quotation Purposes Only |

> **CRITICAL NOTICE:** All dimensions on this document indicate their confidence level as VERIFIED, ESTIMATED, or UNKNOWN. Do NOT assume any dimension is production-ready. Factories must confirm all dimensions and tolerances before committing to tooling.

---

## 1. Product Overview

The reference product is a **manual foldable exterior car sunshade canopy** intended for use on parked passenger vehicles in high-temperature climates. The product is deployed outside the vehicle to provide shade for the windshield and roof area.

The reference product uses an **umbrella-style radial rib mechanism** — the same fundamental structure used in folding umbrellas and canopies — scaled and configured for vehicle application.

This is a **Version 0 Reference Product.** It is derived from publicly available market research and competitor product data. It is not a final product design. Factories are expected to propose alternatives based on their production capabilities.

---

## 2. Design Classification

| Parameter | Value | Confidence |
|---|---|---|
| Deployment type | Manual — no spring assist, no motor | VERIFIED — product requirement |
| Structure type | Radial rib umbrella mechanism | ESTIMATED — from market research |
| Mounting location | Exterior — on top of vehicle | VERIFIED — product requirement |
| Vehicle type | Passenger car / SUV / sedan | VERIFIED — product requirement |
| Primary use condition | Parked vehicle, high-temperature climate | VERIFIED — product requirement |
| Target market | GCC region (Gulf States) and high-temperature climates | VERIFIED — product requirement |

---

## 3. Main Assembly View (Schematic)

```
                TOP VIEW — DEPLOYED
                
              rib tip ──────────────── rib tip
            /         \              /         \
           /            \          /            \
          /              \        /              \
     rib tip      [CANOPY FABRIC]       rib tip
          \              /        \              /
           \            /          \            \
            \         /              \         /
              rib tip ──── HUB ──── rib tip
                           |
                    [Runner / lock]
                           |
                        [shaft]
                     (if applicable)


                SIDE VIEW — DEPLOYED

     ─ ─ ─ ─ ─ ─ canopy edge ─ ─ ─ ─ ─ ─
    /                                      \
   /     CANOPY FABRIC (8 panels)           \
  /                                          \
 rib tip ── rib ── HUB ── rib ── rib tip
                    |
              runner (deployed,
              locked position)


                SIDE VIEW — FOLDED

   [rib bundle]
   ║══════════════════════╡hub╞══╡grip╗
   ║ folded ribs + canopy ║    ║      ║
   ╚══════════════════════╛    ╚══════╝
   ←────────── folded length ─────────→
```

---

## 4. Key Assembly Dimensions

| Dimension | Value | Tolerance | Confidence | Source |
|---|---|---|---|---|
| Canopy coverage width (deployed) | ~150 cm | ±5 cm | ESTIMATED | Derived from AliExpress 150cm product category + market research |
| Canopy coverage depth (deployed) | ~100 cm | ±5 cm | ESTIMATED | Derived from windshield coverage requirement |
| Canopy diameter, circular frame | ~140 cm (TBC) | ±5 cm | ESTIMATED | Derived: 70 cm rib × 2 |
| Number of ribs | 8 | — | ESTIMATED | Market research — most common in budget/mid category |
| Rib length, hub center to tip | ~70 cm | ±3 cm | ESTIMATED | Derived from canopy size |
| Folded overall length | ~40–45 cm | ±5 cm | ESTIMATED | Extrapolated from Dashboard Defender reference (13" folded for 47" frame × scaling) |
| Folded bundle diameter | ~14–18 cm | — | ESTIMATED | Industry estimate |
| Overall weight, complete product | 1.5–2.0 kg | — | ESTIMATED | Market research (interior shades: 360–450g; exterior with hardware: scaled up) |
| Hub body OD | ~65–75 mm | — | ESTIMATED | Industry estimate for 8-rib hub |
| Runner travel, closed to open | UNKNOWN | — | UNKNOWN | Requires physical measurement |
| Canopy overhang past rib tip | ~50–80 mm | — | ESTIMATED | Reference: Dashboard Defender has 2.5" overhang (63 mm) per side |
| Attachment strap length | UNKNOWN | — | UNKNOWN | Depends on vehicle door depth |
| Attachment point count | 4 (2 door + 2 mirror) | — | ESTIMATED | From market research |

> **Reference products used for dimension derivation:**
> - Dashboard Defender SB-7100 (public spec): 57"×35" canopy, 47"×27" frame, 10 ribs, 13" folded. Source: strombergbrand.com
> - AliExpress 150cm car sunshade umbrella category: canopy size stated in listing titles. Source: aliexpress.com
> - Interior windshield shades with umbrella mechanism: 52"–57" × 27"–35" range, 360–450g. Source: Amazon.com

---

## 5. Sub-Assembly Breakdown

| Sub-Assembly | ID | Contents | Qty |
|---|---|---|---|
| Hub Assembly | SA-01 | Hub body, runner, latch button, latch spring | 1 set |
| Rib Assembly | SA-02 | Outer rib, inner rib, hinge joint, upper spreader, lower spreader, tip cap, pivot pins | 8 sets |
| Canopy Assembly | SA-03 | 8 fabric panels, hub collar, hem binding, tip loops, attachment grommets | 1 set |
| Attachment Assembly | SA-04 | Door straps × 2, mirror hooks × 2, buckle adjusters × 4 | 1 set |
| Shaft Assembly | SA-05 | Outer shaft tube, inner shaft tube, shaft lock — **OPTIONAL / TBD** | 0 or 1 set |
| Storage Bag | SA-06 | Bag body, zipper, zipper pull, carry handle | 1 set |
| Retail Packaging | SA-07 | Box, label, instruction sheet | 1 set |

> **SA-05 (Shaft Assembly):** Whether the product uses a central shaft or is supported entirely by the attachment straps is **UNKNOWN** and must be confirmed based on factory experience with similar products. Factories are invited to propose both options.

---

## 6. Assembly Sequence (Conceptual)

| Step | Operation | Notes |
|---|---|---|
| 1 | Press pivot pins into hub body arms (×8) | Hub-to-upper-spreader pivots |
| 2 | Press pivot pins into runner arms (×8) | Runner-to-lower-spreader pivots |
| 3 | Insert latch spring into hub latch pocket | Spring must be pre-loaded correctly |
| 4 | Clip latch button onto hub | Snap-fit or pin-retained — TBD |
| 5 | Connect upper spreader arm to hub pivot point (×8) | Manual rivet or clinch pin |
| 6 | Connect lower spreader arm to runner pivot point (×8) | Manual rivet or clinch pin |
| 7 | Connect rib outer section to hub pivot (×8) | Main rib pin attachment |
| 8 | Insert inner rib section into outer rib section (×8) | Press-fit or lock-pin extension |
| 9 | Install hinge joint at rib mid-section (×8) | If 2-section rib with separate hinge |
| 10 | Connect upper spreader arm mid-point to rib (×8) | Pin through rib body |
| 11 | Connect lower spreader arm mid-point to rib (×8) | Pin through rib body |
| 12 | Install tip cap on each rib end (×8) | Press-fit rubber/TPE |
| 13 | Feed each rib through fabric panel sleeve/pocket (×8) | Canopy slides onto ribs |
| 14 | Tie/loop/eyelet canopy hub collar to hub crown | Fabric to hub interface |
| 15 | Attach door straps to canopy grommets | 2 straps |
| 16 | Attach mirror hooks to canopy edge | 2 hooks |
| 17 | Test open/close function × 5 cycles | Quality check |
| 18 | Apply label / brand markings | If applicable |
| 19 | Fold and insert into storage bag | Final packaging |
| 20 | Insert into retail box with instruction sheet | Shipping unit |

> All assembly steps assume manual labor. No automated assembly steps are assumed at reference stage.

---

## 7. Key Component Interfaces

| Interface | Components | Interface Type | Confidence |
|---|---|---|---|
| Hub-to-upper-spreader | P-001 ↔ P-013 | Pivot pin / rivet | ESTIMATED |
| Runner-to-lower-spreader | P-002 ↔ P-014 | Pivot pin / rivet | ESTIMATED |
| Hub-to-rib | P-001 ↔ P-010 | Pivot pin / rivet | ESTIMATED |
| Upper-spreader-to-rib | P-013 ↔ P-010 | Pivot pin / rivet | ESTIMATED |
| Lower-spreader-to-rib | P-014 ↔ P-010 | Pivot pin / rivet | ESTIMATED |
| Runner lock engagement | P-002 ↔ P-003 | Detent button / spring | ESTIMATED |
| Rib-to-rib hinge (2-section) | P-010 ↔ P-011 ↔ P-012 | Hinge pin through joint body | ESTIMATED |
| Canopy-to-rib | P-030 ↔ P-010 | Fabric sleeve / pocket over rib | ESTIMATED |
| Canopy-to-hub | P-030/P-031 ↔ P-001 | Fabric tie, loop, or snap | UNKNOWN |
| Canopy-to-rib-tip | P-033 (loop) ↔ P-010 | Fabric loop tied to rib, retained by tip cap | ESTIMATED |
| Strap-to-canopy | P-040 ↔ P-034 (grommet) | Strap through grommet, knotted or buckled | ESTIMATED |
| Mirror hook to canopy | P-041 ↔ P-034 (grommet) | Hook through grommet or loop | ESTIMATED |

---

## 8. Design Constraints and Warnings

| Constraint | Description | Confidence |
|---|---|---|
| NO spring-assist deployment | Product must deploy fully manually — no torsion springs, no gas assist | VERIFIED — product requirement |
| NO motor or actuator | Fully passive mechanical system | VERIFIED — product requirement |
| NO permanent vehicle attachment | User must be able to install and remove within 2 minutes | VERIFIED — product requirement |
| Anti-scratch tip caps | Rib tips contact windshield interior or vehicle bodywork — must not scratch | VERIFIED — from Dashboard Defender public spec |
| Wind resistance | Product must remain stable in moderate wind (target: 15 mph minimum) | ESTIMATED — from project Stage 1 research |
| High-temperature durability | All materials must perform at sustained 60–80°C ambient (GCC parked vehicle surface) | ESTIMATED — from project Stage 1 research |
| UV resistance | Canopy and all polymer parts must resist UV degradation | ESTIMATED |

---

## 9. Drawings Required from Factory

The following drawings are expected from the factory as part of their quotation response:

1. Proposed hub assembly drawing with key dimensions
2. Proposed runner/ferrule drawing
3. Rib cross-section and length drawing
4. Hub-to-rib pivot detail
5. Canopy panel cut pattern (for their proposed construction)
6. Attachment strap and hook detail
7. Storage bag dimensions

---

_End of General Assembly — GA-001 Rev 0_
