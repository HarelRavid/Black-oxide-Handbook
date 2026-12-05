# Chapter 2 — The Science of Blackening

This chapter explains *why* the processes work, so that the operating rules in later chapters make sense. It starts from first principles for the newcomer and goes as far as is needed to diagnose process problems. Each section ends with the practical consequence for the line.

> ℹ **NOTE — Where the science is uncertain.** Some mechanisms in this chapter are well established; others are still described differently by different sources. Where that is the case, the text says so and tags the statement. Do not treat a reaction scheme tagged [UNVERIFIED] as a basis for process control. Process control rests on the specification and the supplier's data sheet.

## 2.1 Basics: Oxidation, Reduction and the Oxidation States of Iron

**Oxidation** is the loss of electrons; **reduction** is the gain of electrons. They always occur together: whatever is oxidized gives its electrons to something that is reduced. The substance that accepts the electrons is the **oxidizing agent** (oxidizer).

Iron occurs in three oxidation states that matter here:

| State | Symbol | Meaning | Typical compounds |
|---|---|---|---|
| 0 | Fe | Metallic iron — the steel | — |
| +2 | Fe²⁺, Fe(II), "ferrous" | Iron that has lost two electrons | Fe(OH)₂, FeO (wüstite) |
| +3 | Fe³⁺, Fe(III), "ferric" | Iron that has lost three electrons | Fe₂O₃ (hematite), FeOOH, most red rust |

Every blackening process in this handbook oxidizes the steel surface (Fe⁰) to iron in the +2 and +3 states, and tries to stop at a particular **mixture** of the two: magnetite. The one exception is cold blackening, which deposits a copper compound instead (2.7).

**Conversion coating vs. deposited coating.** In a conversion coating the metal of the part becomes part of the coating: iron atoms leave the metal lattice and end up in the oxide. In a deposited coating (plating, paint, cold black) the coating material comes from the solution or the spray. This is the root of black oxide's small dimensional change: the oxide grows partly into the original surface (metal consumed) and partly above it (outward growth), so the net change is small but not zero (FIG-01-01, 2.11).

**Nomenclature that must not be confused.** The trade uses similar-sounding names for different chemical species:

| Name | Formula | Role in this handbook |
|---|---|---|
| Nitrate | NO₃⁻ (e.g., NaNO₃, KNO₃) | Oxidizer in hot black oxide baths; molten nitre bluing salts |
| Nitrite | NO₂⁻ (e.g., NaNO₂) | Oxidizer in hot black oxide baths; molten nitrite bluing salts |
| Ammonia | NH₃ | Reduction product given off by hot black baths; nitrogen source in gas nitrocarburizing |
| Nitride | Fe₄N, Fe₂₋₃N, CrN … | Iron and alloy compounds with nitrogen, formed in nitriding/nitrocarburizing |
| Nitrogen | N₂ | Inert purge gas in steam blackening and furnaces |

> ⚡ **CAUTION — "Nitre", "nitrate", "nitriding".** "Nitrate blackening" (a hot aqueous caustic bath), "nitre bluing" (molten nitrate salt, no water) and "nitriding" (diffusion of nitrogen into steel in a furnace) are three different processes. They share a root word, not a chemistry. Use the full process name on every work instruction and traveller.

## 2.2 The Iron Oxides: Why Black and Not Red

Three iron oxides matter. Their properties explain both the target finish and the most common defect.

**TAB-02-01 — Iron oxides relevant to blackening**

| Oxide | Formula | Iron states | Colour | Role |
|---|---|---|---|---|
| Wüstite | Fe₁₋ₓO (ideal formula FeO) | The ideal FeO is all Fe(II). Real wüstite is iron-deficient: the vacancies are charge-compensated by some Fe(III), so it contains both Fe(II) and Fe(III); the proportion depends on x [LIT: Max-Planck-Institut für Eisenforschung, Fe₁₋ₓO defect-structure project; arXiv 2205.08212] | Black | Forms on steel only at high temperature (2.3); not a target in this handbook |
| Magnetite | Fe₃O₄ = FeO·Fe₂O₃ | One Fe(II) and two Fe(III) per formula unit [LIT: arXiv 2205.08212] | Black | **Target oxide** of hot, mid-temperature and steam blackening, and of post-oxidation |
| Hematite | α-Fe₂O₃ | Fe(III) only | Red to red-brown | **Defect**: red smut, red cast |

Magnetite forms the black finish that every specification asks for. The colour requirement is written as a ban on the Fe(III) defect. MIL-DTL-13924F requires a colour "similar to charcoal or soot black" with no "reddish-brown or green smut" [SPEC: MIL-DTL-13924F §3.7]. AMS2485 rejects "red oxide spots" and an overall reddish-brown colour [SPEC: AMS2485, as reported]. In chemical terms, the shop is asked to produce mixed-valence Fe₃O₄ and not to over-oxidize it to Fe₂O₃.

Over-oxidation to red Fe₂O₃ has been linked to lower corrosion resistance of the coating, together with porosity [LIT: secondary study cited in research report — primary to be retrieved]. That is consistent with the specifications treating red as a quality defect and not only a cosmetic one.

> ✍ **AUTHOR'S NOTE — GOOD PRACTICE.** Teach operators to use colour as a **diagnostic clue, not an identification**. On a hot black oxide line, a uniform black is consistent with magnetite, but other things also look black — copper selenide from a cold-black solution (2.7), oxide–sulfide films from some stainless baths (Ch 8), thin interference films — and a black part can still fail the oxalic, adhesion or corrosion tests. Colour never proves the phase, the thickness or compliance; the specification's tests do, and phase identification (e.g., XRD) is used only where a requirement justifies it. With that caveat, colour points to likely causes: red-brown suggests something pushed the surface to Fe(III) — the bath dropped below its boil, the part dried in air between tanks, or local overheating occurred. Green usually means the bath is too cold [SUPPLIER: Hubbard-Hall], although one supplier attributes red **or green** work to a bath that is too hot [SUPPLIER: Du-Lite] (see TAB-06-03); brown-green with specks means the part was not clean. Chapter 6 turns this into a troubleshooting matrix; the chemistry here is why it works.

