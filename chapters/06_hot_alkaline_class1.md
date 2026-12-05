# Chapter 6 — Hot Alkaline Black Oxide: Carbon and Low-Alloy Steel (Class 1)

> 🛈 **Draft status:** study and engineering-planning content, not an approved work instruction. Sequences and values are inputs to a product-specific site WI, written from the supplier's current instructions and approved on site (Chapter 0).

This is the core process of the handbook: the boiling caustic–nitrate bath of MIL-DTL-13924F Class 1, SAE AMS2485M, ISO 11408 and DIN 50938. The chapter takes the reader from an empty tank to a controlled production process: make-up, daily operation, bath control, sludge management, rinsing and sealing, difficult materials, troubleshooting, and stripping and reprocessing.

> ⚠ **WARNING — Read Chapter 15 before working on this process.** A hot black oxide bath is a concentrated caustic solution at about 141–152 °C. It causes severe chemical and thermal burns on contact [LIT: MIL-HDBK-205A §5.1.3]. Water reaching the bath in the wrong way can make it erupt violently [SUPPLIER: Du-Lite; Hubbard-Hall; Martech]. Every step in this chapter that adds water or salt, or puts parts into the bath, carries this hazard.

## 6.1 Process Overview and Parameters

### 6.1.1 Specification parameters

MIL-DTL-13924F requires Class 1 coatings to be formed in "a boiling chrome-free alkaline oxidizing solution" [SPEC: MIL-DTL-13924F §3.4]. Its Table I gives the approximate process: NaOH + NaNO₃ + H₂O, one or two tanks boiling at 141–152 °C (285–305 °F), immersion 5–60 min [SPEC: MIL-DTL-13924F Table I]. Time and temperature must be controlled per the coating manufacturer's recommendations [SPEC: MIL-DTL-13924F §3.3]. AMS2485M leaves both to the chemistry manufacturer [SPEC: AMS2485M §3.2.1, as reported].

### 6.1.2 Supplier operating windows

All quantities below are supplier data for specific proprietary products. They show the typical range; they are not a recipe for a different product.

**TAB-06-01 — Supplier operating windows for hot black oxide on steel**

| Product (supplier) | Make-up | Boiling point | Time | Load | Source |
|---|---|---|---|---|---|
| Liquid Black Magic ABM (Hubbard-Hall) | Liquid concentrate as received, to 15 cm (6 in) below top | 141–143 °C (285–290 °F), gentle rolling boil | 15–20 min | Optimum ≈ 0.12 kg/L (1 lb/gal); max ≈ 0.24 kg/L | [SUPPLIER: Hubbard-Hall TDS] |
| Blackon-S (Martech) | 660 g/L stated (5.75 lb/gal) | 141–143 °C (285–290 °F) | 5–20 min | 120–240 g/L (1–2 lb/gal) incl. fixtures | [SUPPLIER: Martech] |
| Oxiblak (Du-Lite) | ≈ 0.96 kg/L of tank volume (8 lb/gal) | 143–146 °C (290–295 °F) after break-in; 145–146 °C (293–295 °F) also stated | 15–30 min | — | [SUPPLIER: Du-Lite] |
| Generic (MIL-HDBK-205A) | Per supplier | 141–143 °C (285–290 °F) stated in §1.5; §5.3.2.2.1 OCR unclear; above 149 °C (300 °F) red iron oxide builds up | Specified time | — | [LIT: MIL-HDBK-205A] |

> ℹ **NOTE — Unit check.** 5.75 lb/gal converts to about 690 g/L, not the 660 g/L printed on the Martech page. Use the supplier's current TDS, not either conversion, when making up a bath.

### 6.1.3 What the bath contains

Proprietary salts are mixtures of sodium hydroxide with sodium nitrate and/or nitrite and additives (2.4). Published examples:

- An 80/10/10 weight ratio of NaOH/NaNO₃/NaNO₂ is described as the standard industry ratio for oil-retentive black oxide on aircraft engine cylinder barrels [LIT: US Patent 6,585,832].
- Training literature gives three example formulations (parts by weight). One is caustic soda 60, sodium nitrate 40, at 130–138 °C [LIT: Altmayer, *Plating & Surface Finishing*, Aug. 1999].
- The *Metal Finishing Guidebook* formulation quoted by a practitioner forum is NaOH 80 oz/gal, potassium nitrite 30 oz/gal and potassium nitrate 20 oz/gal at 146 °C (295 °F) [LIT: secondary, finishing.com quoting the Guidebook — UNVERIFIED].

> ✍ **AUTHOR'S NOTE — GOOD PRACTICE.** Buy a proprietary salt from a supplier who will stand behind MIL-DTL-13924F and AMS2485M compliance, supply a TDS, an SDS and an analysis method, and support you when things go wrong. Self-mixed baths are legal, but MIL-DTL-13924F §3.1 requires materials from manufacturers with "demonstrated … proven performance" [SPEC], and a self-mixed bath puts the whole burden of proving performance on the shop. The formulations above are given to explain the chemistry, not as recipes.

### 6.1.4 Line sequence

The Class 1 sequence is described in Chapter 4 (TAB-04-01, 4.2.1). Supplier sequences show the variants:

