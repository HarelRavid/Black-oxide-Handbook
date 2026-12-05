# Chapter 3 — Standards Landscape and Requirements

This chapter explains which documents govern blackening, what each one requires, and how to turn those requirements into a shop's quality plan. It is the reference chapter for Part V (Quality). Section 3.7 (master requirements matrix) and Section 3.8 (master test matrix) are the two tables a quality engineer will use most.

> ⚡ **CAUTION — Revision control.** Specifications change. MIL-DTL-13924 went from E (2018) to F (2023), and AMS2485 from L (2016) to M (2024). Both revisions changed requirements that affect the process. Always work to the revision stated in the contract or on the drawing. Where none is stated, the contract's general provisions decide. MIL-DTL-13924F states that, unless otherwise specified, the issues of referenced documents are those cited in the solicitation or contract [SPEC: MIL-DTL-13924F §2.2.1, §2.3]. Keep a register of the revisions you hold and check it before every new contract.

## 3.1 How to Read a Process Specification

A process specification such as MIL-DTL-13924F follows a fixed structure. Knowing it lets a newcomer find any requirement quickly.

| Section | Content | Binding? |
|---|---|---|
| 1 Scope | What the document covers; classes or types | Yes — the class must be specified |
| 2 Applicable documents | Documents that form part of the spec "to the extent specified herein" | Yes, to the extent cited |
| 3 Requirements | What the process and product must achieve | **Yes** |
| 4 Verification (or Quality Assurance) | How compliance is proven: lot, sampling, tests, acceptance | **Yes** |
| 5 Packaging | Often "not applicable" for process specs | As stated |
| 6 Notes | Intended use, ordering data, guidance | **No** — "general or explanatory … not mandatory" [SPEC: MIL-DTL-13924F §6] |

Key terms:

- **"Shall"** marks a requirement. **"Should"** and **"may"** mark guidance.
- **Class / type / grade** select between alternative processes or products within one specification.
- **Ordering data / acquisition requirements** are what the *buyer* must state; if the buyer omits them, the shop must ask. MIL-DTL-13924F §6.2 lists them [SPEC: MIL-DTL-13924F §6.2].
- **"Unless otherwise specified"** means the default applies unless the contract or drawing says something different.
- **OQE (Objective Quality Evidence)** is defined in MIL-DTL-13924F as "a statement of fact, either quantitative or qualitative, pertaining to the quality of the product or service based on observations, measurements, or tests which can be verified" [SPEC: MIL-DTL-13924F §4.1]. Every test result must be recorded as OQE [SPEC: MIL-DTL-13924F §4.1.1].
- **Order of precedence.** If the specification's text conflicts with a referenced document, the specification's text wins; laws and regulations are not overridden [SPEC: MIL-DTL-13924F §2.4].

> ✍ **AUTHOR'S NOTE — GOOD PRACTICE.** Read Section 6 of every specification, even though it is not mandatory. It tells you what the specification's authors expected the buyer to provide, and it often explains *why* a requirement exists. In MIL-DTL-13924F, the caustic embrittlement caution, the class-selection guidance and the recommended preservative are all in Section 6.

## 3.2 MIL-DTL-13924F — Clause-by-Clause

**Title:** *Coating, Inorganic, Black, for Ferrous Metals.* **Date:** 10 May 2023, superseding Revision E (12 Sep 2018). **Distribution:** Statement A, public release. **Preparing activity:** US Army DEVCOM Research Laboratory [SPEC: MIL-DTL-13924F cover, §6, concluding material]. The full verified text summary is held in `research/02_MIL-DTL-13924F_verified_findings.md`.

### 3.2.1 Scope and classes (§1)

The specification covers inorganic black coatings on carbon, low-alloy and corrosion-resistant steels and wrought iron. It states that "only limited corrosion protection, under mildly corrosive conditions" is obtained, and prefers chrome-free finishes "unless contraindicated by contract", provided all performance criteria are met and documented as OQE [SPEC: MIL-DTL-13924F §1.1].

**TAB-03-01 — MIL-DTL-13924F classes**

| Class | Process (§1.2) | Basis metal | Table I guidance (approximate) |
|---|---|---|---|
| 1 | Black oxide alkaline oxidizing | Wrought iron, cast and malleable irons, plain carbon and low-alloy steels | NaOH + NaNO₃ + H₂O; 1 or 2 tanks boiling at 141–152 °C (285–305 °F); 5–60 min |
| 2 | Black oxide alkaline chromate oxidizing | Certain CRES tempered below 482 °C (900 °F) | NaOH + NaNO₃ + Na₂Cr₂O₇; 121 ± 5 °C (250 ± 10 °F); 30–45 min |
| 3 | Black oxide fused salt oxidizing | CRES tempered at 482 °C (900 °F) or higher | Molten Na₂Cr₂O₇ and/or K₂Cr₂O₇; 399–454 °C (750–850 °F); 30 min |
| 4 | Black oxide alkaline oxidizing | Other CRES | Proprietary compounds + H₂O; 121–130 °C (250–265 °F); 15–30 min |
| 5 | Black nitriding processes "as appropriate" | Ferrous metals | Per manufacturer's process |

Table I is titled "Materials and processing procedures" and its values are labelled "approximate" [SPEC: MIL-DTL-13924F Table I]. §6.3.2 adds class-usage guidance: Class 2 for 4XX series, Class 3 for 3XX and 4XX, Class 4 for 300-series that can meet salt spray and 4XX that have no salt-spray requirement [SPEC: MIL-DTL-13924F §6.3.2].

