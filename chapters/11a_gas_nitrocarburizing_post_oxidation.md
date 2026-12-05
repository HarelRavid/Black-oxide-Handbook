# Chapter 11A — Gas Nitrocarburizing with Post-Oxidation: Black Nitriding (MIL-DTL-13924F Class 5)

> 🛈 **Draft status:** study and engineering-planning content, not an approved work instruction. Sequences and values are inputs to a product-specific site WI, written from the supplier's current instructions and approved on site (Chapter 0).

> ℹ **NOTE — Chapter 11 has two parts.** 11A (this file) covers the gas route in full; 11B covers salt-bath nitrocarburizing, oxidizing and QPQ (Tenifer/Tufftride/Melonite) in full. Sections 11.1–11.3 (definition, compliance map, materials) apply to both.

Gas nitrocarburizing with post-oxidation produces a black, wear-resistant surface. It does this by diffusing nitrogen and carbon into the steel to form a hard compound layer, then growing a thin oxide on top. MIL-DTL-13924F added it to the black-coating specification in 2023 as Class 5, "Black nitriding processes as appropriate" [SPEC: MIL-DTL-13924F §1.2]. Unlike Classes 1–4, it is a **thermochemical diffusion treatment** carried out in a furnace with a controlled atmosphere. Setting up and operating such a line is a heat-treating undertaking, with its own specifications, pyrometry requirements and gas hazards.

This chapter assumes the science of Chapter 2.10: ammonia dissociation, the nitriding potential K_N, the Lehrer diagram, the compound layer and diffusion zone, porosity, and post-oxidation.

> ⚠ **WARNING — This process uses toxic, flammable and oxidizing gases at around 500–600 °C.** Ammonia, hydrogen (from dissociation), carbon-bearing gases (endothermic gas, CO, CO₂, CH₄) and, in some processes, nitrous oxide are involved. Read 11.12 and Chapter 15 before designing or operating a line. Furnace and gas-system design must follow the equipment manufacturer and the applicable local safety codes. This chapter does not replace either.

## 11.1 What It Is and Where It Is Used

**Definition.** "Ferritic" nitrocarburizing (FNC) means the treatment is carried out while the steel's **core** stays ferritic — below the temperature at which that steel begins to transform to austenite. One furnace supplier describes this as "below the A1 temperature (about 760 °C)" [SUPPLIER: Surface Combustion, *FNC Processes & Applications*]; the actual A1 depends on the steel's composition, so that figure is a supplier's round number, not a limit. The **surface** is a separate question: once it is enriched in nitrogen and carbon, its phases are governed by the Fe–N and Fe–N–C systems, whose boundaries lie at lower temperatures than the core's A1 (Ch 2 §2.10.3) [LIT: Somers, DTU; *Acta Materialia* 2013, phase transformations in the nitrocarburizing surface of carbon steels *(metadata only)*]. Which temperature keeps a given steel's surface zone in the intended condition is a question for the metallurgist and the process specification (open question E45). Nitrogen from dissociated ammonia diffuses into the steel and reacts with nitride-forming elements (Fe, Cr, Al) [SUPPLIER: Surface Combustion]. Nitrocarburizing is performed at 540–590 °C, and its main objective is a compound layer with good wear and tribological performance [LIT: Somers, DTU]. When a post-oxidation step follows, the surface turns black. That combination is what the trade calls "black nitriding" [SUPPLIER: Surface Combustion — e.g. N₂ + N₂O "for blackening"].

**Benefits claimed in the literature:**

- Higher surface hardness, wear resistance and anti-galling.
- Improved lubricity, corrosion resistance and fatigue life.
- Low distortion, because of the low process temperature [SUPPLIER: Surface Combustion].
- Better atmospheric corrosion performance from the compound layer, "particularly after post-oxidation" [LIT: Somers, DTU].
- Fatigue improvement from the diffusion zone, which produces compressive residual stress [LIT: Somers, DTU].

**Typical uses.** Firearm components, hydraulic and automotive parts, and parts needing wear resistance plus a black finish. This is the same market in which the salt-bath variants (Tenifer, Melonite, QPQ) are known (11.10) [LIT: encyclopaedic; trade].

**TAB-11-01 — Class 1 black oxide vs Class 5 black nitriding**

| Aspect | Class 1 hot black oxide | Class 5 gas nitrocarburizing + post-oxidation |
|---|---|---|
| Nature | Conversion coating (oxide) | Diffusion treatment (compound layer + diffusion zone) + oxide |
| Medium | Boiling aqueous caustic–nitrate bath | Furnace atmosphere: NH₃ + carrier gases; then oxidizing gas |
| Temperature | 141–152 °C [SPEC: Table I] | ≈ 540–590 °C nitrocarburizing [LIT: Somers] |
| Layer | ≈ 1 µm magnetite [LIT/SUPPLIER] | Compound layer, e.g. ≈ 13–18 µm on carbon steel [SUPPLIER: Surface Combustion], + diffusion zone + thin oxide |
| Dimensional change | None appreciable [SPEC: §6.3.1] | Growth possible — must be established per part [UNVERIFIED, E9] |
| Surface hardness | Unchanged | Increased |
| Effect on part | Must not reduce hardness [SPEC: §3.3] | Process temperature near or above many tempering temperatures; material selection critical (11.3) |
| MIL-DTL-13924F tests | Colour/smut, oxalic, HE, workmanship | The same — and nothing on the layer itself [SPEC: §3.7, §3.8, §3.10, §3.12] |
| Layer requirements | — | From drawing / heat-treat spec (AMS2759/12 etc.) |
| Accreditation | Nadcap Chemical Processing | Nadcap Heat Treating [to verify] |

