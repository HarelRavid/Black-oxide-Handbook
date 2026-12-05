# Chapter 1 — Introduction to Black Oxide and Nitrate Blackening

## 1.1 What Black Oxide Is — and Is Not

Black oxide is a **conversion coating**. The surface of the steel itself is chemically converted into a thin layer of dark iron oxide. Nothing is deposited on top of the part, as it would be in plating or painting. The coating is therefore integral with the base metal, and the net dimensional change is small (not zero; see 2.11). MIL-DTL-13924F states that black conversion coatings "should produce no appreciable dimensional change of the treated piece", and that drawing dimensions apply after coating [SPEC: MIL-DTL-13924F §6.3.1].

In hot alkaline black oxide, the oxide formed is magnetite, Fe₃O₄ [LIT: MIL-HDBK-205A]. Magnetite is black. Red rust is largely hematite, Fe₂O₃, and other Fe(III) compounds. The difference between a good black finish and a rejected red one is therefore a difference in which oxide forms, and the process is controlled to favour magnetite. Chapter 2 explains the chemistry.

The coating is thin and porous. On its own it gives only limited corrosion protection. The current military specification says so in its scope: "Only limited corrosion protection, under mildly corrosive conditions, is obtained as a result of black conversion coating" [SPEC: MIL-DTL-13924F §1.1]. Its useful protection comes from the **supplementary preservative** — an oil, wax or water-displacing compound that soaks into the porous oxide. MIL-DTL-13924F recommends that a supplementary water-displacing preservative such as MIL-PRF-16173 Grade 3, or an equivalent, be specified [SPEC: MIL-DTL-13924F §6.1].

> ✍ **AUTHOR'S NOTE — GOOD PRACTICE.** Treat "black oxide" and "black oxide + preservative" as two different finishes. The oxide gives colour, low reflectance and a base that holds oil; the preservative gives most of the corrosion resistance. When you quote a job, review a drawing or investigate a corrosion complaint, first establish which preservative was specified and whether it was applied. MIL-STD-171F uses separate finish codes for the two cases (for example 3.3.1 without and 3.3.1.1 with MIL-PRF-16173 Grade 3) [SPEC: MIL-STD-171F Table III].

What black oxide is **not**:

- **Not a plating.** No metal is added, and no electrical current is used in the standard processes.
- **Not a paint or organic coating.** The colour is the colour of the oxide itself.
- **Not a heavy-duty corrosion barrier.** MIL-DTL-13924F notes that the coatings "are not recommended on parts going into long term storage" without a preservative or desiccated packaging [SPEC: MIL-DTL-13924F §6.1].
- **Not a hardening treatment** — with one exception covered in this handbook. Nitrocarburizing with post-oxidation, by gas or salt bath (MIL-DTL-13924F Class 5), does harden the surface; its black colour comes from an oxide formed on top of a hardened nitrocarburized layer (Chapters 11A and 11B).

> ℹ **NOTE — Terminology.** The trade uses several names for the same or overlapping processes: black oxide, blackening, hot black, caustic black, gun bluing, nitrate blackening, chemical blackening. In this handbook, **black oxide** means the conversion of the steel surface to magnetite in a hot aqueous alkaline nitrate/nitrite bath, unless another process is named. **Blackening** is used as the umbrella term for the whole family.

[FIG-01-01] Conversion coating vs. deposited coating — cross-section comparison. Left: black oxide, showing the original steel surface line, the thin oxide grown into and slightly above it, and oil filling the pores. Right: electroplating or paint, showing a distinct layer on top of the original surface with measurable build-up. Scale bar in µm; label "original surface".
<small>AI prompt: "Technical cross-section illustration, two side-by-side panels, clean engineering line-art style, white background. Left panel titled 'Conversion coating (black oxide)': grey steel substrate, a dashed line marking the original surface, a very thin black porous layer straddling the dashed line, small amber oil droplets filling the pores. Right panel titled 'Deposited coating (plating/paint)': grey steel substrate, dashed original-surface line at the top of the steel, a thick uniform coloured layer sitting entirely above the line. Scale bars in micrometres, minimal labels, sans-serif font."</small>

