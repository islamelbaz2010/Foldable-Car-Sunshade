# STAGE 1A — EVIDENCE VALIDATION SPRINT
## Execution-Ready Work Package Set

Status: Previous reports (Stage 0, Stage 1, Executive Stage-Gate Review) are accepted inputs and are not repeated here. This document is execution planning only — no mechanisms, concepts, or CAD. Every cost/duration figure is labeled ESTIMATE unless a source is cited; nothing here should be read as a confirmed budget until real quotes replace the estimates.

---

# WP-01 · COMPETITOR PURCHASE

**Purpose:** Acquire the physical evidence base (4 units) that every downstream work package depends on.
**Business Question:** What does the money buyers currently spend in this category actually buy them?
**Technical Question:** What are the real, physical reference points for architecture, materials, and failure modes across budget/mid/premium tiers?
**Owner:** Supply Chain Engineer
**Required Skills:** Sourcing/procurement, product-listing literacy (distinguishing true manual vs. spring-assisted vs. motorized from marketing copy)
**Required Equipment:** None (pure procurement task)
**Required Purchases:**
1. Budget-tier unit A — manual or semi-automatic, non-spring-assisted, ~$45–100
2. Budget-tier unit B — same tier, different manufacturer (isolates factory-specific defects from architecture-wide ones)
3. Mid-tier unit — automatic/remote, prefer "auto-manual 2-in-1" switchable, ~$150–200
4. Premium unit — Lanmodo Pro or equivalent 4-season automatic, ~$270–400
**Required Budget:** ESTIMATE $550–$980 (units) + $50–100 shipping/customs contingency if importing cross-border = **$600–$1,100 total**
**Expected Duration:** 1–2 weeks (order + shipping lead time; longer if importing from China to a non-US/EU destination — customs clearance time UNKNOWN for target country, confirm before committing to this timeline)
**Dependencies:** None — this is the first work package and gates WP-02 through WP-07
**Success Criteria:** All 4 units received, functional, matching the tier/type specified above (verified against listing description, not assumed from photos)
**Exit Criteria:** 4 units logged into inventory with purchase records, ready for baseline functional test
**Evidence Required:** Purchase receipts, listing screenshots (for spec traceability), as-received condition photos
**Risks:** Listing misrepresents mechanism type (e.g., "semi-automatic" unit turns out spring-assisted, contaminating the "pure manual" reference) — mitigate by direct seller confirmation before ordering, not listing text alone; long shipping/customs delay blocking the whole sprint's critical path
**Deliverables:** Purchase log (spreadsheet), 4 physical units, as-received photo set

### Execution Detail
**Objectives:** Lock in the 4-unit reference set with zero ambiguity about mechanism type before spending on teardown labor.
**Step-by-step execution:**
1. Re-verify current listing availability/price for each of the 4 target tiers (prices from the prior report are time-sensitive).
2. For the budget tier specifically, message the seller directly asking "does this open via spring-assist or fully manual push/pull, with no motor?" — do not rely on title/price alone.
3. Place orders; retain all receipts and listing screenshots (archive the listing page, since sellers edit listings after purchase).
4. On arrival, perform an unboxing photo set before touching the product (see WP-02 for the full baseline protocol — WP-01 ends at receipt confirmation).
**Required tools & templates:** Purchase Log template (columns: Unit ID, Tier, Seller, Price, Order Date, Received Date, Mechanism Type Confirmed Y/N, Listing Archive Link).
**Checklist:**
- [ ] 4 units ordered
- [ ] Mechanism type confirmed pre-purchase for budget tier
- [ ] Listing pages archived
- [ ] Receipts filed
- [ ] Units received and logged
**Acceptance criteria:** Purchase Log complete, 4 units physically in hand, no mechanism-type ambiguity remaining.
**Evidence checklist:** Receipts (4), listing archives (4), as-received photos (4 units × min. 6 angles each).
**Common mistakes:** Buying on price alone and ending up with two units that are mechanically identical (defeats the manufacturer-isolation purpose of Unit B); assuming "manual mode" on a 2-in-1 switchable unit behaves the same as a true non-motorized design (it doesn't — the motor's mass/mechanism is still present even when not powered, which should be noted, not treated as a clean manual reference).
**Expected outputs:** 4 physical units + Purchase Log, feeding directly into WP-02.

---

# WP-02 · COMPETITOR TEARDOWN

**Purpose:** Convert purchased units into a fully documented, component-level physical record.
**Business Question:** None directly — this is the evidence-generation step that answers later business questions in WP-03/04.
**Technical Question:** What is each unit actually made of, how is it actually assembled, and what does it look like before any test-induced damage?
**Owner:** Reverse Engineering Specialist
**Required Skills:** Mechanical disassembly, technical photography, structured documentation discipline
**Required Equipment:** Hand tool set (screwdrivers, hex keys, pliers), digital calipers, precision scale (0.1g) + larger capacity scale, fixed-light photo setup with scale reference, cut-resistant gloves, camera/tripod, labeled sample bags
**Required Purchases:** ESTIMATE $150–300 for tools/photo setup if not already on hand (scale, calipers, basic lighting)
**Required Budget:** ESTIMATE $150–300 (equipment) + labor (internal)
**Expected Duration:** 2–3 days per unit (baseline test → cycle testing → disassembly → documentation) = **2–3 weeks for all 4 units** if run sequentially by one person; **~1 week** if parallelized across 2 people
**Dependencies:** WP-01 complete
**Success Criteria:** Every unit fully disassembled, every component photographed, weighed, and logged under the part numbering system
**Exit Criteria:** 4 complete teardown logs + full photo/video sets, ready to feed WP-03 (BOM) and WP-04 (Failure Analysis)
**Evidence Required:** Teardown log (per unit), full photo set, deployment/retraction video (baseline, pre-teardown)
**Risks:** Spring-loaded components releasing unexpectedly during disassembly (safety); losing track of small hardware without the labeling system; disassembly damage that could be mistaken for in-service wear if not distinguished at time of logging
**Deliverables:** 4 teardown logs, full exploded-view photo sets, baseline deployment videos, labeled/bagged component sets ready for WP-03/04/05/06/07