| Step | Hubbard-Hall (ABM) | Martech (Blackon-S) | Du-Lite (Oxiblak) |
|---|---|---|---|
| Clean | Supplier cleaner, 5–10 min | Alkaline soak cleaner | #45 cleaner, 66–71 °C, 5–15 min |
| Rinse | Bottom-fed overflowing cold | Rinse | Warm ≈ 66 °C, 30–45 s |
| Descale | If scale/rust: 50 % muriatic acid or acid salt, rinse | Acid pickle, rinse | Glass bead blast preferred; HCl 1–2.5 min max on hardened parts |
| Blacken | 141–143 °C, 15–20 min | 141–143 °C, 5–20 min | 143–146 °C, 15–30 min |
| Rinse | Bottom-fed overflowing cold; short transfer | Rinse; short transfer | Overflowing cold, bottom-fed; move quickly |
| Seal | Supplier sealer, 1 min | Water-displacing solution | Water-displacing sealer, no drying needed |

[SUPPLIER: Hubbard-Hall TDS; Martech; Du-Lite]

## 6.2 Bath Make-up — What the Sources Say

> ⚠ **SAFETY GATE — A comparison, not a procedure.** Sections 6.2 and 6.3 compare the instructions of MIL-HDBK-205A (1985, Inactive) and of three suppliers, each for its **own** product. They are not a combined recipe. The site work instruction for make-up, start-up, water addition and replenishment is written from the **current** instructions of the one product actually used, with its revision recorded, and approved before use. Where the sources differ (initial water level, when to switch on heat, wet or dry parts), follow your product's instructions; if they are silent, ask the supplier in writing.

Make-up is the most hazardous single operation in the life of the bath. Dissolving solid caustic salts in water releases a great deal of heat. Adding salts too fast can make the bath erupt or boil over [SUPPLIER: Du-Lite].

### 6.2.1 Before starting

1. Read the supplier's TDS and SDS. Confirm the quantity of salt per litre of tank volume.
2. Confirm the tank is clean and dry inside (a new plain-steel tank needs no special preparation; a used tank must be cleaned and rinsed first) [SUPPLIER: Du-Lite].
3. Check that the heater is **off**, the automatic water valve is **de-energized**, and the exhaust is **on** [SUPPLIER: Martech].
4. Calculate the tank volume (equation 4.1) and the salt quantity. Weigh it out in manageable increments.
5. PPE: goggles **and** face shield, rubber apron, rubber gloves, boots, long sleeves [LIT: MIL-HDBK-205A §5.3.2.1; SUPPLIER: Du-Lite]. Eyewash and safety shower checked. A second person present [PRACTICE].
6. Clear the area of anyone not involved.

### 6.2.2 Make-up of powdered salts — source comparison

The three sources describe the same principle — start with cold water, add salt slowly with constant stirring, then alternate water and salt — but differ in the details. Each column is one source's sequence; do not mix columns.

| Step | MIL-HDBK-205A §5.3.2.1 | Du-Lite | Martech |
|---|---|---|---|
| Initial water | One-third of volume, **cold** | About one-third full, room temperature — "never start with hot water" | Half full, cold; heat off |
| Salt additions | About one-third of total, slowly, stirring vigorously to prevent caking; repeat after each portion dissolves | Slowly, stirring constantly; small increments (≈ 2 kg per addition for a 23 L tank; 4.5–7 kg for tanks of 380 L or more) | Slowly, stirring; "not all at once" |
| Mid-point | — | After half the salts, add cold water to about half the operating level; turn on heat | Add cold water to within 5 cm (2 in) of final level |
| Heating | Heat slowly to boiling while stirring | Alternate small water and salt additions, mixing constantly | Heat on, stir as temperature rises, water valve still off |
| Temperature limit while mixing | Add chemical slowly enough that the bath does not exceed **93 °C (200 °F)** | — | — |
| Final adjustment | Adjust to operating temperature | Reach operating level and full salt quantity | Once boiling, enable the water valve; adjust boiling point with water (high) or salt/evaporation (low) |

[LIT: MIL-HDBK-205A §5.3.2.1; SUPPLIER: Du-Lite; SUPPLIER: Martech]

For liquid concentrate products, the tank is filled with the product as received and heated to a gentle rolling boil until enough water evaporates to reach the boiling point [SUPPLIER: Hubbard-Hall TDS].

> ⚠ **WARNING — Never dissolve salts in water outside the tank and pour the solution in, and never add salt as a solution to a hot bath.** MIL-HDBK-205A: "Never dissolve the chemical in water to make additions. This causes eruptions" [LIT: MIL-HDBK-205A §5.3.2.2.1]. Avoid large lumps of chemical and avoid splashing [LIT: MIL-HDBK-205A §5.3.2.1].

### 6.2.3 Break-in

A newly made bath tends to boil vigorously and splash. MIL-HDBK-205A advises smaller, less frequent loads until the boiling subsides [LIT: MIL-HDBK-205A §5.3.2.2.3]. Du-Lite advises running 1–2 °C (2–4 °F) below the normal range for the first week, then the normal range [SUPPLIER: Du-Lite]. A reddish haze after the cold rinse during the first week indicates the temperature is too high [SUPPLIER: Du-Lite].

