# Chapter 4 — Facility and Line Design

> 🛈 **Draft status:** study and engineering-planning content, not an approved work instruction. Sequences and values are inputs to a product-specific site WI, written from the supplier's current instructions and approved on site (Chapter 0).

This chapter covers the physical line for the **aqueous** processes: hot alkaline black oxide (Class 1), mid-temperature black oxide and the aqueous stainless processes (Classes 2 and 4). The equipment for steam blackening, for gas nitrocarburizing with post-oxidation (Class 5), and for molten-salt processes (Class 3, nitre bluing) is specific to those processes. It is covered in Chapters 10, 11, 8 and 12. The laboratory and test equipment in 4.10 serves all of them.

> ℹ **NOTE — Suppliers disagree on equipment details.** Several equipment rules below differ between chemistry suppliers and MIL-HDBK-205A. Tank material is the most important example (4.3.2). Where sources disagree, both positions are given and named. The governing rule for a given line is the written instruction of the supplier whose chemistry is used, because MIL-DTL-13924F requires processing "in accordance with the coating manufacturer's recommendations" [SPEC: MIL-DTL-13924F §3.3].

## 4.1 Planning the Line

Before drawing a layout, define these inputs and record them in a design basis document:

| Input | Questions to answer | Why it matters |
|---|---|---|
| Part mix | Largest part (length, mass); smallest part; shapes (blind holes, tubes, assemblies); alloys and hardness | Tank size, racks vs barrels, process classes needed, HE controls |
| Throughput | kg/h or parts/shift; batches per hour; working hours | Tank volume, heat input, number of tanks (e.g. two blackening tanks) |
| Processes | Class 1 only? Stainless (2/4)? Mid-temperature? | Number of process tanks; segregation; chemistry purchase |
| Specifications | MIL-DTL-13924F, AMS2485M, ISO 11408, DIN 50938, customer specs | Test equipment; records; HE bake oven; accreditation needs |
| Utilities | Gas, electricity, water quality, compressed air, drains | Heating choice, rinse design, wastewater treatment |
| Environmental permits | Discharge limits for pH, metals, nitrite; air permits | Rinse design, waste treatment, exhaust scrubbing |
| Space | Floor area, height for hoists, floor drainage, separation from other processes | Layout; spill containment |

> ✍ **AUTHOR'S NOTE — GOOD PRACTICE.** Size the line for the part you will hate most: the longest, heaviest or most awkward part you expect to process in the next five years. It sets tank length and depth, hoist capacity, freeboard (4.3.1) and heat input. Under-sized tanks force operators to process parts partly submerged or in overloaded baskets — both produce rejects.

## 4.2 Line Layout and Process Flow

### 4.2.1 Master process sequence (Class 1) — planning outline

TAB-04-01 is the **single master sequence** for a Class 1 line in this handbook. FIG-04-01, FIG-04-02, FIG-09-01, the sampling points in Chapter 14 and the traveller (FORM-07) are drawn from it. It is a planning outline assembled from MIL-DTL-13924F, MIL-HDBK-205A and supplier literature; the site work instruction follows the instructions of the one product actually used (Chapter 0 §0.1.1).

The sequence has two branches after the rinse. **Branch A** applies to parts below 39 HRC. **Branch B** applies to steel parts surface- or through-hardened to 39 HRC and above, which need hydrogen-embrittlement relief [SPEC: MIL-DTL-13924F §3.10 *(text-verified)*].

**TAB-04-01 — Master Class 1 process sequence with HE branch**

| Step | Operation | Branch | Surface state at exit | Source |
|---|---|---|---|---|
| 0 | Incoming inspection; stress relief before cleaning if required | Both | As received | Ch 5; [SPEC: MIL-DTL-13924F §3.2] |
| 1 | Alkaline soak clean (or electro-clean) per cleaner TDS (e.g., 66–71 °C, 5–15 min) | Both | Wet, alkaline | [SUPPLIER: Du-Lite; Hubbard-Hall] |
| 2 | Rinse | Both | Wet | [SUPPLIER: Du-Lite; Hubbard-Hall] |
| 3 | *Optional:* acid descale/pickle, then rinse | Both | Wet | [LIT: MIL-HDBK-205A §2.1.7]; [SUPPLIER: Hubbard-Hall] |
| 4 | Black oxide, rolling boil, 141–152 °C (285–305 °F) per class/supplier | Both | Wet, coated | [SPEC: MIL-DTL-13924F Table I] |
| 5 | Cold rinse, fast transfer; *optional* second rinse or mist spray | Both | Wet, coated | [SPEC: MIL-DTL-13924F §3.4.1, §6.3.5] |
| 6A | Non-chromated sealer per the sealer manufacturer | A | As sealer TDS | [SPEC: MIL-DTL-13924F §3.4.2] |
| 6B | **Dry** (blow out cavities) | B | Dry, unoiled | [LIT: MIL-HDBK-205A §5.3.2.5] |
| 7 | **Sampling point:** pull samples (or test parts) for smut and oxalic-acid tests **before any preservative** | Both | Dry, no preservative | [SPEC: MIL-DTL-13924F §4.4.1–4.4.2]; Ch 14 |
| 8B | HE relief bake per the invoked bake specification (e.g., AMS2759/9), started within its time limit | B | Dry, unoiled | [SPEC: MIL-DTL-13924F §3.10, §4.4.4] |
| 9B | Non-chromated sealer — **position relative to the bake is open** (see NOTE) | B | As sealer TDS | [SPEC: MIL-DTL-13924F §3.4.2]; E41 |
| 10 | Supplementary preservative on clean, dry parts, immediately after the final processing stage or the HE bake | Both | Oiled | [SPEC: MIL-DTL-13924F §3.11] |
| 11 | Final inspection, records, packing | Both | Oiled | Ch 14 |