### Execution Detail
**Objectives:** Zero-ambiguity, fully traceable physical record of all 4 units before any component is tested to failure.
**Step-by-step execution:**
1. As-received functional test: deploy/retract 1x, time it, photograph, note any pre-existing defects.
2. Cycle test: 10x deploy/retract, re-inspect for wear-in behavior, re-time.
3. Assign Unit ID (B1, B2, M1, P1) and begin the part numbering system (`[Unit-ID]-[Category]-[Sequence]`).
4. Disassemble in fixed order: canopy fabric → straps/hardware → hub/joints → ribs. Photograph and weigh before proceeding to each next stage.
5. Bag and label every component immediately after removal — do not batch-label at the end.
6. Attempt reassembly on at least 1 of the 4 units to validate the assembly-sequence documentation (feeds WP-08 manufacturing RFQs).
**Required tools & templates:** Teardown Log template (columns: Part ID, Description, Weight, Dimensions, Material [visual ID], Disassembly Order Step, Photo Ref #, Notes/Anomalies).
**Checklist:**
- [ ] Baseline functional test complete + logged (all 4 units)
- [ ] 10x cycle test complete + logged (all 4 units)
- [ ] Full disassembly complete + logged (all 4 units)
- [ ] All components labeled per numbering system
- [ ] Reassembly attempted on ≥1 unit
- [ ] Photo/video sets archived and linked to log entries
**Acceptance criteria:** No unlabeled components remain; every log entry has a corresponding photo reference.
**Evidence checklist:** 4 teardown logs, 4 baseline + 4 post-cycle videos, full photo sets (est. 40–80 photos per unit).
**Common mistakes:** Disassembling too fast and losing the ability to distinguish "this was already worn" from "I caused this during teardown"; not photographing before removing a component (the single most common reverse-engineering documentation failure); mixing hardware between units.
**Expected outputs:** Complete physical/documentary record for all 4 units — the foundation dataset for WP-03 through WP-07.

---

# WP-03 · BOM ANALYSIS

**Purpose:** Convert the teardown record into a structured, comparable Bill of Materials across all 4 units.
**Business Question:** What does each tier's cost structure actually look like, and which components are commodity vs. custom?
**Technical Question:** What materials and processes does each competitor actually use, confirmed vs. inferred?
**Owner:** Cost Engineer (with Materials Engineer support on material ID)
**Required Skills:** Component costing, material identification (visual + basic lab methods), manufacturing-process recognition from tooling marks
**Required Equipment:** Burn test kit (fabric ID), Shore hardness tester (plastic ID), access to Alibaba/1688 for commodity price cross-referencing
**Required Purchases:** ESTIMATE $50–150 (burn kit, hardness tester if not on hand); optional $200–500 if outsourcing FTIR/spectroscopy on 2–3 ambiguous critical components (frame plastic, fabric coating)
**Required Budget:** ESTIMATE $250–650
**Expected Duration:** 1 week per unit set (can run in parallel with WP-04/05/06/07 since it consumes teardown data rather than fresh testing) = **1–2 weeks**
**Dependencies:** WP-02 complete
**Success Criteria:** Full BOM table for all 4 units with every field populated and Confirmed/Inferred status marked
**Exit Criteria:** BOM validated against Section 4 methodology; ≥80% of components by count have at least visual material ID
**Evidence Required:** BOM table, material test results (where performed), commodity price cross-reference notes
**Risks:** Overconfidence in visual material ID leading to false "Confirmed" status; commodity price cross-referencing pulling stale or mismatched listings
**Deliverables:** 4 BOM tables (cross-comparable via part numbering system), material ID summary, commodity-vs-custom classification for every component

### Execution Detail
**Objectives:** Produce a defensible, appropriately-hedged cost/material picture — not a false-precision spreadsheet.
**Step-by-step execution:**
1. Populate the 10-field BOM table (Part Name, Function, Material, Manufacturing Process, Estimated Cost, Supplier Type, Failure History, Replacement Difficulty, Recyclability, Confirmed/Inferred flag) from teardown log data.
2. Run burn/hardness tests on ambiguous materials; mark result as Confirmed.
3. For commodity components (buckles, webbing, tube stock), search Alibaba/1688 for visually matching parts to estimate unit cost.
4. For custom components (molded hub), explicitly flag "requires real RFQ" rather than guessing — do not estimate custom tooling cost from visual inspection.
5. Cross-reference Failure History field against WP-04 findings once available (this field will be incomplete until WP-04 delivers).
**Required tools & templates:** BOM Table template (10 columns as above + Confirmed/Inferred flag + Source Note).
**Checklist:**
- [ ] All components from all 4 teardown logs transferred to BOM table
- [ ] Material ID performed (visual minimum, lab-confirmed for ≥3 critical components)
- [ ] Commodity cost cross-reference completed
- [ ] Custom components flagged for RFQ (feeds WP-08)
- [ ] Confirmed/Inferred status marked on every row, no blanks
**Acceptance criteria:** No row has an unmarked confidence status; custom components are explicitly routed to WP-08, not estimated here.
**Evidence checklist:** BOM tables (4), lab test results (where run), price cross-reference screenshots.
**Common mistakes:** Presenting an "Inferred" manufacturing process as if it were confirmed; estimating custom tooling cost by eyeballing a molded part (this reliably produces numbers off by 2-5x from real quotes).
**Expected outputs:** 4 cross-comparable BOM tables feeding WP-08 (RFQs) and WP-12 (cost validation).

---

# WP-04 · FAILURE ANALYSIS

**Purpose:** Identify visible wear/failure evidence on the purchased units and structure the failure-mode framework for WP-05/06/07.
**Business Question:** Is the wind-detachment complaint pattern (from Stage 1 desk research) visible as physical evidence on real units, or purely anecdotal?
**Technical Question:** Which specific subsystem (strap, hub, rib, fabric-to-rib joint) shows the earliest/most consistent stress signs?
**Owner:** Mechanical Failure Analyst
**Required Skills:** Failure-mode inspection, fatigue/wear pattern recognition
**Required Equipment:** Macro photography setup, UV-fluorescent light (reveals some coating degradation), simple manual fatigue fixture (see WP-05 for shared equipment)
**Required Purchases:** ESTIMATE $100–250 (UV light, macro lens if not on hand)
**Required Budget:** ESTIMATE $100–250
**Expected Duration:** 3–5 days (largely concurrent with WP-02's teardown, since inspection happens during disassembly)
**Dependencies:** WP-02 in progress or complete
**Success Criteria:** A documented, evidence-based (not assumed) ranking of which subsystem shows first signs of stress/wear across the 4 units
**Exit Criteria:** Root-cause hypothesis from Stage 1 (strap-tensioning as primary failure driver) either supported, contradicted, or inconclusive — stated explicitly, not implied
**Evidence Required:** Macro photos of every joint/seam/stress point, comparative wear notes across all 4 units
**Risks:** New units show no wear yet (most likely outcome for as-purchased units) — this work package alone cannot fully resolve the root-cause question; it must hand off to WP-05 (wind testing) to induce and observe failure directly, not just inspect for pre-existing wear
**Deliverables:** Failure-mode inspection report, macro photo library, explicit root-cause hypothesis status (supported/contradicted/inconclusive)

### Execution Detail
**Objectives:** Establish the pre-test baseline and structure the induced-failure testing that follows in WP-05/06/07.
**Step-by-step execution:**
1. During WP-02 disassembly, photograph every joint/seam under macro + UV light before any destructive testing.
2. Note any manufacturing-defect-looking anomalies (uneven stitching, incomplete fabric coating, visible mold flash on plastic parts) separate from wear.
3. Rank the 4-5 candidate failure points (strap-to-frame, fabric-to-rib seam, hub joint, rib mid-point) by which shows the least margin/most minimal material at the stress point — a purely visual/dimensional risk assessment, clearly labeled as pre-test hypothesis, not confirmed failure data.
4. Hand this ranked hypothesis directly to WP-05/06/07 as the test priority order.
**Required tools & templates:** Failure-Mode Inspection Sheet (columns: Unit ID, Location, Photo Ref, Visual Risk Rank 1-5, Notes).
**Checklist:**
- [ ] All joints/seams photographed under macro + UV
- [ ] Manufacturing anomalies logged separately from wear
- [ ] Candidate failure points ranked
- [ ] Hypothesis handed to WP-05/06/07 test plans
**Acceptance criteria:** Ranked hypothesis exists and is explicitly labeled pre-test/inferential, not a confirmed finding.
**Evidence checklist:** Macro photo library, Failure-Mode Inspection Sheet.
**Common mistakes:** Concluding "no visible wear" means "no failure risk" — new units will rarely show wear; the real evidence comes from WP-05's induced-failure testing, not this inspection alone.
**Expected outputs:** Ranked failure-point hypothesis feeding WP-05, WP-06, WP-07.

---

# WP-05 · WIND TESTING

**Purpose:** Directly test the #1-ranked Stage 1 assumption — wind-detachment root cause — under controlled, repeatable conditions.
**Business Question:** Is wind reliability a solvable, evidence-backed differentiation opportunity, or a fundamental limitation of this product category?
**Technical Question:** At what wind speed does each unit fail, and which subsystem fails first?
**Owner:** Mechanical Failure Analyst (with Reliability Engineer)
**Required Skills:** Test-rig setup, anemometry, structured failure documentation
**Required Equipment:** Variable-speed fan/blower capable of reaching claimed competitor wind ratings (25-30mph equivalent airspeed at the canopy), anemometer, mounting fixture simulating a vehicle roofline, high-frame-rate camera for failure-moment capture
**Required Purchases:** ESTIMATE $300–800 for a suitable variable-speed blower + anemometer if not on hand (a proper wind-tunnel test is a lower-priority upgrade, not required for this stage); vehicle-mockup fixture materials ESTIMATE $100–200
**Required Budget:** ESTIMATE $400–1,000
**Expected Duration:** 1 week (rig build + test all 4 units + document)
**Dependencies:** WP-02 (units available, at least 1 unit per tier undamaged from teardown — note: this requires reserving one unit from disassembly, or reassembling a torn-down unit; flag this coordination need explicitly against WP-02's plan, since WP-02 disassembles all 4 — **recommend purchasing a 5th unit or explicitly reserving one budget-tier unit from full teardown for this test**, correcting a sequencing gap in the original plan)
**Success Criteria:** Documented failure wind-speed and failure-subsystem for all tested units, compared against marketed claims
**Exit Criteria:** Root-cause hypothesis from WP-04 confirmed, contradicted, or refined with real speed/subsystem data
**Evidence Required:** Video of failure moment (all units), logged failure wind speed, post-failure inspection photos
**Risks:** Rig airspeed uniformity may not perfectly replicate real-world gusting vs. steady wind — document this limitation rather than overstating rig-test precision; risk of damaging the reserved test unit before data is captured (mitigate with camera coverage from first fan activation)
**Deliverables:** Wind test report (failure speed + subsystem per unit), failure-moment video library

### Execution Detail
**Objectives:** Generate the single most decision-relevant dataset in the entire sprint — real, induced failure data on the highest-ranked Stage 1 unknown.
**Step-by-step execution:**
1. Build/mount test fixture simulating vehicle roofline dimensions.
2. Calibrate blower against anemometer at the test-article location (not just at the fan outlet — airspeed drops with distance/spread).
3. Mount Unit (reserved/undamaged) per its actual instructions (straps tensioned as instructed, not deliberately under-tensioned — the test should represent a competent, instruction-following user, since the goal is to test the architecture, not user error).
4. Ramp wind speed in defined steps (e.g., 5mph increments), holding 60 seconds at each step, camera rolling continuously.
5. Log the speed and subsystem at first visible failure (fabric separation, joint deformation, frame collapse — whichever occurs first).
6. Repeat for each of the 4 tiers (or reserved units).
7. Repeat once more on the same unit if it survives without damage, this time deliberately under-tensioned by ~20%, to test sensitivity to the exact user-error mode flagged in Stage 1 — this isolates "architecture problem" from "user-tensioning-sensitivity problem."
**Required tools & templates:** Wind Test Log (columns: Unit ID, Speed Step, Time Held, Observation, Failure Y/N, Failure Subsystem, Video Timestamp).
**Checklist:**
- [ ] Fixture built and calibrated
- [ ] Correctly-tensioned test run completed per unit
- [ ] Under-tensioned sensitivity run completed per unit
- [ ] Failure moment captured on video for every failure
- [ ] Post-failure inspection photos logged
**Acceptance criteria:** Every tested unit has a logged failure speed and subsystem, or a logged "survived to rig maximum" result with the rig's max speed noted.
**Evidence checklist:** Wind Test Log, failure-moment videos, post-failure photos.
**Common mistakes:** Testing at the fan outlet instead of at the article location (overstates the achieved wind speed); conflating "the marketed safety release worked as designed" with "the product failed" — these are different findings and should be logged separately, since a competitor's intentional wind-release is not the same evidence as an unintentional structural failure.
**Expected outputs:** The core dataset resolving Stage 1's #1-ranked critical unknown.

---

# WP-06 · UV TESTING

**Purpose:** Validate fabric/coating and plastic UV durability under conditions approximating the target climate.
**Business Question:** Will this product survive its intended climate long enough to avoid a warranty-cost crisis?
**Technical Question:** What is the tensile-strength and brittleness change in canopy fabric and structural plastic after realistic UV exposure?
**Owner:** Materials Engineer
**Required Skills:** Accelerated-aging test protocol design, tensile testing, basic statistics for before/after comparison
**Required Equipment:** QUV/xenon-arc accelerated weathering chamber (if accessible via a testing lab) OR a real outdoor exposure rig in a genuinely high-UV location; tensile tester for fabric swatches; Shore hardness/impact test for plastic brittleness
**Required Purchases:** ESTIMATE — **this is the single most likely work package to require outsourcing rather than in-house purchase.** A QUV chamber is a capital equipment item (many thousands of dollars) not justified for a one-time sprint. Recommend: outsource to a third-party materials testing lab for a fixed-scope accelerated weathering test (**ESTIMATE $800–$3,000** for a scoped fabric + plastic UV exposure test package, real quote required — not sourced here) OR build a low-cost outdoor exposure rig (**ESTIMATE $100–300**) with a longer timeline (see Duration below)
**Required Budget:** ESTIMATE $800–3,000 (lab outsource) or $100–300 + extended time (DIY outdoor rig)
**Expected Duration:** 2–3 weeks (outsourced accelerated test) or 6–10 weeks (DIY outdoor exposure, since it isn't accelerated — this is a real tradeoff between speed and cost that should be a conscious PMO decision, not a default)
**Dependencies:** WP-02 (fabric/plastic samples available from teardown)
**Success Criteria:** Before/after tensile strength (fabric) and brittleness (plastic) data for all 4 units' materials
**Exit Criteria:** Degradation rate established, compared against an estimated real-world exposure timeline for the target climate
**Evidence Required:** Lab report or DIY test log with before/after measurements, sample photos
**Risks:** DIY outdoor rig location may not represent actual Gulf UV intensity if run elsewhere — **this only produces valid evidence if physically located in or closely matching the target climate; if the sprint is being run outside the target region, outsourcing to a lab that can specify UV dosage equivalent to Gulf conditions is the only valid option, not the DIY rig**
**Deliverables:** UV degradation report per unit's fabric/plastic

### Execution Detail
**Objectives:** Replace Stage 1's "plausible, untested" UV durability assumption with real before/after material data.
**Step-by-step execution:**
1. Decide outsource-vs-DIY based on sprint location relative to target climate (see Risk above) — this decision should be made explicitly by the PMO, not defaulted.
2. Cut standardized fabric swatches and plastic coupons from each of the 4 units (from teardown scrap, not functional components needed elsewhere).
3. Baseline-test a control swatch/coupon from each unit (unexposed) for tensile strength / brittleness.
4. Expose test swatches per the chosen protocol (accelerated chamber dosage or real-time outdoor exposure).
5. Re-test post-exposure, compare against baseline.
6. Extrapolate degradation rate against an estimated real climate exposure timeline (requires sourcing actual target-region UV index / peak surface temperature data — UNKNOWN, must be obtained, e.g., from regional meteorological data, before this extrapolation step).
**Required tools & templates:** UV Test Log (columns: Unit ID, Sample Type, Baseline Value, Exposure Duration/Dosage, Post-Exposure Value, % Change).
**Checklist:**
- [ ] Outsource vs. DIY decision made and documented with rationale
- [ ] Baseline (unexposed) samples tested
- [ ] Exposure protocol executed
- [ ] Post-exposure samples tested
- [ ] Real target-climate UV/temperature data sourced for extrapolation
**Acceptance criteria:** Before/after data exists for both fabric and plastic from all 4 units; extrapolation is tied to real climate data, not assumed.
**Evidence checklist:** UV Test Log, lab report (if outsourced), sample photos.
**Common mistakes:** Running a DIY exposure test somewhere that doesn't represent Gulf UV intensity and presenting the result as climate-representative anyway; skipping the baseline test (post-exposure data is meaningless without a same-material, same-batch baseline).
**Expected outputs:** Material degradation data feeding warranty-cost modeling (WP-12) and, later, materials selection at the architecture stage.

---

# WP-07 · HEAT TESTING

**Purpose:** Validate plastic/hardware performance at real parked-vehicle surface temperatures in target climate.
**Business Question:** Same as WP-06 — warranty/failure risk under real conditions.
**Technical Question:** Do structural plastic components (hub, joints) soften, warp, or become brittle at realistic peak temperatures?
**Owner:** Materials Engineer
**Required Skills:** Oven-soak test protocol, dimensional/hardness measurement before and after thermal cycling
**Required Equipment:** Lab oven or environmental chamber capable of sustained target temperature; digital thermometer/IR gun for calibration verification
**Required Purchases:** ESTIMATE $150–400 if using a basic lab/kitchen-grade oven with a calibrated thermometer (adequate for a directional test, not a certified one); outsource to a materials lab if a certified result is required (**ESTIMATE $500–1,500**, real quote required)
**Required Budget:** ESTIMATE $150–1,500 depending on outsource decision
**Expected Duration:** 1 week (once target temperature is sourced — see Dependencies)
**Dependencies:** **Real target-climate parked-vehicle surface temperature data must be sourced first — this is currently UNKNOWN and blocks setting a valid test temperature.** Recommend a short data-gathering step (regional meteorological/automotive-industry published data on peak parked-vehicle roof/dashboard surface temps in Gulf summer) before this work package's physical testing begins.
**Success Criteria:** Structural plastic components tested at real target temperature (not an assumed/generic number) for softening, warping, dimensional change
**Exit Criteria:** Pass/fail or degradation-rate data at the real target temperature
**Evidence Required:** Before/after dimensional and hardness measurements, photos of any visible deformation
**Risks:** Testing at a wrong (too low) assumed temperature and getting a false-pass result — this is the most consequential possible error in this work package, since it would let a genuine climate-failure risk through undetected
**Deliverables:** Heat resistance report for structural plastic components

### Execution Detail
**Objectives:** Close the "assumed number" gap explicitly flagged in Stage 1 before generating any test data.
**Step-by-step execution:**
1. Source real peak parked-vehicle surface temperature data for the specific target GCC city/region (not a generic "hot climate" number) — treat this as its own micro-task with its own evidence requirement, not a guess.
2. Set oven/chamber to the sourced temperature (plus a safety margin, e.g., +10-15%, to account for dark-colored vehicle surfaces or direct sun exposure beyond ambient shade readings).
3. Soak structural plastic components (hub, joints) from all 4 units for a defined duration (e.g., 4-hour soak, representing a worst-case parked day).
4. Measure dimensional change, hardness change, and visually inspect for warping/cracking before and after.
5. Repeat with a thermal cycling protocol (heat soak → cool → repeat, e.g., 5 cycles) to test fatigue rather than single-exposure tolerance, since real-world use is cyclic (daily heat/cool), not a one-time event.
**Required tools & templates:** Heat Test Log (columns: Unit ID, Component, Baseline Dimension/Hardness, Test Temp, Soak Duration, Cycles, Post-Test Dimension/Hardness, Visible Deformation Y/N).
**Checklist:**
- [ ] Real target-climate temperature sourced and documented
- [ ] Baseline measurements taken
- [ ] Single heat-soak test completed
- [ ] Cyclic thermal test completed
- [ ] Post-test measurements and photos logged
**Acceptance criteria:** Test temperature is traceable to a real sourced data point, not assumed; both single-soak and cyclic data exist.
**Evidence checklist:** Heat Test Log, before/after photos, temperature data source citation.
**Common mistakes:** Using a generic "hot climate = 50°C" assumption instead of sourcing the actual target-region figure (which may be materially higher for a dark parked-vehicle surface specifically, as opposed to shaded ambient air temperature).
**Expected outputs:** Heat durability data feeding materials selection and warranty-cost modeling (WP-12).

---

# WP-08 · MANUFACTURING RFQs

**Purpose:** Replace Stage 1's cost/tooling ESTIMATEs with real supplier quotes.
**Business Question:** What does this product actually cost to build, and does local manufacturing make financial sense?
**Technical Question:** Which BOM items require custom tooling vs. off-the-shelf sourcing, confirmed by real supplier response (not visual inference)?
**Owner:** Manufacturing Engineer / DFM Specialist
**Required Skills:** RFQ drafting, supplier communication, quote comparison/normalization
**Required Equipment:** None (communication/documentation task)
**Required Purchases:** None directly; may require sample shipping costs to suppliers for accurate quoting (ESTIMATE $50–200)
**Required Budget:** ESTIMATE $50–200 (shipping) + internal labor
**Expected Duration:** 3–4 weeks (RFQ turnaround from suppliers is typically the bottleneck, not internal drafting time — build this into the critical path, it is not a fast step)
**Dependencies:** WP-03 (BOM Analysis) complete — RFQs cannot be accurately scoped without the confirmed BOM
**Success Criteria:** ≥2 quotes obtained per major BOM category (frame/tube, molded plastic, fabric/coating, hardware) from real candidate suppliers, including at least local (target-country) candidates where they exist
**Exit Criteria:** Cost table with real quoted ranges replacing Stage 1's ESTIMATE, and an explicit local-vs-import cost comparison per category
**Evidence Required:** Written quotes (email/PDF), supplier capability confirmation
**Risks:** Suppliers unwilling to quote without a firm volume commitment (this is common and expected — Stage 1 already flagged target volume as an unresolved PMO decision; RFQs may need to be sent as a *range* of volumes to get workable quote bands rather than a single number)
**Deliverables:** RFQ package sent, quote comparison table, local-vs-import cost/lead-time comparison

### Execution Detail
**Objectives:** Ground every cost assumption in a real market response, and specifically test whether local manufacturing is financially viable at all.
**Step-by-step execution:**
1. From the WP-03 BOM, group components into RFQ categories: aluminum tube/frame fabrication, molded plastic (if custom tooling path retained), coated technical fabric + sewing, hardware/webbing (commodity — may not need a formal RFQ, just price confirmation).
2. Draft RFQ documents per category including confirmed specs from teardown (dimensions, material spec, tolerance expectations where knowable).
3. Send to a volume *range* (e.g., 500 / 5,000 / 50,000 units) rather than a single number, since target volume remains an open PMO decision — this produces a usable cost curve instead of blocking entirely on an undecided number.
4. Send in parallel to: (a) candidate local (target-country) suppliers, (b) Chinese suppliers matching the manufacturing cluster identified in Stage 1 (Shaoxing/Guangdong umbrella-industry cluster), for direct comparison.
5. Normalize returned quotes into a single comparison table (currency, Incoterm, MOQ, lead time all need to be normalized — raw quotes are rarely apples-to-apples).
**Required tools & templates:** RFQ Template (spec sheet + volume tiers + requested quote format); Quote Comparison Table (columns: Supplier, Location, Category, Volume Tier, Unit Price, MOQ, Lead Time, Incoterm).
**Checklist:**
- [ ] BOM categories defined from WP-03
- [ ] RFQ documents drafted per category
- [ ] Sent to ≥2 local candidates per category (or confirmed none exist)
- [ ] Sent to ≥2 China-based candidates per category
- [ ] Quotes normalized into comparison table
**Acceptance criteria:** At minimum, confirmed evidence of local supplier capability (or its absence) per category — this is the single output most directly needed for the Stage 1 "local manufacture vs. assembly-only" open question.
**Evidence checklist:** RFQ documents sent, quotes received, comparison table.
**Common mistakes:** Comparing quotes without normalizing Incoterms (FOB vs. landed cost can differ significantly) or MOQ (a lower unit price at 50,000 units is not comparable to a quote at 500 units).
**Expected outputs:** Real cost data replacing Stage 1 estimates; explicit local-manufacturing viability finding.

---

# WP-09 · SUPPLIER VALIDATION

**Purpose:** Confirm that quoting suppliers from WP-08 can actually deliver at the claimed quality/spec, not just at the claimed price.
**Business Question:** Is the lowest-cost quote actually usable, or does it carry hidden quality risk?
**Technical Question:** Can the candidate supplier physically produce the specified material/tolerance/finish?
**Owner:** Supply Chain Engineer (with Quality Engineer support)
**Required Skills:** Supplier auditing (remote or in-person), sample evaluation against spec
**Required Equipment:** Same measurement tools as WP-03/04 (calipers, scale, hardness tester) to evaluate returned samples
**Required Purchases:** Sample costs from candidate suppliers — ESTIMATE $50–300 total across suppliers (many offer free or low-cost samples for genuine RFQs)
**Required Budget:** ESTIMATE $50–300 + travel cost if in-person factory visits are pursued (ESTIMATE not made here — highly dependent on target country and whether China visits are in scope; flag as a PMO decision, not assumed)
**Expected Duration:** 2–3 weeks (concurrent with late stages of WP-08, since sample requests naturally follow initial quotes)
**Dependencies:** WP-08 (quotes and supplier shortlist)
**Success Criteria:** Physical samples received from top 2-3 candidate suppliers per category, evaluated against the WP-03 BOM spec
**Exit Criteria:** A validated (sample-confirmed) shortlist of suppliers per category, not just a quoted shortlist
**Evidence Required:** Sample evaluation log, photos/measurements of samples vs. spec
**Risks:** Sample quality may not represent actual production-line quality (a known industry pattern — "golden sample" vs. real production consistency) — this is a real limitation of sample-based validation and should be disclosed, not treated as fully resolving supplier risk
**Deliverables:** Validated supplier shortlist, sample evaluation report

### Execution Detail
**Objectives:** Close the gap between "supplier says they can do this" and "supplier demonstrably can do this."
**Step-by-step execution:**
1. Request physical samples from the top 2-3 quoting suppliers per BOM category from WP-08.
2. Evaluate each sample against the WP-03 confirmed spec (dimensions, material, finish) using the same measurement tools already on hand.
3. Score each sample against spec (pass/fail per dimension, not just an overall impression).
4. Where feasible, request basic supplier credentials (business registration, any relevant certifications) — depth of this step is a PMO-level decision on how much diligence this sprint warrants versus deferring full supplier audit to a later stage.
**Required tools & templates:** Sample Evaluation Log (columns: Supplier, Category, Spec Parameter, Target Value, Measured Value, Pass/Fail).
**Checklist:**
- [ ] Samples requested from top 2-3 suppliers per category
- [ ] Samples received and measured against spec
- [ ] Pass/fail scoring completed
- [ ] Shortlist updated based on sample results (not quote price alone)
**Acceptance criteria:** Every category has at least one sample-validated supplier candidate, or an explicit finding that none currently meets spec.
**Evidence checklist:** Sample Evaluation Log, sample photos, measurement data.
**Common mistakes:** Selecting a supplier on quoted price alone without sample validation — this is the single most common source of downstream production-quality surprises in import sourcing.
**Expected outputs:** Sample-validated supplier shortlist feeding the eventual sourcing decision (post-architecture phase).

---

# WP-10 · PATENT FTO PREPARATION

**Purpose:** Prepare a properly scoped, cost-controlled freedom-to-operate inquiry, and obtain an initial risk read before committing to a full formal opinion.
**Business Question:** Is patent risk in this category cheap to clear, or expensive enough to materially affect the investment case?
**Technical Question:** Do the specific mechanisms this project intends to use (manual, non-spring, strap-attached) fall inside or outside actively defended patent claims?
**Owner:** Patent Engineer (working with outside counsel)
**Required Skills:** Patent claim reading, scoping an FTO engagement to control cost
**Required Equipment:** None directly (research + legal engagement task)
**Required Purchases:** Phased approach recommended based on real market pricing (FACT — sourced):
- **Phase A — scoped search only:** $1,000–$3,000 (professional patent search with written report, not a full legal opinion) — sufficient to answer "is there a real risk signal here worth paying for a full opinion?"
- **Phase B — full FTO legal opinion** (only if Phase A flags real risk): **$10,000–$30,000+**, industry-typical range for a scoped (not multi-jurisdiction) FTO opinion from patent counsel
**Required Budget:** ESTIMATE $1,000–3,000 committed now (Phase A); $10,000–30,000 contingent/reserved (Phase B, only if triggered)
**Expected Duration:** Phase A: 1–2 weeks. Phase B (if triggered): 3–6 weeks additional.
**Dependencies:** None — can run fully in parallel with all physical testing work packages
**Success Criteria:** Phase A search explicitly addresses: (1) status of US7509967B2 (in force/expired/lapsed), (2) scope of its claims relative to a non-spring manual design, (3) any additional patents/utility models covering wind-release safety mechanisms or strap-attachment systems
**Exit Criteria:** Written Phase A report received; explicit Go/Escalate-to-Phase-B/Clear decision made by PMO based on it
**Evidence Required:** Written search report (Phase A minimum); full FTO opinion (Phase B if triggered)
**Risks:** Skipping straight to "we're probably fine because we're manual" without the actual search is exactly the unvalidated assumption this whole sprint exists to eliminate — this work package should not be deprioritized just because Stage 1's inference was directionally reassuring
**Deliverables:** Phase A search report; Phase B FTO opinion if triggered; explicit PMO risk decision record

### Execution Detail
**Objectives:** Get a real, professionally-sourced risk read at controlled cost before deciding whether the full FTO spend is warranted.
**Step-by-step execution:**
1. Engage a patent search firm or patent agent (not necessarily full counsel yet) for a scoped Phase A search.
2. Provide explicit scope: US7509967B2 status/claims, plus a targeted search for (a) spring/self-erecting umbrella-tent-frame mechanisms, (b) wind-release/safety-detachment mechanisms specific to car canopies, (c) any relevant utility models in the target GCC country or China (where most competitor products originate) if the search firm's coverage allows.
3. Review the Phase A report against the project's actual intended mechanism (manual, non-spring) — this review can be done internally with the Patent Engineer, does not require Phase B spend yet.
4. If Phase A surfaces a credible overlapping claim, escalate to Phase B (full attorney FTO opinion) before any tooling commitment. If Phase A comes back clean or clearly outside scope, document that finding and defer Phase B, revisiting only if the eventual architecture changes materially (e.g., if a spring-assist mechanism is later added).
**Required tools & templates:** FTO Search Scope Brief (defines exactly what's being asked of the search firm — critical for cost control, since undefined scope is the main driver of runaway FTO cost); PMO Decision Record template (Go/Escalate/Clear + rationale).
**Checklist:**
- [ ] Search firm/patent agent engaged
- [ ] Scope brief finalized (prevents scope creep and cost overrun)
- [ ] Phase A report received
- [ ] Internal review against intended mechanism completed
- [ ] PMO decision recorded (proceed clear / escalate to Phase B / hold)
**Acceptance criteria:** A written report exists addressing the specific scope items above — not a generic "patent landscape overview."
**Evidence checklist:** Scope brief, Phase A report, PMO decision record.
**Common mistakes:** Sending an unscoped request to counsel (drives cost toward the high end of the $10-30k+ range unnecessarily); treating Stage 1's desk-research inference as a substitute for this step rather than the reason to prioritize it.
**Expected outputs:** A real, defensible risk position — the single item on the Stage 1 exit gate most likely to be resolved cheaply and quickly if Phase A comes back clean.

---

# WP-11 · CUSTOMER VALIDATION

**Purpose:** Execute the Section 6 user-testing protocol defined in the prior validation plan.
**Business Question:** Can real, unassisted first-time users achieve safe, timely deployment — and is the brief's <10-second target realistic?
**Technical Question:** What specifically causes user error (wrong strap routing, under-tensioning, mis-sequenced steps)?
**Owner:** Product Validation Lead
**Required Skills:** Usability test moderation, structured observation coding, basic participant recruitment
**Required Equipment:** Stopwatch/timer app, video recording setup (consented), the 4 test units (coordinate with WP-05 — units used for wind-destruction testing cannot also be used here; **recommend using a second budget/mid-tier set, or sequencing this work package before WP-05's destructive test on the same units**, correcting another sequencing dependency the original plan did not make explicit)
**Required Purchases:** Participant incentives — ESTIMATE $20–50 per participant × 12–16 participants = **$240–800**
**Required Budget:** ESTIMATE $240–800 (incentives) + recruitment cost if using a panel service (ESTIMATE $200–600, real quote needed)
**Expected Duration:** 2 weeks (1 week recruitment, 1 week testing sessions — sessions can run in parallel across multiple participants/day)
**Dependencies:** WP-01 (units available); explicit coordination with WP-05 on which physical units are used for destructive vs. non-destructive testing
**Success Criteria:** All 12-16 participants complete the protocol across all 4 unit types (or as many as sequencing allows), full data set logged
**Exit Criteria:** Timing distribution, error taxonomy frequency, and satisfaction data available for the brief's <10-second target to be evaluated against real evidence
**Evidence Required:** Timing logs, video recordings (consented), error coding sheets, satisfaction scores
**Risks:** Small sample size (12-16) gives directional, not statistically definitive, results — this should be stated plainly in the findings, not overstated as conclusive; participant self-consciousness under video recording may not represent true unassisted home use
**Deliverables:** User testing report (timing, errors, satisfaction), video library, error taxonomy frequency table

### Execution Detail
**Objectives:** Generate real behavioral evidence against the brief's own <10-second requirement and against the wind-safety-tensioning tradeoff flagged in Stage 1.
**Step-by-step execution:**
1. Recruit 12-16 participants per the Stage 1 Section 6 spec (balanced gender, range of heights, mix of first-time/experienced, range of vehicle sizes if feasible via a parking-lot test location).
2. Define the error taxonomy in advance (e.g., wrong strap routing, insufficient tension, frame not fully locked, wrong panel orientation) — this must exist before testing begins, not be improvised during sessions.
3. Randomize unit-testing order per participant across the 4 units to control for learning effects.
4. For each participant/unit pair: baseline instructions given (matching what a real customer would receive, e.g., an instruction sheet, not verbal coaching), then time from "package opened" to "fully deployed and secured" (secured = tensioned, not just unfolded).
5. Observer codes errors/confusion points in real time using the pre-defined taxonomy; think-aloud audio recorded.
6. Post-task Likert-scale effort and satisfaction ratings collected.
7. Repeat for closing time.
**Required tools & templates:** Participant Consent Form; Session Protocol Script (ensures every participant gets identical instructions); Error Coding Sheet (pre-defined taxonomy); Post-Task Survey (Likert scale + open comment).
**Checklist:**
- [ ] Error taxonomy defined before first session
- [ ] 12-16 participants recruited, demographics logged
- [ ] Consent obtained
- [ ] Randomized unit order per participant
- [ ] Timing + error + survey data captured for every session
**Acceptance criteria:** Complete data set across all participants; no session run without the taxonomy already defined (retrofitting coding after the fact degrades data quality).
**Evidence checklist:** Timing logs, video library, Error Coding Sheets, surveys.
**Common mistakes:** Coaching participants past their confusion points (defeats the purpose of first-time-user testing); comparing timing data across units tested in different orders without accounting for the learning effect (this is exactly what randomization is meant to prevent — don't skip it to save time).
**Expected outputs:** Real timing/error/satisfaction data resolving the Stage 1 <10-second assumption.

---

# WP-12 · TARGET COST VALIDATION

**Purpose:** Consolidate WP-03, WP-08, WP-09, WP-06, and WP-07 outputs into a real (not estimated) landed cost and warranty-cost model.
**Business Question:** Does the business case still work once real numbers replace Stage 1's estimates?
**Technical Question:** None directly — this is a synthesis work package.
**Owner:** Cost Engineer
**Required Skills:** Cost modeling, landed-cost calculation (duties, freight, Incoterms), basic warranty-cost/claim-rate modeling
**Required Equipment:** Spreadsheet modeling tools
**Required Purchases:** None
**Required Budget:** Internal labor only
**Expected Duration:** 1 week (synthesis step, sequenced after WP-03/06/07/08/09 deliver their data)
**Dependencies:** WP-03, WP-06, WP-07, WP-08, WP-09 all complete or substantially complete — **this is the last work package to close and sits on the critical path's tail end**
**Success Criteria:** A real landed-cost range (replacing Stage 1's $20-40 FOB estimate) and a warranty-cost range (derived from WP-05/06/07 failure-rate data, not assumed) exist
**Exit Criteria:** Business case in the original Stage 1 report is explicitly reconfirmed, revised, or invalidated based on real numbers
**Evidence Required:** Consolidated cost model with every input traceable to a specific upstream work package's evidence
**Risks:** Pressure to plug in optimistic numbers to keep the business case alive — the Cost Engineer's role here is explicitly to resist that and report the real number, even if unfavorable
**Deliverables:** Final validated cost model, explicit comparison against Stage 1's original estimate, updated business case recommendation

### Execution Detail
**Objectives:** Give the PMO a real, defensible number instead of the Stage 1 placeholder — the single output the eventual GO/NO-GO decision most depends on.
**Step-by-step execution:**
1. Pull confirmed component costs from WP-08/09 (quoted + sample-validated).
2. Add packaging/shipping cost using the confirmed dimensions/weight from WP-02 teardown.
3. Add assembly labor cost using WP-02's reassembly-time data × a real target-market labor rate (source this rate — it is currently unsourced and location-dependent).
4. Model tooling cost (if custom tooling path retained) as an amortized per-unit cost across the volume range tested in WP-08's RFQs.
5. Model warranty cost using WP-05's wind-failure-rate data and WP-06/07's material degradation data, applied against an assumed claim/return rate (state the assumption explicitly — this is the one place in this work package where a genuine assumption, not a measured number, is unavoidable, and it must be labeled as such).
6. Compare the resulting total landed + warranty-adjusted cost against the Stage 1 retail price-band data ($45-400 across tiers) to determine viable margin.
**Required tools & templates:** Consolidated Cost Model (spreadsheet, every cell tagged with its source work package).
**Checklist:**
- [ ] Component cost pulled from WP-08/09
- [ ] Packaging/shipping cost calculated from WP-02 data
- [ ] Labor rate sourced (not assumed) for target location
- [ ] Tooling cost amortized across a real volume range
- [ ] Warranty cost modeled from WP-05/06/07 data with explicit claim-rate assumption stated
- [ ] Final model compared against Stage 1 retail price bands
**Acceptance criteria:** Every input traces to a specific upstream work package; the one unavoidable assumption (claim rate) is explicitly flagged, not buried.
**Evidence checklist:** Consolidated Cost Model, source traceability notes.
**Common mistakes:** Silently reverting to Stage 1's placeholder numbers for any input that came back unfavorable from real testing — this defeats the entire purpose of the sprint.
**Expected outputs:** The final, real business-case number the PMO Investment Committee will actually use for the Stage 2 gate decision.

---

# MASTER VALIDATION SCHEDULE

## Execution Order & Critical Path

```
Week 1-2:   WP-01 (Purchase)  ─────────────────────┐
                                                      │
Week 1-2:   WP-10 Phase A (Patent search) ── PARALLEL, independent of everything else
                                                      │
Week 2-4:   WP-02 (Teardown) ◄───────────────────────┘
                │
                ├──► WP-03 (BOM Analysis)      Week 4-5
                │         │
                │         └──► WP-08 (RFQs)     Week 5-8   ◄── longest single dependency chain
                │                   │
                │                   └──► WP-09 (Supplier Validation)   Week 8-10
                │
                ├──► WP-04 (Failure Analysis)   Week 3-4 (concurrent with teardown)
                │         │
                │         └──► WP-05 (Wind Testing)   Week 4-5   ◄── CRITICAL: resolves #1-ranked unknown
                │
                ├──► WP-06 (UV Testing)         Week 4-13 (wide range: outsourced=fast, DIY=slow — PMO decides)
                │
                └──► WP-07 (Heat Testing)       Week 4-5 (blocked until target temp is sourced — do in Week 1-2, parallel)

Week 1-3:   WP-11 (Customer Validation) ── needs units from WP-01; sequence BEFORE WP-05 destroys test units,
                                             OR use a separate unit set — flagged coordination issue

Week 10-11: WP-12 (Target Cost Validation) ── LAST, depends on WP-03/06/07/08/09 all closing first
```

**Critical path (longest dependency chain): WP-01 → WP-02 → WP-03 → WP-08 → WP-09 → WP-12 ≈ 10–11 weeks.**

**Parallel activities (do not sit on critical path, run concurrently):** WP-10 Phase A (patent search — start immediately, fully independent), WP-11 (customer validation — needs only WP-01), WP-04/WP-05 (failure analysis + wind testing — needs only WP-02, resolves faster than the RFQ chain), WP-07 (heat testing — blocked only on sourcing a real temperature figure, which should happen in week 1-2 as its own micro-task, not wait for the rest of the sequence).

**Corrected sequencing issues identified while building this schedule (not present in the original Stage 1 plan):**
1. WP-02 disassembles all 4 purchased units, but WP-05 (wind testing) and WP-11 (user testing) both need functional, undamaged units. **The original plan under-specified this — recommend purchasing 1-2 additional units specifically reserved for destructive/user testing, rather than assuming the teardown units can serve double duty.** This adds an ESTIMATE $150-400 to WP-01's budget, not previously accounted for.
2. WP-06 (UV testing) has by far the widest duration range (2-13 weeks) depending on the outsource-vs-DIY decision, and currently sits on a path that could become the real critical path if DIY is chosen without realizing its schedule impact — **this decision should be made explicitly in Week 1, not defaulted into by cost-consciousness later.**

## Budget Summary (all figures ESTIMATE; ranges reflect real sourced pricing where available — see WP-10 for the one figure with strong external sourcing)

| Work Package | Low Estimate | High Estimate |
|---|---|---|
| WP-01 Competitor Purchase | $600 | $1,100 |
| WP-02 Teardown (equipment) | $150 | $300 |
| WP-03 BOM Analysis | $250 | $650 |
| WP-04 Failure Analysis | $100 | $250 |
| WP-05 Wind Testing | $400 | $1,000 |
| WP-06 UV Testing | $100 | $3,000 |
| WP-07 Heat Testing | $150 | $1,500 |
| WP-08 Manufacturing RFQs | $50 | $200 |
| WP-09 Supplier Validation | $50 | $300 |
| WP-10 Patent FTO Prep (Phase A only, committed) | $1,000 | $3,000 |
| WP-10 Phase B (contingent, only if triggered) | $10,000 | $30,000+ |
| WP-11 Customer Validation | $440 | $1,400 |
| WP-12 Target Cost Validation | $0 | $0 |
| Additional reserved test units (correction #1 above) | $150 | $400 |
| **TOTAL (committed, excluding Phase B)** | **~$3,440** | **~$12,100** |
| **TOTAL (if Phase B patent opinion triggered)** | **~$13,440** | **~$42,100+** |

**This is a materially wider and more realistic range than the prior report's unsourced estimate**, primarily because the patent FTO cost is now grounded in real market pricing rather than guessed, and because the sequencing correction above adds a previously-missed cost item.

## Risk Register

| Risk | Likelihood | Impact | Mitigation | Owner |
|---|---|---|---|---|
| WP-06 UV testing becomes the schedule bottleneck if DIY route chosen without realizing the time cost | Moderate | High (delays entire sprint close) | Force an explicit Week-1 decision, don't default | PMO Director |
| WP-05/WP-11 unit-availability conflict with WP-02 teardown | High (identified above, not previously flagged) | Moderate | Purchase 1-2 reserved units | Supply Chain Engineer |
| WP-10 Phase A surfaces real patent risk, triggering expensive Phase B | Unknown (genuinely can't be assessed pre-search) | High (could add $10-30k+ and 4-6 weeks) | Budget contingently, don't assume clean result | Patent Engineer / PMO |
| WP-08 suppliers won't quote without firm volume | Moderate-High | Moderate (produces a cost curve instead of a number, still usable) | Request quotes across a volume range, not a single figure | Manufacturing Engineer |
| WP-07 heat test runs on an assumed (not sourced) temperature | Moderate if not caught | High (false-pass risk) | Explicit sourcing sub-task before physical test begins | Materials Engineer |
| Small user-testing sample (WP-11) over-interpreted as statistically conclusive | Moderate | Moderate (could mislead architecture decisions later) | State sample-size limitation explicitly in the final report | Product Validation Lead |
| GCC market demand (Stage 1's other Critical/High unknown) is **not addressed by any work package in this set** | Certain — this is a scope gap, not a risk to mitigate within these 12 packages | High | This sprint as scoped validates the *technical/mechanical/IP* unknowns; **GCC market demand and target production volume remain outside this work package set and require a separate, PMO-owned workstream** — flagged explicitly so it is not mistaken for covered | PMO Director |

## Decision Gates

**Gate A (Week 2):** WP-06 outsource-vs-DIY decision made; WP-07 target temperature sourced; reserved test units purchased (schedule-correction items). *Failure to close Gate A risks the entire schedule.*

**Gate B (Week 5):** WP-05 wind test results in hand — PMO reviews whether the #1-ranked Stage 1 unknown (wind-detachment root cause) is resolved. *This is the most decision-relevant gate in the sprint; a clear result here should meaningfully shift confidence one way or the other.*

**Gate C (Week 8-9):** WP-10 Phase A patent report in hand — PMO makes the explicit Go/Escalate-to-Phase-B/Clear call.

**Gate D (Week 10-11):** WP-12 final cost model complete — full sprint synthesis, ready for the actual PMO Investment Committee review (the review this document's predecessor correctly refused to fabricate).

**Final note to the PMO:** this work package set closes the *technical, mechanical, materials, manufacturing, and patent* unknowns from the Stage 1 exit gate. It does **not** close GCC market demand or produce a target production volume — both remain open, PMO-level decisions/workstreams that must run alongside this sprint, not be assumed resolved by it. Do not treat a clean pass on all 12 work packages above as a full Stage 1 exit-gate pass without those two items also closing.