[FIG-06-01] Make-up — **principles common to all three sources** (not a procedure): cold water, heat off, exhaust on; salt added slowly with stirring by an operator in full PPE; automatic water valve off until the bath boils. Caption: "Follow your product's instructions for levels, quantities and the point at which heat is switched on."
<small>AI prompt: "Three-panel instructional pictogram strip, flat industrial safety-poster style. Panel 1: steel tank partly filled with blue water labelled 'cold water', burner icon crossed out, exhaust fan icon on. Panel 2: operator in splash goggles under a face shield, apron and gloves adding salt slowly from a scoop while stirring with a steel paddle, label 'slowly – small portions'. Panel 3: water valve icon with a padlock labelled 'auto water OFF until boiling'. Footer text: 'Principles only – follow your product's instructions'. White background, minimal text, sans-serif."</small>

## 6.3 Daily Operation

### 6.3.0 Process states

What is allowed — water additions in particular — depends on the state of the bath. The table records what the sources say for each state; it is the starting point for the product-specific WI and for the equipment supplier's control design, not a substitute for them.

**TAB-06-04 — Process states of a hot black bath and what the sources say**

| State | Water addition | Salt addition | Parts | Stop / escalate when | Source |
|---|---|---|---|---|---|
| Initial make-up (cold) | Cold water only, in the sequence of the product's instructions | Slowly, in portions, stirring | None | Local boiling, splashing, caking | [LIT: MIL-HDBK-205A §5.3.2.1]; [SUPPLIER: Du-Lite; Martech] |
| Heat-up from cold | **No** automatic water until boiling; crusted salts mixed **before** heating | Not stated as a heat-up step | None | Crust that cannot be broken up; probe crusted | [SUPPLIER: Du-Lite; Martech] |
| Production, at rolling boil | Room-temperature water, above the surface, to hold the boiling point | Per product; some suppliers: at end of day only | Yes | Boil lost > ≈ 2 min after loading | [SUPPLIER: Du-Lite; Martech; Hubbard-Hall] |
| Hot but not boiling (load, heater trip) | **None** (all sources reviewed) | — | Will not blacken | Cause of lost boil unknown | [SUPPLIER: Du-Lite] |
| Idle / end of day | None while boiling stops; desludge with heat off | Some suppliers: salt additions now | None | — | [SUPPLIER: Du-Lite; Martech] |
| Abnormal (eruption, foaming, contamination, wrong chemical added) | None | None | Remove if safe | Always — stop, clear the area, consult supplier and safety | [PRACTICE]; Ch 15.5 |

Any state not in the product's instructions is a HOLD: ask the supplier in writing.

### 6.3.1 Start-up from cold — source comparison

A bath that has cooled overnight may have crusted or settled salts. Unmixed crusted salts can cause eruption and boil-over on reheating [SUPPLIER: Du-Lite].

1. Before heating, mix the solution thoroughly so that no hardened or crusted salts remain [SUPPLIER: Du-Lite].
2. Check temperature probes for crystal build-up [SUPPLIER: Du-Lite].
3. Keep the automatic water valve **off** until the bath boils [SUPPLIER: Martech].
4. Turn on the heat. Stir every 10–15 min while heating [SUPPLIER: Du-Lite]. Mechanical agitation during heat-up prevents local overheating, which causes loose red oxide [SUPPLIER: Martech].
5. At the boil, read the boiling temperature. If above the range, add water (only now that it is boiling); if below, add salt or let it evaporate [SUPPLIER: Du-Lite; Martech].
6. Skim the surface and check the sludge level (6.5) before the first load.
7. Record start-up time, boiling temperature and additions on the bath log (FORM-02).

### 6.3.2 Controlling the boil — what the boiling point tells you, and what it does not

> ✍ **AUTHOR'S NOTE — GOOD PRACTICE — "Set the heat, don't chase the temperature."** Set the heat source once to a gentle rolling boil for the day. Control the operating temperature only through salt and water additions. Do not turn the heater up or down to change the temperature [SUPPLIER: Du-Lite]. This is the single most important habit in hot black oxide.

**Why it works** (2.4.1): a boiling solution is at its boiling point, and for a given chemistry the boiling point rises with the total dissolved-salt concentration. More heat makes it boil harder, not hotter, until enough water evaporates to raise the concentration. To change the temperature, change the concentration.

**What it does not tell you.** The boiling point is a single physical reading of a multi-component bath. It responds to total dissolved solids, so it cannot separate a loss of oxidizer from a gain of carbonate or dissolved iron, and it shifts with atmospheric pressure (4.5.3). The supplier's setpoint is calibrated for its product; it is not transferable to another chemistry or to an aged bath with different contaminants. Water additions correct concentration; they do not restore a depleted component — that is what salt additions guided by analysis (6.4.3) are for.

| Observation | Action | Source |
|---|---|---|
| Boiling point **above** range | Add room-temperature water — slowly, above the surface (e.g., via the wall diffuser), only to a boiling bath | [SUPPLIER: Du-Lite; Martech; Hubbard-Hall] |
| Boiling point **below** range | Add salt slowly, sprinkled over the surface while stirring; or let the bath evaporate | [SUPPLIER: Martech; Du-Lite]; [LIT: MIL-HDBK-205A §5.3.2.2.1] |
| Level low | Add water to restore level, then salt to restore the boiling point | [SUPPLIER: Martech] |
| Bath hot but **not boiling** | **Will not blacken.** Increase heat to a rolling boil; check load size | [SUPPLIER: Du-Lite] |
| Brown foaming ("chocolate-milk" surface) | Heat input too high — turn it down | [SUPPLIER: Du-Lite] |