> ℹ **NOTE — Sealer and preservative are different things.** A *sealer* is a process step required for Class 1 by §3.4.2; a *supplementary preservative* (oil, wax; e.g., MIL-PRF-16173) is the protective film of §3.11. Some water-displacing products are sold as both. MIL-DTL-13924F places the HE bake after the final water rinse and before the preservative; it does **not** say where a Class 1 sealer goes on a part that must be baked. No oiled or sealed part goes into an HE oven unless the sealer manufacturer confirms the product tolerates the bake cycle and the customer accepts the sequence (open question E41).

> ⚡ **CAUTION — Line layout for Branch B.** Because the bake comes before the preservative, a line that handles hardened parts needs a drying station and access to the oven **before** the oil tank, or parts leave the line dry and come back for oiling.

[FIG-04-01] Plan view of a straight-line manual Class 1 line drawn from TAB-04-01: cleaner → rinse → (acid pickle → rinse) → black oxide tank → cold rinse → (mist/second rinse) → **branch point**. Branch A continues to sealer → preservative tank → drip station. Branch B goes to a dry station → sampling bench → HE bake oven → (sealer, if approved) → preservative tank. Show overhead hoist rail, exhaust hoods on heated and acid tanks, spill bund around the whole line, operator walkway on the front side, and water feed on the back wall of the black oxide tank.
<small>AI prompt: "Top-down plan view technical drawing of an industrial black oxide finishing line. Straight row of rectangular tanks left to right labelled: 'Alkaline cleaner', 'Rinse', 'Acid pickle (optional)', 'Rinse', 'Black oxide (boiling)', 'Cold rinse', 'Mist / 2nd rinse'. After the last rinse the flow splits: upper path 'A: < 39 HRC' to 'Sealer' then 'Preservative' then 'Drip'; lower path 'B: ≥ 39 HRC' to 'Dry station' then 'Sampling bench' then 'HE bake oven' then back up to 'Preservative'. Overhead monorail hoist line above the tanks, exhaust hood symbols on cleaner, acid and black oxide tanks, dashed bund line labelled 'spill containment', operator walkway along the front edge. Clean CAD-style line drawing, white background, sans-serif labels."</small>

[FIG-04-02] Process flow diagram (vertical) drawn from TAB-04-01, with decision points: "Scale/rust present?" → pickle; "Part ≥ 39 HRC?" → Branch B (dry → sample → HE bake → preservative); else Branch A (sealer → sample → preservative).
<small>AI prompt: "Vertical process flowchart for black oxide Class 1, rounded rectangles for steps and diamonds for decisions. Steps: 'Incoming inspection', 'Stress relief (if required)', 'Alkaline clean', 'Rinse', diamond 'Scale or rust?' yes→'Inhibited acid pickle'→'Rinse', 'Water-break check', 'Black oxide, rolling boil', 'Cold rinse (fast transfer)', diamond 'Part ≥39 HRC?'. 'No' branch: 'Sealer' → 'Pull test samples (no preservative)' → 'Preservative'. 'Yes' branch: 'Dry' → 'Pull test samples (no preservative)' → 'HE relief bake' → 'Sealer? (only if approved — E41)' → 'Preservative'. Both branches join at 'Final inspection & tests' → 'Pack & certify'. Clean flat style, white background, sans-serif."</small>

### 4.2.2 Layout principles

1. **Straight-through flow.** Parts move in one direction from dirty to clean. Clean parts never pass back over the cleaner or pickle.
2. **Acid separated from caustic.** Acid pickle tanks are placed away from the black oxide tank, with rinses between, and are separately exhausted. Acid drag-in into a hot caustic bath causes violent reactions; caustic drag-in into the pickle neutralizes it [PRACTICE — to confirm].
3. **Short transfer to rinse.** The rinse tank must be immediately next to the black oxide tank. Long transfer times cause red and splotchy finishes [SUPPLIER: Hubbard-Hall white paper; Hubbard-Hall TDS].
4. **Black oxide tank away from walkways and doors.** Only the operator should be near an operating bath [LIT: MIL-HDBK-205A §5.1.3].
5. **Oil tank away from heat sources and ignition.** Solvent-cutback preservatives (MIL-PRF-16173) are flammable (Chapter 15).
6. **Bunded area.** The whole line sits inside a curb or tray that can hold the contents of the largest tank (4.3.4).

## 4.3 Tanks

### 4.3.1 Size and freeboard