## 1.2 Brief History

Blackening steel is old; standardizing it is comparatively recent.

- **Traditional bluing.** Gunsmiths and toolmakers coloured steel long before industrial chemistry, by controlled rusting (rust bluing), by heating in air until interference colours appeared (heat or temper bluing), and by immersion in molten nitrate salts (nitre bluing). Chapter 12 describes these methods. The classic practitioner reference is R. H. Angier, *Firearm Blueing and Browning* [LIT]. Dates and origins for these methods are not given here until a reliable historical source is found [UNVERIFIED].
- **Hot caustic baths.** A chemistry supplier describes workers in the early 1900s immersing iron parts in boiling lye at about 141–149 °C (285–300 °F), heated over open fires [SUPPLIER: Birchwood Technologies]. This is the ancestor of today's hot black oxide bath.
- **Aerospace standardization, 1948.** SAE issued AMS2485, "Coating, Black Oxide", in May 1948 [SPEC: SAE AMS2485, issue date]. The current revision is AMS2485M (September 2024).
- **Military standardization.** The earliest MIL-C-13924 listed in standards databases is dated 23 December 1954 [LIT: GlobalSpec record]. It became MIL-DTL-13924D in 1999, E in 2018, and F on 10 May 2023 [SPEC: MIL-DTL-13924F, cover page].
- **Recent changes.** Two developments define the current landscape:
  - **Rev F broadened the scope.** MIL-DTL-13924F was retitled "Coating, Inorganic, Black, for Ferrous Metals" and added Class 5, "Black nitriding processes as appropriate" [SPEC: MIL-DTL-13924F §1.2].
  - **AMS2485M dropped "boiling".** Rev L had required immersion in "one or more boiling aqueous alkali oxidizing baths". Rev M requires immersion at the times and temperatures the chemistry manufacturer recommends. This opens the aerospace specification to lower-temperature chemistries [SPEC: SAE AMS2485M §3.2.1, as reported; licensed copy to be checked].
- **Chrome-free direction.** Both MIL-DTL-13924E and F prefer chrome-free finishes over those containing hexavalent chromium, unless the contract says otherwise, provided all performance criteria are met and documented as OQE [SPEC: MIL-DTL-13924F §1.1].

[FIG-01-02] Timeline of blackening technology and standards, from traditional bluing to MIL-DTL-13924F (2023) and AMS2485M (2024). Only dated events with sources; undated traditional methods shown as a shaded band without dates.
<small>AI prompt: "Horizontal engineering timeline infographic, flat design, muted blue and charcoal palette, white background. Left: a shaded band labelled 'Traditional bluing (rust, heat, nitre)' with no dates. Markers: 'Early 1900s – boiling caustic baths', '1948 – SAE AMS2485 issued', '1954 – MIL-C-13924', '1999 – MIL-DTL-13924D', '2018 – Rev E', '2023 – Rev F adds Class 5 black nitriding', '2024 – AMS2485M'. Clean sans-serif labels, no decorative imagery."</small>

## 1.3 The Process Family at a Glance

TAB-01-01 compares the processes covered by this handbook. Values are typical ranges from the cited sources; the governing values for any job come from the specification and the supplier's data sheet.

**TAB-01-01 — Blackening processes compared**

