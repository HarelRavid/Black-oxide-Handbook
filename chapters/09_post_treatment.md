# Chapter 9 — Post-Treatment

> 🛈 **Draft status:** study and engineering-planning content, not an approved work instruction. Sequences and values are inputs to a product-specific site WI, written from the supplier's current instructions and approved on site (Chapter 0).

Post-treatment turns a freshly blackened part into a finished, protected, compliant product. It includes rinsing, sealing or dipping, drying, hydrogen-embrittlement relief, the supplementary preservative, and handling and packaging. Because black oxide alone protects poorly (2.12), the steps in this chapter decide most of the part's corrosion performance in service.

## 9.1 Sequence and Timing Rules

The order of post-treatment steps is set by MIL-DTL-13924F. The full line sequence, with its two branches, is the master table TAB-04-01; this section explains the rules behind it.

1. **Rinse** in ambient water — all classes [SPEC: §3.4.1].
2. **Seal or dip** — Class 1: non-chromated sealer per the sealer manufacturer [SPEC: §3.4.2]; Classes 2 and 3: chromic-acid dip, then dry without rinsing [SPEC: §3.4.3]; Class 4: per supplier [SPEC: §3.6].
3. **Test before preservative** — smut, oxalic acid and salt spray are performed before the preservative is applied (or after degreasing to remove it) [SPEC: §4.4.1–§4.4.3].
4. **HE relief** (steel at ≥ 39 HRC) — "shall follow the final water rinse" and "precedes the supplementary preservative treatment" [SPEC: §3.10 *(text-verified)*].
5. **Supplementary preservative** — on clean, dry parts, **immediately** after the final processing stage or the HE relief [SPEC: §3.11].

A *sealer* (step 2) and a *supplementary preservative* (step 5) are different steps, even when one product is sold for both. For Class 1 parts that need a bake, the specification does not say whether the sealer goes before or after the bake. Do not bake sealed or oiled parts unless the sealer manufacturer confirms compatibility with the bake cycle and the customer accepts the sequence (open question E41).

[FIG-09-01] Post-treatment timeline drawn from TAB-04-01. Top lane, Branch A (< 39 HRC): rinse → sealer → pull test samples → preservative → inspect. Bottom lane, Branch B (≥ 39 HRC): rinse → dry → pull test samples → HE bake (AMS2759/9) → sealer only if approved (E41) → preservative → inspect. Mark "start bake within the AMS2759/9 time limit" and "preservative immediately after bake".
<small>AI prompt: "Two-lane horizontal timeline infographic. Lane 1 'A: Part < 39 HRC': 'Cold rinse' → 'Non-chromated sealer' → 'Pull test samples (no oil)' → 'Preservative' → 'Final inspection'. Lane 2 'B: Part ≥ 39 HRC': 'Cold rinse' → 'Dry' → 'Pull test samples (no oil)' → 'HE relief bake per AMS2759/9' (oven icon, clock icon labelled 'start within time limit') → dashed box 'Sealer – only if approved' → 'Preservative immediately' → 'Final inspection'. Flat style, white background, sans-serif, muted blue and grey."</small>

> ⚡ **CAUTION — The sequence conflict for hardened parts.** Water-displacing sealers let parts go straight from the rinse into oil without drying [SUPPLIER: Du-Lite]. For parts that need an HE bake, that convenience is **not allowed**: the bake must come before the preservative [SPEC: §3.10]. Parts at ≥ 39 HRC must leave the rinse, be dried, be baked, and only then be oiled (TAB-04-01, Branch B). Write this branch into the work instruction and the traveller.

## 9.2 Rinsing (Summary)

Rinsing is covered in detail in 4.7 and 6.6.1. The points that matter for post-treatment:

- Transfer from the bath to the rinse as fast as possible; slow transfer causes red and splotchy films [SUPPLIER: Hubbard-Hall].
- The final rinse must remove the last traces of salt [LIT: MIL-HDBK-205A §5.3.2.3.4]. Residual salts contaminate the sealer [SUPPLIER: Hubbard-Hall TDS] and can corrode under the preservative film [PRACTICE].
- AMS2485 requires that parts are not allowed to dry before the rinse is complete [SPEC: AMS2485, as reported].