## 11.2 Compliance Map

### 11.2.1 What MIL-DTL-13924F requires for Class 5

| Clause | Requirement for Class 5 |
|---|---|
| §1.2 | Class 5: "Black nitriding processes as appropriate" |
| §3.1 | Materials from manufacturers with demonstrated, proven performance |
| §3.2–3.2.2 | Cleaning, water-break, stress relief ≥ 39 HRC, coating as final process |
| §3.3 | Controlled time and temperature per the manufacturer; must not reduce hardness, enter the temper-embrittlement range, or cause embrittlement |
| §3.3.1 | No pitting or intergranular attack |
| §3.7 | Complete coverage; smut test; charcoal/soot black; no reddish-brown or green smut |
| §3.8 | Oxalic acid spot test — **Class 5 included** |
| §3.10 | HE relief for parts ≥ 39 HRC after coating |
| §3.11 | Supplementary preservative per end item |
| §3.12 | Workmanship |
| Table I | Class 5: process, temperature and time "in accordance with manufacturer's process" |
| §6.3.9 | "Detailed process steps and OQE will be further defined in the future revisions as this specification matures" |

[SPEC: MIL-DTL-13924F]

### 11.2.2 What MIL-DTL-13924F does not cover

MIL-DTL-13924F says nothing about compound-layer thickness or phase, porosity, diffusion-zone depth, surface hardness, hardness profile, pyrometry, atmosphere control or distortion. For these, the drawing or contract must call up a heat-treat specification. The candidates are:

- **SAE AMS2759/12C** (September 2025), *Automated Gaseous Nitrocarburizing Controlled by Potentials*: produces a continuous compound zone (white layer) "with controlled extent of porosity" by a gaseous process. The process is automatically controlled to maintain nitriding and carburizing potentials, so that the nitrogen and carbon content of the compound zone is repeatable. That content influences wear and corrosion resistance, ductility and fatigue strength [SPEC: AMS2759/12C scope].
- **SAE AMS2753D** (salt-bath route) — see Chapter 11B.
- **SAE AMS2759/10**: automated gaseous nitriding controlled by nitriding potential; links K_N values to classes of white layer [LIT: gas-nitriding literature citing AMS2759/10 — to verify].
- **SAE AMS2759** (general heat treatment of steel parts) and **AMS2750** (pyrometry) [to verify current revisions; AMS2750H indicated by an instrument supplier [LIT: Eurotherm]].

> ⚡ **CAUTION — Contract review is essential for Class 5.** A drawing that says only "MIL-DTL-13924F Class 5" gives you no layer requirement to work to. Before quoting, ask for (TAB-03-04):
> - the heat-treat specification;
> - compound-layer thickness and porosity limits;
> - diffusion depth;
> - surface or case hardness;
> - corrosion requirement (if any);
> - dimensional allowances;
> - the preservative.
>
> Record the answers on the contract review form.

### 11.2.3 Accreditation and customer approvals

Heat treating is a Nadcap special process [LIT: Eurotherm]. Black nitriding for aerospace or defense primes will normally require Nadcap Heat Treating accreditation and the prime's own approval, in addition to MIL-DTL-13924F compliance [PRACTICE — to verify with target customers; open question B12].

## 11.3 Materials

| Topic | Guidance | Source |
|---|---|---|
| Suitable materials | Carbon steel, ductile iron, cast iron and most ferrous metals | [SUPPLIER: Surface Combustion] |
| Alloy effect | Higher alloy content reduces diffusion-zone depth; nitride formers (Cr, Al, Mo, V, Ti) raise hardness via precipitates | [SUPPLIER: Surface Combustion; Somers] |
| Prior heat treatment | Parts should be hardened and tempered before FNC | [SUPPLIER: Surface Combustion] |
| Stress relief | Stress-relieve **below the FNC temperature** before processing | [SUPPLIER: Surface Combustion] |
| Tempering temperature | The process must not reduce hardness or reach the temper-embrittlement range [SPEC: MIL-DTL-13924F §3.3]. At ≈ 540–590 °C, the part's tempering temperature must be above the process temperature, or the core will soften | [SPEC]; [PRACTICE — confirm margin with metallurgist] |
| Distortion and growth | Low distortion is claimed, because of the low temperature [LIT]. The compound layer adds new phases at the surface, and dimensional growth must be measured on qualification parts | [SUPPLIER: Surface Combustion]; [UNVERIFIED — E9] |
| Stainless steels | Nitrocarburizing stainless needs specific activation; low-temperature hardening of stainless below 440 °C is a different process | [LIT: Somers] — out of scope here |

