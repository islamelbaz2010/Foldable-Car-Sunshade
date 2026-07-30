# OPEN ISSUES
## Reference Manufacturing Package — Version 0

---

## Document Header

| Field | Value |
|---|---|
| Project | Foldable Manual Car Sunshade |
| Document | Open Issues — Reference Product V0 |
| Document Number | OI-001 |
| Revision | 0 |
| Date | 2026-07-30 |
| Purpose | Lists all items that cannot be confirmed from publicly available information |

> **Purpose of this document:** Every item listed here represents a dimension, specification, or design decision that cannot be confirmed from publicly available sources. These items are NOT guesses — they have been deliberately left open to be resolved by one of the following: (a) physical teardown of purchased competitor units, (b) factory input as part of quotation response, or (c) engineering design decisions to be made after physical validation sprint completes.

> **To the factory:** Please address as many of these items as possible in your quotation response, based on your experience with similar products.

---

## Open Issues Register

### OI-001 — Hub Geometry and Pivot Arm Configuration

| Field | Value |
|---|---|
| Issue | Hub body (P-001) pivot arm geometry is UNKNOWN |
| Why it matters | Hub pivot arm spacing, arm length, bore diameter, and wall thickness determine: (a) rib spread angle in deployed and closed states, (b) hub structural strength, (c) runner travel distance |
| What is ESTIMATED | OD ~65–75mm, height ~40–55mm, 8 arms spaced 45° apart — from general umbrella knowledge |
| What is UNKNOWN | Arm length from hub axis to pivot hole; pivot hole diameter; arm wall thickness; whether arms are molded integral or are separate steel inserts; hub-to-runner interface geometry |
| Required resolution | Factory to provide hub drawing proposal based on their standard designs, OR physical measurement from competitor teardown (WP-02 of validation sprint) |
| Blocking | Factory cannot confirm tooling cost until hub geometry is resolved |
| Owner | Factory (initial proposal) + Engineering team (validation) |

---

### OI-002 — Runner Travel Distance

| Field | Value |
|---|---|
| Issue | Runner travel distance (distance from closed position to fully deployed locked position) is UNKNOWN |
| Why it matters | Runner travel distance determines: (a) the geometry of the upper and lower spreader arms, (b) the deployed angle of the ribs above horizontal, (c) the force required to deploy and close the canopy |
| What is ESTIMATED | Nothing — entirely unknown without physical measurement |
| What is UNKNOWN | Travel distance in mm; deployment angle (how steeply ribs slope upward from hub when fully deployed); locking notch position on runner |
| Required resolution | Physical measurement from competitor teardown (WP-02) OR factory to specify from their standard hub/runner design |
| Blocking | Spreader arm lengths (P-013, P-014) cannot be confirmed without runner travel |
| Owner | Factory (initial proposal) + Physical measurement (WP-02) |

---

### OI-003 — Central Shaft: Required or Not Required

| Field | Value |
|---|---|
| Issue | Whether the reference product requires a central shaft/post (SA-05) is UNKNOWN |
| Why it matters | If NO shaft: hub floats in center, supported only by rib tension against attachment straps — simpler, lighter, but may be less stable. If YES shaft: hub has rigid post, more stable, but heavier and more complex |
| What is ESTIMATED | Interior windshield sunshades (confirmed market products) have no ground-contact shaft — hub is free. Exterior motorized products (Lanmodo) use a stand/tripod. Manual exterior product: UNKNOWN |
| What is UNKNOWN | Which approach is structurally viable for an exterior manual product; what attachment point a shaft would use |
| Required resolution | Factory to recommend based on their experience. Physical teardown of competitor products may reveal preferred approach. Engineering decision required |
| Blocking | If shaft is included: SA-05 parts (P-050–P-053) are needed. If excluded: SA-05 is eliminated entirely — significantly affects BOM, weight, and folded length |
| Owner | Engineering team + Factory recommendation |

---

### OI-004 — Canopy Attachment to Hub Crown (P-031 to P-001 interface)