> ℹ **NOTE — Class 5 is new and incomplete.** Class 5 was added in Revision F. The specification states that "detailed process steps and OQE will be further defined in the future revisions as this specification matures" [SPEC: MIL-DTL-13924F §6.3.9]. Requirements for the nitrocarburized layer itself (compound-layer thickness, case depth, hardness) must therefore come from the drawing, the contract or a heat-treat specification (3.5.4). Chapter 11 covers this in detail.

### 3.2.2 Requirements (§3)

| Clause | Requirement (summary) |
|---|---|
| 3.1 Materials | Contractor selects materials from manufacturers with demonstrated, proven performance; result must meet all requirements |
| 3.2 Preparation | Thoroughly cleaned; free of rust, scale, grease, oil, paint, foreign matter, visible corrosion products; pass ASTM F22 water-break; no measurable abrasion/erosion unless blasting or hand-tool cleaning is permitted by drawing or contract and tolerances are maintained; take stress-relief steps if HE is possible |
| 3.2.1 Stress relief | After forming and hardening, before cleaning and coating: parts at **Rockwell C 39 or greater** get a stress-relief heat treatment that does not reduce hardness below the minimum. Not necessary if regular qualitative HE testing (period ≤ 90 days of production) shows no harmful effect, recorded as OQE |
| 3.2.2 Final process | Coating after all machining, forming, welding, cold straightening and heat treatment, unless otherwise specified |
| 3.3 Application | Per class; controlled time and temperature per the coating manufacturer; equipment and baths maintained and free of contaminants; process shall not reduce hardness, expose parts to their temper-embrittlement range, or cause embrittlement |
| 3.3.1 Surface attack | No pitting or intergranular attack |
| 3.4 Classes 1–2 | Class 1 from a **boiling chrome-free** alkaline oxidizing solution; Class 2 with chromated oxidizing compounds |
| 3.4.1 Rinse | All classes rinsed in ambient water |
| 3.4.2 Seal | Class 1 sealed with non-chromated sealers per sealer manufacturer |
| 3.4.3 Chromic dip | Classes 2 and 3: ≥ 30 s in 0.06 % chromic acid (8 oz per 100 gal), 66–88 °C (150–190 °F), pH 2–3; dry without further rinsing with warm dry air or equivalent |
| 3.5 Class 3 | Molten salt ≤ 482 °C (900 °F); after immersion cool 8–10 min; hot rinse at 88 °C (190 °F); thorough cold rinse; dry with warm dry air; chromic dip per 3.4.3 |
| 3.6 Class 4 | Per raw-material supplier's instructions; result meets the specification |
| 3.7 Coverage and colour | **All five classes**: complete coverage; pass the smut test; colour similar to charcoal or soot black; slight inherent smut acceptable; no reddish-brown or green smut; spottiness or streaking → reprocess |
| 3.8 Oxalic acid | **Classes 1, 2, 3 and 5**, before preservative: pass the spot test for a good-quality coating per AMS2485 and 4.4.2 |
| 3.9 Salt spray | **Class 4, AISI 300-series only**, before preservative: no corrosion after 96 h |
| 3.10 HE relief | All classes: parts surface- or through-hardened at **39 HRC and above** get HE relief after coating; springs and flexing parts not flexed before relief; relief follows the final water rinse and precedes the preservative |
| 3.11 Preservative | Per end-item specification or as otherwise specified; applied to clean, dry parts immediately after the final stage or HE relief |
| 3.12 Workmanship | Uniform; free of blisters, pits, roughness, nodules, burning, cracks, uncoated areas and other defects affecting function; clean and undamaged |

[SPEC: MIL-DTL-13924F §3.1–§3.12]

### 3.2.3 Verification (§4)

| Clause | Requirement (summary) |
|---|---|
| 4.1 Responsibility | Contractor performs all inspections and records them as OQE; may use own or other suitable facilities unless disapproved; Government may perform or review any inspection |
| 4.2.1 Lot | Same class, same basis metal, approximately same size and shape, coated under similar conditions; **maximum 8 h continuous production** |
| 4.2.2 Sampling | Number of random samples for nondestructive tests (visual, coverage, colour, smut, workmanship) and destructive tests (oxalic acid, salt spray, HE) is **defined by the procuring activity** |
| 4.3 Acceptance | Samples must meet all requirements; **any failure rejects the entire lot**; tests conducted and accepted before shipment unless otherwise specified |
| 4.3.1 Surface attack | A sampling of parts examined at **10×** for pitting or intergranular attack |
| 4.4.1 Smut test | Before preservative (or after degreasing); visual under strong light; wipe with clean white cloth |
| 4.4.2 Oxalic acid | Classes 1, 2, 3, 5; cotton gloves; 3 drops × 0.2 mL of 5 % oxalic acid on one flat spot; observe from 30 s up to 8 min; rinse; compare with Figures 1–3; only "good" (black or dark-brown centre, light border allowed) is acceptable |
| 4.4.3 Salt spray | Class 4, 300-series: 5 % salt fog per ASTM B117, before preservative or after vapour degreasing; 96 h per 3.9 |
| 4.4.4 HE relief | Unless otherwise specified, bake per **SAE AMS2759/9 Table 1** |
| 4.4.4.1 HE test | Samples tested per **ASTM F519**; standard notched round bar under load control unless otherwise specified; any crack or fracture rejects the lot |
| 4.4.5 Water-break | Per MIL-DTL-53072; ASTM F21 or F22; failure → additional cleaning; repeat if more than 4 h elapse before pretreatment/coating |

