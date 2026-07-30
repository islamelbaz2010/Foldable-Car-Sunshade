# EXPECTED DELIVERABLES
## Foldable Manual Car Sunshade — CAD Handoff Package v1.0

## Native CAD Files

| Deliverable | Description |
|---|---|
| Part files | One native file per unique part, fully parametric. |
| Assembly files | Native assembly files for each sub-assembly and the full product. |
| Exploded assembly | Exploded view of each sub-assembly and the full product. |
| Configurations | Open (deployed) and closed (folded) assembly configurations. |
| Motion verification | Runner travel and rib sweep validated in CAD, no interference. |

## Manufacturing Drawings

| Deliverable | Description |
|---|---|
| Part drawings | One drawing per custom part, dimensioned from parameter register. |
| Assembly drawings | Full product and each sub-assembly. |
| Exploded assembly drawings | Exploded views with balloon callouts. |
| Revision table | On every drawing: revision, date, author, description, approved. |

## Neutral Exports

| Deliverable | Format | Purpose |
|---|---|---|
| STEP | `.step` / `.stp` | 3D review and tooling. |
| IGES | `.iges` / `.igs` | Surface / legacy exchange. |
| DXF | `.dxf` | 2D profiles and flat patterns. |
| STL | `.stl` | Prototype / visualization. |
| PDF | `.pdf` | Manufacturing drawing prints. |

## File Naming Rules

- Part files: `P-NNN_Descriptive_Name.ext`
- Assembly files: `SA-NN_Descriptive_Name.ext`
- Drawings: `DWG-NNN_Descriptive_Name.ext` or `.pdf`
- Exports: `P-NNN_Descriptive_Name.step` etc.

## Folder Structure

Place all native and exported files in the repository under:

```
06_Engineering/
├── CAD/
│   ├── Parts/
│   ├── Assemblies/
│   │   ├── Open/
│   │   ├── Closed/
│   │   └── Exploded/
│   └── Drawings/
├── Exports/
│   ├── STEP/
│   ├── IGES/
│   ├── DXF/
│   ├── STL/
│   └── PDF/
```

See `11_Output_Structure/07_CAD_File_Index.md` for detailed mapping.

---

_End of Expected Deliverables — v1.0_