| Process | Chapter | Temperature | Medium | Layer formed | Typical thickness | Specification coverage |
|---|---|---|---|---|---|---|
| Hot alkaline black oxide (carbon and low-alloy steel, iron) | 6 | 141–152 °C (285–305 °F) [SPEC: MIL-DTL-13924F Table I] | Boiling aqueous NaOH + NaNO₃ (± NaNO₂) | Magnetite Fe₃O₄ [LIT] | 0.4–2.4 µm [SUPPLIER: Hubbard-Hall] | MIL-DTL-13924F Class 1; AMS2485M; ISO 11408; DIN 50938 |
| Mid-temperature black oxide | 7 | ≈ 93–99 °C (200–210 °F) [SUPPLIER: Birchwood] | Aqueous, lower-caustic proprietary | Reported as magnetite [SUPPLIER] | ≈ 1 µm [SUPPLIER] | AMS2485M (no "boiling" requirement); position under MIL-DTL-13924F Class 1 is open (see 7.3) |
| Stainless steel — alkaline chromate | 8 | 121 ± 5 °C (250 ± 10 °F) [SPEC: MIL-DTL-13924F Table I] | Aqueous NaOH + NaNO₃ + Na₂Cr₂O₇ | Oxide (chromate process) | [UNVERIFIED] | MIL-DTL-13924F Class 2 |
| Stainless steel — fused salt | 8 (overview) | 399–454 °C (750–850 °F) molten bath, ≤ 482 °C (900 °F) [SPEC: MIL-DTL-13924F §3.5, Table I] | Molten Na/K dichromate | Oxide | [UNVERIFIED] | MIL-DTL-13924F Class 3 |
| Stainless steel — proprietary alkaline | 8 | 121–130 °C (250–265 °F) [SPEC: MIL-DTL-13924F Table I] | Aqueous proprietary | Oxide–sulfide [LIT: MIL-HDBK-205A] | [UNVERIFIED] | MIL-DTL-13924F Class 4; ISO 11408 |
| Steam blackening (gas/steam oxidation) | 10 | Envelope 300–600 °C; processing 430–590 °C, typically 540 °C [SPEC: ASTM B935-20]; P/M practice 500–570 °C [SUPPLIER: powdermetallurgy.com] | Superheated steam, nitrogen purge | Magnetite Fe₃O₄ | ≈ 1–5 µm [LIT: Kazior 2001]; 1–8 µm [LIT: Metals Handbook via secondary — UNVERIFIED] | ASTM B935-20 (process guide for ferrous P/M); no military/aerospace coating spec |
| Nitrocarburizing + post-oxidation (black nitriding) — gas or salt bath/QPQ | 11A / 11B | Gas: 540–590 °C [LIT: Somers]; salt bath ≈ 580 °C, oxidizing bath 350–400 °C [SUPPLIER: TF-GR slides] | Gas: NH₃-based atmosphere, then air/steam/N₂O. Salt: molten cyanate/carbonate, then oxidizing salt | Fe–N–C compound layer + diffusion zone, topped by thin oxide | [UNVERIFIED] | MIL-DTL-13924F Class 5; AMS2759/12C (gas), AMS2753D (salt) |
| Traditional bluing (rust, heat, nitre) | 12 | Rust: boiling-water stage; heat ≈ 260–370 °C; nitre ≈ 330–350 °C molten salt [LIT: NBS LC630] | Acid solution + water; air; molten nitrate | Iron oxides | [UNVERIFIED] | None found |
| Cold (room-temperature) blackening | 13 | Ambient | Acidic Se–Cu solution | Copper selenide deposit — **not an oxide** [LIT; SUPPLIER: Hubbard-Hall] | ≈ 0.4 µm [SUPPLIER: Hubbard-Hall] | Excluded by DIN 50938; does not meet MIL-DTL-13924F Class 1 ("boiling … alkaline oxidizing solution") |

> ℹ **NOTE — These figures do not rank the processes.** Thicknesses, temperatures and (elsewhere) corrosion hours come from different sources, substrates, preparations, preservatives, test methods, sample sizes and failure criteria. Two values are comparable only when those conditions match; where they are not stated, treat the figures as **not comparable**. Salt-spray hours do not convert to years of service. A process is chosen against the part's requirements — corrosion, wear, dimensions, roughness, core properties, cost drivers, hazards and specification coverage — not by a single "best" number.