Du-Lite describes how to recognise a true boil: look for slight eruptions in one corner or along a side wall [SUPPLIER: Du-Lite].

[FIG-06-02] Boiling-point control — schematic only. Rising curve of boiling temperature (y) vs total salt concentration (x), **no numeric axis values**, labelled "one product, one bath age — the curve shifts as the bath ages and with altitude". Arrows: "evaporation → concentration up → temperature up"; "add water → down"; "add salt → up". A side note: "boiling point ≠ full composition — analysis still required".
<small>AI prompt: "Schematic engineering diagram: a rising curve 'boiling temperature' vs 'total salt concentration', no numbers on either axis, with a faint second curve slightly offset labelled 'aged bath / different altitude'. A shaded horizontal band labelled 'supplier's operating window'. Arrows along the curve: 'evaporation ↑', 'add water ↓', 'add salt ↑'. Side box: 'Boiling point tracks total concentration only – bath analysis still required'. Clean vector style, white background, sans-serif."</small>

### 6.3.3 Loading and immersion

1. **Parts clean and passed water-break** (Chapter 5), within the 4 h window [SPEC: MIL-DTL-13924F §4.4.5].
2. **Drain and dry parts before immersion where possible.** Water on parts turns to steam and can splash hot chemical [LIT: MIL-HDBK-205A §5.1.3]. Altmayer's training article advises blowing parts dry before immersion [LIT: Altmayer 1999]. MIL-HDBK-205A accepts wet parts in Class 1 and 4 baths, but warns about water inside tubular parts erupting toward the operator [LIT: MIL-HDBK-205A §5.3.2.2]. AMS2485 asks for parts to be immersed while still wet [SPEC: AMS2485M §3.2.1, as reported]. Resolve this with the supplier for your chemistry; in every case, drain tubes and cavities.
3. **Lower slowly** so that water on the parts evaporates before contact with the bath [LIT: MIL-HDBK-205A §5.3.2.2].
4. **Fully immerse**, parts mid-solution, not touching the bottom or the scum layer [SUPPLIER: Du-Lite; LIT: MIL-HDBK-205A §5.3.2.2].
5. **Watch the boil.** If the bath stops boiling for more than about 2 min after loading, the load is too heavy or the heat too low [SUPPLIER: Hubbard-Hall white paper].
6. **Time the immersion** from the return to a rolling boil, per the qualified process [PRACTICE — confirm timing convention with supplier].
7. **Agitate** by moving the rack or basket gently, if the supplier recommends it [PRACTICE].