[FIG-02-01] The three iron oxides. Three cards (wüstite, magnetite, hematite) with formula and oxidation state of iron. Wüstite card: "ideal FeO = Fe(II); real Fe₁₋ₓO also contains some Fe(III) (vacancies)" — no fixed percentage bar. Magnetite: 1 Fe(II) : 2 Fe(III), "target" tick. Hematite: all Fe(III), "red defect" cross.
<small>AI prompt: "Clean scientific infographic, three vertical cards side by side on white background. Card 1: 'Wüstite Fe1-xO (ideal FeO)', black swatch, text 'ideal: Fe(II); real: Fe(II) + some Fe(III), iron-deficient' with a hatched, unlabelled bar (no percentage). Card 2: 'Magnetite Fe3O4', black swatch, bar 1/3 Fe(II) 2/3 Fe(III), green tick labelled 'Target'. Card 3: 'Hematite Fe2O3', red-brown swatch, bar 100% Fe(III), red cross labelled 'Defect: red smut'. Footer: 'Colour alone does not identify the phase'. Flat design, sans-serif labels."</small>

## 2.3 The Fe–O System: What Forms at What Temperature

When iron oxidizes at high temperature in air or steam, which oxide forms depends on temperature and on the oxygen available.

- **Above about 570 °C, wüstite (FeO) becomes thermodynamically stable** [LIT: *Oxidation of Metals*, 2024, s11085-024-10324-0]. A scale grown on steel above this temperature is predominantly wüstite, with magnetite and hematite in outer layers.
- **Below about 570 °C, wüstite is not stable.** FeO formed at higher temperature decomposes on slow cooling by a eutectoid reaction into iron and magnetite [LIT: *Oxidation of Metals* 2013, s11085-013-9442-7; *Oxidation of Metals* 2024]. In this range, magnetite is the oxide that grows next to the metal.

The 570 °C boundary is the scientific reason why steam blackening is run below it. A P/M practice source gives 500–570 °C and warns that above 570 °C other oxides can form [SUPPLIER: powdermetallurgy.com]. It is also why the black processes in this handbook — aqueous baths at up to about 150 °C, steam at 300–600 °C, post-oxidation after nitrocarburizing — all aim at magnetite.

> ⚡ **CAUTION — The upper end of the steam window.** The agreed working window for steam blackening in this handbook is 300–600 °C (Chapter 10). The 570–600 °C band lies above the wüstite boundary. Running there risks forming FeO, which then transforms on cooling. The cooling rate influences the final wüstite content [LIT: *Oxidation of Metals* 2024]. Chapter 10 sets the processing window from ASTM B935-20 (430–590 °C, typically 540 °C), not from this diagram alone.

[FIG-02-02] Simplified Fe–O stability diagram, temperature (y-axis, 200–900 °C) vs. oxygen content (x-axis, Fe → Fe₂O₃). Show fields Fe + Fe₃O₄, Fe + FeO, FeO, Fe₃O₄, Fe₂O₃; mark the eutectoid line at ≈570 °C. Overlay shaded bands: steam blackening 300–600 °C, post-oxidation, and aqueous baths (≤150 °C, off the bottom of the diagram, with an arrow).
<small>AI prompt: "Simplified iron–oxygen phase diagram for engineers, x-axis 'oxygen content' from Fe to Fe2O3, y-axis 'temperature °C' from 200 to 900. Labelled fields: 'Fe + Fe3O4', 'Fe + FeO (wüstite)', 'FeO', 'Fe3O4', 'Fe2O3'. Bold horizontal dashed line at 570 °C labelled 'wüstite unstable below ~570 °C'. Semi-transparent blue band 300–600 °C labelled 'Steam blackening window'. Clean vector style, white background, sans-serif. Note in corner: 'schematic – not to scale'."</small>

**Practical consequence.** Temperature selects the oxide. Every blackening process is, at heart, a way of holding the surface in the conditions where magnetite forms and grows, and out of the conditions where hematite (too oxidizing) or wüstite (too hot) forms.

## 2.4 Hot Alkaline Black Oxide: Bath Chemistry and Mechanism

### 2.4.1 The bath

A hot black oxide bath is a very concentrated aqueous solution of sodium hydroxide (caustic soda) with oxidizing salts:

- MIL-DTL-13924F Table I lists NaOH, NaNO₃ and water for Class 1, boiling at 141–152 °C (285–305 °F) for 5 to 60 min [SPEC: MIL-DTL-13924F Table I].
- Patent literature describes the caustic black process as using sodium hydroxide, sodium nitrate and sodium nitrite at about pH 14 and 141–152 °C (285–305 °F), with exposures of about 10–30 min [LIT: US Patent 6,899,769, background].
- A commercial salt is typically dissolved at very high concentration — supplier make-ups of about 660 g/L [SUPPLIER: Martech, Blackon-S], and a laboratory study used a commercial salt at 1 kg per litre of water [LIT: *Surfaces* 2019, 2(2), 216–228].

The concentration is so high that the bath boils far above 100 °C. **For a given chemistry, the boiling point tracks the total concentration**: adding water lowers it, and evaporation or salt additions raise it. This is why the suppliers control hot black baths by boiling point rather than by thermostat alone (Chapter 6) [SUPPLIER: Hubbard-Hall; Du-Lite]. It is an operational indicator calibrated for one product, not a full analysis: a single temperature cannot separate caustic, oxidizer, carbonate and dissolved iron, and it shifts with atmospheric pressure. Bath analysis is therefore still needed (6.4.3).

### 2.4.2 The mechanism

The accepted model has two steps [LIT: *Surfaces* 2019, 2(2), 216–228, and its references]:

**Step 1 — Oxidation of surface iron to iron(II) hydroxide.** Surface iron is oxidized in the strongly alkaline solution, with nitrite acting as the oxidizing agent:

  Fe(surface) + 2 OH⁻ → Fe(OH)₂(surface) + 2 e⁻          (2.1)

**Step 2 — The Schikorr reaction.** Iron(II) hydroxide converts to magnetite:

  3 Fe(OH)₂ → Fe₃O₄ + H₂ + 2 H₂O          (2.2)

The same study notes a competing reaction at high pH, in which Fe(OH)₂ dissolves into the bath as a soluble iron species:

  Fe(OH)₂ + OH⁻ → HFeO₂⁻ + H₂O          (2.3)