> ⚡ **CAUTION — Cold black is not black oxide.** A room-temperature selenium–copper finish supplied against a drawing that calls for MIL-DTL-13924 or AMS2485 is a nonconformance, however black it looks. DIN 50938 explicitly excludes room-temperature blackening with acidic heavy-metal solutions, and MIL-DTL-13924F Class 1 requires a boiling alkaline oxidizing solution [SPEC: MIL-DTL-13924F §3.4]. Chapter 13 explains where cold blackening is legitimately used.

[FIG-01-03] Process family map — the blackening processes plotted on a temperature axis from ambient to 600 °C, grouped by medium (aqueous, molten salt, gas/steam), with the MIL-DTL-13924F class shown on each.
<small>AI prompt: "Engineering infographic, horizontal temperature axis from 20 °C to 600 °C, logarithmic-style spacing not required. Three horizontal lanes labelled 'Aqueous bath', 'Molten salt', 'Gas / steam atmosphere'. Rounded bars: 'Cold blackening ~20 °C (not an oxide)' in grey; 'Mid-temperature 93–99 °C'; 'Hot black oxide 141–152 °C – Class 1'; 'Stainless alkaline 121–130 °C – Class 2/4'; 'Fused salt 399–454 °C – Class 3'; 'Steam blackening 300–600 °C'; 'Gas nitrocarburizing + post-oxidation ~560 °C – Class 5'. Flat design, charcoal and steel-blue palette, white background, sans-serif labels."</small>

## 1.4 Where Black Oxide Is Used

MIL-DTL-13924F describes its coatings as "military unique" and names munition cases and gun barrels as uses. It adds that the coatings are "particularly suited for moving parts that cannot tolerate the dimensional buildup of a more corrosion resistant finish", and that they are used for appearance and for reducing light reflection [SPEC: MIL-DTL-13924F §6.1].

The resulting applications fall into four groups:

| Requirement | Why blackening fits | Typical parts |
|---|---|---|
| Close tolerances, no build-up | Negligible dimensional change; drawing dimensions apply after coating [SPEC: MIL-DTL-13924F §6.3.1] | Gears, shafts, splines, sliding fits, threaded parts, gauges |
| Low reflectance | Black, matte-to-satin surface | Firearm components, optical and sighting hardware, defense equipment |
| Oil retention and running-in | Porous oxide holds lubricant [LIT] | Moving parts, tooling, fasteners |
| Appearance | Uniform black colour | Tools, hardware, consumer and decorative items |

Nitrocarburizing with post-oxidation (Class 5, gas or salt bath/QPQ) adds surface hardness and wear resistance to the black appearance. It is therefore chosen where the part must resist wear as well as look black [LIT: AMS2759/12 scope; Chapter 11].

> ✍ **AUTHOR'S NOTE — GOOD PRACTICE.** Before you accept a black oxide job, ask the customer what the finish is *for*. If the answer is "corrosion protection in storage or outdoors", black oxide alone is the wrong finish. The specification itself does not recommend it for long-term storage without a preservative or desiccated packaging [SPEC: MIL-DTL-13924F §6.1]. Say so in writing, and get the preservative and packaging defined on the order.

## 1.5 Selecting a Process

Selection starts from the drawing. If the drawing or purchase order names a specification and class, that decides the process. The questions below are for the cases where the shop must recommend a process, or must check that the specified one is feasible.

1. **What is the basis metal?**
   - Carbon steel, low-alloy steel, wrought iron, cast or malleable iron → Class 1 hot black oxide [SPEC: MIL-DTL-13924F §1.2].
   - Corrosion-resistant steel → Class 2, 3 or 4, depending on alloy and tempering temperature:
     - Class 2 for certain CRES tempered below 482 °C (900 °F).
     - Class 3 for CRES tempered at 482 °C (900 °F) or higher.
     - Class 4 for other CRES [SPEC: MIL-DTL-13924F §1.2].
     - Specifically, Class 4 is used for 300-series steels that can meet the salt-spray requirement, and for 400-series steels that have no salt-spray requirement [SPEC: MIL-DTL-13924F §6.3.2].
   - Powder-metallurgy iron parts → steam blackening is the established practice [SUPPLIER: powdermetallurgy.com].