[SPEC: MIL-DTL-13924F §4]

> ⚡ **CAUTION — Sample sizes are not in the specification.** MIL-DTL-13924F leaves the number of samples to the procuring activity [SPEC: §4.2.2, §6.2(c)]. If the contract does not state sample sizes, ask in writing before the first lot. Do not invent a sampling plan and present it as compliant with the specification. (Open question B5 records what primes typically specify.)

### 3.2.4 Notes that matter (§6)

- **Intended use (6.1):** military unique; munition cases and gun barrels; moving parts that cannot tolerate build-up; not recommended for long-term storage without preservative or desiccated packaging; specify a water-displacing preservative such as MIL-PRF-16173 Grade 3 or equivalent.
- **Caustic embrittlement caution (6.1):** high-strength steel at 39 HRC or more may crack spontaneously under stress during blackening.
- **Acquisition requirements (6.2):** specification title, number and date; class; number of samples; acceptance requirements if different; HE test specimen.
- **Dimensional change (6.3.1):** none appreciable; drawing dimensions apply after coating.
- **Processing (6.3.2):** per MIL-HDBK-205 or as recommended by the material supplier. Note that MIL-HDBK-205A (1985) is listed by DLA ASSIST as **Inactive** (inactivation notice 2013; validated 2023 — validation does not make it active again) [SPEC: ASSIST record *(metadata only)*, checked 2026-12-05]. Its process descriptions remain useful context; its safety, waste and equipment guidance must be checked separately against current SDS, supplier instructions and law.
- **Cast/malleable irons and martensitic 400-series (6.3.3):** can be blackened in Class 4 baths but will not meet the austenitic salt-spray requirement.
- **Class 4 effectiveness (6.3.4):** CRES of minimum composition 17Cr–7Ni.
- **Rinsing (6.3.5):** spray plus tank rinses, or a properly operated double counter-flow rinse, may help effectiveness and water use.
- **Hazardous materials (6.3.7):** chemicals on the EPA consolidated list should be avoided where another finish can meet all requirements.
- **Water-break on low-surface-energy substrates (6.3.8):** not appropriate for some pretreatments and primers; use visual verification.

[SPEC: MIL-DTL-13924F §6]

## 3.3 SAE AMS2485M — Aerospace Black Oxide

**Title:** *Coating, Black Oxide.* **Issued** May 1948; **Revision M** September 2024, superseding L (2016) [SPEC: SAE AMS2485M record]. AMS2485 is a paid SAE document; this section summarizes requirements reported from the research phase. Clauses marked *(to verify)* must be checked against the shop's licensed copy (open question B10).

| Area | AMS2485M requirement (summary) |
|---|---|
| Ordering data | Basis metal; tensile strength or hardness; pre-treatment stress relief if different from the spec; special features; optional periodic-test frequency and sample quantity; quantity |
| References | ARP4992 (periodic test of processing solutions); AS7766 (terms); ASTM G46 (pitting) |
| Cleaning (3.1.1) | Water-break-free; no pitting or intergranular attack; dimensions preserved |
| Stress relief (3.1.2) | Steel ≥ 36 HRC that has been machined, ground, cold-worked or straightened: ≥ 55 HRC (incl. carburized and induction-hardened, excl. nitrided) at 135 ± 14 °C (275 ± 25 °F) ≥ 4 h; < 55 HRC (incl. nitrided) at 191 ± 14 °C (375 ± 25 °F) ≥ 4 h |
| Procedure (3.2.1) | Parts immersed while still wet; one or more aqueous alkali oxidizing baths, **times and temperatures recommended by the chemistry manufacturer** (Rev L required "boiling" baths) *(to verify)* |
| Post-processing | Thorough running-water rinse; parts not allowed to dry before rinsing is complete; dry unless a water-displacing oil is used; dip in corrosion-preventive oil (from Rev L 3.2.2–3.2.4) *(to verify for M)* |
| Appearance | Polished surfaces uniformly lustrous black; other surfaces black or dark grey, uniform on equivalent roughness; no red oxide spots or overall reddish-brown; a reddish-brown cast on a basically black coating is permissible; continuous, smooth, dense, adherent; no rub-off in normal handling |
| Oxalic acid (3.3.3) | Revised in Rev M *(text to verify)*; MIL-DTL-13924F invokes AMS2485 for its good-quality criterion |
| QA | Acceptance tests and periodic tests; failure of a periodic test makes the process nonconforming (4.6.2) *(sample quantities and frequency table to verify)* |

**Differences from MIL-DTL-13924F that matter in practice:**

1. **Bath temperature.** AMS2485M follows the chemistry manufacturer; MIL-DTL-13924F Class 1 still requires a *boiling* solution. A mid-temperature process may therefore satisfy AMS2485M but not MIL-DTL-13924F Class 1 (open question B3; Chapter 7).
2. **Stress-relief threshold.** 36 HRC (AMS, with conditions) vs 39 HRC (MIL).
3. **Periodic testing.** AMS2485M defines periodic tests whose failure makes the *process* nonconforming, not only the lot.
4. **Appearance.** AMS2485 accepts a "reddish-brown cast" on a basically black coating; MIL-DTL-13924F accepts no reddish-brown smut. A part can pass one and fail the other.
5. **Classes.** AMS2485 has no classes and no stainless, fused-salt or nitriding variants.

