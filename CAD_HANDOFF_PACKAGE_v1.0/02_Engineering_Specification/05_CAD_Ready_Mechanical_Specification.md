# CAD-READY MECHANICAL SPECIFICATION
## Foldable Manual Car Sunshade — Reference Mechanical Design V0

---

| Field | Value |
|---|---|
| Document | CAD-Ready Mechanical Specification |
| Number | CADS-001 |
| Revision | 0 |
| Date | 2026-07-30 |
| Branch | feature/reference-cad-v1 |

---

## 1. Scope

This document is a CAD-ready mechanical specification for the V0 reference product. No native CAD files are produced in this branch because no CAD kernel (FreeCAD, OpenSCAD, Fusion 360, etc.) is available in the workspace. This specification is written to be imported directly into a parametric CAD system by the next engineer.

All dimensions reference the **Parameter Register** (`03_Parameter_Register.csv`). Default values are derived from the evidence reviewed in `01_Engineering_Readiness_Report.md` and `04_Assumptions_Log.md`.

---

## 2. Coordinate System

| Axis | Definition |
|---|---|
| **Z** | Vertical / hub axis. Hub crown at `Z = HUB_HEIGHT/2`. Runner slides along +Z (deploy) and –Z (close). Canopy opens upward (+Z). |
| **X** | Vehicle lateral direction. `+X` = passenger side, `–X` = driver side (or vice versa). Canopy width lies along X. |
| **Y** | Vehicle longitudinal direction. `+Y` = front of vehicle, `–Y` = rear of vehicle. Canopy length lies along Y. |
| **Origin (0,0,0)** | Hub centerline at hub base / runner start position. |

### Global layout sketch (deployed, top view)

```
                  +Y (front)
                    ^
                    |
        (-X)  ________________  (+X)
              |      |       |
              |   3  |  1    |   3 = front-left triangular panel
              |------H-------|   1 = front central panel
              |   5  |  2    |   H = hub at origin
              |      |       |   2 = rear central panel
              |______|_______|   5/6 = rear-left/right triangular
                    |   4      4/3 = side triangular
                    |
                  –Y (rear)

        Overall: CANOPY_LENGTH × CANOPY_WIDTH
```

---

## 3. Sub-Assembly SA-01 — Hub / Runner / Latch

### 3.1 Hub body (P-001)

**Geometry**
- Outer body: cylinder / faceted cylinder of `HUB_OD` × `HUB_HEIGHT`.
- Central bore: `HUB_BORE_DIAMETER` through the full height (or partial, depending on runner design).
- Arms: `HUB_ARM_COUNT` identical arms spaced 360°/`HUB_ARM_COUNT` (60° for 6 ribs).
  - Each arm extends radially `HUB_ARM_LENGTH` from the hub axis.
  - Arm end contains a through-hole for pivot pin `PIVOT_DIA_RIB_HUB` (main rib).
  - Arm side contains a through-hole for upper spreader pivot pin `PIVOT_DIA_HUB_UPPER`.
- Latch pocket: a slot or pocket on the hub body to accept `P-003` latch button and `P-004` spring.

**CAD constraints**
- Hub axis = global Z axis.
- Arms should be drafted `HUB_DRAFT_ANGLE` for injection molding.
- Wall thickness ≥ `HUB_WALL_THICKNESS`.
- All pivot holes concentric with their respective arm axis.

### 3.2 Runner (P-002)

**Geometry**
- Cylindrical collar of `RUNNER_OD` × `RUNNER_HEIGHT`.
- Bore: `RUNNER_ID` (or `HUB_OD + RUNNER_BORE_CLEARANCE` if sliding on hub OD).
- `RUNNER_ARM_COUNT` arms spaced 60°.
- Arm end contains a through-hole for lower spreader pivot `PIVOT_DIA_RUNNER_LOWER`.
- Outer surface contains a latch notch of `RUNNER_LATCH_NOTCH_DEPTH`.

**Motion**
- Closed position: runner at `Z = 0`.
- Deployed position: runner at `Z = RUNNER_TRAVEL`.
- Travel direction: +Z.

### 3.3 Latch (P-003) and spring (P-004)

**Function**
- Button projects through a slot in hub wall.
- Spring biases the button outward so the tip engages the runner notch when `RUNNER_TRAVEL` is reached.
- User presses button to disengage and lower runner.

**CAD constraints**
- Latch tip and runner notch must align at deployed runner position.
- Button stroke ≥ `RUNNER_LATCH_NOTCH_DEPTH + 1 mm` clearance.
- Spring pocket must retain `P-004` without rotation.