Reaction (2.3) is where the dissolved iron that later forms sludge comes from (Chapter 6).

**Why the bath must be so hot.** The Schikorr reaction is thermodynamically favoured even at room temperature, but magnetite formation is "usually kinetically hindered at temperatures below 100 °C" [LIT: *Surfaces* 2019]. In other words, the reaction *can* happen at room temperature, but it is too slow to build a coating. Running at 141–152 °C makes it fast enough to produce a coating in minutes. In the same study, the authors' nitrite-free electrochemical blackening did not succeed below 80 °C [LIT: *Surfaces* 2019].

**Where the electrons go.** Equation (2.1) releases electrons; the nitrite (and nitrate) accept them and are reduced. The end product of nitrite reduction is ammonia, NH₃. Ammonia is therefore given off by working hot black baths [LIT — trade literature; see 2.4.3].

### 2.4.3 The classic "ferrite" scheme

Older trade and textbook literature describes the same overall chemistry through soluble sodium iron compounds ("sodium ferrite" and "sodium ferrate") that react together to precipitate magnetite. The scheme most often quoted is:

  3 Fe + NaNO₂ + 5 NaOH → 3 Na₂FeO₂ + H₂O + NH₃          (2.4)
  6 Na₂FeO₂ + NaNO₂ + 5 H₂O → 3 Na₂Fe₂O₄ + NH₃ + 7 NaOH          (2.5)
  Na₂FeO₂ + Na₂Fe₂O₄ + 2 H₂O → Fe₃O₄ + 4 NaOH          (2.6)

[UNVERIFIED — widely reproduced in trade literature; primary source (ASM Handbook Vol. 5 or Freeman) to be confirmed. The equations are atom- and charge-balanced as written.]

The two descriptions are compatible: in both, iron is oxidized at the surface to Fe(II) and partly Fe(III), and magnetite results. The ferrite scheme also shows plainly two facts that matter on the shop floor:

- **Ammonia is a product** (2.4, 2.5). Ventilation must handle it (Chapter 15).
- **NaOH is regenerated** (2.5, 2.6), while nitrite and nitrate are consumed. Bath replenishment therefore restores the oxidizers and the water balance more than the caustic (Chapter 6).

A laboratory study of NaOH–NaNO₃ baths reported a **dual growth mechanism** — direct oxidation of the surface, plus precipitation of magnetite from dissolved iron in the solution — with the best coatings at 140 °C, 25–50 % nitrate and 15–30 min [LIT: secondary report of a study on magnetite thin films by hot alkaline nitrate blackening; primary to be retrieved]. The precipitation route is the likely origin of the loose "inherent smut" that MIL-DTL-13924F allows in small amounts [SPEC: MIL-DTL-13924F §3.7, §4.4.1].

[FIG-02-03] Mechanism of hot alkaline blackening at the steel surface. Cross-section of steel in contact with boiling caustic solution: arrows showing Fe → Fe(OH)₂ at the surface (2.1), conversion to Fe₃O₄ (2.2), dissolution as HFeO₂⁻ into the bath (2.3) and re-precipitation as loose magnetite/smut; nitrite ions accepting electrons and NH₃ bubbles leaving. Temperature label 141–152 °C.
<small>AI prompt: "Scientific schematic, cross-section of a steel surface (grey) immersed in a boiling alkaline solution (pale blue with bubbles). Show a thin black magnetite layer growing on the steel. Labelled arrows: 'Fe → Fe(OH)2 (2.1)', 'Fe(OH)2 → Fe3O4 (2.2 Schikorr)', 'Fe(OH)2 → HFeO2– dissolves (2.3)', 'precipitates as loose smut'. Small ions labelled NO2– moving to the surface, small bubbles labelled NH3 rising. Header: 'Hot alkaline blackening, 141–152 °C'. Clean vector style, sans-serif labels, white background."</small>

### 2.4.4 Practical consequences

| Science | What it means on the line |
|---|---|
| Magnetite forms fast only well above 100 °C | The bath must be at a **rolling boil** during processing; a bath that drops below its boil under load produces red, loose films [SUPPLIER: Hubbard-Hall white paper] |
| Boiling point tracks total concentration (for one chemistry) | Control water and salt balance by boiling point, not heater output; analyse the bath for what boiling point cannot show |
| Over-oxidation gives Fe(III) | Avoid air-drying of parts between tanks; transfer fast; rinse immediately |
| Iron dissolves (2.3) | Dissolved and colloidal iron accumulate → sludge; skim and desludge |
| NH₃ is produced | Exhaust ventilation over the tank |
| NaOH regenerated, oxidizers consumed | Replenish with supplier salt and water, guided by analysis |

## 2.5 Mid-Temperature Black Oxide: What Is Known and What Is Not

Mid-temperature systems run at about 93–99 °C (200–210 °F) with lower caustic content, and suppliers state that they produce magnetite [SUPPLIER: Birchwood Technologies, Tru Temp]. This raises a scientific question: if magnetite formation by the Schikorr route is kinetically hindered below about 100 °C [LIT: *Surfaces* 2019], how do these baths work?

The sources reviewed give one partial answer. Patents assigned to the mid-temperature technology describe a **hybrid conversion coating**: an iron/oxygen-rich intermediate coating formed first, followed by a top layer of magnetite [LIT: US Patent 6,899,769; US 6,309,476]. The second step is described as a reaction of the intermediate coating with nitrate or nitrite, giving a brown or black finish under milder conditions [LIT: US 6,309,476]. That is a different route from the hot bath. Whether the resulting coating is equivalent to hot black oxide in structure and performance is a question for testing, not for chemistry alone.

> ℹ **NOTE.** The mechanism of mid-temperature blackening below 100 °C is logged as open question C6. The handbook does not state that mid-temperature coatings are equivalent to hot black oxide. Their specification status is discussed in Chapter 7.

## 2.6 Stainless Steel: Why It Resists Blackening

Stainless steels resist ordinary black oxide baths because their chromium content forms a thin, protective **passive film** that blocks the attack on the underlying metal [LIT]. Blackening stainless steel therefore needs either a more aggressive chemistry or a specific activation step.

The four MIL-DTL-13924F processes approach this differently [SPEC: MIL-DTL-13924F Table I; LIT: MIL-HDBK-205A]:

| Class | Chemistry | Principle |
|---|---|---|
| 2 | Alkaline chromate: NaOH, NaNO₃, Na₂Cr₂O₇ at 121 ± 5 °C | Oxidizing alkaline bath with dichromate |
| 3 | Fused salt: Na/K dichromate, molten at 399–454 °C | Molten oxidizing salt at high temperature |
| 4 | Proprietary alkaline compounds at 121–130 °C | Produces an oxide–sulfide coating [LIT: MIL-HDBK-205A] |

Two specification facts reflect the chemistry:

- **Composition limits.** Class 4 is stated to be effective on corrosion-resisting steels of minimum composition 17Cr–7Ni [SPEC: MIL-DTL-13924F §6.3.4].
- **Corrosion behaviour.** The 96 h salt-spray requirement applies only to Class 4 on AISI 300-series steels, before preservative [SPEC: MIL-DTL-13924F §3.9]. Martensitic 400-series and cast irons can be blackened in Class 4 baths but will not meet it [SPEC: MIL-DTL-13924F §6.3.3].

According to a supplier, the stainless black finish adds no corrosion resistance and may slightly reduce it [SUPPLIER: Hubbard-Hall].

High-chromium alloys also behave differently in ordinary hot black baths. They can turn red or mahogany if the immersion is too short or the bath too hot at entry. One supplier recommends a lower temperature with longer immersion, or a two-bath system [SUPPLIER: Hubbard-Hall white paper].

## 2.7 Cold Blackening: A Copper Selenide Deposit, Not an Oxide

Room-temperature blackening solutions are acidic. A typical formulation contains selenium dioxide (selenious acid in solution), an inorganic copper salt such as copper sulfate or copper nitrate, and an inorganic acid such as phosphoric, sulfuric, nitric or hydrochloric acid [LIT: EP 0258202 A1].

The black film is a **copper selenide**, not an iron oxide. Two mechanisms are proposed in the literature:

1. **Displacement then reaction.** Cu²⁺ is displaced onto the iron as metallic copper, and the copper is then converted by selenious acid into copper selenide [LIT: as reported in Zhongcheng, *Plating & Surface Finishing*, Dec. 2003].
2. **Direct redox.** Iron reduces selenite, and copper ions precipitate the selenide at the surface [LIT: Zhongcheng 2003]:

  3 Fe + SeO₃²⁻ + 6 H⁺ → 3 Fe²⁺ + Se²⁻ + 3 H₂O          (2.7)
  Cu²⁺ + Se²⁻ → CuSe (black)          (2.8)

The authors of the 2003 study favoured mechanism 2 on phosphated surfaces, and stated that the mechanism there "is therefore not clear". The phase of the deposit is reported differently by different sources: CuSe [LIT: Zhongcheng 2003] or Cu₂Se [LIT: encyclopaedic source]. This is logged as open question C4.

Iron dissolves in the process, so the working solution accumulates iron and forms precipitates as it is used [LIT: US Patent 4,728,365].

The practical consequences are covered in Chapter 13. In summary:

- The deposit is thin and soft; a supplier reports about 0.4 µm [SUPPLIER: Hubbard-Hall].
- It is not a conversion coating, so the oxalic acid test and colour requirements of the oxide specifications do not describe it.
- DIN 50938 explicitly excludes it [SPEC: DIN 50938, scope, as reported].

## 2.8 Gas and Steam Oxidation; Interference Colours

### 2.8.1 Steam blackening

In steam blackening, clean iron or steel is held in superheated steam. The overall reaction produces magnetite and hydrogen:

  3 Fe + 4 H₂O(g) → Fe₃O₄ + 4 H₂          (2.9)

[LIT — standard reaction; balanced as written]

The process is run in a sealed furnace. Nitrogen purges air from the chamber before steam is admitted and purges residual steam and hydrogen afterwards. Steam is admitted only once the furnace is above 100 °C, so that it does not condense on the parts [SUPPLIER: powdermetallurgy.com]. The hydrogen produced by (2.9) keeps the atmosphere slightly reducing. When it is insufficient above about 400 °C, magnetite can be oxidized further to red Fe₂O₃ spots [SUPPLIER: powdermetallurgy.com]. This is the gas-phase counterpart of red smut in the hot bath: too oxidizing a condition gives Fe(III).

On powder-metallurgy parts, the magnetite grows on the external surface and into interconnected pores, sealing them. This raises apparent hardness (up to about 90 HRB is reported), airtightness, corrosion and wear resistance. Excess oxide in the pores can embrittle the part, particularly at low density [SUPPLIER: powdermetallurgy.com]. A trade article reports impact-strength reductions of 25–50 % after P/M steam treatment [LIT — secondary; primary to be retrieved].

### 2.8.2 Heat (temper) bluing and interference colours

When clean steel is heated in air at modest temperature, it grows a very thin, transparent oxide film. The colours seen — straw, bronze, purple, blue — are **not** the colour of the oxide. They are **interference colours**. Light reflected from the top of the film interferes with light reflected from the metal beneath. When the film thickness is about a quarter of a wavelength, that wavelength is cancelled, and the eye sees the complementary colour [LIT: Peet & Bhadeshia, University of Cambridge, "Oxide on Steel and Tempering Colours"]. The interference explanation was accepted by about 1925 [LIT: same].

As the film thickens, the sequence on steel is: light straw, straw, dark straw or light golden brown, brown or bronze, purple, dark blue, light blue [LIT: NBS Letter Circular LC630, *Bluing of Iron and Steel*]. Further heating gives weaker "second-order" colours. The useful range for heat bluing is about 260–370 °C (500–700 °F). Times range from an hour or more at the lower end to about a minute at the upper end, according to the same source [LIT: NBS LC630 — OCR of time values partly illegible].

Two consequences follow:

- The colour is a direct gauge of film thickness, so heat bluing is controlled by temperature and time together.
- The film is extremely thin — fractions of a micrometre, on the order of a quarter of a visible wavelength — so it gives little protection without oil.

> ⚡ **CAUTION — Heat bluing tempers the steel.** The heat-bluing range overlaps the tempering range of hardened steels. NBS LC630 notes that hardened steel softens at these temperatures and recommends aqueous or electrolytic methods where full hardness must be kept [LIT: NBS LC630]. MIL-DTL-13924F also forbids processes that reduce hardness [SPEC: MIL-DTL-13924F §3.3].

