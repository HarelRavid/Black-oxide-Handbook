# Chapter 11B — Salt-Bath Nitrocarburizing with Oxidation and QPQ (Tenifer / Tufftride / Melonite)

> 🛈 **Draft status:** study and engineering-planning content, not an approved work instruction. Sequences and values are inputs to a product-specific site WI, written from the supplier's current instructions and approved on site (Chapter 0).

Salt-bath nitrocarburizing produces the same kind of surface as the gas process of Chapter 11A — an ε-iron-nitride compound layer over a diffusion zone. The medium is a molten salt instead of a furnace atmosphere. When it is followed by oxidizing in a second salt bath, with polishing and re-oxidizing in the QPQ variant, the result is the black, wear- and corrosion-resistant finish widely used on firearm components and hydraulic parts. It falls within MIL-DTL-13924F Class 5, "black nitriding processes as appropriate" [SPEC: MIL-DTL-13924F §1.2]. As for the gas process, the specification does not define the layer (11.2).

> ℹ **NOTE — Trade names.** Tufftride, Tenifer, Melonite and ARCOR are trade names of related licensed salt-bath processes [LIT: encyclopaedic — Wikipedia, "Ferritic nitrocarburizing" and "Quench polish quench"; LIT: trade article on CLIN processes]. QPQ ("Quench–Polish–Quench") names a sequence, not a chemistry [LIT: Wikipedia — secondary]. The bath designations used below (TF1, REG1, AB1) are those of one licensor's process documentation [SUPPLIER: TF-GR slides]. Other licensors use other names. Operate only under the licensor's current instructions.

> ⚠ **WARNING — Cyanate/cyanide molten salts.** The nitrocarburizing bath is a melt of alkali cyanate and carbonate and contains cyanide [SUPPLIER: TF-GR slides]. Molten salt at about 580 °C, cyanide toxicity, violent reaction with moisture, and strict wastewater and waste rules make this one of the most hazardous processes in this handbook. This chapter explains the process so that it can be planned, specified, audited and compared. It is not an operating licence. A line must be installed and run under the licensor's instructions, an approved risk assessment, and the environmental and occupational permits that apply.

> ⚠ **SAFETY GATE — Planning information only.** Every operating value in this chapter is for understanding, planning, auditing and comparing. The salt-bath route is **not ready to operate** from this handbook: occupational exposure limits for cyanides, Israeli requirements for cyanide-bearing salts (E31), the waste and detoxification route (15.7, TAB-15-04), the emergency procedure and the failure scenarios must first be obtained from the licensor and approved by the site's safety and environmental functions. Do not complete any detoxification chemistry from this text.

## 11B.1 Specifications

| Document | Scope | Notes |
|---|---|---|
| MIL-DTL-13924F Class 5 | Black nitriding processes "as appropriate"; appearance, smut, oxalic acid, HE, workmanship | Layer not defined (11.2) [SPEC] |
| SAE AMS2753 (Rev D, 2019, **stabilized**) | *Liquid Salt Bath Ferritic Nitrocarburizing, Non-Cyanide Bath*: "an epsilon-iron nitride case on ferrous parts produced by immersion in a low-temperature, agitated, fused salt bath" | Stabilized in 2019 as mature technology not expected to change [SPEC: AMS2753D record]. Its tables cover case hardness, typical process parameters and compound layer thickness [SPEC: AMS2753C record] |

AMS2753 lists typical applications: increasing wear and fatigue resistance of carbon, low-alloy, tool and corrosion-resistant steels, cast irons and ferrous P/M products. It does **not** recommend the process for parts plated with silver, copper, zinc or cadmium, or for parts with copper-alloy inserts. It also states that it does not address the hazards involved [SPEC: AMS2753C abstract].