## 3.4 ISO 11408 and DIN 50938

### 3.4.1 ISO 11408:1999

*Chemical conversion coatings — Black oxide coating on iron and steel — Specification and test methods.* Current edition 1999 (Edition 1, published 1999-08); no newer technical edition. Its latest review date is **in conflict**: the external review of 2026-12-05 reports reconfirmation on 9 September 2026, while the ISO page fetched for this edition the same day reads "last reviewed and confirmed in 2021" [SPEC: ISO record *(metadata only — conflict)*]. Either way the 1999 text is current; a reconfirmation does not change requirements. It covers cast and wrought iron, carbon, low-alloy and stainless steel.

| Area | ISO 11408 (summary, as reported) |
|---|---|
| Purchaser information | Essential: significant surface, substrate, sampling, appearance sample. Optional: neutral surface reaction, porosity/continuity, preservative and humidity test, heat treatment, oxalic test, wear, friction, salt spray, adhesion |
| HE | Pre-treatment per ISO 9587 before aqueous cleaning; post-treatment per ISO 9588; surface-hardened parts 190–220 °C ≥ 2 h; caution for Rm > 1000 MPa (caustic embrittlement) |
| Appearance (7.1) | No red oxide spots or overall reddish-brown; wipe with Whatman No. 40 filter paper before preservative — no reddish-brown or green smut; non-uniformity accepted on locally hardened, welded, riveted parts |
| Oxalic acid (7.2) | 50 g/L oxalic acid in distilled/deionized water; 3 drops (≈ 0.2 mL — whether per drop, as in MIL-DTL-13924F, or in total, to verify: E39); ambient temperature; 30 s to 8 min; compare with Figure 3 |
| Salt spray (7.3) | Austenitic stainless only: 96 h NSS per ISO 9227, no preservative, no rust on the significant surface |
| Sampling (8) | Random sample per ISO 4519 attribute plans |
| Annexes | A (informative): processing procedures; B: neutral surface reaction and porosity/continuity tests |

### 3.4.2 DIN 50938

*Black oxide coatings on iron materials* — current edition 2025-06, superseding 2018-01, 2016-10, 2000-04 and earlier [LIT: DIN Media record *(metadata only)*].