2. **What is the hardness?** At 39 HRC or above, MIL-DTL-13924F requires stress relief before cleaning and hydrogen-embrittlement relief after coating, and warns of caustic embrittlement [SPEC: MIL-DTL-13924F §3.2.1, §3.10, §6.1]. AMS2485M sets its pre-coat stress-relief threshold at 36 HRC for machined, ground, cold-worked or straightened parts [SPEC: SAE AMS2485M §3.1.2, as reported]. Chapter 5 explains how to handle the conflict.
3. **Can the part tolerate the process temperature?** The process must not reduce hardness or expose the part to its temper-embrittlement range [SPEC: MIL-DTL-13924F §3.3]. This matters most for Class 3 (up to 482 °C), steam blackening and Class 5, where process temperatures can approach or exceed the part's tempering temperature.
4. **Does the part need wear resistance or surface hardness?** If yes, consider Class 5 (Chapters 11A gas, 11B salt bath/QPQ). If no, Class 1–4 black oxide is simpler and cheaper.
5. **Are there features that trap solution?** Blind holes, crevices, welded or riveted joints and assemblies can trap caustic bath solution, which then bleeds out and causes staining or corrosion [PRACTICE — to be confirmed]. ISO 11408 accepts non-uniform appearance on locally hardened, welded or riveted parts [SPEC: ISO 11408 §7.1, as reported]. Gas processes avoid liquid entrapment.
6. **Is the finish only for touch-up or tooling, with no specification?** Cold blackening may be acceptable (Chapter 13).

[FIG-01-04] Process selection decision tree following the six questions in 1.5, ending in boxes for Class 1, Class 2, Class 3, Class 4, Class 5, steam blackening, cold blackening (no spec), and "refer to customer".
<small>AI prompt: "Engineering decision-tree flowchart, top-down, white background, rounded rectangles for questions and coloured terminal boxes for outcomes. Questions: 'Basis metal?', 'Hardness ≥ 39 HRC?', 'Tolerates process temperature?', 'Wear resistance needed?', 'Solution traps / assemblies?', 'Specification required?'. Terminal boxes: 'Class 1 hot black oxide', 'Class 2', 'Class 3', 'Class 4', 'Class 5 black nitriding', 'Steam blackening', 'Cold blackening (no spec)', 'Refer to customer'. Thin connector arrows, sans-serif font, charcoal and steel-blue palette."</small>

> ⚡ **CAUTION.** The decision tree is a guide for discussion with the customer. It never overrides the drawing. If the drawing calls for a class that you believe is wrong for the part, raise it in writing before processing; do not substitute another process.

## 1.6 Boundary Processes

Two other finishes are often confused with black oxide, or quoted as alternatives to it. They are outside the scope of this handbook. They are described here only so that the reader can recognize them.

- **Phosphate conversion coatings** (zinc or manganese phosphate). These are also conversion coatings. They are dark grey to black, crystalline and thicker than black oxide, and are normally oiled. MIL-HDBK-205A covers both phosphate and black oxide [LIT: MIL-HDBK-205A], which is why the two are often specified side by side.
- **Black chrome and other black platings.** These are deposited coatings, with measurable build-up, and are governed by plating specifications.

Black finishes on copper alloys (MIL-F-495; MIL-STD-171F finish 3.2) and on zinc are non-ferrous processes. Appendix F lists them for reference only.

## Chapter 1 — Key Points

- Black oxide converts the steel surface to magnetite; it adds negligible thickness.
- Alone it gives limited corrosion protection; the supplementary preservative is part of the finish system.
- The governing documents are MIL-DTL-13924F (Classes 1–5), SAE AMS2485M, ISO 11408 and DIN 50938 (Chapter 3).
- Cold (selenium–copper) blackening is not black oxide and does not meet these specifications.
- Class 5 (gas nitrocarburizing + post-oxidation) is the one process in the family that also hardens the surface.
- Process selection starts from the drawing; hardness at or above 39 HRC triggers embrittlement controls.
