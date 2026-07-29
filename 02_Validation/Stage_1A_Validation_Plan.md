# Product Validation Committee — Stage 1 → Stage 2 Gate
## Validation Plan for the Foldable Car Sunshade Opportunity

**Mandate reminder:** This document defines *how to obtain evidence*, not what to build. No mechanisms, concepts, or architecture are proposed below. Every line is tagged FACT / EVIDENCE / ASSUMPTION / ESTIMATE / UNKNOWN.

---

## SECTION 1 — Validation Objectives (ranked by impact)

Carried forward from the Stage 1 report, restated as testable assumptions:

| # | Assumption (currently unverified) | Why it matters | Impact if wrong | Rank |
|---|---|---|---|---|
| 1 | Wind-detachment failure is caused primarily by the strap-tensioning attachment system, not frame/fabric rigidity | Determines the entire differentiation strategy; the Stage 1 conclusion was an INFERENCE, not a confirmed root cause | If wrong, the "reliability" differentiation thesis collapses and the project has no clear angle left | **1 — Critical** |
| 2 | GCC demand for this product category exists at a viable scale | Determines whether to invest at all | If wrong, everything downstream is moot regardless of engineering quality | **1 — Critical** |
| 3 | A manual (non-spring, non-motorized) design sits outside the actively defended patent zone | Legal exposure; tooling commitment risk | If wrong, could face injunction/licensing cost after tooling investment | **1 — Critical** |
| 4 | Real first-time-user open/close time for a manual design can be under 10 seconds while still achieving correct wind-safe tensioning | Brief's own hard requirement may be internally contradictory (flagged Stage 1, Step 6) | If wrong, the brief's spec needs revision before architecture, not after | **2 — High** |
| 5 | Fabric/coating and plastic joints commonly used in this category survive Gulf heat/UV without accelerated degradation | Materials selection, warranty exposure | If wrong, product fails in-market regardless of mechanical design quality | **2 — High** |
| 6 | Local (target-country) manufacturing can supply coated technical fabric and molded/machined components at cost parity or better than Chinese import | Manufacturing philosophy in the brief (local, manual, minimal tooling) | If wrong, "local manufacture" reduces to "local assembly of imported parts," a materially different business | **2 — High** |
| 7 | Target production volume is large enough to justify dedicated injection tooling | Tooling investment decision | If wrong, off-the-shelf hardware substitution should be the default, not custom molding | **3 — Medium** |
| 8 | Estimated FOB cost band ($20–40, Stage 1 ESTIMATE) reflects real achievable cost, not just Chinese-market pricing | Business case validity | If wrong, margin assumptions in the business case are invalid | **3 — Medium** |
| 9 | Packaging/shipping volume assumptions (based on Lanmodo's ~80–90cm roll) generalize to a differently-attached design | Logistics cost | If wrong, shipping cost model needs rework | **4 — Low-Medium** |
| 10 | No safety/liability exposure beyond product-return risk (e.g., detached frame as a road hazard) | Legal/insurance exposure | If wrong, could add compliance cost or restrict claims | **4 — Low-Medium** |

**Committee note:** Items 1–3 gate everything else. Items 4–6 can be investigated in parallel with 1–3 but should not drive spend ahead of them. Items 7–10 are appropriately sequenced *after* 1–6 — validating them earlier would be premature optimization of an unconfirmed direction.

---

## SECTION 2 — Competitor Purchase Plan

**Selection logic:** each purchase must map to a specific validation objective from Section 1, not just "buy something representative." Below are recommendations by tier, based on the pricing/positioning data already gathered in Stage 1 (FACT, sourced from Amazon/eBay listings).

### Budget model
**Candidate class:** Semi-automatic or fully manual umbrella-frame car cover, ~$45–100 retail (e.g., the "Mein LAY" semi-automatic type, or a comparable manual-only competitor at the low end).
**Why:** This tier is the closest existing analog to the project's own target architecture (manual, no motor). It is the most directly relevant teardown for validating Objective #1 (attachment failure root cause) and Objective #8 (real cost floor) — if a $45–60 unit uses the same friction-strap system, its failure mode under a simulated wind test is the most direct evidence available.
**Confidence this is the right purchase:** Moderate — the exact SKU should be selected at purchase time based on which listing most closely matches a *pure* manual (no spring-assist) design; several "semi-automatic" listings actually include spring-assist, which would contaminate the comparison. **ACTION: verify "manual vs. spring-assisted" from product description before ordering, not from price alone.**

### Mid-range model
**Candidate class:** Fully automatic, remote-controlled unit, ~$150–200 retail (e.g., WESTTELE or similar white-label automatic, "auto-manual 2-in-1" switchable models).
**Why:** These explicitly market a "half-fixed connection... releases at wind level 5" as a *safety feature*. This is the single most direct artifact for validating whether wind-release is an intentional, patentable design decision (relevant to Objective #3, patent landscape) versus an unintentional failure mode being retroactively marketed as a feature. Also the best available reference for benchmarking real open/close timing (Objective #4) since this tier explicitly claims fast (~8 second) deployment.
**Confidence:** Moderate-High — this tier is well-represented and the "auto-manual 2-in-1" variant specifically is valuable because it lets the committee test the *same physical frame* in both manual and remote mode, isolating the motor's actual contribution to speed and reliability.

### Premium model
**Candidate class:** Lanmodo Pro (4-season, automatic), ~$270–400 retail.
**Why:** Market leader with the longest track record and the most complete accessory/positioning ecosystem (multi-use as beach umbrella, camping tent, etc.). This is the reference standard for materials/build-quality benchmarking (Objective #5) and for understanding what "premium" actually buys the customer beyond the mid-range tier — informing whether a reliability-focused product should target mid-range or premium pricing.
**Confidence:** High — Lanmodo is the only brand in this category with independently verifiable multi-year market presence (2017 Kickstarter through current retail listings), making it the most reliable single reference point for longevity/durability comparison, even though direct long-term-failure data was not found in Stage 1 search (UNKNOWN, flagged for direct teardown/inspection wear analysis).

**Total minimum purchase set: 3 units.** Recommend a 4th unit — a second budget-tier unit from a *different* manufacturer than the first — to distinguish "problem inherent to the architecture" from "problem specific to one factory's build quality." Single-sample teardowns cannot separate these two causes (ASSUMPTION: build-quality variance between OEMs is significant enough to matter; this is standard practice in competitive teardown work, not verified for this specific category).

---

## SECTION 3 — Reverse Engineering Plan (applies identically to each purchased unit)

### Disassembly procedure
1. As-received inspection and functional test *before* disassembly (document baseline open/close time, fit, any pre-existing defects).
2. Controlled deployment cycle count (10x open/close) to check for wear-in behavior before teardown.
3. Progressive disassembly in a fixed order: canopy fabric → strap/attachment hardware → hub/joint assembly → individual rib segments. Photograph and weigh at each stage before proceeding to the next.
4. Retain all fasteners, adhesives, and small hardware in labeled bags tied to the part numbering system (below) — do not discard anything until the BOM validation (Section 4) is complete.

### Required tools
Standard hand tools (screwdrivers, hex keys, pliers), digital calipers, a precision scale (0.1g resolution for hardware, larger-capacity scale for full assemblies), a fabric thickness gauge, a Shore hardness tester for plastic components, a UV-fluorescent light (some coated fabrics reveal degradation/aftermarket rework under UV), and a camera/tripod setup (see Photography Plan). **UNKNOWN whether any component requires specialized disassembly tools (e.g., riveted vs. bolted hub) — determine on first unit and adjust procedure for remaining units.**

### Safety precautions
- Spring-loaded or tensioned components (ribs under bend-stress even in "manual" designs) can release energy unexpectedly during disassembly — treat every rib/hub joint as potentially spring-loaded until visually confirmed otherwise.
- Cut-resistant gloves when handling any embedded steel wire (noted in one competitor's anti-theft strap — "high-strength steel wire embedded in the belt," FACT from Stage 1 sourcing).
- Standard eye protection for any cutting/sectioning of fabric or plastic for material sampling.

### Documentation procedure
- One structured teardown log per unit (spreadsheet), timestamped, with a row per component referencing the part numbering system.
- Before/after weight and dimension capture at each disassembly stage.
- A single named committee member (Reverse Engineering Specialist) owns the log; no verbal/undocumented findings carry into Section 4.

### Photography plan
- Fixed lighting, fixed background, scale reference (ruler/coin) in every frame.
- Full-unit shots: as-received, mid-disassembly, fully exploded (flat-lay of every component).
- Macro shots of every joint, seam, and stress point — these are the images most likely to reveal the actual wind-failure root cause (Objective #1) if it's visible as wear/deformation on the purchased unit.

### Video recording plan
- Record every deployment/retraction cycle (baseline and post-teardown reassembly if reassembly is attempted) for timing data (feeds Section 6 and Objective #4).
- Record disassembly itself only if a component's assembly sequence is non-obvious from photos alone (saves time on straightforward components).

### Part numbering system
Format: `[Unit-ID]-[Category]-[Sequence]` — e.g., `B1-FRAME-003` for the third frame component of Budget Unit 1. Categories: FRAME, HUB, JOINT, FABRIC, STRAP, HARDWARE, PACKAGING. Consistent across all four purchased units so components can be directly compared across brands/tiers.

### Component labeling system
Physical labels (tags, not ink-on-part where it would contaminate material analysis) matching the part numbering system, retained with each bagged component through Section 4 and Section 5 testing.

---

## SECTION 4 — BOM Validation Methodology

For every component identified during teardown, capture:

| Field | Method |
|---|---|
| Part Name | Descriptive, consistent across units for cross-comparison |
| Function | Committee determination from teardown + deployment observation |
| Material | Visual/tactile ID as a starting point; confirm ambiguous cases via burn test (fabric), density/float test, or send-out for FTIR/spectroscopy if budget allows for critical components (frame plastic, coating) |
| Manufacturing Process | Inferred from tooling marks, parting lines (injection molding), extrusion marks (aluminum tube), stitch pattern (sewing) — this is INFERENCE-by-inspection, not a factory-confirmed fact, and should be labeled as such in the output log |
| Estimated Cost | Cross-reference against Alibaba/1688 listings for visually matching commodity components (tube stock, buckles, webbing) where possible; flag non-commodity/custom parts (molded hub) as requiring a real quote, not an estimate |
| Supplier Type | Commodity/off-the-shelf vs. custom-tooled — this single classification is one of the most decision-relevant outputs of the whole teardown, since it directly informs Section 7 (manufacturing) and Section 5 of the Stage 1 report (cost reduction) |
| Failure History | Cross-reference visible wear/damage against the specific complaint pattern already documented in Stage 1 (strap tensioning, fabric-to-rib separation) — this is the direct test of Objective #1 |
| Replacement Difficulty | Assessed during reassembly attempt — can a component realistically be user-replaced/repaired, or does failure of one part effectively total the unit? Feeds warranty-cost estimation (Section 8) |
| Recyclability | Material-based assessment (aluminum: high; mixed-fiber coated fabric: low; molded plastic: depends on resin ID) |

**Exit condition for this section:** a complete BOM table exists for all 4 purchased units, cross-referenced by the part numbering system, with every "Manufacturing Process" and "Material" field marked as either Confirmed (lab-tested) or Inferred (visual only) — this distinction must be preserved in the final table, not collapsed into false certainty.

---

## SECTION 5 — Failure Analysis Plan

| Failure mode | Validation method | Confidence this method is sufficient |
|---|---|---|
| Weak joints | Cyclic bend-fatigue testing on isolated hub/rib joints (manual fixture, count cycles to failure); compare across all 4 units | Moderate — a proper fatigue rig gives better data than manual cycling but may not be available at this budget stage; flag as a possible outsourced test |
| Wind resistance | Controlled fan/blower test at stepped wind speeds (measure the speed at which fabric-to-rib separation occurs on each unit, compare to marketed claims) | High — this directly tests the #1 ranked assumption and is achievable without specialized lab equipment |
| UV degradation | Accelerated UV chamber exposure (or, lower-cost proxy: direct outdoor exposure rig in a genuinely hot/high-UV location for several weeks, tracking fabric tensile strength and plastic brittleness before/after) | Moderate — a proper QUV chamber gives faster, more controlled results; outdoor proxy testing is slower but cheaper and arguably more climate-representative for the actual target market |
| Heat resistance | Oven-soak testing of plastic components at target climate peak temperatures (surface temperatures on a parked black car roof in Gulf summer can exceed ambient air temperature significantly — exact figure UNKNOWN, needs sourcing before setting a test temperature) | Requires the target temperature to be sourced first — **ACTION: obtain real Gulf-region parked-vehicle surface temperature data before designing this test**, not an assumed number |
| Water resistance | Standard spray/immersion test on fabric seams and joint areas | High confidence this is a solved, standard test method |
| Fabric tearing | Tensile/tear-strength testing (grab test or tongue tear test) on sample swatches from each unit's canopy | High |
| Joint fatigue | Same fixture as "weak joints" above, extended cycle count | High |
| Plastic cracking | Combine with heat/UV testing above — post-exposure impact/flex test on plastic joints | Moderate — depends on getting the UV/heat test right first |
| Corrosion | Salt-spray or humidity-chamber exposure on any metal fasteners/hardware (more relevant to coastal Gulf cities than inland) | Moderate — relevance depends on which specific GCC location is the actual target (UNKNOWN, not yet specified) |
| Assembly wear | Repeated deploy/retract cycling (100+ cycles) with periodic inspection for loosening, fraying, or play in joints | High |
| Packaging damage | Simulated shipping test (drop test, vibration table if available, or a lower-cost proxy of a real courier shipment round-trip with damage inspection) | Moderate |
| Shipping damage | Same as above, extended to a full container/pallet simulation if volume justifies it — likely premature at this stage given volume is still UNKNOWN (Section 1, Objective #7) | Low priority until volume is known |

---

## SECTION 6 — Customer Validation Testing Protocol

### Recruitment target
Minimum viable panel for directional (not statistically definitive) results: **12–16 participants**, structured as:
- First-time users: majority of panel (this product category is overwhelmingly a first-use scenario for any given buyer — EVIDENCE, not FACT, based on the low-frequency-use nature of the product)
- A small subset of "experienced users" (existing owners of any competitor unit, if recruitable) for comparison baseline
- Balanced male/female split
- Range of heights (a genuine range, not just "short/tall" labels — record actual height, since Stage 1 flagged installation difficulty correlating with height/vehicle-height mismatch)
- Range of vehicle sizes (sedan, SUV, at minimum — pickup/van if available, since compatibility claims in Stage 1 were "universal" but unverified)

### What to measure
| Metric | Method |
|---|---|
| Opening time | Stopwatch, from "package opened" to "fully deployed and secured" (secured = straps tensioned, not just canopy unfolded — this distinction matters given the Stage 1 hypothesis that under-tensioning is the failure root cause) |
| Closing time | Same, reverse process |
| Errors | Structured error taxonomy defined *before* testing begins (e.g., wrong strap routing, insufficient tension, frame not fully locked) — coded by an observer, not self-reported |
| Confusion | Think-aloud protocol during first attempt; observer notes hesitation points |
| Setup mistakes | Cross-referenced against the error taxonomy above |
| Physical effort | Simple post-task Likert-scale self-report (1–5) plus observer note on any visible strain, especially for shorter participants reaching over taller vehicles |
| User satisfaction | Post-task Likert-scale + open-ended comment |

**Critical design note:** every participant should test **all four purchased competitor units** (Section 2) in randomized order to control for learning effects, not just one unit each — this is the only way to get a real comparative dataset rather than four independent anecdotes.

---

## SECTION 7 — Manufacturing Validation

| Item | Validation method |
|---|---|
| Manufacturing complexity | Directly informed by the Section 4 BOM validation — complexity is a function of the confirmed component list, not a separate estimate |
| Assembly sequence | Reconstructed during the reassembly step of teardown (Section 3); time and document each step |
| Assembly time | Stopwatch during reassembly attempt — acknowledge this will be slower than a trained factory line, but gives a relative comparison across the 4 units |
| Required tooling | Derived from Section 4's "Manufacturing Process" (Inferred) field — cross-check against real supplier RFQs, not assumption alone |
| Manufacturing bottlenecks | Identify the single slowest/highest-skill step in the reconstructed assembly sequence — this is the step most likely to also be the highest-defect-rate step at scale |
| Automation opportunities | Explicitly **out of scope** per the project's manual-only manufacturing philosophy — flag any step that seems to obviously demand automation as a *risk to the manual-manufacturing thesis itself*, not as an opportunity to pursue |
| Local manufacturing feasibility | Requires direct outreach to real candidate local suppliers (fabric coating, tube fabrication, sewing, injection molding if applicable) with the confirmed BOM in hand — **this cannot be done from teardown data alone; it requires an actual supplier survey**, which should be scheduled as a parallel workstream, not sequenced after everything else |

---

## SECTION 8 — Cost Validation

| Item | Validation method |
|---|---|
| Real BOM cost | Replace Stage 1's ESTIMATE ($20–40 FOB) with real quotes: for commodity components, direct supplier quotes at the target order volume (once known); for custom components, formal RFQ against the confirmed teardown specs |
| Packaging cost | Quote based on the confirmed packaged dimensions/weight from teardown (Section 3 weighing step) |
| Shipping cost | Modeled once packaging dimensions and target volume are both known — premature before Objective #7 (volume) is resolved |
| Assembly cost | Derived from Section 7's assembly-time data × target local labor rate (labor rate itself is UNKNOWN and market-specific — needs sourcing) |
| Tooling cost | Real quotes against confirmed custom-component specs (the molded hub, if that path is retained) — do not use Stage 1's rule-of-thumb estimate for a funding decision |
| Inventory cost | Depends on decided BOM complexity and supplier lead times — sequence after Section 4/7 are complete |
| Expected warranty cost | Model against the failure-rate data from Section 5 (wind/UV/heat testing) applied to an assumed claim rate — this is the step that converts physical test data into a financial number, and should not be estimated before Section 5 produces real failure-threshold data |

---

## SECTION 9 — Validation Matrix

| Validation Item | Current Confidence | Validation Method | Required Evidence | Priority | Owner | Exit Criteria |
|---|---|---|---|---|---|---|
| Wind-detachment root cause | Low (inference only) | Fan/blower test across 4 units + teardown wear inspection | Failure video/data showing which subsystem fails first, at what wind speed, on each unit | **High** | Mechanical Failure Analyst | Root cause identified and consistent across ≥3 of 4 units |
| GCC market demand | Unknown | Light market research (local retailer/importer survey, online marketplace search in target country) | Evidence of existing sales, price points, or explicit demand signal in-market | **High** | Product Manager / PMO | At least directional evidence of existing demand or a validated absence of it |
| Patent FTO | Low-Moderate | Formal patent search + counsel opinion scoped to spring/auto-erect and wind-release mechanisms | Written FTO opinion | **High** | Patent Engineer | Written opinion received, risk zone confirmed or cleared |
| Open/close time vs. wind-safety tradeoff | Unknown | Section 6 user testing, explicitly timing "secured" not just "unfolded" | Timing data across ≥12 users on ≥3 unit types | **High** | Product Validation Lead | Real achievable time range established, compared against brief's <10s target |
| Heat/UV material durability | Unknown | Section 5 accelerated aging or outdoor exposure testing | Pre/post tensile and brittleness data | **High** | Materials Engineer | Failure threshold identified relative to real Gulf climate data |
| Local manufacturing feasibility | Unknown | Direct supplier survey against confirmed BOM | Real quotes from ≥2 candidate local suppliers per component category | **High** | Supply Chain Engineer | At least one viable local sourcing path confirmed per major component category, or explicitly ruled out |
| Target production volume | Unknown | PMO/business decision, not a lab test | A committed number or range from leadership | **High** | PMO Director | Number provided and documented |
| Real FOB/BOM cost | Low (estimate only) | Real supplier RFQs against confirmed BOM | Quoted prices at stated volume | Medium | Cost Engineer | Quotes obtained covering ≥80% of BOM cost by value |
| Tooling investment case | Unknown | Depends on volume + local feasibility above | Cost/lead-time quote for custom tooling vs. off-the-shelf alternative | Medium | Manufacturing Engineer / DFM Specialist | Clear cost comparison produced |
| Packaging/shipping model | Low | Derived from teardown dimensions once attachment redesign direction is set | Confirmed packaged dimensions, weight, and target shipping mode | Low-Medium | Supply Chain Engineer | Model completed once upstream items resolved |
| Warranty cost exposure | Unknown | Derived from Section 5 failure data + assumed claim rate | Modeled cost range | Medium | Quality Engineer / Cost Engineer | Range produced, sanity-checked against category-wide return-rate reputation (Stage 1 complaint pattern) |

---

## SECTION 10 — Exit Gate

Per mandate: the project may not proceed to Product Architecture until every **High** priority item above is resolved. Current status:

| Item | Status |
|---|---|
| Wind-detachment root cause | **Requires More Evidence** |
| GCC market demand | **Requires More Evidence** |
| Patent FTO | **Requires More Evidence** |
| Open/close time vs. wind-safety tradeoff | **Requires More Evidence** |
| Heat/UV material durability | **Requires More Evidence** |
| Local manufacturing feasibility | **Requires More Evidence** |
| Target production volume | **Failed** — not yet a business decision made at all, not merely lacking evidence |

**No item is currently Passed.** This is expected at this stage — Section 9 exists precisely to define how each item moves from "Requires More Evidence" to "Passed" or "Failed." **Gate status: CLOSED. Architecture may not begin.**

---

## SECTION 11 — PMO Decision

### Executive Summary
Stage 1 produced a directionally useful but evidence-thin business case. This validation plan converts every High-priority unknown into a specific, physical or research-based test with a defined owner and exit criterion. None of the seven High-priority items currently has sufficient evidence to pass. The single item most likely to derail the project if skipped is **target production volume** — this is not a research question, it is a leadership decision, and every downstream manufacturing/cost/tooling validation item is blocked by its absence.

### Critical Unknowns
1. Root cause of the wind-detachment failure (attachment system vs. frame vs. fabric-joint) — currently inference only.
2. Whether GCC demand exists at any viable scale.
3. Patent exposure in the spring/auto-erect and wind-release mechanism space.
4. Whether the brief's own <10-second target is physically achievable alongside safe strap tensioning.
5. Material survivability under real Gulf heat/UV conditions.
6. Whether "local manufacturing" is achievable for the full BOM or only partial (assembly-only).
7. Target production volume — a decision, not a research finding, and the single most blocking unknown.

### Evidence Still Missing
All of the above — none currently exists in physical/tested form. Stage 1's findings were desk-research-based (FACT/EVIDENCE from public sources); Stage 2 requires physical teardown, lab/field testing, and direct supplier/market contact, none of which has occurred yet.

### Recommended Purchases
4 units total: 1 budget-tier manual/semi-automatic (verify non-spring before ordering), 1 additional budget-tier unit from a different manufacturer, 1 mid-range automatic (prefer an auto-manual 2-in-1 switchable model), 1 premium (Lanmodo Pro or equivalent 4-season automatic).

### Recommended Tests
In priority order: (1) wind/blower failure test across all 4 units, (2) user timing/error study per Section 6, (3) heat/UV accelerated or outdoor exposure test, (4) fabric tensile and joint fatigue testing, (5) packaging/shipping simulation — sequenced last since it depends on outcomes of the earlier tests.

### Budget Estimate for Validation Sprint
**ESTIMATE, not a quote:** competitor unit purchases (4 units, likely $500–$900 total based on Stage 1 pricing data) + basic test equipment/fixtures if not already available (scale, calipers, fan/blower rig, UV or oven exposure setup — ESTIMATE $500–$2,000 depending on what's already on hand) + user testing panel incentives (12–16 participants — ESTIMATE, market-dependent, not sourced) + patent FTO opinion (typically a fixed-fee engagement with patent counsel — ESTIMATE, requires an actual quote from counsel, not guessed here) + light GCC market research (ESTIMATE, scope-dependent). **A confident total figure cannot be given without at least one real quote (patent counsel, local market research vendor) — flagged as the first action item, not a number to accept as-is.**

### Expected Duration

> **⚠ SUPERSEDED — Duration Correction (2026-07-30)**
> The estimates below were produced before the detailed WP-by-WP schedule was built. They are retained as the original record but are no longer the authoritative figure.
>
> **Old Estimate (this document, original):** 3–5 weeks physical/lab workstream; 4–6 weeks total if run in parallel.
>
> **Revised Authoritative Estimate:** 10–11 weeks critical path, per `Stage_1A_Work_Packages.md` Master Schedule (WP-01 → WP-02 → WP-03 → WP-08 → WP-09 → WP-12). WP-06 UV Testing may extend to 13 weeks if the DIY outdoor-exposure route is chosen, making it the real critical path — the PMO must decide outsource vs. DIY by Gate A (Week 2).
>
> **Reason for difference:** The 4–6 week estimate assumed full parallel execution and did not account for the WP-08 RFQ supplier-response turnaround, which is the longest single dependency in the chain.
>
> **Reference:** `02_Validation/Stage_1A/Stage_1A_Work_Packages.md` — Master Validation Schedule section. Use that document's schedule for all planning purposes.

**ESTIMATE (original, superseded):** 3–5 weeks for the physical/lab workstream (purchase lead time + teardown + testing), which can run in parallel with the GCC market research and patent FTO workstreams (also estimated 2–4 weeks each, vendor-dependent). Realistic total: **4–6 weeks** if run in parallel, not sequentially.

### Confidence Increase Expected
**Moderate-to-High** for the mechanical/materials/manufacturing unknowns (items 1, 4, 5, 6) — these are answerable with reasonable confidence through direct physical testing. **Lower certainty** for the market/commercial unknowns (items 2, 7) — a 4–6 week light research pass improves confidence but likely will not fully resolve demand sizing without a longer, dedicated market study; this should be flagged honestly to leadership rather than implied as fully resolved after this sprint.

### Decision
**GO WITH CONDITIONS** — proceed to the validation sprint defined above. **Do not** treat this as authorization to begin Product Architecture. The sprint itself is the next gate; Architecture requires a second, separate gate review once Section 10's table shows all High-priority items as Passed or explicitly, deliberately accepted as residual risk by the PMO Director.

**STOP. Awaiting Stage 2 approval.**

---

## Gate Approval Record

| Field | Value |
|---|---|
| **Approval Date** | 2026-07-30 |
| **Approved By** | PMO Director |
| **Repository Version** | 1.0 |
| **Gate Status** | 🔴 CLOSED — Validation Sprint Required. Architecture may not begin. |
| **Note** | Duration estimate in Section 11 superseded — see supersession notice in that section. Authoritative schedule: 10–11 weeks critical path per Stage_1A_Work_Packages.md. |