**Scope of the 2025-06 edition (publisher's description, checked 2026-12-05):** immersion processes; **excludes** room-temperature blackening with acidic heavy-metal solutions, **fasteners** and **semi-finished products** [SPEC: DIN 50938:2025-06 *(metadata only)*]. DIN 50938 is therefore not proposed for screws, bolts, nuts or semi-finished stock; for such orders, ask the customer which specification applies — this handbook does not suggest an alternative.

The bullets below summarize the **2016** edition *(secondary)*. They have not been compared with the 2025 text and must not be treated as 2025 requirements (open question B10).

- Limited to immersion processes; excludes room-temperature blackening with acidic heavy-metal solutions.
- A designation system covering process group, heat treatment and supplementary treatment (example from the 2000 edition: "DIN 50938 – Fe//A/T5", single-bath process, waxed).
- Tests on the unsealed coating: appearance; protective value in condensation climate per DIN EN ISO 6270-2 CH; acetic acid test; oxalic acid test; **mass per unit area** by stripping.

DIN 50938 is the only standard reviewed that gives a method for measuring how much coating is present — as **mass per unit area**, which is not the same quantity as thickness (14.3.8).

> ✍ **AUTHOR'S NOTE — GOOD PRACTICE.** When a drawing calls for a black oxide "thickness", ask the customer which document defines the requirement and how it is to be measured. A layer of around a micrometre is at or below the useful range of many magnetic and eddy-current gauges; whether a particular gauge can measure it on a particular substrate is a question of demonstrated measurement capability, not of gauge type. Options to discuss: coating mass per DIN 50938 (a different quantity; its conversion to thickness needs assumptions), metallographic cross-section, or a before/after dimensional check where fits matter. Agree the method and acceptance in writing; do not invent a thickness requirement [PRACTICE — to be confirmed by practitioners].

## 3.5 Supporting Standards

### 3.5.1 Documents invoked by the coating specifications

| Document | Title / subject | Invoked by | Role |
|---|---|---|---|
| ASTM B117 | Operating Salt Spray (Fog) Apparatus | MIL-DTL-13924F §2.3, §4.4.3 | Salt-spray method for Class 4. It is a method; the acceptance (96 h, no corrosion) comes from the coating spec |
| ISO 9227 | Corrosion tests in artificial atmospheres — salt spray | ISO 11408 §7.3 | NSS method |
| ASTM F519 | Mechanical HE testing of plating/coating processes | MIL-DTL-13924F §4.4.4.1 | HE test specimens and loading |
| SAE AMS2759/9 | Hydrogen Embrittlement Relief (Baking) of Steel Parts | MIL-DTL-13924F §4.4.4 | Bake times/temperatures: Table 1 gives minimum soak times at 191 °C (375 °F); Table 2 covers high-alloy, ultra-high-strength and case-hardened surfaces [SPEC: AMS2759/9E record]. Scope: removal of hydrogen from plating and other chemical processing such as stripping, chemical milling, pickling and etching [SPEC: AMS2759/9E scope] |
| ASTM F22 / F21 | Water-break test / atomizer test | MIL-DTL-13924F §3.2, §4.4.5 | Cleanliness check |
| ASTM D1735 | Water fog testing | Listed in MIL-DTL-13924F §2.3 | No requirement clause found that invokes it (3.6) |
| MIL-DTL-53072 | CARC application procedures and QC | MIL-DTL-13924F §2.2, §4.4.5 | Source of the water-break clause wording |
| ISO 9587 / ISO 9588 | Pre-/post-treatments to reduce HE risk | ISO 11408 | Stress relief and HE bake |
| ISO 4519 | Sampling procedures for electrodeposited and related coatings | ISO 11408 §8 | Attribute sampling |
| ASTM G46 | Examination and evaluation of pitting corrosion | AMS2485 | Pitting evaluation |
| SAE ARP4992 | Periodic test for processing solutions | AMS2485M | Solution test frequency guidance |

AMS2759/9E requires the purchaser to tell the processor the final heat-treat condition (minimum tensile strength, minimum hardness or PH stainless temper). For carburized or carbonitrided parts, and parts tempered below 191 °C (375 °F) such as music wire, 52100 or 440C, it also requires the tempering temperature [SPEC: AMS2759/9E ordering information]. The bake must not exceed the part's tempering temperature. That is why this information must be on the order.

### 3.5.2 Supplementary preservatives — MIL-PRF-16173

MIL-PRF-16173 covers solvent-dispersed corrosion-preventive compounds that deposit thin, easily removable films after the solvent evaporates [SPEC: MIL-PRF-16173E scope]. Its grades are [SPEC: MIL-PRF-16173E §1.2]:

| Grade | Film |
|---|---|
| 1 | Hard film (80 °C (175 °F) minimum flow point of the solvent-deposited film) |
| 2 | Soft film |
| 3 | Water-displacing, soft film |
| 4 | Transparent, non-tacky film |
| 5 | Low-pressure-steam-removable film |

MIL-DTL-13924F §6.1 recommends Grade 3 "or comparable material" [SPEC: MIL-DTL-13924F §6.1]. A Navy interim amendment, MIL-PRF-16173E(SH) with Interim Amendment 2 (19 October 2017), is used by NAVSEA in lieu of earlier issues [SPEC: MIL-PRF-16173E(SH) Int. Amd. 2 cover]. Check which issue the contract invokes.

### 3.5.3 Finish codes — MIL-STD-171F

MIL-STD-171F (*Finishing of Metal and Wood Surfaces*, 31 May 2011), Table III, gives finish codes that drawings use instead of spelling out the specification [SPEC: MIL-STD-171F Table III, as reported]:

| Code | Finish |
|---|---|
| 3.2 | Black oxide on copper alloys per MIL-F-495 (non-ferrous; out of scope) |
| 3.3 | Black oxide on iron and steel per MIL-DTL-13924 |
| 3.3.1 / 3.3.1.1 | Class 1 without / with MIL-PRF-16173 Grade 3 |
| 3.3.2 / 3.3.2.1 | Class 2 without / with Grade 3 |
| 3.3.3 / 3.3.3.1 | Class 3 without / with Grade 3 |
| 3.3.4 | Class 4 |

MIL-STD-171D specified a dry Grade 3 film of 275–400 mg/ft² for finish 3.3.1.1. Whether this still applies under 171F is open question B9.

### 3.5.4 Heat-Treat Specifications for Class 5

Because MIL-DTL-13924F defines Class 5 only by appearance, oxalic acid, HE and workmanship, the nitrocarburized layer itself is controlled by heat-treat specifications called up on the drawing:

| Document | Scope (from SAE records) |
|---|---|
| SAE AMS2759 | Heat treatment of steel parts — general requirements (parent of the slash series) [SPEC: AMS2759 family, to verify current revision] |
| SAE AMS2759/12C (Sept 2025) | Automated gaseous nitrocarburizing controlled by potentials: "a continuous compound zone (white layer) with controlled extent of porosity by means of a gaseous process, automatically controlled to maintain nitriding and carburizing potentials" [SPEC: AMS2759/12C scope] |
| SAE AMS2759/10 | Automated gaseous nitriding controlled by nitriding potential; relates K_N values to white-layer classes [LIT: gas nitriding literature citing AMS2759/10 Table 5 — to verify] |
| SAE AMS2759/6 | Gas nitriding and heat treatment of low-alloy steel parts [UNVERIFIED — from legacy package; check SAE record] |
| SAE AMS2753D (2019, stabilized) | Liquid salt-bath ferritic nitrocarburizing ("non-cyanide bath"): ε-iron-nitride case by immersion in a low-temperature, agitated, fused salt bath [SPEC: AMS2753D record]; Chapter 11B |
| SAE AMS2750 | Pyrometry — furnace classes, TUS, SAT, instrumentation (to verify current revision) |
| Nadcap AC7102 | Heat-treating audit criteria (to verify current revision and slash sheets) |

> ℹ **NOTE.** AMS2759/12C was revised in September 2025 [SPEC: AMS2759/12C record]. Earlier revisions (2007, A 2007, B 2018) differ. Chapter 11A will summarize requirements only after a licensed copy of the current revision is reviewed.

### 3.5.5 Steam Treatment

**ASTM B935-20(2024)**, *Standard Guide for Steam Treatment of Ferrous Powder Metallurgy (PM) Materials* (2020 edition, approved 1 Oct 2020, reapproved 2024 [SPEC: ASTM store *(metadata only)*, checked 2026-12-05]; first approved 2005). The content summarized in this handbook was read from the 2020 text is the only standard found for steam blackening. It is a process guide: batch and continuous procedures, processing at 430–590 °C (typically 540 °C), safety notes and quality checks to be agreed between producer and user [SPEC: ASTM B935-20]. Chapter 10 summarizes it.


## 3.6 Commonly Mis-cited Standards and Known Editorial Issues

### 3.6.1 Standards that do not govern black oxide

- **ASTM D769** — *Standard Specification for Black Synthetic Iron Oxide*. It is a **pigment** specification, not a coating specification [LIT: ASTM catalogue]. Drawings that call out "black oxide per ASTM D769" are in error; raise a query with the customer.
- **ASTM B117 as an acceptance standard** — B117 describes how to *run* a salt-spray cabinet. It does not say how many hours a coating must survive. The requirement always comes from the coating specification or the drawing.
- **ASTM E140** — hardness conversion tables. It is not a test method for hardness or microhardness [UNVERIFIED — from legacy package; check ASTM scope].

### 3.6.2 Editorial issues in MIL-DTL-13924F

The following issues appear in the 2023 text. They are listed so that the reader recognizes them. The handbook does not "correct" the specification; when a question arises, the shop should ask the customer or the preparing activity for clarification.

| Clause | Issue |
|---|---|
| 3.2.1 | Cites "ASTM A519" for HE testing; A519 is a tube specification, and the HE test method elsewhere in the spec is ASTM F519 |
| 3.4.1 / 3.4.2 | Headings ("Class 1 coating process – Rinsing", "Class 2 coating process – Sealing") do not match the text (rinse applies to all classes; sealing text concerns Class 1) |
| 4.4.4.1 vs 6.2(e) | The HE specimen is said to be described in "table I" of ASTM F519 in one place and in "annex A1" in another |
| 4.4.5 | Water-break text is taken from MIL-DTL-53072 (a painting specification) and says "immediately prior to painting" |
| 2.3 | ASTM D1735 is listed, but no requirement clause invoking it was found |

## 3.7 Master Requirements Matrix

**TAB-03-02 — Requirements across the governing specifications** (✓ = required; — = not addressed; values summarized; see the clause for full text)

| Requirement | MIL-DTL-13924F | AMS2485M | ISO 11408 | DIN 50938 |
|---|---|---|---|---|
| Scope substrates | Carbon, low-alloy, CRES, wrought/cast/malleable iron | Steel parts (no classes) | Cast/wrought iron, carbon, low-alloy, stainless | Iron materials, immersion processes |
| Classes / types | 1–5 | None | None | Designation system |
| Cold (Se–Cu) blackening accepted | No (Class 1 "boiling … alkaline") | No (aqueous alkali oxidizing) | Not addressed [to verify] | **Excluded** |
| Bath temperature | Class 1 "boiling"; Table I guidance | Per chemistry manufacturer | Annex A informative | [to verify] |
| Cleaning / water-break | ✓ ASTM F22 (§3.2, §4.4.5) | ✓ water-break-free | [to verify] | [to verify] |
| Pre-coat stress relief | ≥ 39 HRC (§3.2.1) | ≥ 36 HRC if machined/ground/cold-worked/straightened | ISO 9587 | [to verify] |
| Coating as final operation | ✓ (§3.2.2) | — | — | — |
| No hardness loss / temper embrittlement | ✓ (§3.3) | — | — | — |
| No pitting / intergranular attack | ✓ (§3.3.1), 10× check | ✓ (ASTM G46) | — | — |
| Rinse | Ambient water, all classes | Running water, no drying before rinse complete | — | — |
| Sealing | Class 1: non-chromated sealer | Corrosion-preventive oil | Optional preservative | Supplementary treatment by designation |
| Chromic dip | Classes 2, 3 only (0.06 %, 66–88 °C, pH 2–3) | — | — | — |
| Colour | Charcoal/soot black; no reddish-brown or green smut | Black/dark grey; lustrous on polished; reddish-brown *cast* permissible | No red spots or overall reddish-brown | ✓ appearance |
| Smut / rub test | ✓ white cloth | No rub-off in normal handling | ✓ Whatman No. 40 filter paper | — |
| Oxalic acid spot test | ✓ Classes 1, 2, 3, 5 | ✓ (3.3.3, revised) | Optional (7.2) | ✓ |
| Salt spray | Class 4, 300-series: 96 h ASTM B117 | — [to verify] | Austenitic stainless: 96 h ISO 9227 | — |
| Condensation / acetic acid | — | — | Optional humidity test | ✓ |
| Coating mass | — | — | — | ✓ |
| Post-coat HE relief | ≥ 39 HRC, AMS2759/9 Table 1 | Not found [to verify] | ISO 9588 | [to verify] |
| HE test | ✓ ASTM F519 (when relief required) | — | — | — |
| Preservative | Per end item; MIL-PRF-16173 Gr 3 suggested; apply immediately | Corrosion-preventive oil | Purchaser option | Designation |
| Workmanship | ✓ (§3.12) | ✓ continuous, smooth, dense, adherent | — | — |
| Lot definition | ≤ 8 h continuous production, same class/metal/size/conditions | [to verify] | — | — |
| Sampling | By procuring activity | Per ordering data / spec tables [to verify] | ISO 4519 | [to verify] |
| Periodic process tests | — | ✓ (failure → process nonconforming) | — | — |
| Lot rejection rule | Any sample failure rejects lot | [to verify] | — | — |

## 3.8 Master Test Matrix

**TAB-03-03 — Tests, methods and acceptance** (for step-by-step procedures see Chapter 14)

| Test | NDT / DT | Applies to | Method | When | Acceptance | Record |
|---|---|---|---|---|---|---|
| Water-break | NDT (on surface) | All, before coating | ASTM F22 or F21 | After cleaning; repeat if > 4 h elapse (MIL §4.4.5) | Unbroken water film | Traveller |
| Visual / coverage / colour | NDT | All classes | Strong light | Before preservative | Complete coverage; charcoal/soot black; no spottiness/streaking (MIL §3.7) | Lot record |
| Smut | NDT | All classes | Clean white cloth (MIL) / Whatman 40 (ISO) | Before preservative or after degreasing | Slight inherent smut OK; no reddish-brown or green | Lot record |
| Workmanship | NDT | All | Visual | Final | MIL §3.12 | Lot record |
| Surface attack | NDT | All | 10× magnification | Sampling of parts | No pitting or intergranular attack | Lot record |
| Oxalic acid spot | DT (spot) | MIL Classes 1, 2, 3, 5; AMS; ISO optional; DIN | 3 drops × 0.2 mL, 5 % (50 g/L) oxalic acid, 30 s–8 min, rinse, compare to figures | Before preservative | "Good" figure: black or dark-brown centre | Lot record + photo |
| Salt spray | DT | MIL Class 4 300-series; ISO austenitic stainless | ASTM B117 / ISO 9227, 5 % NaCl | Before preservative (or after vapour degreasing) | 96 h, no corrosion / no rust on significant surface | Test report |
| HE relief bake | Process | Parts ≥ 39 HRC (MIL) | AMS2759/9 Table 1 | After final rinse, before preservative | Time/temperature per AMS2759/9 | Oven chart |
| HE test | DT | When HE relief required (MIL) | ASTM F519 notched round bar, load control | Per sampling plan | No crack or fracture | Test report |
| Coating mass | DT | DIN 50938 | Stripping method | Per DIN | Per DIN / order | Test report |
| Condensation | DT | DIN 50938 | DIN EN ISO 6270-2 CH | Per DIN | Per DIN | Test report |
| Acetic acid | DT | DIN 50938 | Per DIN | Per DIN | Per DIN | Test report |
| Periodic solution tests | Process | AMS2485M | ARP4992 guidance; shop schedule | Per spec table | Within limits | Bath log |
| Class 5 layer tests | DT | Class 5 (from heat-treat spec/drawing) | Metallography, microhardness | Per drawing/AMS2759/12 | Per drawing/spec | Test report (Chapter 11) |

> ⚡ **CAUTION — Destructive tests consume parts.** Government checklists note that most lot tests are nondestructive, but the oxalic acid spot test and the HE test for parts at 40 HRC and above are destructive, and that this should be conveyed to the contracting officer [GOV-CHECKLIST: PDREP 24A-MPR-MPS Addendum 1, MIL-DTL-13924D Class 1]. For Class 4 300-series, the 96 h salt spray is destructive [GOV-CHECKLIST: PDREP Addendum 2, Class 4]. Agree in advance whether destructive tests use production parts or representative test panels of the same material and process. Note that the checklist threshold (40 HRC) refers to Revision D; Revision F uses 39 HRC.

## 3.9 Drawing Callouts and Purchase-Order Requirements

Before accepting a job, verify that the drawing and purchase order contain everything the specifications require the buyer to state. Use FORM-01 (contract review checklist, Appendix A).

**TAB-03-04 — Contract review checklist (minimum content)**

| Item | Source of requirement | If missing |
|---|---|---|
| Specification number **and revision** | MIL-DTL-13924F §6.2(a) | Ask; do not assume latest |
| Class (MIL) | MIL-DTL-13924F §1.2, §6.2(b) | Ask |
| Basis metal and condition (alloy, heat treatment) | AMS2485M ordering data; ISO 11408 | Ask |
| Hardness or tensile strength | AMS2485M; AMS2759/9E ordering | Ask; needed for stress relief and HE decisions |
| Tempering temperature (if carburized, carbonitrided or tempered < 191 °C) | AMS2759/9E ordering | Ask |
| Supplementary preservative (specification and grade) | MIL-DTL-13924F §3.11; MIL-STD-171F code | Ask; do not ship un-oiled unless stated |
| Sample sizes for NDT and DT | MIL-DTL-13924F §4.2.2, §6.2(c) | Ask in writing |
| Acceptance before shipment, if different | MIL-DTL-13924F §6.2(d) | Default: test before shipment |
| HE test specimen, if different | MIL-DTL-13924F §6.2(e) | Default: F519 notched round bar, load control |
| Significant surfaces; masking; areas not to be coated | ISO 11408; drawing | Ask |
| Appearance sample (if any) | ISO 11408 | Ask |
| Class 5: compound layer, case depth, hardness, porosity, heat-treat spec | Drawing / AMS2759/12 (MIL-DTL-13924F §6.3.9) | Ask — MIL-DTL-13924F does not define them |
| Certification and records requirements | Contract quality clauses | Ask |

Example callouts (illustrative format, not taken from any specific drawing):

- `FINISH: BLACK OXIDE PER MIL-DTL-13924F, CLASS 1, SUPPLEMENTARY PRESERVATIVE PER MIL-PRF-16173 GRADE 3.`
- `FINISH: MIL-STD-171F FINISH 3.3.1.1.`
- `FINISH: BLACK OXIDE PER AMS2485M. PART HARDNESS 40–44 HRC.`
- `FINISH: BLACK NITRIDE PER MIL-DTL-13924F CLASS 5; NITROCARBURIZE PER AMS2759/12 [layer requirements per drawing note].`

## 3.10 Accreditation and Audits

### 3.10.1 Nadcap

Nadcap (the National Aerospace and Defense Contractors Accreditation Program) accredits special-process suppliers to audit criteria (AC) published through PRI. AS7108 establishes the requirements for suppliers of chemical processing services to be accredited by Nadcap [SPEC: SAE AS7108 scope]. For chemical processing:

- **AC7108** — Chemical Processing (base checklist). Revision J applies to audits from 12 June 2022 [LIT: Nadcap scope of accreditation, Magellan Aerospace].
- **AC7108/4** — Solution analysis and testing in support of chemical processing. Its scope items include hydrogen-embrittlement testing, metallographic preparation, salt-spray testing and coating-weight testing in support of AC7108 [LIT: Nadcap scope of accreditation, Magellan Aerospace].
- **AC7108/11** — Conversion coating (e.g. chromate and phosphate coatings) [LIT: JAQG list of Nadcap audit criteria, Jan 2026].
- **AC7108/12** — Standalone cleaning, descaling, passivation and electropolishing [LIT: Nadcap scope documents].

No black-oxide-specific slash sheet was found; one prime contractor's special-process list maps MIL-DTL-13924 to AC7108/11 [LIT: GA-ASI Special Process List]. Whether this is general practice is open question B7. For Class 5, the relevant program is Nadcap **Heat Treating** (AC7102 family), not chemical processing [to verify].

### 3.10.2 Prime-contractor approvals and government surveillance

Defense and aerospace primes usually maintain their own approved special-processor lists, with their own process specifications that invoke or tailor MIL-DTL-13924 or AMS2485. A shop must hold the prime's approval as well as any Nadcap accreditation.

Government quality representatives (DCMA in the US) may use checklists such as the PDREP "Mandatory Process Review" addenda for black oxide. The Class 1 checklist (written against Revision D) asks, among other things [GOV-CHECKLIST: PDREP 24A-MPR-MPS Addendum 1]:

- which document invokes the black oxide requirement;
- whether the bath temperature regulator is calibrated;
- whether system accuracy tests (SAT) are performed twice a month on temperature control and recording systems, with test instruments and sensors meeting specified accuracy tables.

These questions use pyrometry terminology from heat treating. Whether AMS2750 formally applies to aqueous black oxide tanks is open question B6. In the meantime, the safe course is to calibrate bath controllers and recorders and to keep SAT records that would satisfy such a checklist (Chapter 16).

### 3.10.3 Israeli context

No Israeli national (SII), IDF or defense-industry black oxide specification was found in the research phase (open question B11). Israeli defense primes are expected to work to MIL-DTL-13924 and AMS2485 or to their own internal process specifications. This must be confirmed with the customer for each contract.

## Chapter 3 — Key Points

- Work to the revision stated on the contract. The current revisions are MIL-DTL-13924F (2023) and AMS2485M (2024).
- MIL-DTL-13924F defines five classes. Class 5 (black nitriding) is defined only by appearance, oxalic acid, HE and workmanship requirements; layer properties come from heat-treat specs and the drawing.
- Sample sizes under MIL-DTL-13924F are set by the buyer, not the specification. Ask.
- The specifications disagree on the stress-relief threshold, the bath temperature and the colour tolerance. Know which one governs.
- DIN 50938 is the only reviewed standard with a coating-mass method.
- ASTM D769 is a pigment specification and ASTM B117 is a test method; neither is a black oxide acceptance standard.
- Nadcap accreditation for black oxide is under the chemical-processing program (AC7108, /4, /11); Class 5 falls under heat treating.

## Chapter 3 — Sources

- MIL-DTL-13924F (10 May 2023) — `sources/standards/MIL-DTL-13924F_2023-05-10.pdf`.
- SAE AMS2485M (2024), SAE MOBILUS record; content as reported in the Phase 2 research report.
- ISO 11408:1999; DIN 50938 (2016, 2025-06) — as reported in the Phase 2 research report.
- MIL-PRF-16173E and MIL-PRF-16173E(SH) Int. Amd. 2 (2017) — GlobalSpec record; Hubbard-Hall copy.
- SAE AMS2759/9 (Rev E, 2018) records; AMS2759/12C (2025) record — SAE MOBILUS.
- MIL-STD-171F (2011) — as reported.
- Nadcap: SAE AS7108 record; scope-of-accreditation documents (Magellan Aerospace, Galion SAS); JAQG Nadcap AC list (Jan 2026).
- PDREP Mandatory Process Review checklists, Addenda 1 and 2 (MIL-DTL-13924D Classes 1 and 4), December 2016.