## 9.3 Sealers and Dips

| Class | Requirement | Notes |
|---|---|---|
| 1 | Non-chromated sealer per the sealer manufacturer [SPEC: §3.4.2] | Supplier examples: Hubbard-Hall recommends specific non-chrome seals for MIL-DTL-13924E Class 1 and a 1-min "Metal Guard" immersion [SUPPLIER: Hubbard-Hall Black-Magic Infusion TDS]; Du-Lite water-displacing sealers [SUPPLIER: Du-Lite] |
| 2, 3 | Chromic-acid dip, 0.06 %, 66–88 °C, pH 2–3, ≥ 30 s; dry without rinsing [SPEC: §3.4.3] | Chapter 8.6 |
| 4 | Per supplier [SPEC: §3.6] | Water-displacing products or water-soluble oils can improve protection [SUPPLIER: Hubbard-Hall] |
| 5 | Not specified in MIL-DTL-13924F | Chapter 11 |

Which non-chromated sealers are accepted by primes for Class 1 is open question B8. Keep each sealer's TDS, SDS and any qualification test results as OQE.

**Sealer/oil tank operation** [SUPPLIER: Du-Lite; Hubbard-Hall; PRACTICE]:

- Immerse for the time stated by the sealer manufacturer (e.g. 1 min [SUPPLIER: Hubbard-Hall]).
- With water-displacing oils, water collects at the bottom of the tank. Drain it through the bottom petcock daily, for example the next morning before production [SUPPLIER: Du-Lite].
- Keep the tank covered when not in use. Monitor its condition — water content, contamination, film appearance on parts. Replace on a defined schedule [PRACTICE].
- Drain parts over the tank and hang them to let the solvent evaporate in a ventilated area away from ignition sources (Chapter 15).

## 9.4 Drying

Drying is required:

- after the chromic-acid dip (Classes 2 and 3), with warm dry air or a comparable method that prevents flash rusting or staining [SPEC: §3.4.3];
- before an HE bake;
- before a preservative that is not water-displacing.

Methods: clean, dry compressed air; a circulating-air oven; or dipping in a water-displacing oil where allowed [LIT: MIL-HDBK-205A §5.3.2.5]. A hot chromate rinse lets many parts dry by themselves [LIT: MIL-HDBK-205A §5.3.2.5].

> ✍ **AUTHOR'S NOTE — GOOD PRACTICE.** Blind holes and threads hold water. If they are not dried before the bake or the oil, they rust under the preservative. Blow out cavities with dry air, and orient parts in the oven so that cavities drain.

## 9.5 Hydrogen-Embrittlement Relief

### 9.5.1 When it is required

| Specification | Requirement |
|---|---|
| MIL-DTL-13924F §3.10 | All classes: steel parts surface- or through-hardened at **39 HRC and above** receive HE relief after coating; springs and parts subject to flexure must not be flexed before relief; relief follows the final water rinse and precedes the preservative |
| MIL-DTL-13924F §4.4.4 | Unless otherwise specified, bake per **SAE AMS2759/9 Table 1** |
| MIL-DTL-13924F §4.4.4.1 | Adequacy verified by testing per **ASTM F519** (notched round bar, load control, unless otherwise specified); any crack or fracture rejects the lot |
| ISO 11408 | Post-treatment per ISO 9588; surface-hardened parts 190–220 °C for ≥ 2 h (as reported) |
| AMS2485M | Post-coat bake not found in reviewed text (open question B4) |

[SPEC: as cited]

### 9.5.2 AMS2759/9

AMS2759/9 covers baking of heat-treated steel parts to remove hydrogen introduced by plating and other chemical processing such as stripping, chemical milling, pickling and etching [SPEC: AMS2759/9E scope]. Its tables are [SPEC: AMS2759/9E record]:

- **Table 1** — minimum bake soak time (hours) at 191 °C (375 °F);
- **Table 2** — minimum bake temperatures and times for high-alloy and ultra-high-strength steels and for case-hardened surfaces.