Calculate the working volume from the largest load plus clearance on all sides. Parts must hang in the middle of the solution, never resting on the tank bottom, where sludge collects [SUPPLIER: Du-Lite].

| Rule | Value | Source |
|---|---|---|
| Solution level below tank top (freeboard) | About 15 cm (6 in) | [LIT: MIL-HDBK-205A §5.3.2.1]; [SUPPLIER: Hubbard-Hall TDS] |
| Freeboard (small tanks) | 7.5–15 cm (3–6 in) | [SUPPLIER: Du-Lite] |
| Extra freeboard for long parts in deep tanks | Increase; boiling and displacement are greater | [LIT: MIL-HDBK-205A §5.3.2.2.3] |
| Load density, optimum | ≈ 0.12 kg of work per litre (1 lb/gal), including baskets/racks | [SUPPLIER: Hubbard-Hall TDS] |
| Load density, maximum | ≈ 0.24 kg per litre (1 lb per 0.5 gal) | [SUPPLIER: Hubbard-Hall TDS] |

The load density matters because each load cools the bath. The bath must not drop below a rolling boil for more than a few minutes, even with the heaviest load [SUPPLIER: Hubbard-Hall TDS]. If it drops below boil for more than about two minutes after a load is added, the supplier's remedy is to increase heat or reduce the load [SUPPLIER: Hubbard-Hall white paper].

**Volume formula (rectangular tank):**

  V [L] = L [cm] × W [cm] × H_solution [cm] / 1000          (4.1)

### 4.3.2 Material of construction — a supplier conflict

| Source | Position on black oxide tank material |
|---|---|
| Hubbard-Hall white paper (2025) | "Never build a hot black oxide tank from stainless steel. Use mild steel." Galvanic contact between stainless and mild steel in hot black solution causes a red cast and inconsistent colour [SUPPLIER: Hubbard-Hall] |
| Hubbard-Hall TDS (Liquid Black Magic ABM) | Mild steel required for the black oxide tank; cleaning and rinse tanks may also be mild steel; acid tanks plastic, rubber-lined steel or polypropylene [SUPPLIER: Hubbard-Hall] |
| Du-Lite Oxiblak operating instructions | Tanks may be stainless steel or plain steel; "the caustic solutions do not harm either material" [SUPPLIER: Du-Lite] |
| MIL-HDBK-205A | Chromate rinse tank of mild steel. Racks, barrels and baskets of mild steel only, not stainless. The black oxide tank material is not stated in the extracted text [LIT: MIL-HDBK-205A §5.2.4, §5.2.6] |

> ⚡ **CAUTION — Decide tank material with your chemistry supplier, in writing.** The sources disagree. The majority position (Hubbard-Hall, and MIL-HDBK-205A for fixtures) is mild steel, and it is consistent with the documented galvanic red-cast mechanism. If a stainless tank is proposed, obtain the supplier's written confirmation for that chemistry. In any case, **never mix stainless and mild steel in contact inside the bath** (tank, heaters, fixtures, barrels) [SUPPLIER: Hubbard-Hall white paper]. Logged as open question C7.

