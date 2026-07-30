# CAD FILE INDEX
## Foldable Manual Car Sunshade — Reference Mechanical Design V0

---

| Field | Value |
|---|---|
| Document | CAD File Index |
| Number | CFI-001 |
| Revision | 0 |
| Date | 2026-07-30 |
| Branch | feature/reference-cad-v1 |

---

## Native CAD Status

**No native CAD files are produced in this branch.**

The workspace has no installed CAD kernel (FreeCAD, OpenSCAD, Fusion 360, Blender, CadQuery, etc.). The V0 mechanical design is therefore delivered as a complete CAD-ready specification. A CAD operator can implement the model in any parametric CAD system using the files below.

---

## Engineering Package File Index

| # | File | Purpose | Format |
|---|---|---|---|
| 1 | `01_Engineering_Readiness_Report.md` | Phase 0 review, blocker assessment, continue decision | Markdown |
| 2 | `02_Product_Architecture.md` | Component list, sub-assemblies, interfaces, deployment/fold states | Markdown |
| 3 | `03_Parameter_Register.csv` | All editable parameters, defaults, ranges, sources | CSV |
| 4 | `04_Assumptions_Log.md` | Evidence-based assumptions, deviations from RFQ_v0, open items | Markdown |
| 5 | `05_CAD_Ready_Mechanical_Specification.md` | Coordinate system, sub-assembly geometry, CAD constraints, configurations | Markdown |
| 6 | `06_Manufacturing_Drawings.md` | CAD-ready drawings for every derivable component | Markdown |
| 7 | `07_CAD_File_Index.md` | This index | Markdown |
| 8 | `08_Reference_BOM_v0.csv` | V0 bill of materials based on 6-rib evidence | CSV |

---

## Expected Native CAD Deliverables (to be created when CAD tools are available)

When a CAD environment is available, the following files should be created in the indicated locations:

| File type | Location | Notes |
|---|---|---|
| Native part files (.FCStd, .sldprt, .f3d, .step etc.) | `06_Engineering/CAD/Parts/` | One file per unique part |
| Native assembly files | `06_Engineering/CAD/Assemblies/` | SA-01 to SA-07 (SA-05 omitted) |
| Exploded assembly | `06_Engineering/CAD/Assemblies/Exploded/` | Per sub-assembly and full product |
| Open configuration | `06_Engineering/CAD/Assemblies/Open/` | Runner at `RUNNER_TRAVEL` |
| Closed configuration | `06_Engineering/CAD/Assemblies/Closed/` | Runner at `0` |
| Drawing sheets (.pdf, .dwg) | `06_Engineering/CAD/Drawings/` | Derived from `06_Manufacturing_Drawings.md` |
| STEP exports | `06_Engineering/Exports/STEP/` | Neutral 3D, when supported |
| IGES exports | `06_Engineering/Exports/IGES/` | Neutral 3D, when supported |
| STL exports | `06_Engineering/Exports/STL/` | Rapid prototype / visualization, when supported |
| DXF exports | `06_Engineering/Exports/DXF/` | Fabric / flat pattern / 2D profiles, when supported |
| PDF drawings | `06_Engineering/Exports/PDF/` | Manufacturing prints, when supported |

> **Rule:** Only create exports that are natively generated from the CAD system. Never fabricate exported files.

---

## Part-to-File Mapping (future CAD)

| Part No | CAD part file name | Drawing file name |
|---|---|---|
| P-001 | `P-001_Hub_Body` | `DWG-001_Hub_Body` |
| P-002 | `P-002_Runner` | `DWG-002_Runner` |
| P-003 | `P-003_Latch_Button` | `DWG-003_Latch_Button` |
| P-004 | `P-004_Latch_Spring` | `DWG-004_Latch_Spring` |
| P-010A | `P-010A_Rib_Short` | `DWG-005_Rib_Short` |
| P-010B | `P-010B_Rib_Long` | `DWG-005_Rib_Long` |
| P-011 | `P-011_Rib_Inner` | `DWG-006_Rib_Inner` |
| P-012 | `P-012_Hinge_Joint` | `DWG-007_Hinge_Joint` |
| P-013 | `P-013_Upper_Spreader` | `DWG-008_Spreader_Arm` |
| P-014 | `P-014_Lower_Spreader` | `DWG-008_Spreader_Arm` |
| P-015 | `P-015_Rib_Tip_Cap` | `DWG-009_Rib_Tip_Cap` |
| P-016–P-020 | `P-016_020_Pivot_Pins` | `DWG-010_Pivot_Pins` |
| P-030A–F | `P-030_Canopy_Panels` | `DWG-011_Canopy_Panels` |
| P-031 | `P-031_Hub_Collar` | `DWG-012_Hub_Collar` |
| P-032 | `P-032_Hem_Binding` | `DWG-013_Hem_Binding` |
| P-033 | `P-033_Rib_Tip_Loop` | `DWG-014_Rib_Tip_Loop` |
| P-034 | `P-034_Attachment_Grommet` | `DWG-015_Attachment_Grommet` |
| P-040A/B | `P-040_Straps` | `DWG-016_Straps` |
| P-041 | `P-041_Mirror_Hook` | `DWG-017_Mirror_Hook` |
| P-042 | `P-042_Buckle_Adjuster` | `DWG-018_Buckle_Adjuster` |
| P-043 | `P-043_Anchor_Ring` | `DWG-019_Anchor_Ring` |
| P-044/P-045 | `P-044_045_Windproof_Rope` | `DWG-020_Windproof_Rope` |
| P-060–P-062 | `P-060_Storage_Bag` | `DWG-021_Storage_Bag` |

---

## Version Control Notes

- All CAD files should follow the part-numbering scheme above.
- Parameters must be driven from `03_Parameter_Register.csv` or an equivalent design table.
- No `*.step`, `*.iges`, `*.stl`, or `*.stp` files should be committed until they are real CAD exports.
- The `.gitignore` already blocks `CAD/` and `Exports/`; verify these rules before adding binary CAD exports.

---

_End of CAD File Index — CFI-001 Rev 0_