| Field | Value |
|---|---|
| Issue | Method of attaching canopy hub collar (P-031) to hub crown (P-001) is UNKNOWN |
| Why it matters | This attachment must be secure enough to resist wind uplift at the canopy center, but must be easy to install during production assembly |
| What is ESTIMATED | Options include: fabric tie loop through hub crown slot; snap-fit; Velcro patch on hub; press-fit cap |
| What is UNKNOWN | Which method is used in competitor products; which method is most reliable in high-temperature conditions |
| Required resolution | Physical teardown of competitor units (WP-02) — this joint will be clearly visible |
| Blocking | Hub body tooling design cannot be finalized without knowing which attachment method is used |
| Owner | Physical measurement (WP-02) + Factory proposal |

---

### OI-005 — Rib-to-Hub Attachment (Fiberglass into Polymer Hub)

| Field | Value |
|---|---|
| Issue | How a solid fiberglass rod (P-010) is pivoted from an injection-molded hub arm (P-001) is UNKNOWN |
| Why it matters | Fiberglass is strong in tension/compression but can crush or split under localized bearing load from a pivot pin. The attachment method must prevent the fiberglass from fracturing at the pivot hole location |
| What is ESTIMATED | Options: (a) steel insert sleeve pressed into hole drilled in fiberglass rod (standard umbrella practice); (b) injection-molded end piece bonded to fiberglass rod end; (c) metal ferule crimped onto rib end |
| What is UNKNOWN | Which method competitor products use; whether any reinforcement is required at pivot location |
| Required resolution | Physical teardown (WP-02) will reveal the end fitting method. Factory should propose their standard approach |
| Blocking | Pivot pin diameter, hub arm pivot bore, and rib end design all depend on this interface |
| Owner | Physical teardown (WP-02) + Factory proposal |

---

### OI-006 — Door Strap Geometry and Vehicle Compatibility

| Field | Value |
|---|---|
| Issue | Optimal door strap length, width, and routing path to vehicle door gap are UNKNOWN |
| Why it matters | Strap must reach from canopy attachment grommet to door gap position, span the required distance without excessive slack, and apply sufficient clamping force when the door is closed |
| What is ESTIMATED | Strap width: 20–25mm; strap length: 80–150cm; attachment to canopy: through grommet and buckle |
| What is UNKNOWN | Optimal strap length for typical sedan/SUV; how much tension is required to hold canopy against wind; whether one size fits all vehicles or vehicle-specific lengths are needed |
| Required resolution | Vehicle measurement study required (not yet performed). Physical testing on WP-01 competitor products and WP-11 user tests will provide data |
| Blocking | P-040 strap length cannot be specified without vehicle measurement |
| Owner | Physical testing (WP-11) + Engineering decision |

---

### OI-007 — Mirror Hook Geometry and Vehicle Compatibility

| Field | Value |
|---|---|
| Issue | Optimal mirror hook shape for vehicle mirror engagement is UNKNOWN |
| Why it matters | Vehicle exterior mirror shapes vary significantly across car models and generations. A hook designed for one mirror may not fit others |
| What is ESTIMATED | Hook body length ~60–100mm; hook must be soft-contact (padded) to avoid scratching mirror housing |
| What is UNKNOWN | Optimal hook opening width and depth; whether a single hook size can fit the range of target vehicle mirrors; whether padded hook or formed rubber hook is preferred |
| Required resolution | Vehicle study — measure mirror profiles across target vehicle models (sedans and SUVs). Factory to provide standard catalog hook with dimensions |
| Blocking | P-041 tooling cannot be finalized without hook geometry |
| Owner | Engineering team + Vehicle study |

---

### OI-008 — Wind Speed Performance Specification

| Field | Value |
|---|---|
| Issue | The specific wind speed at which the product must remain functional (and at which it may yield) has not been confirmed by physical test |
| Why it matters | Rib diameter, hub arm strength, strap clamping force, and canopy material weight are all affected by the wind load design specification |
| What is ESTIMATED | Functional to 15 mph (24 km/h); survival to 25 mph (40 km/h) — estimated from market research and project Stage 1 committee assessment |
| What is UNKNOWN | Confirmed wind speed from WP-05 wind testing of competitor products; how wind detachment mechanism actually works (strap release vs. hook release vs. hub failure) |
| Required resolution | WP-05 wind test on competitor units (R1 reserved unit) |
| Blocking | If wind speed requirement changes significantly, hub, rib, and strap specifications may need to be revised |
| Owner | WP-05 physical test |

---

### OI-009 — Hub Material Selection (Temperature Resistance)