**Immersion time.** Coating thickness grows mainly with dwell time and levels off beyond roughly 60–90 min. Job shops typically run 10–15 min; bearing manufacturers have run 30–60 min for thicker coatings [SUPPLIER: Hubbard-Hall, Bob's Brain]. Excessively long immersion can produce a loose film with poor corrosion resistance [LIT: Altmayer 1999]. Set the time at qualification and keep it fixed.

### 6.3.4 Single-bath vs two-bath practice

MIL-DTL-13924F allows "1 or 2 tanks" for Class 1 [SPEC: MIL-DTL-13924F Table I]. Two-bath practice uses a lower-boiling first bath and a higher-boiling second bath. It is mainly used for hard-to-blacken steels.

**TAB-06-02 — Single- and two-bath options from the sources**

| Option | First bath | Second bath | Notes | Source |
|---|---|---|---|---|
| Single bath, difficult steels | 142–143 °C (287–289 °F), ≥ 30 min | — | Hardened steel and difficult parts | [SUPPLIER: Du-Lite] |
| Single bath, high-Cr steels | ≤ 141 °C (285 °F), 45 min to over 1 h | — | Preferred by Hubbard-Hall over two-bath | [SUPPLIER: Hubbard-Hall white paper] |
| Two tanks | 139–141 °C (283–285 °F), 5–10 min | 149–152 °C (300–305 °F), 5–10 min | Said to outperform a 20–40 min single bath and cut time by > 50 % | [SUPPLIER: Du-Lite] |
| Two tanks, high-Cr | Below 141 °C (285 °F), ≥ 20 min | Above 143 °C (290 °F), ≥ 20 min | Alternative to single-bath method | [SUPPLIER: Hubbard-Hall white paper] |
| One tank, dual temperature | Start at ≈ 141 °C (285 °F) | Let evaporation raise boil to ≈ 149 °C (301 °F), hold ≈ 10 min | — | [SUPPLIER: Du-Lite] |
| Nickel steels | 141–143 °C (285–290 °F), 20 min | 154–157 °C (310–315 °F), 20 min | Du-Lite purifier addition; warm rinse 66 °C, 1 min | [SUPPLIER: Du-Lite] |
| Alternate two-stage (training article) | Boil 138–145 °C (280–293 °F), 15 min | Boil 154–157 °C (310–315 °F), 15–20 min | For carburized parts, do not exceed 149 °C (300 °F) | [LIT: Altmayer 1999] |

> ⚡ **CAUTION — Temperature limits.** Some second-bath temperatures above (e.g. 154–157 °C) exceed the MIL-DTL-13924F Table I guidance of 141–152 °C. Table I is "approximate" and the spec defers to the manufacturer [SPEC: §3.3, Table I]. Check against the customer's specification before using them. Never exceed the part's tempering temperature. Altmayer's limit of 149 °C (300 °F) for carburized parts is an example [LIT: Altmayer 1999].

### 6.3.5 End of day

1. Make salt additions at the end of the day, not during production. Salt added during processing can settle on the work and cause spots [SUPPLIER: Du-Lite].
2. Turn off the heat and wait until boiling stops. Then remove sludge with a hoe or scoop (6.5) [SUPPLIER: Du-Lite].
3. Skim the surface.
4. Cover the tank.
5. Record additions, sludge removed and the final boiling point on the bath log.

## 6.4 Bath Analysis and Replenishment

### 6.4.1 What is consumed

- **Water** is lost only by evaporation [SUPPLIER: Martech].
- **Salts** are lost mainly by **drag-out** on parts and fixtures [SUPPLIER: Martech; Du-Lite].
- **Oxidizers** (nitrite, nitrate) are consumed by the reaction, while NaOH is partly regenerated (2.4.3) [LIT — reaction scheme UNVERIFIED].
- **Contaminants** build up: dissolved and colloidal iron, sodium carbonate (from CO₂ absorbed from air) and soils [SUPPLIER: Hubbard-Hall TDS; Martech].

### 6.4.2 How suppliers control the bath

The supplier literature reviewed controls the bath by **boiling point**, with salts added to raise it and water to lower it [SUPPLIER: Martech; Du-Lite; Hubbard-Hall]. Replenishment rules:

- Frequent small additions give more uniform results than large, infrequent ones [SUPPLIER: Hubbard-Hall TDS; Martech].
- Liquid concentrate: preferably add by metering pump straight from the container; if by hand, pour slowly along a corner [SUPPLIER: Hubbard-Hall TDS].
- Powder: sprinkle over the whole surface while stirring; never dump large additions [SUPPLIER: Martech]. MIL-HDBK-205A: add slowly over the bath surface to avoid local boiling and splatter [LIT: MIL-HDBK-205A §5.3.2.2.1].
- Add salts only to raise the level or the boiling point [SUPPLIER: Martech].
- Keep the supplier's iron-control additive in stock where one is offered (e.g. Blackon-S-R, Rectifier L-2) [SUPPLIER: Martech; Hubbard-Hall white paper].

### 6.4.3 Chemical analysis

Boiling point measures total concentration. It does not show whether the *ratio* of caustic to oxidizer has drifted, or how much carbonate or iron has built up. A practitioner forum discussion notes the lack of a standard titration for black oxide baths, comparable to the total/free acidity titrations used for phosphate baths [LIT: finishing.com, 2021]. The reviewed TDSs do not specify an analysis method either [SUPPLIER: Hubbard-Hall TDS].

For aerospace work, AMS2485M references SAE ARP4992 (periodic test for processing solutions) [SPEC: AMS2485M references, as reported], and Nadcap AC7108/4 audits solution analysis [LIT: Nadcap scope documents]. A shop seeking AMS2485M or Nadcap therefore needs a documented analysis schedule.

**Recommended approach** (to be completed with the supplier and practitioners — open question C2):

1. Obtain the supplier's written analysis method and control limits (typical analytes: total alkalinity / free NaOH, nitrite, nitrate, carbonate, dissolved iron).
2. Set the frequency (e.g. weekly at start-up, then per ARP4992 guidance and bath history).
3. Record results on FORM-03 (titration worksheet) and trend them.
4. Define corrective actions for each out-of-limit result.

> ⚡ **CAUTION.** Do not invent titration limits. Until supplier limits are in hand, control by boiling point and by the oxalic and appearance results, and record that analysis limits are pending.

### 6.4.4 Bath life

Du-Lite recommends replacing small-tank solutions every 9–12 months [SUPPLIER: Du-Lite]. Large-tank practice and the criteria for dumping a bath (carbonate, iron, performance) are open question C2. Do not mix chemistries of different suppliers in one tank; Du-Lite instructs that a competitor's bath be used up, discarded and the tank rinsed before changing [SUPPLIER: Du-Lite].

## 6.5 Sludge, Scum and Bath Condition

| Item | What it is | Action | Source |
|---|---|---|---|
| Sludge (bottom) | Insoluble iron oxides, sodium carbonate, soils | Do not let it accumulate. At day's end, heat off, boiling stopped, lift out with a hoe or scoop | [LIT: MIL-HDBK-205A §5.3.2.2.4]; [SUPPLIER: Du-Lite; Hubbard-Hall TDS] |
| Scum (surface) | Hydrated iron oxide; brown floating scum | Skim a couple of times a day with a steel dust-pan-type tool; keep parts away from it | [LIT: MIL-HDBK-205A §5.3.2.2.5]; [SUPPLIER: Du-Lite; Hubbard-Hall TDS] |
| Smut on work | Scum carried out on parts, or suspended sludge settling on work | Remove scum and sludge | [LIT: MIL-HDBK-205A §5.3.2.2.5] |
| Red bath colour | Iron drawn from parts and tank walls | Normal if parts blacken properly | [SUPPLIER: Du-Lite] |
| Colloidal iron | Excess red iron oxide in suspension → loose red film | Desludge and skim; supplier rectifier additive; improve cleaning | [SUPPLIER: Hubbard-Hall white paper] |
| Contaminated bath | Non-ferrous metals, etc. | Supplier restoring chemicals | [LIT: MIL-HDBK-205A §5.3.2.2.6] |

> ⚠ **WARNING — Sludge under a gas-fired tank.** "Sludge on the bottom of gas-heated tanks can cause overheating and violent eruption. Clean the bath regularly" [SUPPLIER: Martech]. This answers in part the question of whether the MIL-HDBK-205A warning on bottom heating under sludge applies to black oxide (open question C1): at least one supplier says it does. Desludge on a fixed schedule, and never on a boiling bath.

## 6.6 Rinsing, Sealing, Drying and Oiling

### 6.6.1 Rinsing

1. **Transfer immediately.** Keep the time from bath to rinse as short as possible to prevent red off-colour [SUPPLIER: Hubbard-Hall TDS]. Hot parts flash-dry the solution and leave corrosive salt deposits that appear as splotchy red-brown film [SUPPLIER: Hubbard-Hall white paper].
2. **First rinse:** overflowing, bottom-fed cold rinse [SUPPLIER: Hubbard-Hall TDS; Du-Lite]. MIL-DTL-13924F requires an ambient-water rinse for all classes [SPEC: §3.4.1]. MIL-HDBK-205A describes an overflowing warm rinse in which parts stay until cool enough to prevent red off-colour, with agitation or raising and re-immersing [LIT: MIL-HDBK-205A §5.3.2.3.1].
3. **Heavy parts:** do not remove heavy parts from the rinse before they have cooled; premature removal causes a tenacious red film [SUPPLIER: Hubbard-Hall white paper].
4. **Mist rinse:** if solution dries on parts before rinsing, use a very fine mist. Coarse drops cause steam eruptions at the bath surface, and the water dilutes the bath [LIT: MIL-HDBK-205A §5.3.2.3.3; SUPPLIER: Hubbard-Hall white paper].
5. **Final rinse:** a cold overflowing rinse to remove the last traces of salt [LIT: MIL-HDBK-205A §5.3.2.3.4]. Thorough final rinsing protects the sealant from contamination [SUPPLIER: Hubbard-Hall TDS].
6. **Rinse maintenance:** discard the warm rinse before it becomes too contaminated to rinse effectively; treat before discharge [LIT: MIL-HDBK-205A §5.3.2.3.2].

Du-Lite advises against a hot-water boil-out tank, because it deposits residual chemicals that stain all parts processed afterwards [SUPPLIER: Du-Lite].

### 6.6.2 Sealing and preservative (Class 1)

- MIL-DTL-13924F: Class 1 is sealed with **non-chromated** sealers per the sealer manufacturer [SPEC: §3.4.2]. The chromic-acid dip of §3.4.3 is for Classes 2 and 3 only.
- The supplementary preservative is applied to clean, dry parts immediately after the final processing stage, or after the HE bake if one is required [SPEC: §3.11, §3.10].
- With a water-displacing sealer, parts need not be dried first; the displaced water collects at the bottom of the oil tank and is drained off [SUPPLIER: Du-Lite]. Supplier example: 1 min immersion [SUPPLIER: Hubbard-Hall TDS]. This applies to Branch A only (TAB-04-01); parts that need an HE bake are dried and baked first, and the sealer's position relative to the bake is open (E41).
- Preservative selection is covered in Chapter 9.

> ℹ **NOTE — Older sequences used dichromate.** Older Class 1 sequences (MIL-C-13924C era) included a sodium dichromate "neutralize" dip after rinsing [LIT: Altmayer 1999, quoting MIL-C-13924C Table 2], and MIL-HDBK-205A describes a chromate rinse [LIT: MIL-HDBK-205A §5.3.1]. **MIL-DTL-13924F requires Class 1 to be chrome-free** ("boiling chrome-free alkaline oxidizing solution" and non-chromated sealers) [SPEC: §3.4, §3.4.2]. Do not copy old sequences into a current work instruction.

### 6.6.3 HE relief bake

For parts at 39 HRC and above, the bake follows the final water rinse and precedes the preservative [SPEC: MIL-DTL-13924F §3.10], per AMS2759/9 Table 1 unless otherwise specified [SPEC: §4.4.4]. The parts must therefore be dried, baked and only then oiled (TAB-04-01, Branch B). The bake must start within the time limit set by AMS2759/9. A 1999 training article gave "within 4 h of black oxide application" [LIT: Altmayer 1999]. Confirm the limit from the current AMS2759/9 (open question E14). Chapter 9 covers the bake in detail.

## 6.7 Difficult Materials and Parts

| Material / part | Issue | Guidance | Source |
|---|---|---|---|
| Hardened steels, tool steels | Harder to blacken; HE and caustic-embrittlement risk | Longer single bath or two-bath practice (TAB-06-02); stress relief and HE controls (5.2, 6.6.3) | [SUPPLIER: Du-Lite]; [SPEC: MIL-DTL-13924F §3.2.1, §3.10, §6.1] |
| High-chromium steels (non-stainless) | Red/mahogany with short immersion or hot entry | ≤ 141 °C (285 °F), 45–60+ min, or two-bath | [SUPPLIER: Hubbard-Hall white paper] |
| Nickel steels | Difficult | Two-tank method with purifier (TAB-06-02) | [SUPPLIER: Du-Lite] |
| Carburized parts | Temper limit | Do not exceed 149 °C (300 °F) in the alternate two-stage method | [LIT: Altmayer 1999] |
| Cast and malleable iron | Class 1 substrate; castings with > 0.5 % Si may turn red in 1–14 days | Use the supplier's process for cast iron; some products do not blacken cast iron and need a separate product | [SPEC: MIL-DTL-13924F §1.2]; [SUPPLIER: Du-Lite; Hubbard-Hall TDS] |
| High-carbon and alloy steels | Carbon and non-ferrous alloying elements are not converted; powdery or off-colour areas | Cleaning/pickling; supplier advice | [LIT: Altmayer 1999] |
| Stainless parts | Do not blacken in Class 1 | Chapter 8 (Classes 2–4) | [SUPPLIER: Hubbard-Hall TDS; Du-Lite] |
| Assemblies with non-ferrous parts | Bath contamination; aluminium destroys the bath; soft solder damaged | Disassemble, or reject the job | [SUPPLIER: Du-Lite]; [LIT: MIL-HDBK-205A §5.3.2.2.6] |
| Tubes, blind holes | Water eruption on entry; solution entrapment | Drain and dry before entry; orient to drain; thorough rinsing | [LIT: MIL-HDBK-205A §5.3.2.2]; open question E4 |
| Machined high-strength parts (e.g. aircraft cylinder barrels) | Specks and hairline cracks after black oxide, linked to bath composition and machining residual stress | Stress relief; bath chemistry per customer/supplier. A patent reports that changing the bath ratio (60 % NaOH / 40 % NaNO₂) substantially prevented specks and cracks in test pieces | [LIT: US Patent 6,585,832] |
| Mixed-metal fixtures | Galvanic red cast varying load to load | Mild-steel, single-metal fixtures; insulate stainless barrel saddles | [SUPPLIER: Hubbard-Hall white paper] |

## 6.8 Troubleshooting

**TAB-06-03 — Troubleshooting matrix, hot black oxide on steel**

| Symptom | Likely causes | Corrective action | Source |
|---|---|---|---|
| Parts do not blacken | Bath hot but not boiling | Bring to a rolling boil; check heat and load | [SUPPLIER: Du-Lite] |
| Loose red film, wipes off | Bath dropped below rolling boil > 2 min under load; scorching at heaters or flues; high colloidal iron | Increase heat or reduce load; agitate, add heaters, enlarge flue area; desludge, skim, rectifier; improve cleaning | [SUPPLIER: Hubbard-Hall white paper] |
| Tenacious red film, does not wipe off | Heavy parts removed from rinse before cool; long transfer | Shorten transfer; fine mist spray rinse; keep heavy parts in rinse until cool | [SUPPLIER: Hubbard-Hall white paper]; [LIT: MIL-HDBK-205A §5.3.2.3.1] |
| Splotchy red-brown over thin grey-black | Flash-drying of salts during transfer | Shorten transfer; spray rinse | [SUPPLIER: Hubbard-Hall white paper] |
| Red or mahogany on high-Cr steels | Immersion too short; entry too hot | ≤ 141 °C, 45–60+ min, or two-bath | [SUPPLIER: Hubbard-Hall white paper] |
| Red cast, inconsistent load to load | Galvanic couple stainless–mild steel in bath | Mild-steel tank and fixtures; insulate stainless; no mixed-metal fixtures | [SUPPLIER: Hubbard-Hall white paper] |
| Red or green work | Temperature too high | Lower boiling point 0.5–3 °C (1–5 °F) by water addition | [SUPPLIER: Du-Lite] — ⚠ conflicts with the next row: Hubbard-Hall attributes green to a bath that is too **cold**. Check the actual boiling point before acting (open question E32) |
| Green cast | Operating at or below ≈ 135 °C (275 °F) | Raise boiling point by evaporation or salt | [SUPPLIER: Hubbard-Hall white paper] |
| Red iron oxide build-up, red smut | Operating near or above 149 °C (300 °F) | Lower boiling point | [SUPPLIER: Hubbard-Hall TDS]; [LIT: MIL-HDBK-205A §5.3.2.2.1] |
| Reddish haze after cold rinse (new bath) | Temperature too high during break-in | If it wipes off, lower temperature | [SUPPLIER: Du-Lite] |
| Brown-green with black specks | Inadequate cleaning: scale, heat-treat marks, burnt oil | Improve cleaning and pickling; scrub a test part to confirm | [SUPPLIER: Hubbard-Hall white paper] |
| Blotchy finish | Poor cleaning; uneven buffing; old oxide remaining; mixed metals in part | Clean, strip old oxide, check part material | [SUPPLIER: Du-Lite] |
| Smut on work | Scum or suspended sludge | Skim; desludge | [LIT: MIL-HDBK-205A §5.3.2.2.5] |
| Cloudy stain | Rinse after cleaner too hot; cleaner residue | Warm rinse ≈ 66 °C (Du-Lite system) | [SUPPLIER: Du-Lite] |
| White specks | Cold rinse after cleaner (Du-Lite system) | Warm rinse ≈ 66 °C | [SUPPLIER: Du-Lite] |
| Brown foam on surface | Heat input too high | Turn heat down | [SUPPLIER: Du-Lite] |
| Parts turn red days after processing | Excess Si (> 0.5 %) in cast metal; or inadequate rinsing/oiling | Use supplier's cast-iron process; check rinse and preservative | [SUPPLIER: Du-Lite]; [PRACTICE] |
| Eruption / boil-over | Crusted salts not mixed; hot water added; water into non-boiling bath; sludge under gas firing | Mix before heating; cold/room-temp water only, into boiling bath, via diffuser; desludge | [SUPPLIER: Du-Lite; Martech] |
| Violent boiling, bath contamination | Non-ferrous metals in bath | Remove; restoring chemicals or dump | [LIT: MIL-HDBK-205A §5.3.2.2.6] |
| Loose film, poor corrosion resistance | Immersion too long | Return to qualified time | [LIT: Altmayer 1999] |
| Poor salt-spray / corrosion results | Missing or poor preservative; poor cleaning; delayed or missing bake; bare storage | Check preservative application; water-break; bake timing; packaging | [LIT: Altmayer 1999] |
| Oxalic test borderline/poor | Thin or defective coating — time, temperature, cleaning | Review the parameters above; reprocess per 6.9 | [SPEC: MIL-DTL-13924F §4.4.2] |

[FIG-06-03] Defect atlas — **real photographs only** (route P in IMAGE_PLAN.md), from deliberately produced defects on scrap coupons of the shop's own materials: good charcoal-black finish; loose red film; tenacious red film; splotchy red-brown; green cast; brown-green with specks; blotchy finish; smut on white cloth. Each tile captioned with the observed symptom and the **possible** causes in TAB-06-03 — a colour suggests causes to check; it does not diagnose them. Until real photos exist, the figure is a grey grid marked "PLACEHOLDER — NOT FOR INSPECTION".
<small>No AI prompt — evidence figure. Photographing instructions: fixed distance, diffuse daylight-balanced light, grey card and scale bar in frame, coupon ID, material and bath conditions recorded.</small>

## 6.9 Stripping and Reprocessing

MIL-DTL-13924F classifies spottiness or streaking as unsatisfactory and grounds for reprocessing [SPEC: MIL-DTL-13924F §3.7]. Any failed sample rejects the whole lot [SPEC: §4.3]. Reprocessing is therefore a normal part of the process and must be controlled.

**Procedure outline:**

1. **Disposition** through the nonconformance process (NCR; Chapter 14). Reprocessing must be authorized, and some customers require their approval [PRACTICE].
2. **Remove preservative** (degrease).
3. **Strip the oxide.** Du-Lite: 50 % hydrochloric acid (20 °Bé) / 50 % water, room temperature, about 10 s; longer exposure etches the parts and dulls the new finish [SUPPLIER: Du-Lite].
4. **Rinse**, clean, water-break check.
5. **Reprocess** through the full sequence.
6. **Re-test** the reprocessed lot as a new lot.

> ⚡ **CAUTION — Reprocessing hardened parts.** Each strip adds acid exposure, so hydrogen and metal removal accumulate. For parts at 39 HRC and above, every reprocess cycle repeats the HE controls (bake per AMS2759/9) [SPEC: MIL-DTL-13924F §3.10]. Limit the number of reprocess cycles in the work instruction, and record each cycle on the traveller. Check dimensions on close-tolerance parts after stripping [PRACTICE].

## Chapter 6 — Key Points

- Class 1 requires a **boiling**, chrome-free alkaline oxidizing bath; Table I guidance is 141–152 °C, 5–60 min. Supplier windows are typically 141–146 °C.
- Sections 6.2–6.3 compare sources; the WI follows one product's current instructions. The common principles: cold water first, salt added slowly with stirring, heat off at the start, exhaust on, never add salt as a solution.
- Set the heat to a rolling boil and control temperature only with water and salt. A hot bath that is not boiling will not blacken.
- Add water only to a boiling bath, above the surface (e.g., via the wall diffuser), as the product's instructions direct (TAB-06-04). Mix crusted salts before reheating.
- Desludge and skim regularly; sludge under gas firing can cause eruption.
- Transfer to the rinse immediately; the suppliers link red defects to slow transfer and loss of boil (colour suggests causes, it does not diagnose them).
- Class 1 is sealed with non-chromated sealers; old dichromate sequences do not meet Rev F.
- Bath analysis methods and limits must come from the supplier; boiling point alone does not show drift in ratio, carbonate or iron.
- Reprocessing is controlled, recorded and repeats HE controls on hardened parts.

## Chapter 6 — Sources

- MIL-DTL-13924F (2023) §3.3–§3.4.2, §3.7, §3.10–§3.11, §4.3, §4.4, Table I.
- MIL-HDBK-205A (1985) §1.5, §5.1.3, §5.2, §5.3 — OCR text; uncertain values flagged.
- Hubbard-Hall: *Liquid Black Magic ABM TDS*; *Off-Colored Black Oxide Finishes* white paper; *Bob's Brain: Black Oxide*.
- Du-Lite: *Oxiblak Operating Instructions*.
- Martech: *Blackon-S* product page. https://www.martechholdings.com/black-oxides-blackon-s.html
- F. Altmayer, "Training 'Colombo' — Part VI", *Plating & Surface Finishing*, Aug. 1999, pp. 24–26. https://sterc.org/pdf/p0899b.pdf
- US Patent 6,585,832 (black oxide bath composition and cylinder-barrel specks/cracks).
- finishing.com discussion threads (practitioner forum — secondary).