**Construction details** (combine with the supplier's drawing):

- Welded mild-steel tank, with wall thickness and stiffening suitable for the weight of a very dense solution. The make-up of about 0.96 kg of salt per litre of tank volume [SUPPLIER: Du-Lite, 8 lb/gal] makes the solution much heavier than water. A structural engineer should check the tank and the floor slab [PRACTICE].
- External insulation on walls and, where not fired, the bottom. MIL-HDBK-205A notes that heating costs are high and calls for thorough insulation [LIT: MIL-HDBK-205A §5.2].
- A drain valve rated for hot caustic, with a lockable handle and a blind flange or plug.
- A cover, for heat retention when idle and to reduce evaporation [PRACTICE].
- No copper, brass, bronze, tin, zinc, galvanized steel, aluminium or soldered joints anywhere in contact with the solution (4.8) [SUPPLIER: Du-Lite; Hubbard-Hall; LIT: MIL-HDBK-205A §5.2.6].

### 4.3.3 Other tanks

| Tank | Material | Notes |
|---|---|---|
| Alkaline cleaner | Mild steel [SUPPLIER: Hubbard-Hall TDS] | Heated; overflow weir to skim oil [LIT: MIL-HDBK-205A §2.1] |
| Rinses | Mild steel [SUPPLIER: Hubbard-Hall TDS] or polypropylene [PRACTICE] | Overflow weir, bottom inlet, drain (4.7) |
| Acid pickle | Plastic, rubber-lined steel or rigid polypropylene [SUPPLIER: Hubbard-Hall TDS] | Separate exhaust; acid-resistant pumps/valves |
| Chromic dip (Classes 2, 3) | Mild steel [LIT: MIL-HDBK-205A §5.2.4] | Heated 66–88 °C (150–190 °F) [SPEC: MIL-DTL-13924F §3.4.3]; Cr(VI) controls (Chapter 15) |
| Seal / oil | Mild or stainless steel [PRACTICE] | Drain petcock at the bottom for displaced water [SUPPLIER: Du-Lite] |

### 4.3.4 Installation and containment

MIL-HDBK-205A requires the black oxide tank to be installed on a concrete slab, inside a curb or non-combustible tray that catches drips and contains the chemicals if the tank fails [LIT: MIL-HDBK-205A §5.2].

- Size the bund for at least the full contents of the largest tank, plus any local regulatory margin [PRACTICE — check local regulation].
- Line the bund with a coating resistant to hot caustic; separate the acid area so acid and caustic spills cannot mix [PRACTICE].
- Keep floor drains inside the bund closed or routed to treatment, never to storm or sewer directly [PRACTICE].

## 4.4 Heating

### 4.4.1 Heating methods

| Method | Sources say | Notes |
|---|---|---|
| Gas burners **under** the tank (underfired), insulated | Preferred [SUPPLIER: Hubbard-Hall TDS]; recommended (LP or natural gas) [SUPPLIER: Du-Lite]. MIL-HDBK-205A describes burners beneath the tank with a surrounding second wall that leads combustion gases along the sides before the flue [LIT: MIL-HDBK-205A §5.2.1.1] | Burner safety controls on larger units: pilot, flame safeguard valve, automatic throttling [SUPPLIER: Du-Lite] |
| Electric immersion heaters | Acceptable; mild or stainless sheath; de-rated heaters burn out less often [SUPPLIER: Hubbard-Hall ABM TDS]. Hubbard-Hall's Black-Magic Infusion TDS instead requires immersion units of **mild steel**, insulated [SUPPLIER: Hubbard-Hall Infusion TDS] — the two TDSs differ. Must heat bath to temperature in reasonable time; protect with grating [LIT: MIL-HDBK-205A §5.2.1.2] | **Stainless sheath + mild steel tank = mixed metals in the bath (4.3.2).** Confirm with supplier. Scorching at the heater surface can cause loose red film; remedy is agitation or more heaters at lower watt density [SUPPLIER: Hubbard-Hall white paper] |
| Steam plate coils | Workable [SUPPLIER: Du-Lite] | Steam pressure must reach a temperature well above the 141–152 °C bath — check boiler capability [PRACTICE] |
| Gas immersion tubes (fire tubes) through the solution | "Never use immersion gas pipe heaters" — salts harden on them [SUPPLIER: Du-Lite]. Hot gas flues can scorch the solution; remedy is larger flue area [SUPPLIER: Hubbard-Hall white paper] | Sources disagree on whether this design is acceptable; avoid unless the supplier approves |

> ⚡ **CAUTION — Bottom heating under sludge.** Black oxide baths form sludge on the tank bottom. MIL-HDBK-205A warns against bottom heating under sludge in phosphate tanks, because steam pockets form and erupt. Whether this applies equally to underfired black oxide tanks is open question C1. Until it is answered, desludge regularly (Chapter 6) and follow the supplier's heating design.

### 4.4.2 Heat-load estimate

The heater must (a) bring the bath to temperature in a reasonable time and (b) hold a rolling boil under the heaviest load. One trade source sizes gas burners to heat from about 18 °C (65 °F) to about 149 °C (300 °F) in about one hour [LIT: trade article, as reported in Phase 2 research — to verify].

A first estimate of the heat-up power:

  P_heat-up [kW] = m_solution [kg] × c_p [kJ/(kg·K)] × ΔT [K] / (t [h] × 3600) + P_losses          (4.2)

The operating demand is the load heating plus losses:

  P_operating [kW] ≈ ṁ_load [kg/h] × c_p,steel [kJ/(kg·K)] × ΔT [K] / 3600 + P_evaporation [kW] + P_surface [kW] + P_wall [kW]          (4.3)

where ṁ_load is the mass of parts **and** racks or baskets entering per hour, ΔT is the rise from their entry temperature to the bath temperature, and c_p,steel ≈ 0.46–0.50 kJ/(kg·K) [LIT — standard property]. The factor 3600 converts kJ/h to kJ/s (kW). Equations 4.2 and 4.3 estimate the heat delivered to the bath; the installed burner or heater rating must also cover heater efficiency and a recovery margin, which the heating-equipment supplier sets.

> ℹ **Worked check (illustrative only — not a line design).** Load term only: ṁ_load = 200 kg/h of steel and fixtures, c_p = 0.48 kJ/(kg·K), entry at 20 °C, bath at 141 °C → ΔT = 121 K. P_load = 200 × 0.48 × 121 / 3600 ≈ 3.2 kW. Evaporation, surface and wall losses are not estimated here; they need the supplier's bath data and the tank design (C3). Do not use the specific heat of water for the concentrated bath. The specific heat and boiling behaviour of a concentrated caustic–nitrate solution are not those of water. Obtain them from the chemistry supplier [UNVERIFIED — supplier data needed]. Appendix B provides a worksheet. Open question C3 asks practitioners for real heat-load data.

> ✍ **AUTHOR'S NOTE — GOOD PRACTICE.** The hot black bath is controlled by setting the heat to a gentle rolling boil for the day and adjusting the boiling point with water and salt, not by chasing temperature with the heater [SUPPLIER: Du-Lite]. That only works if the heater has enough reserve to keep the boil under load. Size for recovery under load, not just for heat-up.

## 4.5 Water Additions and Temperature Control

Water is added to a hot black bath constantly, to replace evaporation and to hold the boiling point. **This is the most dangerous routine operation on the line** (Chapter 15). The equipment design must make it safe.

### 4.5.1 Water feed design

All the sources reviewed agree on the principle: water enters at the top, along the back wall, as a thin film, away from the operator.

- MIL-HDBK-205A: a water diffuser for Classes 1 and 4 only (never Class 3). It is a pipe with small holes along the back of the tank, directed at the back wall, so that a thin film runs down the wall away from the operator [LIT: MIL-HDBK-205A §5.2.2].
- Hubbard-Hall: a feed pipe hung across the back of the tank near the top, with holes of about 3–5 mm (1/8–3/16 in) drilled about 5 cm (2 in) apart, so water cascades down the tank wall. "DO NOT INTRODUCE WATER BELOW THE SURFACE OF THE SOLUTION" [SUPPLIER: Hubbard-Hall TDS].
- Du-Lite: iron (never copper) water supply lines near the top of the black oxide tank [SUPPLIER: Du-Lite].

[FIG-04-03] Cross-section of a hot black oxide tank showing: underfired gas burner and flue path along the walls, insulation, solution level with 15 cm freeboard, perforated water diffuser pipe on the back wall with a thin film running down the wall, thermocouple in a corner away from the wall, parts hanging mid-solution on a mild-steel rack, sludge layer at the bottom, exhaust hood slot along the back edge, operator on the front side.
<small>AI prompt: "Engineering cross-section of an industrial hot black oxide tank, front view cut. Labelled: 'mild steel tank', 'insulation', 'gas burner below tank', 'flue gases along side walls', 'solution level (boiling)', '15 cm freeboard', 'perforated water diffuser pipe on back wall – water film runs down wall', 'thermocouple in corner', 'parts on mild-steel rack, mid-depth', 'sludge layer', 'lateral exhaust slot hood at back edge', small operator figure on front side wearing chemical splash goggles under a face shield. Clean technical illustration, white background, sans-serif labels."</small>

### 4.5.2 Automatic boiling-point control

For anything beyond small manual tanks, the sources recommend automatic control:

- An automatic indicating temperature controller with a motor-operated water inlet valve [SUPPLIER: Hubbard-Hall TDS]; a motor-operated valve that feeds water when the temperature exceeds the setpoint [LIT: MIL-HDBK-205A §5.2.5]; an automatic Partlow controller on large tanks [SUPPLIER: Du-Lite].
- Hubbard-Hall asks to be consulted before a water inlet is installed [SUPPLIER: Hubbard-Hall TDS].

**Principle.** The heat input is fixed at a rolling boil. As water evaporates, the solution concentrates and the boiling temperature rises. When it rises above the setpoint, the controller opens the water valve and the added water lowers the boiling point. Temperature therefore acts as a concentration signal.

> ⚠ **WARNING — Water into a non-boiling bath.** The suppliers reviewed instruct that water be added only to a bath that is boiling [SUPPLIER: Du-Lite], that the automatic valve stay off until the bath boils at start-up [SUPPLIER: Martech], and never with hot water [SUPPLIER: Du-Lite: "never add hot water to a hot tank. It can erupt violently"]. This handbook does **not** specify interlock logic: what the valve may do in each process state (TAB-06-04) — start-up, production, heater trip, low level, contamination — is designed by the equipment supplier to the chemistry supplier's written instructions for the specific product, and reviewed by the site safety function (open question E43).

> ℹ **NOTE — Temperature is a concentration signal only for a given chemistry.** The boiling point tracks total dissolved salts for one product at one bath age. It does not separate caustic from oxidizer, carbonate or iron build-up, and it shifts with atmospheric pressure (altitude, below). Boiling-point control is the suppliers' operating method, but bath analysis is still required (6.4.3).

### 4.5.3 Temperature measurement

| Element | Requirement / guidance | Source |
|---|---|---|
| Indicating thermometer | Dial readable at a glance, at least 12.5 cm (5 in) diameter | [LIT: MIL-HDBK-205A §5.2.5] |
| Sensor location | Thermocouple bulb in a corner of the tank, away from the wall | [LIT: MIL-HDBK-205A §5.2.5] |
| Verification | Check the indicating thermometer frequently against a reference; verify a dial thermometer every 3 months in boiling water (100 °C at sea level) | [LIT: MIL-HDBK-205A]; [SUPPLIER: Du-Lite] |
| Reference | Mercury thermometers are referenced in older sources; use a calibrated reference thermometer or thermocouple instead | [LIT: MIL-HDBK-205A; SUPPLIER: Hubbard-Hall] — mercury not recommended [PRACTICE] |
| Crystal build-up | Check probes for salt crystal build-up, especially at cold start | [SUPPLIER: Du-Lite] |
| Recording | Recorder or data logger for audit evidence | [GOV-CHECKLIST: PDREP Addendum 1 asks about temperature control **and recording** systems] |
| Calibration and SAT | Calibrate controller and recorder. The PDREP checklist asks about SAT twice a month; whether that frequency, or AMS2750 at all, applies to an aqueous bath depends on the invoked documents (Chapter 16, F23) | [GOV-CHECKLIST: PDREP Addendum 1 *(applicability to be confirmed)*]; Chapter 16 |

> ⚡ **CAUTION — Altitude.** The boiling point of water — and therefore of the bath at a given concentration — depends on altitude. Du-Lite advises lowering the operating range by about 1.7 °C (3 °F) where water boils at 98.3 °C (209 °F) or lower [SUPPLIER: Du-Lite]. Most Israeli sites are near enough to sea level for this not to matter, but Jerusalem (≈ 750–800 m) is not [PRACTICE — confirm with supplier].

## 4.6 Ventilation and Exhaust

The hot black tank gives off steam, caustic mist and ammonia (2.4). Cleaners and acid pickles also need exhaust.

| Guidance | Source |
|---|---|
| Hoods over the cleaning and blackening tanks; hoods, piping and fans of steel, **not aluminium** | [SUPPLIER: Du-Lite] |
| Black oxide, hot alkaline cleaning and acid pickling tanks exhausted **outdoors**; ductwork of the same materials as the tanks; **no galvanized steel** | [SUPPLIER: Hubbard-Hall TDS] |
| Good fume-removal system; Class 1 and 4 systems resemble those for phosphating; Class 3 baths totally enclosed with less air movement | [LIT: MIL-HDBK-205A §5.3.2.2.2] |
| Phosphate tanks: fan capacity of 200 ft³/min per ft² of tank surface | [LIT: MIL-HDBK-205A §4.2.3]. In SI this is ≈ 61 m³/min per m² (≈ 1.0 m³/s per m²). The SI value printed in the extracted text (10.6 m³/min per m²) does not match the conversion and is treated as an OCR error [UNVERIFIED — check original] |

Design notes:

- Use lateral slot (push–pull or pull) hoods along the long side opposite the operator, so the operator's face is not between the tank and the hood [PRACTICE].
- Caustic attacks aluminium and zinc; acid fumes attack mild steel. Separate exhaust systems for acid and alkaline tanks avoid both problems and avoid mixing incompatible fumes [PRACTICE].
- Whether a scrubber is needed depends on the local air permit. MIL-HDBK-205A is quoted in the research report as specifying scrubbing for heated corrosive tanks [LIT — as reported; to verify]. Israeli requirements are open (Chapter 15).

## 4.7 Rinse Design

### 4.7.1 Why rinsing is critical

Rinsing stops the reaction, removes salts that would otherwise corrode or stain the finish, and protects the sealer from contamination. Hubbard-Hall asks for a thorough final rinse "to minimize contamination of the sealant" [SUPPLIER: Hubbard-Hall TDS]. AMS2485 requires that parts are not allowed to dry before rinsing is complete [SPEC: AMS2485, as reported].

### 4.7.2 Rinse tanks

| Feature | Guidance | Source |
|---|---|---|
| Cold rinse after black oxide | Overflowing, **fed from the tank bottom**; quick transfer | [SUPPLIER: Du-Lite]; [SUPPLIER: Hubbard-Hall TDS] |
| Inlet design | Water enters opposite the overflow, near the bottom, through a vacuum breaker or similar to prevent back-siphoning; overflow weir and drain | [LIT: MIL-HDBK-205A §5.2.3.3] |
| Warm rinse (optional) | First rinse overflows and warms from hot parts; drain for emptying when contaminated; parts must stay until cool enough to prevent red off-colour | [LIT: MIL-HDBK-205A §5.2.3.2, §5.3.2.3.1] |
| Mist rinse nozzles | Very small droplets, small volumes, to prevent spattering; used if solution dries on parts before rinsing | [LIT: MIL-HDBK-205A §5.2.3.1, §5.3.2.3.3] |
| Counter-flow | Spray + tank rinses, or a properly operated double counter-flow rinse, can improve rinsing and reduce water use | [SPEC: MIL-DTL-13924F §6.3.5] |
| Rinse after cleaner (Du-Lite) | Warm rinse ≈ 66 °C (150 °F), overflowing, 30–45 s; too hot → parts dry → cloudy stains; cold → white specks | [SUPPLIER: Du-Lite] |
| Rinse after cleaner (Hubbard-Hall) | Bottom-fed overflowing **cold** rinse | [SUPPLIER: Hubbard-Hall TDS] |

> ℹ **NOTE.** Du-Lite and Hubbard-Hall specify different rinse temperatures after the cleaner (warm vs cold). This is a chemistry-specific choice. Follow the supplier of the system in use.

[FIG-04-04] Double counter-flow rinse: two tanks in series; fresh water enters the last (cleanest) tank at the bottom, overflows into the first tank, and the first tank overflows to drain/treatment. Parts move in the opposite direction (from black oxide tank to tank 1 then tank 2). Show vacuum breaker on inlet and optional spray nozzles above tank 2.
<small>AI prompt: "Schematic of a double counter-flow rinse system: two adjacent rinse tanks. Fresh water enters bottom of 'Rinse 2 (clean)' through a vacuum breaker, overflows via weir into 'Rinse 1', which overflows to 'to wastewater treatment'. Thick arrow above tanks shows parts moving from 'Black oxide tank' into Rinse 1 then Rinse 2. Optional spray nozzles above Rinse 2. Blue water flow arrows opposite to part flow. Clean schematic style, white background, sans-serif labels."</small>

### 4.7.3 Water quality

City or well water is acceptable for Du-Lite's process, but water with high copper content must be avoided [SUPPLIER: Du-Lite]. Copper contaminates the bath (4.8). For the final rinse before sealing, and for make-up and replenishment water, the shop should define a water-quality requirement with its supplier, such as maximum conductivity or chloride [PRACTICE — limits to be confirmed]. Chloride and sulfate carried into the sealer can cause later corrosion under the oil film [PRACTICE — to confirm].

## 4.8 Racks, Baskets, Barrels and Hoists

| Rule | Source |
|---|---|
| Mild steel only; **no stainless** for racks, barrels, baskets | [LIT: MIL-HDBK-205A §5.2.6]; [SUPPLIER: Hubbard-Hall TDS] |
| Steel or stainless allowed | [SUPPLIER: Du-Lite] — conflicts with the above; see 4.3.2 |
| No mixed stainless + mild steel fixtures; insulate stainless barrel saddles with wood or rubber; hang stainless baskets from a wooden bar | [SUPPLIER: Hubbard-Hall white paper] |
| Never copper or brass wire; never brazed baskets; welded, never soldered; no tin, copper, zinc, lead, galvanized, bronze or aluminium | [SUPPLIER: Du-Lite; Hubbard-Hall TDS]; [LIT: MIL-HDBK-205A §5.2.6] |
| Must drain well | [LIT: MIL-HDBK-205A §5.2.6] |
| Parts suspended mid-solution, never on the tank bottom | [SUPPLIER: Du-Lite] |
| Small operations: by hand; large operations: overhead monorail and air hoist | [SUPPLIER: Du-Lite] |

**Fixture design principles** [PRACTICE — to be reviewed by practitioners]:

- Orient parts so that blind holes and cups face down or drain, and tubes are inclined. Trapped caustic causes bleed-out staining later (open question E4).
- Use minimal contact points; contact marks are uncoated areas. Agree with the customer where contact marks are acceptable.
- Separate parts in baskets so that surfaces do not mask each other. Use barrels only for small parts whose surface marking from tumbling is acceptable.
- Label every fixture with its material, and keep stainless pickle fixtures physically separate from black oxide fixtures.

> ⚠ **WARNING — Aluminium in the black oxide bath.** Du-Lite states that aluminium, including anodized parts, "destroys the bath and coats the tank". The tank must then be sandblasted and the solution discarded [SUPPLIER: Du-Lite]. MIL-HDBK-205A warns that some non-ferrous metals cause violent boiling [LIT: MIL-HDBK-205A §5.3.2.2.6]. Incoming inspection must catch aluminium components in assemblies (Chapter 5).

## 4.9 Drying, Oiling and HE-Bake Ovens

- **Drying.** Moisture is removed with clean, dry compressed air, a circulating-air oven, or by dipping in a water-displacing oil [LIT: MIL-HDBK-205A §5.3.2.5]. For Class 2 and 3 chromic dips, parts dry without further rinsing, with warm dry air [SPEC: MIL-DTL-13924F §3.4.3].
- **Oil / seal tank.** With water-displacing sealers, parts need no drying; water falls to the bottom of the oil tank and is drained through a petcock the next day [SUPPLIER: Du-Lite].
- **HE-bake oven.** Required where parts at 39 HRC and above are processed [SPEC: MIL-DTL-13924F §3.10]. AMS2759/9 Table 1 bakes are at 191 °C (375 °F) [SPEC: AMS2759/9 record]. The oven needs:
  - temperature uniformity and instrumentation suitable for the bake specification;
  - a recorder;
  - calibration;
  - capacity to start the bake within the time limit set by AMS2759/9 after processing [UNVERIFIED — time limit to be read from the licensed copy].

  Chapter 16 covers pyrometry.

> ⚠ **WARNING — Preservatives are flammable.** Solvent-cutback compounds (MIL-PRF-16173) deposit their film by solvent evaporation [SPEC: MIL-PRF-16173E scope]. Keep the oil tank away from the gas burners and the bake oven. Provide a cover that closes automatically in a fire, ventilation for solvent vapour and fire protection per local code (Chapter 15).

## 4.10 Utilities, Laboratory and Test Equipment

### 4.10.1 Utilities

| Utility | Use | Notes |
|---|---|---|
| Natural gas / LPG | Underfired black oxide and cleaner tanks | Burner management per local gas code |
| Electricity | Heaters, controls, pumps, exhaust fans, hoists | Rated for wet, corrosive area |
| Water | Make-up, rinses, emergency showers | Quality per 4.7.3; backflow prevention |
| Compressed air | Drying; air hoists; agitation | Oil-free, dry for drying parts |
| Drains | Rinse overflow to treatment | Segregate acid, alkaline and Cr(VI) streams |
| Emergency eyewash and safety shower | Within immediate reach of caustic and acid tanks | Chapter 15 |

### 4.10.2 Laboratory and test equipment

**TAB-04-02 — Minimum laboratory and test equipment**

| Item | Purpose | Required by |
|---|---|---|
| Calibrated reference thermometer / thermocouple + readout | Verify bath controllers; SAT | MIL-DTL-13924F §3.3 (controlled temperature); [GOV-CHECKLIST] |
| Titration set (burettes, flasks, reagents per supplier method) | Bath analysis (free caustic, nitrite/nitrate as specified by supplier) | Supplier TDS; AMS2485M periodic tests (ARP4992) |
| Hydrometer or density meter (if supplier uses density) | Bath concentration | [PRACTICE — per supplier] |
| Oxalic acid test kit: 5 % (50 g/L) oxalic acid in distilled/deionized water, dropper delivering ≈ 0.2 mL, timer, cotton gloves, reference figures | Oxalic acid spot test | MIL-DTL-13924F §4.4.2; ISO 11408 §7.2 |
| Clean white cloths; Whatman No. 40 filter paper | Smut test | MIL-DTL-13924F §4.4.1; ISO 11408 §7.1 |
| Inspection lighting (strong light) and 10× magnifier | Visual and surface-attack check | MIL-DTL-13924F §4.3.1, §4.4.1 |
| Atomizer / water-break test set-up | Cleanliness check | ASTM F21 / F22 |
| Salt-spray cabinet (or approved external laboratory) | Class 4 300-series; ISO austenitic stainless | ASTM B117 / ISO 9227 |
| Hardness tester | Incoming verification of part hardness (HE and stress-relief decisions) | MIL-DTL-13924F §3.2.1, §3.10 |
| HE test (ASTM F519) | When HE relief is required | Usually external accredited lab [PRACTICE] |
| Analytical balance; stripping set-up | Coating mass, if DIN 50938 applies | DIN 50938 |
| pH meter | Chromic dip pH 2–3 (Classes 2, 3); wastewater | MIL-DTL-13924F §3.4.3 |
| Camera / photo booth | OQE photographs of oxalic test results and defects | [PRACTICE] |

## 4.11 Commissioning and Process Qualification

Commissioning proves that the equipment works. Qualification proves that the process produces conforming parts. Both should be completed and recorded before the first customer lot.

**Commissioning checklist (summary — full form in Appendix C):**

1. Tank leak test with water before chemicals; check bund integrity.
2. Heater and burner safety functions; heat-up time test with water.
3. Exhaust airflow measured at every hood.
4. Water-feed interlock tested (valve cannot open below boil — simulate).
5. Controllers, recorders and thermometers calibrated; first SAT recorded.
6. Emergency shower and eyewash tested; spill kit, PPE and first-aid in place.
7. Chemical make-up per the supplier's procedure and Chapter 6, witnessed by a trained person; break-in per supplier (e.g. run 1–2 °C below normal for the first week [SUPPLIER: Du-Lite: 2–4 °F]).

**Process qualification (first article):**

1. Process test panels and representative parts of each material and class to be offered.
2. Perform every test in the master test matrix (TAB-03-03) that applies, including destructive tests.
3. Record all parameters (bath analysis, boiling point, time, transfer times, rinse conditions).
4. Freeze the parameters as the approved process in the work instruction. Customer and prime approvals usually require this package.

MIL-DTL-13924F §3.1 requires materials from manufacturers with demonstrated, proven performance [SPEC]. Keep the supplier's certificates and the qualification results together as OQE.

## Chapter 4 — Key Points

- Size the line from the most difficult part and the hourly load; the bath must hold a rolling boil under the heaviest load.
- Keep 15 cm freeboard. Hang parts mid-solution, and keep load density near the supplier's optimum.
- Tank material is a supplier conflict (mild steel vs stainless). Never mix stainless and mild steel in contact inside the bath. Use mild-steel, welded, copper-free fixtures.
- Add water only above the surface (e.g., along the back wall), to a boiling bath, as the product's instructions direct; the automatic-feed control is designed by the equipment supplier (E43).
- Exhaust outdoors with steel ducts (no aluminium or galvanized steel); separate acid from caustic.
- Rinse fast, bottom-fed and overflowing; use counter-flow or spray to save water.
- Calibrate and record bath temperature; government checklists ask for SAT on controllers and recorders.
- Commission with water first, then qualify the process with a full first-article test set.

## Chapter 4 — Sources

- MIL-DTL-13924F (2023).
- MIL-HDBK-205A, *Phosphatizing and Black Oxide Coating of Ferrous Metals* (1985), §2, §4.2.3, §5 — OCR text via 90thidpg.us; values marked where OCR is uncertain.
- Du-Lite Corporation, *Oxiblak Black Oxide — Operating Instructions*. https://du-lite.com/wp-content/uploads/2021/09/OXIBLAK_OI.pdf
- Hubbard-Hall, *Liquid Black Magic ABM — Technical Data Summary* (rev. Oct 2026). https://www.hubbardhall.com/document?id=2231000&type=TDS
- Hubbard-Hall, *Off-Colored Black Oxide Finishes: Causes and Remedies* (white paper, 2025).
- PDREP Mandatory Process Review checklist, Addendum 1 (MIL-DTL-13924D Class 1), Dec 2016.