> ✍ **AUTHOR'S NOTE — GOOD PRACTICE.** Get the steel grade, the heat-treat condition **and the tempering temperature** for every Class 5 job before quoting. A part tempered at 200 °C will lose its hardness at 570 °C, whatever the drawing says. If the customer cannot give the tempering temperature, the job cannot be planned safely.

## 11.4 Line Design

### 11.4.1 Furnace types

**TAB-11-02 — Furnace types for gaseous nitrocarburizing and post-oxidation**

| Type | Features | Limitations | Source |
|---|---|---|---|
| Batch integral quench (BIQ) | FNC, post-oxidation (also carbonitriding, carburizing); cycles of 3–4 h; automated load/unload; oil/polymer quench; atmosphere cooling with top cool | Not recommended for classical gas nitriding (no retort) | [SUPPLIER: Surface Combustion] |
| FNC quench furnace (round design) | Smaller footprint and volume; top cool option; automated load/unload | Cannot run processes above 677 °C (1250 °F) | [SUPPLIER: Surface Combustion] |
| Pit furnace with retort | Nitriding, nitrocarburizing, oxynitriding, pre-oxidation, post-oxidation (bluing and blackening); custom sizes; retort and load removable; top cool option | Atmosphere piping disconnected during load/unload; slower cooling than oil quench; not productive for short cycles | [SUPPLIER: Surface Combustion] |
| Cover-and-base (bell) | Piping, probes and flue stay connected during loading; several bases can share one heating cover | — | [SUPPLIER: Surface Combustion] |
| Horizontal retort ("Metalined") | No pit required; fast atmosphere change; faster cooling than pit; automated loading | Load must stay in the furnace until part temperature is low | [SUPPLIER: Surface Combustion] |
| Continuous furnace | Automated, high productivity for similar parts; quench available | Not designed for large parts | [SUPPLIER: Surface Combustion] |

**Retort-based convection furnaces.** Retort-based nitriding and FNC is described as a complex process. Convection, and uniform gas exposure across the workload, are crucial [LIT: Seco/Warwick, *Thermal Processing*, Fall 2015].

### 11.4.2 Gas supply and atmosphere

Process atmospheres are ammonia-based, with carrier or diluent gases. TAB-11-03 shows how much ammonia remains undissociated in a range of systems [SUPPLIER: Surface Combustion].

**TAB-11-03 — Example FNC atmosphere systems and residual NH₃**

| System | Residual NH₃ (as reported) |
|---|---|
| Ammonia | 55 % |
| Ammonia / nitrogen | 55 % |
| Ammonia / endothermic (RX) gas | 42 % |
| Ammonia / N₂ / CO₂ | 21 % |
| Ammonia / N₂ / CO | 20 % |
| Ammonia / N₂ / CH₄ | 22 % |
| Ammonia / N₂ / air | 24 % |
| Ammonia / exothermic (DX) gas | 20 % |

For cast iron, the same source lists three atmospheres:

- 40 % endothermic gas + 60 % ammonia;
- 35 % N₂ + 5 % CH₄ + 60 % ammonia;
- 40 % ammonia + 55 % N₂ + 5 % CO₂ [SUPPLIER: Surface Combustion].

Other carbon carriers in use include methanol, endothermic gas, methane, propane, CO and CO₂ [LIT: Seco/Warwick 2015].

Commercial gas processes are associated with particular gas systems, for example:

- NH₃ + N₂ + CH₄ (ε or γ′ layers);
- RX + NH₃ (ε);
- NH₃ + CO₂ + N₂, with N₂ + N₂O used for blackening (ε with deep diffusion and black oxide) [SUPPLIER: Surface Combustion].

**Oxidizing gases for pre- and post-oxidation:** air, steam (H₂O) or nitrous oxide (N₂O) [SUPPLIER: Surface Combustion; *Metals* 2019; core.ac.uk 16MnCr5 study].