[FIG-02-04] Thin-film interference on a heat-blued steel surface. Ray diagram: incident white light, reflection from the top of the oxide film and from the metal, path difference, cancellation of one wavelength. Beside it, a colour strip from straw to blue with arrow "increasing film thickness / temperature".
<small>AI prompt: "Physics illustration of thin-film interference on steel: grey steel substrate, very thin transparent oxide film on top, incident white light ray splitting into two reflected rays (one from film top, one from metal surface), annotation 'path difference ≈ ½ λ → destructive interference'. To the right, a horizontal colour strip from pale straw through bronze, purple, dark blue, light blue, labelled 'film thickness increases →'. Clean vector style, white background, sans-serif labels."</small>

## 2.9 Rust Bluing and Nitre Bluing

### 2.9.1 Rust bluing

Rust bluing builds magnetite by repeated cycles:

1. An acid solution is applied so that the steel rusts evenly. The rust is red Fe(III).
2. The part is boiled in water, which converts the red rust into black oxide.
3. Loose oxide is removed with fine wire (carding).
4. The cycle repeats until the colour is deep enough [LIT — encyclopaedic and practitioner sources; authoritative source pending, open question C5].

The chemistry is the reverse of the hot bath's failure mode. Here red Fe(III) is the starting point, and the boiling step brings the surface back to mixed-valence magnetite. A related historical acid-and-boiling formulation appears in NBS LC630 ("blue-black" solution of ferric chloride, mercuric nitrate, hydrochloric acid and alcohol; immerse, dry about 12 h, repeat, then boil in water for 1 h) [LIT: NBS LC630].

> ⚠ **WARNING.** Historical bluing formulations, including those in NBS LC630, contain toxic substances such as mercury and arsenic compounds. They are cited for their chemistry only. They are not recommended for use, and Chapter 12 does not present them as procedures.

### 2.9.2 Nitre (molten salt) bluing

In nitre bluing, clean, dry parts are immersed in molten nitrate or nitrite salts. There is no water in the bath; the molten salt is the oxidizer. NBS LC630 records baths such as [LIT: NBS LC630]:

- equal parts KNO₃ and NaNO₃ at about 330 °C;
- the same with a small addition of MnO₂ at about 330 °C;
- a KNO₂/NaNO₂ mixture at about 350 °C.

Mixed salts melt at lower temperature, giving better control. Parts must be dry, because moisture causes spattering. Treated parts are quenched in cold water, rinsed in boiling water, dried and optionally oiled [LIT: NBS LC630].

The colour is again governed by oxide thickness, as in heat bluing, and the process temperature lies in the tempering range. MIL-DTL-13924F Class 3 is a related molten-salt process, but with dichromate salts at higher temperature (399–454 °C) and for stainless steels [SPEC: MIL-DTL-13924F Table I]. Per the agreed scope, both are covered at overview level (Chapters 8 and 12).

> ⚠ **WARNING — Molten oxidizing salts.** Molten nitrate and nitrite salts are strong oxidizers at temperatures above 300 °C. Water or moist parts entering the bath cause violent spattering [LIT: NBS LC630]. Contact with organic matter, oil or reducing agents can cause fire or explosion. Chapter 15 covers the controls.

## 2.10 Gas Nitrocarburizing and Post-Oxidation (Class 5)

This section gives the scientific basis for Chapter 11. Gas nitrocarburizing is a **diffusion** process: nitrogen and carbon enter the steel from the furnace atmosphere and form new phases in and below the surface. Post-oxidation then grows a thin oxide on top.

### 2.10.1 Temperatures and purpose

- Classical gas nitriding is performed at 480–530 °C for 20–80 h [LIT: Somers, "Nitriding and Nitrocarburizing: Status and Future Challenges", DTU].
- Nitrocarburizing is performed at 540–590 °C. Its main objective is a **compound layer** with good wear and tribological performance [LIT: Somers, DTU].

The nitrocarburizing range lies close to two temperatures discussed in this chapter: about 570 °C, above which wüstite is stable in the **Fe–O** system (2.3), and 592 °C, which appears in the **Fe–N** (Lehrer) diagram as the upper limit of the regime in which ε forms at nitrogen contents beyond those that stabilize γ′ (2.10.3) [LIT: Somers, DTU, p. 2–3]. Both are boundaries in binary model systems for pure iron. Neither is a universal process limit for an alloy steel, and neither by itself says what happens in the nitrogen- and carbon-enriched surface of a real part. They are also near or above the tempering temperatures of many hardened steels, which matters for material selection (Chapter 11).

### 2.10.2 Ammonia dissociation and nitrogen uptake

Ammonia supplies nitrogen to the steel surface. The key surface reactions are [LIT: Somers, DTU; equations reconstructed from the source text]:

  NH₃ ⇌ N(adsorbed) + 3/2 H₂          (2.10)
  N(adsorbed) ⇌ [N] (dissolved in the steel)          (2.11)
  2 N(adsorbed) ⇌ N₂          (2.12)

Reaction (2.12), the recombination to nitrogen gas, is thermodynamically preferred over (2.11). Nitriding is possible only because (2.12) is kinetically slow [LIT: Somers, DTU]. A nitriding atmosphere is therefore not at equilibrium. It is a controlled non-equilibrium state, and that is why it must be controlled actively.

### 2.10.3 Nitriding and carburizing potentials; the Lehrer diagram

The nitrogen "pressure" that the atmosphere imposes on the steel surface is described by the **nitriding potential**, K_N:

  K_N = p(NH₃) / p(H₂)^(3/2)          (2.13)

where p(NH₃) and p(H₂) are the partial pressures of ammonia and hydrogen [LIT: *Metall. Mater. Trans. B* 2020, s11663-020-02029-x; Japanese patent family US 10,570,496]. K_N has units of bar⁻¹ᐟ² (or atm⁻¹ᐟ²). The analogous **carburizing potential**, K_C, describes the carbon activity imposed by the carbon-bearing gases [LIT: Somers, DTU].