| Field | Value |
|---|---|
| Issue | ABS (standard hub material) has a glass transition temperature of ~105°C — potentially marginal for GCC parked vehicle conditions where surface temperatures can reach 80–90°C |
| Why it matters | If hub softens or deforms in high-temperature conditions, the pivot geometry changes and the product fails |
| What is ESTIMATED | PA6 (Tg ~220°C) is preferred over ABS for this application — higher cost tooling and material |
| What is UNKNOWN | Actual surface temperature of hub in parked vehicle sun conditions in GCC; whether competitors use ABS or PA6; whether ABS passes a soak test at target temperature |
| Required resolution | WP-07 heat test on competitor products will inform material performance. Material specification for hub to be confirmed after heat test results |
| Blocking | Hub material selection affects mold tool steel choice and material cost |
| Owner | WP-07 heat test + Materials engineer |

---

### OI-010 — Canopy Fabric Temperature Resistance

| Field | Value |
|---|---|
| Issue | Maximum sustained operating temperature of 5-layer coated polyester fabric (P-030) has not been tested in GCC conditions |
| Why it matters | PVC coatings begin to soften above 60–70°C; aluminized coatings may delaminate; polyester fabric itself softens above 120°C |
| What is ESTIMATED | Standard 5-layer UV car sunshade fabric is designed for outdoor use — but GCC parked vehicle conditions are more severe than typical outdoor use |
| What is UNKNOWN | Whether the standard fabric specification passes a 2-hour soak at 80°C; whether UV degradation accelerates at GCC solar irradiance levels |
| Required resolution | WP-06 UV test and WP-07 heat test on competitor fabrics |
| Owner | WP-06 / WP-07 materials testing |

---

### OI-011 — Pivot Pin Material and Corrosion Resistance

| Field | Value |
|---|---|
| Issue | Optimal pivot pin material for GCC coastal humid conditions (high salt air in UAE, Bahrain, Kuwait coastal areas) is UNKNOWN |
| Why it matters | Carbon steel pivot pins with thin zinc plating may corrode in salt air, causing pivot binding and eventual joint failure |
| What is ESTIMATED | Options: zinc-plated carbon steel (budget), stainless steel 304 (preferred), brass (alternative) |
| What is UNKNOWN | Which material competitors use; whether corrosion is a field complaint; cost difference between options |
| Required resolution | Factory to advise on standard pivot pin material and propose corrosion protection options with pricing |
| Owner | Factory proposal + materials review |

---

### OI-012 — ✅ RESOLVED 2026-07-30: US7509967B2 Patent Identity Correction

| Field | Value |
|---|---|
| Status | **RESOLVED — 2026-07-30** |
| Issue (was) | US7509967B2 was incorrectly characterized as a vehicle sunshade patent in the FTO Scope Brief |
| Correct identification | **US7509967B2 title:** "Tent and Frame for Automatic Umbrella Style Canopy Tent." Assignee: CHO BYUNG-OH. Filed: 2005-04-21. Granted: 2009-03-31. Source: patents.google.com (VERIFIED) |
| What the patent actually covers | Automatic canopy tent frame with spring-loaded extendible spreader arms for a TENT — not a vehicle application |
| Actions taken | `03_Research/Patents/FTO_Scope_Brief.md` corrected to v1.1. Sections 1, 9.1, 10.1, and 11.1 updated. Risk Area A downgraded from HIGH to LOW. Search firm now instructed to conduct broad CPC B60J 3/02 search to identify actual vehicle sunshade patents. Brief is ready to deliver to patent firm. |
| Residual instruction to patent firm | Confirm expiration status of US7509967B2; check for continuation/child patents; conduct independent search for actual vehicle sunshade patents in CPC B60J 3/02 |

---

### OI-013 — Canopy Shape (Circular vs. Elliptical)

| Field | Value |
|---|---|
| Issue | Whether the canopy should be circular or elliptical has not been determined |
| Why it matters | A windshield is wider than tall (~1.8:1 aspect ratio typically). An elliptical canopy would give better windshield coverage with less wasted area. However, a standard umbrella hub produces a circular rib pattern. Elliptical coverage requires either: (a) unequal rib lengths (complex hub), (b) elliptical fabric cut on a circular rib frame, or (c) a custom hub geometry |
| What is ESTIMATED | Current reference package assumes roughly circular canopy on circular rib frame, with fabric shaped to create slightly reduced coverage in one axis |
| What is UNKNOWN | Optimal shape for windshield coverage across target vehicle models; factory capability for elliptical designs |
| Required resolution | Vehicle windshield measurement study + factory capability discussion |
| Owner | Engineering team + Factory |

