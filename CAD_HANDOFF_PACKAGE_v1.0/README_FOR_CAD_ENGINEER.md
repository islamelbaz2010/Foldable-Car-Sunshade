# README FOR CAD ENGINEER
## Foldable Manual Car Sunshade — CAD Handoff Package v1.0

---

## Project Objective

Produce a Version 0 reference 3D CAD model and manufacturing drawings for a manually deployed, foldable car sunshade. The design is not a new invention or optimization; it is a reference reproduction of the competitor product shown in the included images.

---

## Current Status

- Reference design specification is complete.
- No native CAD geometry has been created.
- You are the first CAD development step.

---

## Engineering Completion Status

| Item | Status |
|---|---|
| Product architecture (6-rib full-car canopy) | Complete |
| Parameter register | Complete |
| Assumptions / evidence log | Complete |
| CAD-ready mechanical specification | Complete |
| Manufacturing drawings (specification tables) | Complete |
| Native CAD parts/assemblies/exports | Not started — your work |

---

## Required Deliverables

1. Parametric 3D parts for every custom component in the BOM.
2. Sub-assembly models (hub, ribs, canopy, attachment, storage bag).
3. Full assembly with open and closed configurations.
4. Exploded assembly views.
5. Manufacturing drawing sheets (PDF) for every component.
6. Native CAD exports: STEP, IGES, STL, DXF where supported.

---

## Expected CAD Outputs

| Output | Format | Location |
|---|---|---|
| Native parts | .FCStd / .sldprt / .f3d | `06_Engineering/CAD/Parts/` |
| Assemblies | .FCStd / .sldasm / .f3z | `06_Engineering/CAD/Assemblies/` |
| Exploded views | same as assembly | `06_Engineering/CAD/Assemblies/Exploded/` |
| Drawing sheets | .pdf / .dwg | `06_Engineering/CAD/Drawings/` |
| STEP exports | .step / .stp | `06_Engineering/Exports/STEP/` |
| IGES exports | .iges / .igs | `06_Engineering/Exports/IGES/` |
| STL exports | .stl | `06_Engineering/Exports/STL/` |
| DXF exports | .dxf | `06_Engineering/Exports/DXF/` |

---

## Known Unknowns

All of the following are captured as editable parameters. Do not fix them without evidence:

- Hub and runner exact geometry
- Runner travel and latch notch position
- Rib and spreader exact lengths and cross-sections
- Number of rib fold sections and hinge placement
- Canopy flat pattern and seam allowances
- Strap / windproof rope lengths and end fittings
- Mirror hook and door anchor geometry
- Folded bundle size

See `10_Open_Questions/08_Open_Issues.md` and `07_Parameters/03_Parameter_Register.csv` for details.

---

## Files Included

| Folder | Contents |
|---|---|
| `01_Project_Overview` | Project README and document/image registry |
| `02_Engineering_Specification` | CAD-ready spec, product architecture, readiness report |
| `03_RFQ_REFERENCE` | Historical RFQ package: general assembly, exploded view, fabric drawing, specification |
| `04_BOM` | RFQ BOM, tube cutting list, plastic parts list, V0 reference BOM |
| `05_Reference_Images` | Competitor product photographs |
| `06_Reference_Drawings` | V0 manufacturing drawings specification |
| `07_Parameters` | Parameter register (CSV) |
| `08_Assumptions` | Evidence-based assumptions and deviations from RFQ |
| `09_Manufacturing` | Material master list and manufacturing process list |
| `10_Open_Questions` | Open issues register |
| `11_Output_Structure` | CAD file index and expected output map |

**Root documents:** `START_HERE.md`, `README_FOR_CAD_ENGINEER.md`, `DESIGN_INTENT.md`, `EXPECTED_DELIVERABLES.md`, `CAD_TASK_LIST.md`, `CHANGELOG.md`, `PACKAGE_MANIFEST.csv`, `FINAL_RELEASE_REPORT.md`

---

## Suggested CAD Build Order

1. Open `07_Parameters/03_Parameter_Register.csv` and import it into a design table.
2. Read `02_Engineering_Specification/05_CAD_Ready_Mechanical_Specification.md` for the coordinate system and constraints.
3. Build the hub, runner, and spreader arms from the spec.
4. Build one rib, then pattern/derive the other five using the angle formula.
5. Build the hinge joint and tip cap.
6. Build the canopy flat pattern from the panel parameters, then convert to a draped surface for visualization.
7. Build the attachment straps, windproof ropes, hooks, and buckles.
8. Build the storage bag.

---

## Recommended Assembly Order

1. Hub assembly (P-001, P-002, P-003, P-004).
2. Six rib assemblies with hinges and tip caps (P-010 to P-020).
3. Spreaders and pivots.
4. Canopy assembly (P-030 to P-034).
5. Attachment assembly (P-040 to P-045).
6. Storage bag (P-060 to P-062).
7. Full product assembly.

---

## Priority Parts

Build these first — the rest of the model depends on them:

- `P-001` Hub body
- `P-002` Runner
- `P-010A/B` Ribs
- `P-012` Rib hinge
- `P-013` / `P-014` Spreader arms
- `P-015` Rib tip cap
- `P-030A-F` Canopy panels

---

## Important Constraints

- **Rib count = 6** in V0. The RFQ assumed 8; the reference photographs show 6.
- **Canopy deployed size = 4000 x 2100 mm** in V0 (full-vehicle), not the smaller windshield-only size in the RFQ.
- **No central support shaft.** The hub is supported by straps and windproof ropes.
- **All dimensions must remain driven by the parameter register.** Do not hard-code values.
- **Do not redesign or optimize.** Reproduce the reference architecture as evidence allows.
- **Do not fabricate exports.** Only generate STEP/IGES/STL/DXF from native CAD.

---

## Items That Must Remain Parameterized

Every value in `07_Parameters/03_Parameter_Register.csv` must stay editable. In particular:

- `RIB_COUNT`
- `CANOPY_LENGTH`
- `CANOPY_WIDTH`
- `HUB_OD`, `HUB_HEIGHT`, `HUB_ARM_COUNT`, `HUB_ARM_LENGTH`
- `RUNNER_TRAVEL`, `RUNNER_OD`, `RUNNER_ID`
- `RIB_OD`, `RIB_SHORT_LENGTH`, `RIB_LONG_LENGTH`, `RIB_SECTION_COUNT`
- `SPREADER_UPPER_LENGTH`, `SPREADER_LOWER_LENGTH`
- `PANEL_CENTRAL_*`, `PANEL_SIDE_*`
- `PRIMARY_STRAP_LENGTH`, `MIRROR_HOOK_STRAP_LENGTH`, `WINDPROOF_ROPE_LENGTH`

---

## Expected Final Deliverables

A factory should be able to use the package to:

- Understand the product architecture.
- Review manufacturability (DFM).
- Estimate tooling.
- Estimate prototype cost.
- Begin DFM discussions.

Your final CAD package must include native parts, assemblies, open/closed configurations, exploded views, manufacturing drawings, and neutral exports (where supported).

---

_End of README for CAD Engineer_