At a given temperature, K_N determines the nitrogen activity at the surface and therefore which iron nitride forms. For the **binary Fe–N system** (pure iron, nitrogen only), the phase stability of iron nitrides as a function of temperature and nitriding potential is shown in the **Lehrer diagram**, first established experimentally around 1930 [LIT: Somers, DTU, Fig. 1]. Its main features, for Fe–N [LIT: Somers, DTU, p. 2–3]:

- At low K_N, nitrogen dissolves in ferrite (α-Fe); no compound layer forms.
- At intermediate K_N, γ′-Fe₄N₁₋ₓ is stable. It has a narrow composition range, but forms over a broad range of gas compositions.
- For temperatures below 592 °C, ε-Fe₂N₁₋z is first stabilized at nitrogen contents beyond those needed to stabilize γ′. This does not mean that ε disappears above 592 °C; above that temperature the sequence of phases with increasing nitrogen is different (nitrogen austenite enters the diagram), and that region is outside the scope of this handbook.

**Applicability.** The Lehrer diagram is drawn for pure iron and nitrogen only. Nitrocarburizing adds carbon, so the relevant system is Fe–N–C, in which ε can dissolve carbon (written ε-Fe₂(N,C)₁₋z) and cementite can appear; Somers presents Fe–N–C sections separately from the Lehrer diagram [LIT: Somers, DTU, p. 3–4]. Alloying elements shift all boundaries further. The diagram is used here to explain why K_N must be controlled, not to read operating limits for a steel.

A higher K_N gives a thicker compound layer; for this reason practical processes set an upper limit on K_N [LIT: US Patent 10,570,496]. AMS2759/10 links nitriding-potential values to classes of white layer, and AMS2759/12 covers gaseous nitrocarburizing under automatic control of both potentials [SPEC: AMS2759/10 and /12 scopes, as reported]. Controlling the atmosphere is therefore not a quality refinement. It is the only way to get a defined layer.

[FIG-02-05] Lehrer diagram — **to be redrawn from the published diagram** (route C, code-drawn from digitized boundaries of a citable source, with permission), not drawn freehand or by an image model. Must state "Fe–N system, pure iron" in the title, show α, γ′ and ε fields and the 592 °C feature as in the source, and carry the note "Nitrocarburizing (Fe–N–C) and alloy steels differ — see text". Hold until a metallurgist has approved the figure and wording (E45).
<small>No AI prompt — quantitative scientific diagram; produce from source data only.</small>

### 2.10.4 The compound layer and diffusion zone

A nitrocarburized surface has two zones [LIT: Somers, DTU]:

1. **Compound layer ("white layer")** at the surface. It consists of γ′-Fe₄N₁₋ₓ and/or ε-Fe₂(N,C)₁₋z, and in nitrocarburizing it may contain cementite. How it develops depends on the process and the substrate [LIT: Somers, DTU, p. 3–4]:
   - **Nitriding of pure iron (Fe–N):** γ′ is the first phase at the surface; ε can then nucleate on top, and the ε/γ′ bilayer grows parabolically with time.
   - **Nitrocarburizing of pure iron (Fe–N–C):** the first phase at the surface is **cementite** (θ-Fe₃C), because ferrite dissolves less carbon than nitrogen; nucleation of γ′ is suppressed. ε appears later — promoted by a high nitriding potential, retarded by a high carburizing activity — and becomes dominant on prolonged treatment, while cementite can disappear if the carburizing potential is low enough. ε has not been observed to nucleate as the first phase.
   - **Alloy steels:** the sequence also depends on the steel's carbon and alloy content. The two examples above are for pure iron and are not a universal rule. The outcome depends on **both** K_N and K_C, not on K_N alone.
2. **Diffusion zone** beneath it: nitrogen in solid solution in ferrite, and/or a dispersion of alloying-element nitrides (Cr, Al, Mo, V, Ti). Its growth is controlled by nitrogen diffusion in ferrite. The precipitates raise hardness, and the misfit with the matrix produces compressive residual stress, which improves fatigue performance.

**Porosity.** Iron nitrides are metastable relative to iron and N₂ gas at 1 bar. During prolonged treatment, N₂ forms inside the compound layer, first near the surface at grain boundaries where the nitrogen content is highest. The pores coalesce into channels open to the atmosphere. Carbon can then be taken up along these channels [LIT: Somers, DTU]. AMS2759/12 refers to a continuous compound zone "with controlled extent of porosity" [SPEC: AMS2759/12C scope]. Porosity is therefore a controlled characteristic, not simply a defect.

### 2.10.5 Post-oxidation

After nitrocarburizing, the surface is oxidized in a separate stage, using air, steam or nitrous oxide (N₂O) as the oxygen source [LIT: *Metals* 2019, oxi-nitrocarburizing of low-carbon steel; core.ac.uk study on 16MnCr5]. This produces a thin dark oxide on the compound layer. In one study, the post-oxidation time was increased from 3 to 4 h specifically to thicken the oxide and improve corrosion resistance [LIT: core.ac.uk 53526477]. The compound layer, "particularly after post-oxidation", gives enhanced atmospheric corrosion performance [LIT: Somers, DTU]. The oxide formed is reported in the literature as magnetite [UNVERIFIED — confirm phase identification from a primary source for Chapter 11].

The post-oxidation stage is chemically the same family as steam blackening (2.8.1): a controlled gas-phase oxidation aimed at magnetite. The difference is the substrate: the oxide grows on a porous iron nitride/carbonitride layer rather than on ferrite, and the pores of the compound layer can take up the oxide and later the preservative.

[FIG-02-06] Cross-section of a nitrocarburized and post-oxidized surface — **explanatory schematic, not a micrograph**. From the top: thin dark oxide layer; compound layer (labelled "ε and/or γ′, possibly cementite — depends on steel and process") with pore channels near the surface; diffusion zone with fine nitride precipitates fading into the core; core microstructure. No layer order inside the compound layer is drawn, and no thickness values. A real micrograph from qualification, when available, is shown beside it as evidence.
<small>AI prompt: "Metallographic-style cross-section illustration, layered from top to bottom: very thin black band labelled 'post-oxidation oxide'; white band with small dark pores in its upper part labelled 'compound layer (ε and/or γ′; composition depends on steel and process), porous zone'; grey graded zone with tiny dark dots fading downward labelled 'diffusion zone (N in ferrite + alloy nitrides)'; plain grey bottom labelled 'core'. Scale bar placeholder 'µm'. Clean technical illustration, white background, sans-serif labels."</small>