---

### OI-014 — Storage Bag Dimensions

| Field | Value |
|---|---|
| Issue | Storage bag (P-060) dimensions cannot be confirmed until folded product dimensions are confirmed |
| Why it matters | Bag that is too small forces difficult packing; bag that is too large looks cheap and takes up more trunk space |
| What is ESTIMATED | Bag: ~45cm length × 18cm diameter — based on ESTIMATED folded product dimensions |
| What is UNKNOWN | Actual folded product dimensions — depends on rib length, hub geometry, and number of rib sections |
| Required resolution | Confirmed after prototype is available |
| Owner | Engineering team — post prototype |

---

### OI-015 — Factory Cost Reality Check

| Field | Value |
|---|---|
| Issue | No factory quote has been obtained yet — all cost estimates in this package are UNKNOWN |
| Why it matters | Without a factory quote, the project cannot assess commercial viability or tooling investment decision |
| What is ESTIMATED | Typical umbrella-style consumer canopy products are manufactured in China for USD 5–15 ex-factory at volume. Tooling for a new hub + runner mold: ESTIMATED USD 2,000–8,000 per mold. Total tooling ESTIMATED USD 8,000–25,000 for full product |
| What is UNKNOWN | Actual factory cost at any volume; actual tooling cost; actual lead time |
| Required resolution | This RFQ package is the instrument to resolve this issue — awaiting factory responses |
| Owner | PMO Director + Supply Chain Engineer |

---

## Summary Table

| Issue ID | Category | Blocking | Priority | Resolution Path |
|---|---|---|---|---|
| OI-001 | Hub geometry | Yes — tooling cost | High | Factory proposal + WP-02 teardown |
| OI-002 | Runner travel | Yes — spreader arm lengths | High | Factory proposal + WP-02 teardown |
| OI-003 | Shaft required? | Yes — BOM scope | High | Engineering decision + factory recommendation |
| OI-004 | Hub collar attachment | No — minor interface | Medium | WP-02 teardown |
| OI-005 | Rib-to-hub attachment | Yes — rib end design | High | WP-02 teardown + factory proposal |
| OI-006 | Door strap length | No — adjustable via buckle | Medium | WP-11 user test + vehicle study |
| OI-007 | Mirror hook geometry | Yes — tool design | High | Vehicle measurement + factory catalog |
| OI-008 | Wind speed spec | Yes — structural sizing | High | WP-05 wind test |
| OI-009 | Hub material (temp) | No — alternative specs quoted | Medium | WP-07 heat test |
| OI-010 | Fabric temp resistance | No — covered by factory spec request | Medium | WP-06/07 testing |
| OI-011 | Pivot pin corrosion | No — factory to advise | Low | Factory proposal |
| **OI-012** | **Patent misidentification — ✅ RESOLVED** | Was blocking — now resolved | CLOSED 2026-07-30 | FTO Scope Brief corrected to v1.1 |
| OI-013 | Canopy shape circular vs. elliptical | No — circular acceptable as reference | Medium | Engineering decision |
| OI-014 | Storage bag dimensions | No — confirmed post-prototype | Low | Post-prototype |
| OI-015 | Factory cost unknown | Yes — commercial viability unknown | High | This RFQ |

---

## What This Package Can and Cannot Do

### What This Package CAN Do

- Allow a factory to understand the product category and propose a quotation
- Allow a factory to propose modifications and alternatives
- Allow a factory to confirm which components they can manufacture and which must be sourced
- Allow the engineering team to benchmark cost before physical design begins
- Allow the project to assess tooling investment requirement

### What This Package CANNOT Do

- Confirm any dimension with manufacturing precision (no CAD, no physical measurement)
- Guarantee any specific design will be technically optimal
- Replace physical teardown data from WP-02 (which is in progress)
- Replace wind test data from WP-05
- Replace patent clearance from the FTO Phase A engagement

---

_End of Open Issues — OI-001 Rev 0_