The purchaser must give the processor the final heat-treat condition (minimum tensile strength, minimum hardness or PH stainless temper). For carburized or carbonitrided parts, and for parts tempered below 191 °C (375 °F) — music wire, 52100, 440C and similar — the tempering temperature must also be given [SPEC: AMS2759/9E ordering information].

The table values are not reproduced here: AMS2759/9 is a licensed SAE document. The shop must hold the current revision (Rev E, 2018, at the time of writing [SPEC: SAE record]) and set its bake parameters from it.

> ℹ **NOTE — Historical bake values.** Older documents give different values. MIL-HDBK-205A: for ultimate tensile strength ≥ 1379 MPa (200 ksi), bake at 191 ± 14 °C (375 ± 25 °F) for ≥ 3 h, or equivalent, after coating, if the procuring agency requires it [LIT: MIL-HDBK-205A §5.1.5]. A 1999 training article: bake within 4 h of black oxide application, at 150 °C (302 °F) for 2–4 h [LIT: Altmayer 1999]. These are background only. Revision F requires AMS2759/9 Table 1 unless otherwise specified.

### 9.5.3 Bake practice

1. **Dry parts** before loading (9.4).
2. **Start the bake promptly.** The maximum delay between processing and the start of the bake must be read from the current AMS2759/9 (open question E14). Older practice was "within 4 h" [LIT: Altmayer 1999].
3. **Do not flex springs** or flexing parts before the bake [SPEC: §3.10].
4. **Never exceed the tempering temperature.** If the AMS2759/9 bake would exceed it, raise this with the customer before processing [PRACTICE].
5. **Record** the oven chart (temperature, time at temperature, load ID). The oven needs calibration and pyrometry control (Chapter 16).
6. **Preservative immediately after** the bake [SPEC: §3.11].
7. **HE testing** per ASTM F519 at the frequency agreed with the customer [SPEC: §4.2.2, §4.4.4.1]. Typically this is done by an accredited external laboratory [PRACTICE].

> ⚡ **CAUTION — The bake does not cure caustic embrittlement.** Caustic embrittlement happens during immersion in the hot bath [SPEC: MIL-DTL-13924F §6.1]. A post-coat bake removes hydrogen; it does not repair cracks that formed in the bath. Pre-coat stress relief (5.2) is the control for caustic embrittlement.

## 9.6 Supplementary Preservatives

### 9.6.1 Requirement

The material and method for the supplementary preservative follow the end-item specification, "or as otherwise specified". Unless otherwise specified, it is applied to clean, dry parts immediately after the final processing stage or the HE relief [SPEC: MIL-DTL-13924F §3.11]. §6.1 recommends that "a supplementary water displacing preservative coating such as MIL-PRF-16173, grade 3 or comparable material" be specified [SPEC: §6.1].

### 9.6.2 MIL-PRF-16173 grades

MIL-PRF-16173 covers solvent-dispersed corrosion-preventive compounds that deposit thin, easily removable films after the solvent evaporates [SPEC: MIL-PRF-16173E scope].

**TAB-09-01 — MIL-PRF-16173 grades**

| Grade | Film | Use notes |
|---|---|---|
| 1 | Hard film; 80 °C (175 °F) minimum flow point of the solvent-deposited film [SPEC] | Extended exposure, including outdoors [SPEC: intended use, as summarized]. Hides corrosion beneath it [LIT: technical manual excerpt] |
| 2 | Soft film [SPEC] | Thick, grease-like; protection during rework or storage [LIT: technical manual excerpt] |
| 3 | Water-displacing, soft film [SPEC] | Black solvent cutback leaving a dark-brown, opaque, water-displacing film [LIT: technical manual excerpt]. **Recommended by MIL-DTL-13924F §6.1 and coded in MIL-STD-171F finish 3.3.x.1** |
| 4 | Transparent, non-tacky film [SPEC] | Easily removed by water spray; replacement at about 1-month intervals in severe exposure [LIT: technical manual excerpt] |
| 5 | Low-pressure-steam-removable film [SPEC] | Removable with low-pressure steam/hot water [LIT: technical manual excerpt] |

[SPEC: MIL-PRF-16173E §1.2; LIT: technical manual excerpt describing MIL-C-16173 grades]

