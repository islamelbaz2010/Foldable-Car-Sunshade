# DESIGN INTENT
## Foldable Manual Car Sunshade — CAD Handoff Package v1.0

This package is a reference reproduction of an existing manual foldable car sunshade, not a new design or optimization.

## Product Philosophy

- **No redesign.** Reproduce the reference architecture shown in the included competitor photographs.
- **No optimization.** Do not reduce cost, improve strength, or change geometry without explicit engineering approval.
- **No feature additions.** Do not add motors, electronics, extra hinges, additional straps, or cosmetic details not supported by evidence.
- **No cosmetic redesign.** Surface finishes, textures, colors, and parting lines must match the reference where evidence exists.

## Reference Product

- 6-rib manual umbrella-style frame.
- 6-panel canopy with rectangular deployed coverage 4000 x 2100 mm.
- No central support shaft.
- Hub and runner mechanism with upper and lower spreaders.
- 6 windproof tension ropes and 2 primary attachment straps.
- Folded bundle stored in a drawstring bag.

## What Must Be Preserved

- **Rib count = 6.** Do not revert to the 8-rib assumption in the historical RFQ.
- **Manual mechanism only.** No springs, motors, or automatic deployment.
- **Overall architecture.** Hub, runner, ribs, spreaders, canopy, straps, and storage bag as specified.
- **All major dimensions parameter-driven.** Every value in `07_Parameters/03_Parameter_Register.csv` must remain editable.
- **Low manufacturing cost target.** Use standard processes: injection molding, pultrusion, wire forming, die cutting, sewing, assembly.

## Approval Required Before Any Change

Any proposed change to the architecture, rib count, major dimensions, materials, or manufacturing processes must be approved by the Engineering Lead and PMO before implementation.

---

_End of Design Intent — v1.0_