> ⚡ **CAUTION — "Non-cyanide".** AMS2753 is titled "Non-Cyanide Bath" [SPEC]. The licensor documentation reviewed for the TF1-type bath gives a cyanide content limit of up to 5 % [SUPPLIER: TF-GR slides]. Whether a given commercial bath qualifies under AMS2753's definition must be confirmed from the licensed AMS2753 text and the licensor (open question E28). Do not assume.

## 11B.2 Process Overview

**TAB-11B-01 — Salt-bath process sequence (licensor documentation)**

| Step | Bath / medium | Temperature | Time | Purpose | Source |
|---|---|---|---|---|---|
| 1. Clean | Washer | — | — | Remove oil and soils | [SUPPLIER: TF-GR slides] |
| 2. Preheat | **Air** furnace | 350–400 °C | To temperature | Dry and preheat. **Only completely dry parts may enter the salt** | [SUPPLIER: TF-GR slides] |
| 3. Nitrocarburize | TF1 bath (alkali cyanate + carbonate) | Usually 580 °C; must not fall below 540 °C during treatment (see NOTE on the 480–630 °C range) | Typically 30–90 min, minimum 30 min | Compound layer + diffusion zone | [SUPPLIER: TF-GR slides] |
| 4. Cool — option Q | AB1 oxidizing bath (alkali nitrate + hydroxide + carbonate) | 350–400 °C | 5–20 min (encyclopaedic); per licensor | Oxidize surface (black); oxidize TF1 residue; gradual cooling | [SUPPLIER: TF-GR slides; Wikipedia — secondary] |
| 4. Cool — alternatives | Water, forced air, nitrogen, vacuum, oil | — | — | Per requirement | [SUPPLIER: TF-GR slides] |
| 5. Clean | Heated, agitated rinse cascade; short dip in dewatering fluid | 60–80 °C rinse | — | Remove salt | [SUPPLIER: TF-GR slides] |
| 6. Polish (QPQ "P") | Vibratory finishing, lapping, centreless grinding etc. | — | — | Smooth the porous outer zone | [LIT: Wikipedia QPQ — secondary] |
| 7. Re-oxidize (QPQ second "Q") | AB1 bath | 350–400 °C | 20–30 min reported | Final oxide; corrosion resistance | [LIT: Wikipedia QPQ — secondary; Härtecenter] |
| 8. Rinse, oil | Rinse; oil dip | — | — | Corrosion protection | [LIT: Wikipedia QPQ — secondary] |

> ℹ **NOTE — Three different temperature numbers.** The same slide set gives a range of 480–630 °C and a rule that the bath must not fall below 540 °C. The slides do not state whether the wider range is the envelope of the process family (all variants and part types), a melt-stability limit, or something else, and the slide owner, date and page are not yet identified (SRC-TFGR, E44). This handbook therefore keeps three quantities apart: (1) a **reported family envelope** (480–630 °C) — background only; (2) the **licensor's working value and minimum during treatment** for the TF1 process described (≈ 580 °C, not below 540 °C); (3) the **qualified window** for a given line and part, which only the licensor's current instructions and the site's qualification can set. No intermediate value is chosen here, and the upper end of the envelope is not assumed to remain ferritic for every steel (Ch 2 §2.10.3).

The process family in one licensee's naming [SUPPLIER: Härtecenter]:

- **TF1** — nitrocarburizing only;
- **Q** — with oxidizing (AB1) treatment;
- **QP** — oxidized and polished;
- **QPQ** — oxidized, polished and re-oxidized: "2-fold oxidative cooling and an intermediate processing (polishing)".