## 2.11 Coating Structure: Thickness, Porosity, Dimensions, Optics

**Thickness.** Black oxide is thin. Figures from the sources:

- About 1 µm for caustic black oxide [LIT: US Patent 6,576,346, background].
- 0.4–2.4 µm for hot black on steel, increasing with dwell time and levelling off beyond about 60–90 min [SUPPLIER: Hubbard-Hall].
- About 3 µm average, maximum 5.77 µm, in a laboratory study [LIT: secondary report]. This is thicker than industrial figures and is treated as a laboratory result.

No specification reviewed sets a thickness requirement. DIN 50938 is the only one with a coating-mass (mass per unit area) test [SPEC: DIN 50938, as reported].

Four quantities are easily confused: **layer thickness** (µm), **mass per unit area** (g/m²), **substrate metal consumed**, and **net dimensional change** of the part. They are related, but converting one to another needs assumptions about the oxide's density, composition and porosity, and about how much of the layer grew inward. The figures above are thicknesses reported by their sources under their own conditions.

**Smoothness.** A chemically blackened surface measured in one study was relatively smooth, with Ra = 12 ± 1 nm on the tested specimens [LIT: *Surfaces* 2019]. The coating follows the original surface texture rather than levelling it. That is why AMS2485 expects polished surfaces to be lustrous black and other surfaces black or dark grey [SPEC: AMS2485, as reported].

**Dimensions.** Because the oxide is thin and grows partly into the original surface, MIL-DTL-13924F says the coatings "should produce no appreciable dimensional change" and applies drawing dimensions after coating [SPEC: MIL-DTL-13924F §6.3.1 *(text-verified)*]. "No appreciable" is guidance, not a guarantee of zero change; for critical fits, check dimensions before and after on qualification parts (14.3.8). This is not true of Class 5. Nitrocarburizing forms a compound layer of new phases, and the effect on dimensions must be established for the specific part and process (Chapter 11) [UNVERIFIED — quantitative data to be sourced].

**Porosity.** The oxide is porous, and this is useful: the pores are the reservoir for the supplementary oil or wax (2.12).

**Optics.** The dark, thin, slightly rough oxide absorbs most visible light. This is the basis of its use to decrease light reflection [SPEC: MIL-DTL-13924F §6.1].

## 2.12 Corrosion Protection: The Coating as a System

Black oxide by itself protects poorly, and the specifications say so:

- MIL-DTL-13924F: "only limited corrosion protection, under mildly corrosive conditions" [SPEC: MIL-DTL-13924F §1.1].
- ISO 11408 calls the protection very limited, even with preservative treatment [SPEC: ISO 11408, as reported].
- NBS LC630 (c. 1941): most coloured films "provide only slight protective value against corrosion" unless oil, wax or lacquer is applied [LIT: NBS LC630].

The protective mechanism is a **two-part system**. The porous oxide holds the supplementary preservative and gives it a mechanical key. The preservative — oil, wax or a water-displacing compound such as MIL-PRF-16173 Grade 3 — does most of the work of excluding water and oxygen [SPEC: MIL-DTL-13924F §6.1]. A supplier gives anecdotal salt-spray figures that illustrate this: the same preservative on blackened steel performs roughly twice as long as on bare steel [SUPPLIER: Hubbard-Hall — anecdote, not a specification value].

The Army Research Laboratory's study of non-hexavalent-chromium sealers for MIL-DTL-13924D used a 24 h salt-fog performance objective. It noted that Class 1 has no official salt-fog requirement, and that adding one might help produce a more robust coating [LIT: ARL-TR-8809, 2019].

> ✍ **AUTHOR'S NOTE — GOOD PRACTICE.** Because the preservative carries most of the protection, the time between the final rinse (or HE bake) and the preservative matters. MIL-DTL-13924F requires the preservative to be applied to clean, dry parts "immediately after the final stage of processing or embrittlement relief treatment" [SPEC: MIL-DTL-13924F §3.11]. Write a maximum hold time into the work instruction and record it on the traveller.

## 2.13 The Substrate: How the Steel Affects the Result

The same bath gives different results on different steels.

- **Plain carbon and low-alloy steels, wrought iron.** The reference case for Class 1 [SPEC: MIL-DTL-13924F §1.2].
- **Cast and malleable irons.** Listed under Class 1 [SPEC: MIL-DTL-13924F §1.2]. They can also be treated in Class 4 baths, but will not meet the austenitic salt-spray requirement [SPEC: MIL-DTL-13924F §6.3.3]. Cast iron colours more slowly than steel in heat tinting [LIT: NBS LC630].
- **High-chromium alloys.** Their passive film resists attack. In Class 1 baths they may turn red or mahogany unless immersion is long and entry temperature moderate (2.6) [SUPPLIER: Hubbard-Hall white paper].
- **Surface condition.** Scale, heat-treat discolouration and burnt-on oil block the reaction and give brown-green films with black specks [SUPPLIER: Hubbard-Hall white paper]. Cleaning is part of the chemistry, not a preliminary (Chapter 5).
- **Locally hardened, welded or riveted parts.** ISO 11408 accepts non-uniform appearance on such parts [SPEC: ISO 11408 §7.1, as reported]. The local metallurgy differs, so the oxide grows differently.
- **Mixed metals.** In a hot black tank, a galvanic couple between stainless steel and mild steel causes an inconsistent red cast. This is the reason hot black tanks are built of mild steel, never stainless [SUPPLIER: Hubbard-Hall white paper].

## 2.14 Embrittlement: Two Different Mechanisms

Two distinct mechanisms can crack high-strength steel during blackening. The handbook treats them separately because their causes and controls differ.

### 2.14.1 Hydrogen embrittlement (HE)

Atomic hydrogen generated at the steel surface — mainly during acid pickling and some cleaning operations — can diffuse into the steel. In high-strength steels, it can cause delayed brittle cracking under stress. MIL-HDBK-205A explains that acid pickling releases atomic hydrogen which is absorbed by the steel and must be removed by heating. It also states that black oxide bath temperatures "will normally drive off" hydrogen from most hydrochloric-acid pickles [LIT: MIL-HDBK-205A]. The steam reaction (2.9) also produces hydrogen.