---

## 4. Sub-Assembly SA-02 — Rib / Spreader Mechanism (× 6)

### 4.1 Rib layout (top view, deployed)

The 6 ribs are arranged radially from the hub. Because the canopy is rectangular, two rib lengths are used.

| Rib ID | Angle (from +Y) | Length parameter | Purpose |
|---|---|---|---|
| R-01 | 0° | `RIB_SHORT_LENGTH` | Front center rib |
| R-02 | +α | `RIB_LONG_LENGTH` | Front-right corner rib |
| R-03 | –α | `RIB_LONG_LENGTH` | Front-left corner rib |
| R-04 | 180° | `RIB_SHORT_LENGTH` | Rear center rib |
| R-05 | 180° + α | `RIB_LONG_LENGTH` | Rear-right corner rib |
| R-06 | 180° – α | `RIB_LONG_LENGTH` | Rear-left corner rib |

where `α = atan((CANOPY_WIDTH / 2) / (CANOPY_LENGTH / 2))`.

```
                 +Y
                  |
              R-03  R-01  R-02
               \    |    /
                \   |   /
                 \  H  /
                  \ | /
        R-06 ------+------ R-05
                  / | \
                 /  |  \
                /   |   \
              R-04  |  
                    –Y
```

### 4.2 Main rib (P-010A/B)

**Geometry**
- Straight solid round rod of `RIB_OD`.
- Length per table above.
- If `RIB_SECTION_COUNT = 2`, each rib is split into `RIB_SECTION_1_LENGTH` and `RIB_SECTION_2_LENGTH`.
- Hinge joint `P-012` at the joint.
- Tip cap `P-015` pressed onto the free end.

**CAD constraints**
- Rib base is pinned to hub arm at the appropriate angle.
- Spreader attachment points are located at the rib mid-point (`0.5 × RIB_SHORT_LENGTH` or `0.5 × RIB_LONG_LENGTH`).
- Hinge axis is perpendicular to the rib centerline and lies in the X-Y plane (or angled for folding).

### 4.3 Mid-rib hinge (P-012)

**Geometry**
- Two coaxial bores accepting `RIB_SECTION_1` and `RIB_SECTION_2`.
- Central pivot bore for the hinge pin.
- Stop feature to lock the rib straight at `RIB_HINGE_ANGLE = 180°`.

**CAD constraints**
- Hinge pin axis perpendicular to rib axis.
- When folded, the inner section lies alongside the outer section.

### 4.4 Spreader arms (P-013 / P-014)

**Geometry**
- Wire rod of `SPREADER_WIRE_DIA`.
- Length `SPREADER_UPPER_LENGTH` or `SPREADER_LOWER_LENGTH`.
- Each end formed into an eye/loop of `SPREADER_EYE_DIA`.
- Bend radius `SPREADER_BEND_RADIUS`.

**CAD constraints**
- Upper spreader connects hub arm to rib mid-point.
- Lower spreader connects runner arm to rib mid-point.
- In deployed position, the spreaders form a triangle with the hub arm / runner arm and the rib segment.
- The included angle between spreader and rib should avoid binding at full travel.

### 4.5 Pivot pins (P-016 to P-020)

**Geometry**
- Cylindrical pin, diameter per parameter.
- Length = boss width + `2 × PIVOT_LENGTH_PEEN_ALLOWANCE`.
- Material: `SPREADER_MATERIAL` / zinc-plated steel.

**CAD constraints**
- Interference fit in plastic boss (press or clinch).
- Clearance fit through metal eye/loop and through rib hole (if drilled).

---

## 5. Sub-Assembly SA-03 — Canopy

### 5.1 Panel layout

| Panel | Shape | Dimensions (parameterized) |
|---|---|---|
| P-030A | Trapezoid (front central) | length = `PANEL_CENTRAL_FRONT_LENGTH`; front width = `PANEL_CENTRAL_FRONT_WIDTH`; inner (hub) width derived from hub collar OD |
| P-030B | Trapezoid (rear central) | length = `PANEL_CENTRAL_REAR_LENGTH`; width = `PANEL_CENTRAL_REAR_WIDTH` |
| P-030C | Triangle (front-left) | base = `PANEL_SIDE_BASE`; height = `PANEL_SIDE_HEIGHT` |
| P-030D | Triangle (front-right) | base = `PANEL_SIDE_BASE`; height = `PANEL_SIDE_HEIGHT` |
| P-030E | Triangle (rear-left) | base = `PANEL_SIDE_BASE`; height = `PANEL_SIDE_HEIGHT` |
| P-030F | Triangle (rear-right) | base = `PANEL_SIDE_BASE`; height = `PANEL_SIDE_HEIGHT` |