Check the issue invoked by the contract. NAVSEA uses MIL-PRF-16173E(SH) with Interim Amendment 2 (19 October 2017) in lieu of earlier issues [SPEC: MIL-PRF-16173E(SH) Int. Amd. 2 cover].

> ℹ **NOTE — Grade 3 appearance.** Grade 3 is described as leaving a dark-brown, opaque film [LIT]. Engineers sometimes substitute Grade 4 (transparent, non-tacky) where appearance matters [LIT: Phase 2 research — engineering forum]. Which grade is used, and whether a substitution is acceptable, is a drawing or contract decision (open question B8). Do not substitute on your own initiative.

### 9.6.3 Film weight

MIL-STD-171D specified 275–400 mg/ft² (≈ 3.0–4.3 g/m²) of dry Grade 3 film for finish 3.3.1.1 [LIT: MIL-STD-171D, as reported]. Whether this applies under MIL-STD-171F is open question B9. If it is invoked, film weight must be measured. Typical methods are weighing a test panel before and after, or weighing a part before and after stripping [PRACTICE — method to confirm].

### 9.6.4 Application

- Dip or spray per the compound manufacturer; agitate the tank as needed [PRACTICE].
- Drain, and allow the solvent to flash off in a ventilated area [PRACTICE].
- Do not stack or pack parts until the film is dry or tack-free, as appropriate for the grade [PRACTICE].
- Keep the preservative tank free of water and contamination (9.3).

## 9.7 Handling, Storage and Packaging

- **Handling.** Use clean gloves after coating. Fingerprints on an unoiled black oxide surface can cause local corrosion [PRACTICE]. For the oxalic acid test, MIL-DTL-13924F requires clean cotton gloves or equivalent [SPEC: §4.4.2].
- **Long-term storage.** MIL-DTL-13924F does not recommend the coatings for parts going into long-term storage. Where it is required, a protective preservative or desiccated package is recommended [SPEC: §6.1]. The 1999 training article gives the same advice: no bare storage; use a preservative fluid, a desiccated package or a water-displacing preservative such as Grade 3 [LIT: Altmayer 1999].
- **Packaging.** MIL-DTL-13924F states packaging requirements are not applicable [SPEC: §5.1]. Packaging is set by the contract. Use VCI or desiccated packaging when the contract or storage period calls for it [PRACTICE].
- **Temperature exposure.** Unsealed hot black oxide on steel is reported to be stable up to about 370 °C (700 °F); above that, oxidation and red rust or mottling can appear [SUPPLIER: Hubbard-Hall]. Room-temperature black is reported stable to about 120 °C (250 °F), but in practice is not used above about 38 °C (100 °F) [SUPPLIER: Hubbard-Hall].

## Chapter 9 — Key Points

- Order: rinse → seal/dip → test (before preservative) → HE bake (if ≥ 39 HRC) → preservative immediately.
- Class 1 is sealed with non-chromated sealers. The chromic dip is for Classes 2 and 3 only.
- Parts that need an HE bake must be dried and baked before oiling — no wet-to-oil shortcut.
- Bake per AMS2759/9 Table 1 (current revision) unless otherwise specified; never above the tempering temperature; test per ASTM F519.
- The preservative is part of the finish. MIL-PRF-16173 Grade 3 is the default recommendation. Substitutions are the customer's decision.
- Do not put un-preserved black oxide parts into long-term storage.

## Chapter 9 — Sources

- MIL-DTL-13924F (2023) §3.4.1–§3.4.3, §3.6, §3.10–§3.11, §4.4, §5.1, §6.1.
- SAE AMS2759/9E (2018) — SAE MOBILUS record (scope, tables, ordering information).
- MIL-PRF-16173E (1993) and MIL-PRF-16173E(SH) Int. Amd. 2 (2017).
- Technical manual excerpt describing MIL-C-16173 grades (Scribd 84A226155) — secondary.
- MIL-HDBK-205A (1985) §5.1.5, §5.3.2.3–§5.3.2.5.
- F. Altmayer, *Plating & Surface Finishing*, Aug. 1999.
- Hubbard-Hall: TDSs and *Bob's Brain: Black Oxide*; Du-Lite: *Oxiblak Operating Instructions*.