[FIG-11B-01] QPQ line flow: washer → air preheat furnace (350–400 °C) → TF1 salt pot (≈ 580 °C, aerated) → AB1 oxidizing pot (350–400 °C, agitated/aerated) → quench tank (< 40 °C) → rinse cascade (3–4 stages, 60–80 °C) → dewatering → polishing → second AB1 → rinse → oil. Show exhaust over pots and rinse-water to detox/treatment.
<small>AI prompt: "Industrial process flow diagram for salt-bath nitrocarburizing QPQ line, left to right: 'Washer' → 'Preheat furnace (air) 350–400 °C' → 'TF1 salt pot ≈580 °C (aerated)' → 'AB1 oxidizing pot 350–400 °C' → 'Quench tank <40 °C' → 'Rinse cascade 60–80 °C (3–4 stages)' → 'Dewatering' → 'Polishing' → loop back arrow to 'AB1' → 'Rinse' → 'Oil'. Fume hood symbols above pots; dashed line from rinse cascade to 'Detox / wastewater treatment'. Clean engineering style, white background, sans-serif."</small>

## 11B.3 Bath Chemistry and Control

### 11B.3.1 Nitrocarburizing bath (TF1-type)

| Parameter | Value | Effect if out of range | Source |
|---|---|---|---|
| Composition | Molten alkali cyanate + alkali carbonate | — | [SUPPLIER: TF-GR slides] |
| Cyanate (CNO⁻) | 35–38 %, maintained by regenerator additions | Too high → thick, porous compound layers, lower wear and corrosion resistance. Too low → reduced activity, thinner layers | [SUPPLIER: TF-GR slides] |
| Cyanide (CN⁻) | ≤ 5 %; influenced by aeration | Excess shortens pot life and disturbs regeneration | [SUPPLIER: TF-GR slides] |
| Iron (Fe) | ≤ 0.02 % | Higher iron (sludge) increases porosity | [SUPPLIER: TF-GR slides] |
| Temperature | Usually 580 °C; not below 540 °C | Too hot or too long → scaling, poorer quality, high sludge | [SUPPLIER: TF-GR slides] |
| Aeration | Required | Controls CN⁻ and supports the reactions | [SUPPLIER: TF-GR slides] |

**Regeneration.** During nitrocarburizing, cyanate is consumed and carbonate accumulates. A regenerator (REG1 in the reviewed documentation) converts carbonate back to cyanate. The amount is taken from the licensor's tables, weighed, and added in small portions to the aerated bath [SUPPLIER: TF-GR slides]. Encyclopaedic sources describe the same conversion of carbonate back to cyanate [LIT: Wikipedia — secondary].

### 11B.3.2 Oxidizing bath (AB1-type)

| Parameter | Value | Effect if out of range | Source |
|---|---|---|---|
| Composition | Molten alkali nitrate + alkali hydroxide + alkali carbonate | — | [SUPPLIER: TF-GR slides] |
| Temperature | 350–400 °C | — | [SUPPLIER: TF-GR slides] |
| NaNO₃ | 8–15 % (partly reduced to NaNO₂ in use) | — | [SUPPLIER: TF-GR slides] |
| Na₂CO₃ | ≈ 30 % | Excess → parts harder to clean; crust; sludge on pot bottom | [SUPPLIER: TF-GR slides] |
| Agitation and aeration | Required: even temperature and composition; aeration re-oxidizes nitrite to nitrate | — | [SUPPLIER: TF-GR slides] |
| Oxidation potential | Controlled | Too high → reddish parts. Too low → reduced corrosion resistance, inconsistent dark colour | [SUPPLIER: TF-GR slides] |

**Detoxifying function.** In the AB1 bath, cyanide and cyanate carried over on parts are oxidized by nitrate to carbonate, producing nitrite; aeration re-oxidizes the nitrite to nitrate [SUPPLIER: TF-GR slides]. Cooling in AB1 therefore also oxidizes TF1 salt residues to carbonate before the parts reach the rinse water [SUPPLIER: TF-GR slides].

**Warning signs of a depleted AB1 bath** [SUPPLIER: TF-GR slides]:

- not liquid at 400 °C;
- no foaming or reaction when a load enters;
- brown-coloured melt.

### 11B.3.3 Analysis

The licensor documentation lists the controlled variables [SUPPLIER: TF-GR slides]:

- **TF1:** CNO⁻, CN⁻, Fe, aeration.
- **AB1:** NaNO₃, Na₂CO₃, temperature, oxidation potential.

The analysis methods, frequencies and corrective additions come from the licensor. Nadcap AC7108/4-type solution-analysis discipline applies in principle; whether salt-bath heat treating is audited under chemical processing or heat treating is open question E29.

## 11B.4 Equipment (Overview)

Plant elements, combined from the process documentation and general practice:

- **Preheat furnace** (air, 350–400 °C) [SUPPLIER: TF-GR slides].
- **Salt pots** (crucibles) for TF1 and AB1, in pot furnaces, with **aeration** (TF1, AB1) and **agitation** (AB1) [SUPPLIER: TF-GR slides]. The crucible material, heating method and pot-life data must come from the licensor or equipment supplier (open question E30).
- **Fume extraction** over the pots [PRACTICE].
- **Quench tank**, kept below 40 °C; higher temperatures cause reddish colouring [SUPPLIER: TF-GR slides].
- **Rinse cascade**, heated to 60–80 °C, agitated. Heat speeds salt dissolution, and fast water flow improves cleaning [SUPPLIER: TF-GR slides].
- **Polishing equipment** for QPQ (vibratory, lapping, centreless etc.) [LIT: Wikipedia QPQ — secondary].
- **Wastewater detoxification** and salt-waste handling (11B.8).
- **Handling**: fixtures and baskets that drain fully, and transfer equipment that keeps salt drag-out low [PRACTICE].

**Rinse cascade design.** The licensor documentation illustrates the effect of cascade rinsing on water use. Relative to a single rinse tank (100 %, 2000 L), a multi-stage cascade cuts water use to a few percent or less; the 3-stage and 4-stage examples are well under 1 % [SUPPLIER: TF-GR slides — Stiefel table; row mapping partly inferred]. One cascade example steps salt content down through about 10 %, 1 % and 0.1 % before the final cold rinse [SUPPLIER: TF-GR slides]. Fresh rinse water should contain less than 1 % AB1 salt, which reduces surface tension and prevents gas bubbles and discolouration [SUPPLIER: TF-GR slides].

> ✍ **AUTHOR'S NOTE — GOOD PRACTICE.** Two rules on the salt line prevent most incidents: parts and fixtures must be **completely dry** before entering molten salt, and the quench and rinse water must never reach a salt pot. Design the layout so that wet areas (quench, rinse) are physically downstream and separated from the pots, with splash protection [PRACTICE — based on SUPPLIER: TF-GR slides; NBS LC630 on spattering].

## 11B.5 Layer Formation and Properties

- **Compound layer:** ε-iron nitride, plus special nitrides in alloy steels. Its porosity (compact vs porous) is a key variable. Its thickness depends on material, temperature, bath chemistry (cyanate content) and time [SUPPLIER: TF-GR slides].
- **Diffusion layer:** nitrogen dissolved in the iron lattice. Unalloyed steels cooled slowly can also form iron-nitride needles [SUPPLIER: TF-GR slides].
- **Alloy effect:** at constant parameters, higher alloy content decreases compound-layer thickness and total nitriding depth, and increases surface hardness. Surface hardness and case depth also vary with chromium content [SUPPLIER: TF-GR slides].
- **Oxide:** QPQ is reported to create an iron-oxide layer of about 3–4 µm, which gives the black finish [LIT: Wikipedia QPQ — secondary; primary to verify, E8].
- **Corrosion:** oxidizing salt treatment, combined with polishing and impregnation, is reported to raise salt-spray resistance up to 1,000 h [SUPPLIER: trade article on CLIN processes — supplier-affiliated]. A licensee states that the oxidized black surface's corrosion resistance is "in many cases … superior to that of galvanic surface layers" [SUPPLIER: Härtecenter]. These are claims, not specification values.
- **AB1 cooling benefits** [SUPPLIER: TF-GR slides]:
  - significantly increased corrosion resistance;
  - oxidation of TF1 residue;
  - less distortion from gradual cooling;
  - better running properties.