Hydrogen-embrittlement susceptibility rises with strength, so the specifications set thresholds by hardness or tensile strength: ≥ 39 HRC in MIL-DTL-13924F, ≥ 36 HRC (with conditions) in AMS2485M, and Rm > 1000 MPa in ISO 11408. The thresholds disagree (open question B4). The requirements are tabulated in 5.2.1 (stress relief) and 9.5.1 (HE relief); Chapter 5 sets out how to deal with the conflict in practice.

### 2.14.2 Caustic embrittlement

Caustic embrittlement is a form of stress-corrosion cracking. High-strength steel under internal or applied stress cracks while in contact with hot, concentrated caustic — exactly the environment of a hot black oxide bath. MIL-DTL-13924F carries a specific caution: high-strength steel at 39 HRC or more "may be subjected to 'caustic embrittlement' that could lead to spontaneous cracking if under internal or applied stress during the blackening treatment" [SPEC: MIL-DTL-13924F §6.1]. ISO 11408 gives the equivalent caution for Rm > 1000 MPa [SPEC: ISO 11408, as reported].

The difference matters:

- A hydrogen-relief bake after coating does nothing against caustic embrittlement, because the cracking happens *in the bath*.
- The controls for caustic embrittlement are those that reduce stress *before* the part enters the bath (stress relief, 3.2.1 of the specification), and process choice. For very high-strength parts, a process without hot caustic may need to be discussed with the customer (Chapter 1.5) [PRACTICE — to be confirmed].

[FIG-02-07] Hydrogen embrittlement vs. caustic embrittlement — side-by-side comparison. Left: hydrogen atoms entering steel during pickling, diffusing to a stressed notch, delayed crack after processing; control = bake. Right: stressed high-strength part in hot caustic bath with crack initiating during immersion; control = stress relief before processing, process selection.
<small>AI prompt: "Two-panel technical comparison illustration. Left panel 'Hydrogen embrittlement': steel part in acid pickling tank, small 'H' atoms entering the surface and migrating to a notch, later a crack at the notch with a clock icon 'delayed'; footer 'Control: HE relief bake after coating'. Right panel 'Caustic embrittlement': stressed high-strength part immersed in a hot caustic bath (bubbles), crack initiating at a stressed corner during immersion; footer 'Control: stress relief before processing; process selection'. Clean vector style, muted colours, sans-serif labels."</small>

## Chapter 2 — Key Points

- Every blackening process except cold blackening aims to produce magnetite, Fe₃O₄, a mixed Fe(II)/Fe(III) oxide. Red defects are over-oxidized Fe(III), mainly hematite.
- Wüstite becomes stable above about 570 °C; magnetite is the target below it.
- Hot black baths work because magnetite formation (Schikorr reaction) is fast only well above 100 °C. The boiling point indicates total bath concentration for a given chemistry, but not its composition. Ammonia is a by-product.
- Stainless steels need special chemistries because of their passive film; Class 4 produces an oxide–sulfide coating.
- Cold blackening deposits copper selenide. It is not an oxide.
- Steam blackening forms magnetite and hydrogen; heat bluing colours are interference effects of very thin films.
- Gas nitrocarburizing (540–590 °C) builds a compound layer (γ′, ε) and a diffusion zone. Phase control depends on the nitriding potential K_N = p(NH₃)/p(H₂)^1.5. Post-oxidation adds a thin oxide on top.
- Corrosion protection comes from the oxide + preservative system, not the oxide alone.
- Hydrogen embrittlement and caustic embrittlement are different mechanisms with different controls.

## Chapter 2 — Sources

- MIL-DTL-13924F, *Coating, Inorganic, Black, for Ferrous Metals*, 10 May 2023 (ASSIST).
- MIL-HDBK-205A, *Phosphatizing and Black Oxide Coating of Ferrous Metals*, 1985.
- National Bureau of Standards, Letter Circular LC630, *Bluing of Iron and Steel* (c. 1941). https://nvlpubs.nist.gov/nistpubs/Legacy/LC/nbslettercircular630.pdf
- "An Electrochemical Route for Hot Alkaline Blackening of Steel: A Nitrite Free Approach", *Surfaces* 2019, 2(2), 216–228. https://www.mdpi.com/2571-9637/2/2/17
- M. A. J. Somers, "Nitriding and Nitrocarburizing: Status and Future Challenges", Technical University of Denmark. https://core.ac.uk/download/13805683.pdf
- Effect of nitriding potential on compound layer formation, *Metall. Mater. Trans. B* (2020). https://link.springer.com/article/10.1007/s11663-020-02029-x
- "Investigation of Microstructure, Nanohardness and Corrosion Resistance for Oxi-Nitrocarburized Low Carbon Steel", *Metals* (Feb 2019).
- Oxy-nitrocarburizing of 16MnCr5 steels (2015). https://core.ac.uk/download/53526477.pdf
- Wüstite transformation in oxide layers on hot-work tool steel, *Oxidation of Metals* (2024). https://link.springer.com/10.1007/s11085-024-10324-0
- Isothermal transformation of FeO scale, *Oxidation of Metals* (2013). https://link.springer.com/article/10.1007/s11085-013-9442-7
- M. Peet and H. K. D. H. Bhadeshia, "Oxide on Steel and Tempering Colours", University of Cambridge. https://www.phase-trans.msm.cam.ac.uk/2008/Oxide/Oxide.html
- Z. Zhongcheng, "Compound-Layer Blackening of Steel at Room Temperatures", *Plating & Surface Finishing*, Dec. 2003. https://sterc.org/pdf/psf2003/120349.pdf
- Patents: EP 0258202 A1; US 4,728,365; US 6,309,476; US 6,576,346; US 6,899,769; US 10,570,496.
- Supplier literature: Hubbard-Hall (TDS and white paper on off-coloured black oxide, 2025); Birchwood Technologies (Tru Temp); Martech (Blackon-S); Du-Lite (Oxiblak); powdermetallurgy.com (steam treatment).
- ARL-TR-8809, *Examination of Non-Hexavalent Chromium, Alternative Sealers for MIL-DTL-13924D Black Oxide Coatings on Ferrous Substrates*, 2019.