### 5.2 Rib sleeves and seams

- Each panel has a rib sleeve along one edge of width `RIB_SLEEVE_WIDTH`.
- Adjacent panels are sewn together with a `SEAM_ALLOWANCE` on each side.
- The seam between two adjacent panels creates a closed pocket for the rib.
- Rib sleeve must accommodate `RIB_OD` plus fabric clearance.

### 5.3 Hem and grommets

- Outer perimeter has a folded hem of width `HEM_WIDTH`.
- Hem binding tape `P-032` of `HEM_BINDING_WIDTH` is sewn over the raw edge.
- `P-034` grommets:
  - 4 primary grommets for main straps (front/rear, left/right, at hem).
  - 6 windproof rope eyes / grommets, one at each rib tip.
- `P-033` tip loops: a 20 mm webbing loop sewn at each rib tip position, wrapping around the rib just inside `P-015`.

### 5.4 Hub collar (P-031)

- Circular fabric cap of `HUB_COLLAR_OD` with central opening `HUB_COLLAR_OPENING`.
- 6 radial slits to pass over hub arms.
- Attachment method to hub: parameterized (tie loop / snap / Velcro) pending physical evidence.

---

## 6. Sub-Assembly SA-04 — Attachment

### 6.1 Primary straps (P-040A / P-040B)

- 25 mm nylon webbing, length `PRIMARY_STRAP_LENGTH` or `MIRROR_HOOK_STRAP_LENGTH`.
- One end: `P-043` anchor ring through primary grommet.
- Other end: `P-041` mirror hook or door anchor.
- `P-042` buckle adjuster on each strap for length adjustment.

### 6.2 Windproof ropes (P-044 / P-045)

- 4 mm cord with hook at one end and `P-045` tension adjuster.
- One rope per rib tip, total `WINDPROOF_ROPE_COUNT`.
- Length `WINDPROOF_ROPE_LENGTH`.
- Attaches to canopy at rib tip loop or windproof grommet.

### 6.3 Mirror hook (P-041)

- Body length `HOOK_BODY_LENGTH`.
- Hook opening `HOOK_OPENING_WIDTH`.
- Padded or soft-contact inner surface (EVA or rubber pad).

---

## 7. Sub-Assembly SA-06 — Storage Bag

- Cylindrical or rectangular bag, length `BAG_LENGTH`, diameter `BAG_DIAMETER`.
- One end closed, one end cinched by `P-061` drawstring.
- `P-062` carry handle sewn near closed end.
- Material: `BAG_MATERIAL`.

---

## 8. Open and Closed Configurations

### Deployed (open)

- Runner at `Z = RUNNER_TRAVEL`.
- Ribs spread to angles per Section 4.1.
- Ribs may be slightly elevated above horizontal by `DEPLOYED_RIB_ANGLE`.
- Canopy tensioned.
- Straps and windproof ropes anchored to vehicle.

### Folded (closed)

- Runner released to `Z = 0`.
- Ribs fold inward.
- Mid-rib hinges fold to `RIB_FOLDED_ANGLE`.
- Bundle collapses around hub.
- Target bundle size: `FOLDED_LENGTH` × `FOLDED_DIAMETER`.

---

## 9. Engineering Notes for CAD Implementation

1. **Parameter-driven model**: All dimensions must be linked to `03_Parameter_Register.csv`. Do not hard-code any dimension.
2. **Configurable rib count**: The model should accept `RIB_COUNT` from 4 to 12 and recalculate arm spacing and panel angles.
3. **Rectangular canopy**: Use the rib-angle formula in Section 4.1. For a circular canopy, set `CANOPY_LENGTH = CANOPY_WIDTH` and all `RIB_*_LENGTH` equal.
4. **No shaft**: The hub has a short stem for the runner only. No central post extends to the ground.
5. **Interference and motion**: Verify that spreader arms do not collide with hub, runner, or adjacent ribs through the full runner travel.
6. **Fabric not modeled as rigid**: The canopy panels are flexible; the CAD model should show the flat pattern and a draped surface for visualization only.
7. **Export rules**: When native CAD is created, export STEP/IGES/STL/DXF/PDF per PHASE 5. Do not fabricate exports from this spec.

---

_End of CAD-Ready Mechanical Specification — CADS-001 Rev 0_