Typical compound-layer thickness, case hardness and process parameters are tabulated in AMS2753 (Tables 1–3) [SPEC: AMS2753C record]. The values are not reproduced here — obtain the licensed copy (E28).

## 11B.6 Operation — Key Rules

These rules come from the process documentation. The licensor's operating manual governs in detail.

1. **Clean, then preheat in air** at 350–400 °C until dry [SUPPLIER: TF-GR slides].
2. **TF1 at its set temperature** (usually 580 °C), never below 540 °C during treatment [SUPPLIER: TF-GR slides].
3. **Time** at least 30 min; typically 30–90 min. Excess time or temperature gives scaling, poor quality and sludge [SUPPLIER: TF-GR slides].
4. **Keep cyanate in range** with regenerator additions; keep CN⁻ ≤ 5 % and Fe ≤ 0.02 % via aeration and desludging [SUPPLIER: TF-GR slides].
5. **Cool in AB1** (for Q/QPQ) at 350–400 °C, with agitation and aeration. Watch for the warning signs in 11B.3.2 [SUPPLIER: TF-GR slides].
6. **Quench below 40 °C**; rinse in a heated cascade; dewater [SUPPLIER: TF-GR slides].
7. **QPQ:** polish, then re-oxidize in AB1 for 20–30 min, rinse and oil [LIT: Wikipedia QPQ — secondary].
8. **Record** bath temperatures, analysis results, additions, times and loads for every batch [PRACTICE].
9. **Mixed loads.** Components with different treatment times, and different materials, can be processed together in one charge [SUPPLIER: TF-GR slides]. Qualify any mixed-load practice first.

## 11B.7 Quality

The tests are the same as for the gas process (11.9), plus salt-bath-specific checks:

| Check | Notes | Source |
|---|---|---|
| MIL-DTL-13924F Class 5 tests | Colour, smut, oxalic acid, HE (if ≥ 39 HRC), workmanship | [SPEC] |
| Compound-layer thickness and porosity | Metallography on coupons | [SPEC: AMS2753 Table 3 — to verify] |
| Case hardness | Per AMS2753 Table 1 / drawing | [SPEC: AMS2753 record] |
| Colour defects | Red: AB1 oxidation potential too high, or quench water > 40 °C. Inconsistent dark: AB1 potential too low | [SUPPLIER: TF-GR slides] |
| Residual salt / talc | Excess AB1 salt or hard water gives talc-like residue | [SUPPLIER: TF-GR slides] |
| Corrosion test | If specified (e.g. ASTM B117) | [PRACTICE] |

## 11B.8 Safety, Environment and Waste

| Hazard | Control | Source |
|---|---|---|
| Molten salt at up to ≈ 580 °C; violent reaction with moisture | Completely dry parts; air preheat; splash protection; PPE (face shield over goggles, aluminised or salt-rated clothing as per licensor) | [SUPPLIER: TF-GR slides]; [PRACTICE] |
| Cyanide and cyanate in TF1 salt; carry-over | The licensor documentation states that the AB1 bath oxidizes TF1 carry-over; rinse water goes to a detoxification route designed to the licensor's instructions and the permit; never mix TF1 salt with acids (hydrogen cyanide risk) | [SUPPLIER: TF-GR slides]; licensor; TAB-15-04 |
| Oxidizing AB1 melt (nitrate) | Keep organics and oils away; fire protection | [PRACTICE] |
| Salt waste, sludge, rinse waters | Licensor and licensed waste contractor; local permits; no generic treatment instructions in this handbook (15.7) | [PRACTICE]; AMS2753 notes it does not address hazards [SPEC] |
| Fumes | Extraction over pots | [PRACTICE] |

Occupational exposure limits for cyanides, and Israeli rules for cyanide-bearing salts, must be added in Chapter 15 (open question E31).