**Gas-train elements** (combine with the furnace manufacturer's design):

- Anhydrous ammonia storage and supply (Chapter 15).
- Mass-flow controllers for each gas.
- A nitrogen supply, including an **N₂ emergency flow line** for safe purge on failure [SUPPLIER: UPC/Nitrex nitriding control solutions].
- An ammonia dissociator, where dissociated ammonia is used as a gas source [SUPPLIER: UPC/Nitrex; Surface Combustion].
- An effluent-gas neutralizer, burner or rich-fume incinerator [SUPPLIER: UPC/Nitrex; Surface Combustion].
- Pressure control and power control [SUPPLIER: UPC/Nitrex].

### 11.4.3 Atmosphere analysis and potential control

Controlling the potentials is the core of the process (2.10.3). The compound layer depends on K_N:

  K_N = p(NH₃) / p(H₂)^(3/2)          (11.1)

[SUPPLIER: Surface Combustion; Somers]

| Instrument | Function | Source |
|---|---|---|
| Hydrogen analyzer (e.g. thermal-conductivity type with sampling system) | Measures H₂ in the furnace atmosphere, and hence ammonia dissociation; basis for calculating K_N | [SUPPLIER: UPC/Nitrex, H2Smart] |
| Oxygen probe for nitrocarburizing | Used with the H₂ analyzer for nitrocarburizing control, and for pre- and post-oxidation control | [SUPPLIER: UPC/Nitrex, Nitrocarb probe] |
| Oxygen probe for K_N | Oxygen probes can measure nitriding potential when fully dissociated ammonia is used on the reference side | [LIT: US Patent 6,024,893] |
| NH₃ analyzer / gas analysis at a sample point | Continuous measurement of K_N variation at the sample point, with automatic adjustment | [LIT: Seco/Warwick 2015] |
| Controller / SCADA | Recipe execution, K_N and K_C set-points, alarms, records | [SUPPLIER: UPC/Nitrex] |

Control packages are marketed as configured to meet AMS2759/10, AMS2759/12, AMS2750 and Nadcap [SUPPLIER: UPC/Nitrex brochure]. This is a supplier statement; compliance is demonstrated by the shop.

[FIG-11-01] Gas nitrocarburizing line schematic: NH₃ tank → vaporizer → mass-flow controllers (NH₃, N₂, CO₂/endo, N₂O/air) → furnace retort with fan; sample line from furnace to H₂ analyzer and O₂ probe → controller computing K_N/K_C → feedback to MFCs; furnace exhaust → effluent burner/neutralizer → stack; N₂ emergency purge line; gas detectors (NH₃, CO, H₂) in the room; separate washer and quench/cooling station.
<small>AI prompt: "Engineering P&ID-style schematic of a gas nitrocarburizing furnace installation. Left: 'NH3 storage' tank → 'vaporizer' → manifold of four 'MFC' boxes labelled NH3, N2, CO2/Endo, N2O/air → into a 'Retort furnace (fan, heaters)'. Sample line from furnace to 'H2 analyzer' and 'O2 probe' → 'Controller (KN, KC)' with feedback arrows to MFCs. Furnace exhaust → 'Effluent burner / neutraliser' → stack. Dashed line 'N2 emergency purge'. Room gas detectors labelled NH3, CO, H2. Side boxes 'Pre-wash' and 'Cooling / quench'. Clean technical line drawing, white background, sans-serif."</small>

### 11.4.4 Exhaust, burn-off and room ventilation

- Furnace effluent contains ammonia, hydrogen and, depending on the carrier, CO. It must be burned or neutralized before discharge. Companion equipment listed in the literature includes a rich-fume incinerator and an effluent-gas neutralizer [SUPPLIER: Surface Combustion; UPC/Nitrex].
- Room ventilation and gas detection for NH₃, CO and H₂, per the risk assessment (11.12).

### 11.4.5 Washing and fixturing

- **Washer.** Parts must be thoroughly cleaned before treatment [SUPPLIER: Surface Combustion]. Use an industrial washer whose cleaning chemistry leaves no residues that interfere with nitriding (chlorinated residues, silicones) [PRACTICE — confirm with furnace supplier].
- **Fixtures.** Heat-resistant alloy baskets and fixtures that allow gas flow to every surface. Nitriding embrittles fixtures over time, so they must be inspected [PRACTICE].
- **Masking.** In gas nitriding, masking requires plating (e.g. a plated stop-off); in ion nitriding it is mechanical [SUPPLIER: Surface Combustion].

### 11.4.6 Utilities

Electric or gas heating per the furnace design; cooling water for quench or retort cooling; compressed air; nitrogen (bulk or generator — an "NX nitrogen atmosphere generator" is listed as companion equipment [SUPPLIER: Surface Combustion]); anhydrous ammonia storage; electrical supply for the analyzers and controls.

## 11.5 Process Cycle — Step by Step

The generic cycle has five stages [SUPPLIER: Surface Combustion]:

1. **Pre-oxidize / pre-heat.**
2. **Purge in with nitrogen.**
3. **Introduce process gases** (nitrocarburize).
4. **Purge out / process cool.**
5. **Post-oxidize** (if required — for Class 5 it is required for the black finish).

**TAB-11-04 — Expanded process sequence**

| Step | Action | Purpose / control | Source |
|---|---|---|---|
| 0. Pre-requisites | Parts hardened and tempered; stress-relieved below FNC temperature; contract requirements known | Avoid distortion and core softening | [SUPPLIER: Surface Combustion]; [SPEC: MIL-DTL-13924F §3.2.1, §3.3] |
| 1. Clean | Thorough cleaning; water-break where applicable | Uniform nitriding; MIL §3.2 | [LIT]; [SPEC] |
| 1a. Optional activation | Pre-oxidize (N₂O or H₂O), shot blast, machine, phosphate coat or acid etch | Activates surfaces that resist nitriding | [SUPPLIER: Surface Combustion] |
| 2. Load | Fixtures allowing gas access; load thermocouples per pyrometry plan | Uniform temperature and gas exposure | [LIT: Seco/Warwick]; AMS2750 |
| 3. Pre-heat / pre-oxidize | In air or oxidizing gas, as per recipe | Clean and activate surface | [SUPPLIER: Surface Combustion] |
| 4. Purge in | Nitrogen purge of air before flammable process gases | Safety — no flammable mixture | [SUPPLIER: Surface Combustion] |
| 5. Nitrocarburize | Temperature typically in 540–590 °C range [LIT: Somers]; K_N and K_C controlled to recipe; time per required layer | Compound layer and diffusion zone | [LIT]; [SPEC: AMS2759/12 scope] |
| 6. Purge out / cool | Nitrogen purge of process gases; cool per recipe | Safety; layer stability | [SUPPLIER: Surface Combustion] |
| 7. Post-oxidize | Oxidizing gas (air, steam, N₂O) at recipe temperature and time | Black oxide on compound layer; corrosion resistance | [SUPPLIER: Surface Combustion; *Metals* 2019; 16MnCr5 study] |
| 8. Cool and unload | Below safe handling temperature; purged atmosphere | Safety | [PRACTICE] |
| 9. Post-treatment | Oil or wax impregnation; preservative per end item | Corrosion protection | [SPEC: MIL-DTL-13924F §3.11] |
| 10. HE relief | If ≥ 39 HRC per MIL §3.10 | Spec requirement | [SPEC] — see 11.8 note |
| 11. Inspect and test | Per 11.9 | Acceptance | — |

**Recipe parameters from the literature (examples only — not recipes):**

- One study nitrocarburized low-carbon steel at 560 °C, then oxidized it in air or steam [LIT: *Metals* 2019].
- A study on 16MnCr5 introduced nitrous oxide with ammonia, which cut nitriding time from 3 to 2 h. Raising the nitrocarburizing temperature from 550 to 580 °C cut that phase from 4 to 3 h. Post-oxidation was lengthened from 3 to 4 h to thicken the oxide and improve corrosion resistance [LIT: core.ac.uk 53526477].
- Pit-furnace cycles of about 590–610 °C appear in one supplier's time-temperature chart [SUPPLIER: Surface Combustion].
- BIQ cycles are 3–4 h [SUPPLIER: Surface Combustion].

[FIG-11-02] Class 5 cycle chart: temperature (y) and gas atmosphere bands (x = time). Segments: pre-heat/pre-oxidize in air (~350–450 °C, label "per recipe"); N₂ purge; ramp to nitrocarburizing temperature (~570 °C) with NH₃ + carrier, K_N set-point band shown on a secondary axis; N₂ purge out; post-oxidation (air/steam/N₂O) at recipe temperature; cool under N₂; unload.
<small>AI prompt: "Heat-treatment cycle chart with two stacked panels. Top: temperature °C vs time, segments labelled 'pre-heat / pre-oxidize (per recipe)', 'N2 purge', 'nitrocarburize ~570 °C', 'N2 purge out', 'post-oxidize', 'cool under N2', 'unload'. Bottom: coloured horizontal bands showing atmosphere in each segment: 'air', 'N2', 'NH3 + carrier (KN, KC controlled)', 'N2', 'air / steam / N2O', 'N2'. Secondary small line showing 'KN set-point band' during nitrocarburizing. Clean scientific chart style, white background, sans-serif."</small>

## 11.6 Process Parameters and Control Windows

This handbook does not publish a production recipe for Class 5. Control windows must come from three places:

1. The heat-treat specification called up by the customer (e.g. AMS2759/12C), held under licence.
2. The furnace and control-system supplier, for the specific equipment and gas system.
3. The shop's own qualification work (11.7, 11.9).

**What the recipe must define** (minimum content of a qualified Class 5 recipe):

| Parameter | Notes |
|---|---|
| Material(s) and prior condition | Grade, hardness, tempering temperature |
| Cleaning and activation method | Including pre-oxidation if used |
| Load configuration | Fixtures, maximum load, spacing, load thermocouple locations |
| Pre-heat / pre-oxidation | Atmosphere, temperature, time |
| Purge | Gas, flow, time or number of volume changes, O₂ end-point if measured |
| Nitrocarburizing | Temperature and tolerance; time; gas flows; K_N set-point and tolerance; K_C set-point and tolerance |
| Post-oxidation | Gas, temperature, time |
| Cooling | Method, atmosphere, rate if specified |
| Post-treatment | Oil/wax/preservative |
| Acceptance tests | Per 11.9 |

> ⚡ **CAUTION — Recipe changes are process changes.** A change to temperature, time, K_N, K_C, gas system or post-oxidation alters the layer. Treat any such change as a process change requiring re-qualification and, where customers require it, their approval [PRACTICE].

## 11.7 Operation: Loading, Recipes, Records and Pyrometry

### 11.7.1 Daily operation

1. Check gas supplies, analyzers (zero/span per manufacturer), the effluent burner pilot and the gas-detection system.
2. Verify that the recipe on the controller matches the approved recipe for the part (revision-controlled).
3. Load per the loading plan; attach load thermocouples where required.
4. Run the cycle. The operator monitors the alarms (temperature, K_N, flow, burner flame, gas detection).
5. Unload only after purge and cool are complete.
6. Record: furnace chart (temperature and atmosphere), recipe ID, load ID, operator, alarms and deviations.

### 11.7.2 Pyrometry — AMS2750

AMS2750 covers pyrometric requirements for thermal processing equipment used for heat treatment. It addresses temperature sensors, instrumentation, the equipment itself, system accuracy tests (SAT) and temperature uniformity surveys (TUS). Their purpose is to ensure that parts are heat-treated in accordance with the applicable specification [SPEC: AMS2750D scope].

Key elements, from supplier summaries of AMS2750 (the current revision must be read in full [to verify]):

- **Furnace class and instrumentation type.** The customer specifies the instrumentation type and temperature-uniformity class. A higher furnace class requires more precise instrumentation [LIT: Nabertherm AMS2750 summary].
- **Thermocouple accuracy.** For base-metal thermocouples (J, K, N), ±1.1 °C (±2 °F) or ±0.4 % [LIT: Eurotherm summary of AMS2750H].
- **Control and recording instruments.** Accuracy ±1.1 °C (±2 °F) or ±0.2 %. Recording instruments digital, with 0.1 °C readability. Calibration intervals by furnace class: Class 1 monthly; Classes 2–4 quarterly; Classes 5–6 semi-annually [LIT: Eurotherm summary of AMS2750H].
- **Sensor replacement.** Users must have procedures controlling replacement of sensors, including limits on maximum life and number of uses, based on SAT, TUS and other data [SPEC: AMS2750F §3.1.4.4, as excerpted].
- **AMS2750F** was a complete rewrite, with no change bars [SPEC: AMS2750F rationale, as excerpted].

> ℹ **NOTE.** Pyrometry is covered for all processes in Chapter 16. For Class 5, AMS2750 compliance is normally a hard requirement of the heat-treat specification and of Nadcap Heat Treating. Plan the furnace class, instrumentation type, TUS and SAT programme before the furnace is purchased [PRACTICE].

## 11.8 Post-Treatment

- **Oil or wax impregnation.** The compound layer near the surface is porous (2.10.4). Like black oxide, the post-oxidized surface benefits from a preservative. MIL-DTL-13924F §3.11 applies [SPEC].
- **Polishing (QPQ concept).** In the salt-bath QPQ sequence, the part is nitrocarburized, mechanically polished, then oxidized again and oil-dipped [LIT: encyclopaedic — QPQ]. A gas-process analogue — polishing between nitrocarburizing and a second post-oxidation — would have to be qualified by the shop [UNVERIFIED].
- **HE relief.** MIL-DTL-13924F §3.10 applies to all classes, including 5 [SPEC]. Whether a bake is meaningful after a process that has already held the part at 540–590 °C is a question for the customer. Do not omit a specified bake without written agreement (open question E24).

## 11.9 Quality

### 11.9.1 Tests required by MIL-DTL-13924F for Class 5

| Test | Clause | Notes |
|---|---|---|
| Coverage, colour, smut | §3.7, §4.4.1 | Charcoal/soot black; no reddish-brown or green smut |
| Oxalic acid spot test | §3.8, §4.4.2 | Before preservative. Class 5 is explicitly included |
| Surface attack at 10× | §4.3.1 | — |
| HE relief and test | §3.10, §4.4.4 | If ≥ 39 HRC |
| Workmanship | §3.12 | — |

[SPEC: MIL-DTL-13924F]

### 11.9.2 Layer tests (from heat-treat practice and the customer's spec)

| Test | What it measures | Notes | Source |
|---|---|---|---|
| Metallography (cross-section, etched) | Compound-layer thickness and microstructure; porous-zone extent; oxide layer | Literature examines at 200× and 500× | [SUPPLIER: Surface Combustion] |
| Microhardness profile (HV) | Hardness vs depth; diffusion depth | Method and depth criterion per spec/drawing | [PRACTICE — per AMS2759/12 or drawing] |
| Surface hardness | Hardness of white layer | One source reports ≈ HV 500 for carbon steel; another (different process) 960 HV at the surface | [SUPPLIER: Surface Combustion; US Patent 4,793,871] |
| Phase identification (XRD) | ε vs γ′ in compound layer | If specified | [PRACTICE] |
| Corrosion test (e.g. ASTM B117) | Corrosion resistance of the system | Only if specified; hours per drawing | [PRACTICE] |
| Dimensional check | Growth/distortion | On qualification and per sampling plan | [PRACTICE — E9] |
| TUS / SAT | Furnace conformance | Per AMS2750 | [SPEC: AMS2750] |

**Example layer data from the literature** (for orientation only):

- Carbon steel compound layer 12.7 µm, typically 13–18 µm; ductile iron about 15 µm [SUPPLIER: Surface Combustion].
- A patented gas nitrocarburizing process at about 610 °C reported a non-porous compound layer 18 µm deep with 960 HV surface hardness [LIT: US Patent 4,793,871].

### 11.9.3 Test coupons

Because metallography and hardness profiling are destructive, the usual practice is to process **test coupons** of the same material and prior condition with each load, and section them [PRACTICE — coupon requirements per AMS2759/12 or customer, to verify]. Coupons also provide the flat surface needed for the oxalic acid test.

## 11.10 Salt-Bath and Plasma Variants (Comparison)

Salt-bath nitrocarburizing and QPQ are covered in full in **Chapter 11B**. The table below is kept as a quick comparison; plasma (ion) nitrocarburizing remains at comparison level.

**TAB-11-05 — Gas, salt-bath and plasma nitrocarburizing compared**

| Aspect | Gas FNC + post-oxidation | Salt bath (Tenifer/Tufftride, QPQ; Melonite) | Plasma (ion) |
|---|---|---|---|
| Medium | NH₃ + carrier gases; oxidizing gas | Molten cyanate-based salt; oxidizing salt bath (AB1) [SUPPLIER: Härtecenter; dlib.si] | N₂ + H₂ (+ CH₄) glow discharge [SUPPLIER: Surface Combustion] |
| Temperature | ≈ 540–590 °C [LIT: Somers] | ≈ 580 °C nitrocarburizing; bath should not drop below 540 °C; preheat in air 350–400 °C; oxidizing bath 350–400 °C [SUPPLIER: TF-GR slides; Härtecenter]; [LIT: dlib.si] | Similar range [PRACTICE] |
| Post-oxidation | Gas (air, steam, N₂O) | Oxidizing salt quench; QPQ = nitrocarburize, polish, re-oxidize 20–30 min, oil dip [LIT: Wikipedia QPQ — secondary] | Gas, in some systems |
| Oxide | Thin; phase to confirm [E8] | ≈ 3–4 µm iron oxide reported for QPQ [LIT: Wikipedia — secondary] | — |
| Corrosion claims | Improved [LIT] | Up to 1,000 h salt spray, with polishing and impregnation [SUPPLIER: trade article, ProQuest — supplier-affiliated] | — |
| Compound layer | Dual-phase ε/γ′ possible | ε, γ′ or mixed [SUPPLIER: HEF Durferrit] | Mono-phase white layer possible; can be up to 10 % faster [SUPPLIER: Surface Combustion] |
| Masking | Plating | — | Simple mechanical [SUPPLIER: Surface Combustion] |
| Main hazards | NH₃, H₂, CO, N₂O; flammable atmospheres | Molten salts; cyanate/cyanide chemistry; dry parts only | High voltage; vacuum |
| Fit with this handbook | **Chapter 11A** | **Chapter 11B** | Comparison only |

> ⚠ **WARNING — Salt-bath chemistry.** See Chapter 11B for the cyanate/cyanide hazards and controls.

## 11.11 Troubleshooting

The sources reviewed give limited troubleshooting data for gas FNC. The table below combines what is supported, and marks the rest for practitioner input (open question E25).

| Symptom | Possible cause | Action | Source |
|---|---|---|---|
| Thin or absent compound layer | K_N too low; passive surface (alloyed/stainless); poor cleaning | Check analyzers and K_N control; activation (pre-oxidation, etch); cleaning | [LIT: Somers]; [SUPPLIER: Surface Combustion] |
| Excessive compound layer / porosity | K_N too high; time too long | Lower K_N set-point; shorten time; AMS2759/12 limits | [LIT: US Patent 10,570,496; AMS2759/12C scope] |
| Non-uniform layer across load | Poor gas circulation; temperature non-uniformity; dense loading | Fan; loading plan; TUS | [LIT: Seco/Warwick]; [SPEC: AMS2750] |
| Spalling of white layer | Dual-phase layer (gas nitriding) | Grinding may be required; consider process with mono-phase layer | [SUPPLIER: Surface Combustion] |
| Core hardness loss | Process temperature above tempering temperature | Material/temper review before processing | [SPEC: MIL-DTL-13924F §3.3] |
| Poor or patchy black | Post-oxidation conditions; surface contamination | Review post-ox gas, temperature, time | [UNVERIFIED — E25] |
| Oxalic acid test fails | Oxide too thin/defective | Review post-oxidation | [SPEC: §3.8]; [UNVERIFIED] |
| Distortion / growth out of tolerance | Residual stress; layer growth | Stress relief below process temperature; allowance in machining | [SUPPLIER: Surface Combustion]; [UNVERIFIED — E9] |

## 11.12 Safety

### 11.12.1 Ammonia

| Property | Value | Source |
|---|---|---|
| NIOSH REL | TWA 25 ppm (18 mg/m³); STEL 35 ppm (27 mg/m³) | [LIT: NIOSH Pocket Guide] |
| OSHA PEL | TWA 50 ppm (35 mg/m³) | [LIT: NIOSH Pocket Guide; OSHA] |
| IDLH | 300 ppm | [LIT: NIOSH] |
| Flammability | LEL 15 %, UEL 28 %. Although not classed as a flammable gas for DOT labelling, NIOSH advises it "should be treated as one" | [LIT: NIOSH Pocket Guide] |
| Reactivity / corrosion | Incompatible with strong oxidizers, acids, halogens, salts of silver and zinc; corrosive to copper and galvanized surfaces | [LIT: NIOSH Pocket Guide] |
| Health effects | Irritation of eyes, nose and throat; breathing difficulty; pulmonary oedema; skin burns; liquid causes frostbite | [LIT: NIOSH Pocket Guide] |
| Form | Shipped as a liquefied compressed gas | [LIT: NIOSH Pocket Guide] |

Israeli occupational exposure limits and storage regulations apply in Israel and must be checked (Chapter 15; open question E26).

### 11.12.2 Other gases

- **Hydrogen** forms from ammonia dissociation (2.10.2) and is flammable.
- **Endothermic (RX) gas** contains N₂, CO and H₂. The literature lists a "lower explosive limit" temperature of 760 °C (1400 °F) for RX gas and says operation at FNC temperatures, which are below it, requires care [SUPPLIER: Surface Combustion]. The exact meaning of this figure (it is a temperature, not a concentration) must be confirmed with the furnace supplier (open question E33).
- **Carbon monoxide** (RX, CO carriers) is toxic.
- **Nitrous oxide** (N₂O) is an oxidizer.

### 11.12.3 Engineering controls

[SUPPLIER: Surface Combustion; UPC/Nitrex; PRACTICE]

- Nitrogen purge in and purge out of every cycle, plus an emergency N₂ flow line.
- Effluent burner, incinerator or neutralizer, with flame supervision.
- Atmosphere piping disconnected during pit-furnace loading.
- Gas detection (NH₃, CO, H₂) with alarms and automatic shut-off.
- Ventilation; an ammonia storage area designed to code.
- Emergency procedures and escape-respirator provision.
- Furnace safety design per the furnace manufacturer and applicable combustion and atmosphere-furnace standards (e.g. NFPA 86 is cited by a control supplier [LIT: UPC brochure]).

## Chapter 11A — Key Points

- Class 5 is a furnace diffusion process: nitrocarburizing at about 540–590 °C builds a compound layer and diffusion zone, then post-oxidation makes the surface black.
- MIL-DTL-13924F governs only appearance, smut, oxalic acid, HE and workmanship for Class 5. Layer requirements come from heat-treat specs (AMS2759/12C) and the drawing. Always clarify them at contract review.
- The part's tempering temperature must be above the process temperature. Stress-relieve below it.
- Control of K_N = p(NH₃)/p(H₂)^1.5 (and K_C) with H₂ analyzers and probes is what makes the layer repeatable. Recipe changes are process changes.
- AMS2750 pyrometry (furnace class, instrumentation, TUS, SAT) applies. Plan it before buying the furnace.
- Quality rests on metallography and microhardness of coupons, plus the MIL-DTL-13924F tests.
- Ammonia (REL 25 ppm; IDLH 300 ppm; LEL 15 %) and flammable or toxic process gases demand engineered safety systems.

## Chapter 11A — Sources

- MIL-DTL-13924F (2023) §1.2, §3, §4, §6.3.9, Table I.
- SAE AMS2759/12C (2025) — SAE MOBILUS scope; AMS2750D/F records and excerpts.
- M. A. J. Somers, "Nitriding and Nitrocarburizing: Status and Future Challenges", DTU.
- B. T. Bernard, *Ferritic Nitrocarburizing (FNC) Processes & Applications*, Surface Combustion, Inc. (via Gear Technology).
- United Process Controls / Nitrex: nitriding control solutions pages and brochure.
- Seco/Warwick, *Thermal Processing*, Fall 2015.
- Eurotherm: AMS2750H pyrometry solution note; Nabertherm AMS2750 summary.
- *Metals* (Feb 2019), oxi-nitrocarburized low-carbon steel; 16MnCr5 oxy-nitrocarburizing study (2015).
- US Patents 4,793,871; 6,024,893; 10,570,496.
- NIOSH Pocket Guide to Chemical Hazards — Ammonia; NIOSH IDLH documentation; OSHA chemical data.
- Salt-bath references: Tufftride/Tenifer licensor slides, TF-GR series (SRC-TFGR; hosted by University of Zagreb; owner, date and page numbers to be identified — E44); Härtecenter (Tenifer TF1/Q/QP/QPQ); Cajner et al., *Materiali in Tehnologije* 37 (2003); HEF Durferrit QPQ brochure; Wikipedia articles on QPQ and ferritic nitrocarburizing (secondary); ProQuest trade article on CLIN processes.
