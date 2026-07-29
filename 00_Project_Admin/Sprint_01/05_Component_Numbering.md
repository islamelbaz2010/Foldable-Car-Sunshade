# SPRINT 01 — COMPONENT NUMBERING SYSTEM

_Sprint 01 · WP-02 · Used by all teardown, BOM, and test documents_

---

## Format

```
[Unit-ID] - [Category] - [Sequence]
```

**Example:** `B1-FRAME-003` = Budget Unit 1, frame component, third frame part logged

---

## Unit IDs

| Unit ID | Tier | Description | Use |
|---|---|---|---|
| B1 | Budget A | First budget unit — primary teardown | WP-02, WP-03, WP-04 |
| B2 | Budget B | Second budget unit, different manufacturer — primary teardown | WP-02, WP-03, WP-04 |
| M1 | Mid-tier | Automatic / remote unit — primary teardown | WP-02, WP-03, WP-04 |
| P1 | Premium | Lanmodo Pro or equivalent — primary teardown | WP-02, WP-03, WP-04 |
| R1 | Reserved A | First reserved unit — do NOT tear down | WP-05 wind test, WP-11 user test |
| R2 | Reserved B | Second reserved unit (if purchased) | WP-05, WP-11 backup |

---

## Category Codes

| Code | Category | Examples |
|---|---|---|
| FRAME | Structural ribs / tubes | Main ribs, secondary ribs, spreader rods |
| HUB | Central hub and spreader mechanism | Hub body, hub cap, hub cover, hub mechanism parts |
| JOINT | Mid-rib fold joints and hinges | Hinge joints, slider joints, locking joints |
| FABRIC | All canopy fabric parts | Main panels, corner panels, rib sleeves/pockets, reinforcement patches |
| STRAP | Vehicle attachment straps and related | Straps, webbing, hooks, rings, loops |
| HARDWARE | Fasteners and small hardware | Rivets, bolts, screws, pins, washers, springs, grommets |
| PACKAGING | Bag and packaging | Storage bag, inner packaging, outer box, instruction sheet |
| OTHER | Anything that does not fit above | Electronics (M1, P1 only: motor, remote, battery, PCB, cable) |

---

## Sequence Rules

- Number sequentially starting from 001 within each category per unit
- Never reuse a number within the same unit + category combination
- If a component is split during disassembly (e.g., hub body separates into two pieces), assign the original ID to the larger piece and a new number to the secondary piece, noting the relationship in the log
- Electronics sub-components (M1, P1 only) — number within the HARDWARE or OTHER category, and note "motor assembly" or "remote" in the Part Name field

---

## Cross-Unit Comparison

When comparing the same part type across all units, use the Part Name field consistently, not the Component ID. Component IDs are unit-specific. The BOM Template's Part Name column is the cross-unit comparison key.

| Consistent Part Name (use exactly) | Category |
|---|---|
| Main rib | FRAME |
| Central hub body | HUB |
| Hub cover / cap | HUB |
| Mid-rib hinge joint | JOINT |
| Canopy panel — [position: center front / center rear / corner 1–4] | FABRIC |
| Attachment strap | STRAP |
| Buckle | HARDWARE |
| Rivet | HARDWARE |
| Storage bag | PACKAGING |
| Instruction sheet | PACKAGING |
| Motor assembly | OTHER (M1/P1 only) |
| Remote control | OTHER (M1/P1 only) |
| Battery pack | OTHER (M1/P1 only) |
| Charging cable | OTHER (M1/P1 only) |

---

## Labeling Rules

- Label every physical component with its Component ID immediately after removal — do not batch-label
- Use small adhesive labels or tie-on tags — do not write directly on the part (ink can contaminate material analysis)
- Bag each labeled component and write the Component ID on the bag
- Mixed hardware (e.g., 10 identical rivets) — place all in one bag, labeled with the Component ID, and note "Qty 10" in the BOM

---

## Example Sequence for Unit B1

```
B1-FRAME-001    Main rib 1
B1-FRAME-002    Main rib 2
B1-FRAME-003    Main rib 3
...
B1-HUB-001      Central hub body
B1-HUB-002      Hub cover / cap
B1-JOINT-001    Mid-rib hinge joint 1
B1-JOINT-002    Mid-rib hinge joint 2
...
B1-FABRIC-001   Canopy panel — center front
B1-FABRIC-002   Canopy panel — center rear
B1-FABRIC-003   Canopy panel — corner 1
...
B1-STRAP-001    Attachment strap 1
B1-STRAP-002    Attachment strap 2
B1-STRAP-003    Attachment strap 3
B1-HARDWARE-001 Buckle — strap 1
B1-HARDWARE-002 Buckle — strap 2
B1-HARDWARE-003 Buckle — strap 3
B1-HARDWARE-004 Rivets (all — Qty 12)
B1-PACKAGING-001 Storage bag
B1-PACKAGING-002 Instruction sheet
```