## 11B.9 Gas vs Salt Bath — Choosing the Route for Class 5

| Factor | Gas (11A) | Salt bath (11B) |
|---|---|---|
| Specification support | AMS2759/12C (2025, active) | AMS2753D (stabilized 2019) |
| Layer control | Automated K_N/K_C control | Bath chemistry (cyanate, cyanide, Fe), time and temperature |
| Black finish | Gas post-oxidation | AB1 oxidizing bath; QPQ polish + re-oxidize |
| Corrosion claims | Improved | Up to 1,000 h salt spray claimed with polishing and impregnation |
| Cycle time | 3–4 h BIQ cycles reported | 30–90 min in TF1, plus preheat and cooling |
| Main hazards | NH₃, H₂, CO, N₂O | Molten cyanate/cyanide salts; molten oxidizing salts |
| Environmental burden | Effluent gas burn-off | Cyanide-bearing salt waste and rinse water |
| Licensing | Equipment/control suppliers | Licensed proprietary salt processes |

[SUPPLIER: Surface Combustion; TF-GR slides; Härtecenter]; [LIT: trade article]; [SPEC: AMS2759/12C, AMS2753D records *(metadata only)*]. The corrosion figures in this table come from different sources under different, mostly unstated, test conditions; they are **not comparable** and do not rank the two routes (Ch 1 §1.3).

> ✍ **AUTHOR'S NOTE — GOOD PRACTICE.** When a customer specifies "QPQ", "Tenifer" or "Melonite" by name, they are specifying a licensed salt-bath route, and a gas process is a substitution that needs their approval. When they specify only "MIL-DTL-13924F Class 5", either route may be acceptable — ask which one, and which layer requirements apply.

## Chapter 11B — Key Points

- Salt-bath nitrocarburizing uses a molten cyanate/carbonate bath — in the licensor documentation reviewed, about 580 °C, not below 540 °C during treatment, 30–90 min, after preheating dry parts in air at 350–400 °C. The reported 480–630 °C envelope is background only (E44).
- In this handbook the salt-bath route is planning-only until the licensor's safety, waste and emergency documentation is approved on site.
- Cyanate (35–38 %), cyanide (≤ 5 %) and iron (≤ 0.02 %) are the control variables. Cyanate is restored by regenerator additions.
- The AB1 oxidizing bath (350–400 °C) blackens the surface and detoxifies carry-over. Its oxidation potential sets the colour.
- QPQ = nitrocarburize + oxidize, polish, re-oxidize, oil.
- AMS2753D (stabilized) is the aerospace salt-bath specification; MIL-DTL-13924F Class 5 covers only appearance and oxalic-type tests.
- Cyanide-bearing molten salts require licensed processes, strict dryness rules, detoxification and permits.

## Chapter 11B — Sources

- MIL-DTL-13924F (2023) §1.2.
- SAE AMS2753 records (Rev B 1991, Rev C 2008/2015, Rev D 2019 stabilized) — SAE MOBILUS; ANSI webstore abstract.
- SRC-TFGR — Tufftride/Tenifer/Melonite licensor slides (TF-GR series), hosted by University of Zagreb (Faculty of Mechanical Engineering and Naval Architecture), 2007. Classified as supplier material. Owner, revision and page numbers to be identified (E44).
- Härtecenter: "Salt Bath Nitrocarburizing — Tenifer process TF1, Q, QP, QPQ".
- F. Cajner, D. Landek, E. Stupnišek Lisac, "Improvement of properties of steels applying salt bath nitrocarburizing with post-oxidation", *Materiali in Tehnologije* 37 (2003) 333–339 (metadata; full text to review).
- Trade article on CLIN (Controlled Liquid Ionic Nitrocarburizing) processes, ProQuest record.
- Wikipedia: "Quench polish quench"; "Ferritic nitrocarburizing" (secondary).
