# Chapter 5 — Pre-treatment

> 🛈 **Draft status:** study and engineering-planning content, not an approved work instruction. Sequences and values are inputs to a product-specific site WI, written from the supplier's current instructions and approved on site (Chapter 0).

Most black oxide defects start before the part reaches the blackening tank. MIL-DTL-13924F makes preparation a requirement in its own right, separate from the coating [SPEC: MIL-DTL-13924F §3.2]. This chapter covers everything from receiving the part to the moment it is clean, active and ready for the bath. It applies mainly to the aqueous processes. Chapters 10 and 11 add the furnace-specific steps for steam blackening and nitrocarburizing.

## 5.1 Incoming Inspection

### 5.1.1 What to check and why

**TAB-05-01 — Incoming inspection checklist**

| Check | Why | Source / reference |
|---|---|---|
| Part number, revision, quantity, order requirements against contract review (TAB-03-04) | Traceability; correct specification and class | MIL-DTL-13924F §6.2 |
| Material and heat-treat condition (certificate) | Class selection; stress-relief and HE decisions; temper limits | MIL-DTL-13924F §1.2, §3.2.1, §3.3; AMS2759/9E ordering |
| **Hardness** (certificate, or verified by test where required) | ≥ 39 HRC triggers stress relief and HE relief (MIL); ≥ 36 HRC triggers stress relief if machined/ground/cold-worked/straightened (AMS) | MIL-DTL-13924F §3.2.1, §3.10; AMS2485M §3.1.2 |
| All machining, welding, forming, straightening and heat treatment complete | Coating must be the final process unless otherwise specified | MIL-DTL-13924F §3.2.2 |
| Non-ferrous components in assemblies (aluminium, copper, brass, solder, zinc, cadmium, tin) | Contaminate or destroy the bath; aluminium "destroys the bath"; soft solder can be damaged by the alkaline bath | [SUPPLIER: Du-Lite]; [LIT: MIL-HDBK-205A §5.3.2.2.6] |
| Mixed stainless + carbon steel assemblies | Galvanic red cast; stainless part may not blacken in the Class 1 bath (e.g. stainless barrel on steel receiver — "only the receiver blackens") | [SUPPLIER: Du-Lite; Hubbard-Hall white paper] |
| Castings — silicon content | Du-Lite reports castings turning red within 1–14 days when silicon exceeds 0.5 %, and recommends a different process for them | [SUPPLIER: Du-Lite] |
| Surface condition: scale, heat-treat colour, rust, paint, burnt-on oil, buffing compound | Determines cleaning and descaling route (5.3, 5.4) | [SUPPLIER: Hubbard-Hall white paper; Du-Lite] |
| Existing coatings (old black oxide, plating, paint) | Must be stripped first; old oxide causes blotchy finish | [SUPPLIER: Du-Lite troubleshooting] |
| Features that trap solution: blind holes, crevices, lap joints, tubes | Bleed-out staining; steam eruptions from water inside tubes | [LIT: MIL-HDBK-205A §5.3.2.2]; open question E4 |
| Masking requirements on the drawing | Selective coating (5.6) | Drawing |
| Significant surfaces; appearance sample | Inspection criteria | ISO 11408 |

> ⚡ **CAUTION — Do not rely on the customer's certificate alone for hardness when it decides a process step.** If the certificate gives a hardness range that spans 39 HRC (for example 36–42 HRC), treat the parts as ≥ 39 HRC. Never reduce controls on an assumption. Record the basis for the decision on the traveller [PRACTICE].

### 5.1.2 Segregation and identification

Keep each lot physically separated and identified from receipt to shipment. MIL-DTL-13924F defines a lot as parts of the same class and basis metal, of approximately the same size and shape, coated under similar conditions, with a maximum of 8 h of continuous production [SPEC: MIL-DTL-13924F §4.2.1]. A customer batch that exceeds 8 h of production becomes more than one lot for sampling and acceptance. The traveller must show this.

## 5.2 Stress Relief Before Coating

### 5.2.1 Requirements

| Spec | Trigger | Treatment | Waiver |
|---|---|---|---|
| MIL-DTL-13924F §3.2.1 | Ferrous parts at **Rockwell C 39 or greater**, after forming and hardening | Stress relief heat treatment, before cleaning and coating, at a temperature that gives maximum relief without reducing hardness below the specified minimum | Not necessary if regular qualitative HE testing (periods ≤ 90 days of production) shows the cleaning and coating process has no harmful effect, recorded as OQE |
| AMS2485M §3.1.2 | Steel **≥ 36 HRC** that has been machined, ground, cold-worked or straightened | ≥ 55 HRC (incl. carburized, induction-hardened; excl. nitrided): 135 ± 14 °C (275 ± 25 °F), ≥ 4 h. < 55 HRC (incl. nitrided): 191 ± 14 °C (375 ± 25 °F), ≥ 4 h | [to verify in licensed copy] |
| ISO 11408 | Per ISO 9587 | Pre-treatment before aqueous cleaning | — |

[SPEC: as cited; AMS2485M and ISO 11408 as reported in the Phase 2 research]

### 5.2.2 Why stress relief comes first

Two mechanisms make residual stress dangerous in blackening (2.14):

- **Caustic embrittlement** happens *in the hot bath* when a high-strength part is under internal or applied stress [SPEC: MIL-DTL-13924F §6.1]. Only stress reduction before the bath prevents it.
- **Hydrogen embrittlement** needs stress to produce cracking. Lower residual stress lowers the risk while hydrogen is in the part.

### 5.2.3 Practical rules

1. **Which threshold applies?** Apply the one in the specification on the order. If the order invokes both MIL-DTL-13924F and AMS2485M (for example through a prime's process spec) and their triggers or treatments differ, **do not combine them yourself**: a "stricter" bake may not exist — two cycles can differ in temperature and time in ways that are not comparable, and a hotter bake can temper the part. Stop at contract review and get a documented decision from the customer and engineering (Chapter 0 §0.2.1; open question B4).
2. **Do not soften the part.** The stress-relief temperature must stay below the part's tempering temperature. MIL-DTL-13924F forbids reducing hardness below the specified minimum [SPEC: §3.2.1, §3.3]. Obtain the tempering temperature on the order (AMS2759/9E lists it as purchaser information for carburized or carbonitrided parts, and for alloys tempered below 191 °C (375 °F), such as music wire, 52100 or 440C) [SPEC: AMS2759/9E ordering].
3. **Record it.** Furnace or oven chart, temperature, time, load, operator. The stress-relief oven needs the same calibration discipline as the HE bake oven (Chapter 16).
4. **The waiver is not a shortcut.** The MIL-DTL-13924F waiver requires a documented HE testing programme at intervals of no more than 90 days of production [SPEC: §3.2.1]. Set it up formally if you intend to use it.

## 5.3 Cleaning

### 5.3.1 What must be removed

MIL-DTL-13924F requires parts to be free of rust, scale, grease, oil, paint, wax, dirt and other foreign matter, with no visible corrosion products, and to pass the water-break test [SPEC: MIL-DTL-13924F §3.2]. MIL-HDBK-205A groups soils into three types [LIT: MIL-HDBK-205A §2.1]:

1. Grease, oil and drawing compounds.
2. Rust and mill scale.
3. Salts and chemical residues.

No single method removes all three, so the choice and order of methods matter [LIT: MIL-HDBK-205A §2.1]. Cleaning chemistry is chosen by the contractor ("supplier validated cleaning materials and methods … at the option of the contractor") [SPEC: MIL-DTL-13924F §3.2].

### 5.3.2 Cleaning methods

**TAB-05-02 — Cleaning methods (from MIL-HDBK-205A §2.1 unless otherwise noted)**

| Method | Typical conditions | Removes | Notes |
|---|---|---|---|
| Alkaline soak (dip) | 30–75 g/L (4–10 oz/gal); 82 °C (180 °F) to rolling boil | Oils, greases, light soils | Overflow weir to skim oil. Supplier example: Du-Lite #45 at ≈ 90 g/L (12 oz/gal), 66–71 °C (150–160 °F), 5–15 min [SUPPLIER: Du-Lite] |
| Alkaline spray | 2–15 g/L (¼–2 oz/gal); 70–82 °C (160–180 °F); 30–75 s | Oils, soils | Conveyorized lines |
| Electrolytic alkaline | 45–105 g/L (6–14 oz/gal); 82 °C to boil | Tenacious films | Noted as rarely used before phosphating because it creates non-uniform coatings; effect on black oxide not stated [to verify] |
| Emulsion | Concentrate 1 : 10 to 1 : 200 with water | Heavy oils | Hot-water rinse afterwards |
| Solvent dip / vapour degreasing | Chlorinated solvents in the source | Oils, greases — not rust or scale | Some chlorinated solvents can form HCl with water and metal; recovery equipment needed. MIL-DTL-13924F §6.3.6: avoid Class I and II ozone-depleting chemicals |
| Steam cleaning | Steam or hot water + detergent | Heavy soils on large parts | High steam and chemical use |
| Phosphoric acid cleaning | 1 : 1–1 : 3 dilutions | Light rust + oil | Mainly a phosphate pretreatment; check compatibility with black oxide [to verify] |
| Abrasive blasting | Air/water nozzle or wheel blasting | Scale, rust, old coatings | Only if permitted by drawing/contract and tolerances maintained (MIL-DTL-13924F §3.2); see 5.4.3 |

> ⚠ **WARNING.** Solvent cleaning requires at least goggles; hot alkaline cleaners cause severe burns. MIL-HDBK-205A specifies face shields, rubber aprons, gloves and boots as needed for cleaning operations [LIT: MIL-HDBK-205A §2]. Chapter 15 gives the full PPE matrix.

### 5.3.3 Cleaner control

- Keep the cleaner within the supplier's concentration and temperature range and record both on the bath log [PRACTICE].
- Skim oil continuously (overflow weir) or daily [LIT: MIL-HDBK-205A §2.1].
- Replace the cleaner when it no longer passes parts that meet the water-break test, or on a fixed schedule set during qualification [PRACTICE].
- Remove buffing and polishing compounds completely. Iron residue from polishing and buffing carried into the black oxide bath raises colloidal iron and causes loose red film [SUPPLIER: Hubbard-Hall white paper]. Uneven buffing causes blotchy finish [SUPPLIER: Du-Lite].

### 5.3.4 Rinsing after cleaning

Rinse temperature after the cleaner is chemistry-specific:

- **Du-Lite:** warm rinse, about 66 °C (150 °F), overflowing, 30–45 s. Rinse water that is too hot dries the parts and leaves cloudy stains; a cold rinse leaves white specks [SUPPLIER: Du-Lite].
- **Hubbard-Hall:** bottom-fed overflowing cold rinse [SUPPLIER: Hubbard-Hall TDS].

Follow the supplier of the system in use (4.7).

## 5.4 Descaling, Pickling and Stripping

### 5.4.1 When to pickle

Pickling removes rust, mill scale and heat-treat oxide that cleaners cannot. MIL-HDBK-205A notes that hydrochloric acid pickling is frequently used before black oxide to remove all traces of corrosion [LIT: MIL-HDBK-205A §2.1.7]. Pickle only when needed: every pickle adds hydrogen and some metal loss.

### 5.4.2 Pickling practice

| Point | Guidance | Source |
|---|---|---|
| Order | Remove oil and grease first (solvent or alkaline), then pickle, then rinse thoroughly | [LIT: MIL-HDBK-205A §2.1.7] |
| Acids | Sulfuric (widely used for mild and low-carbon steel), hydrochloric, nitric, phosphoric | [LIT: MIL-HDBK-205A §2.1.7] |
| Supplier example | 50 % by volume muriatic (hydrochloric) acid, or 60–240 g/L (8 oz–2 lb/gal) of an acid salt; rinse thoroughly | [SUPPLIER: Hubbard-Hall TDS] |
| Inhibitors | Dibutylthiourea or proprietary inhibitors prevent smut and over-pickling; keep inhibitor out of the coating bath | [LIT: MIL-HDBK-205A §2.1.7] |
| Time limit on hardened parts | Hydrochloric acid only 1–2.5 min, "because it can cause hydrogen embrittlement in hardened parts"; glass-bead blasting preferred for weld scale, rust, heat discolouration | [SUPPLIER: Du-Lite] |
| Spent pickle | Discard when iron saturation makes it ineffective; dispose per local regulations | [LIT: MIL-HDBK-205A §2.1.7] |
| Tank | Plastic, rubber-lined steel or rigid polypropylene | [SUPPLIER: Hubbard-Hall TDS] |
| Fixtures | Stainless steel acceptable (and longer-lived) for acid steps — keep them out of the black oxide tank | [SUPPLIER: Hubbard-Hall white paper] |

**Hydrogen.** Acid pickling releases atomic hydrogen that the steel can absorb, and hydrogen is normally removed by heat [LIT: MIL-HDBK-205A §2.1.7]. MIL-HDBK-205A states that black oxide bath temperatures will normally drive off hydrogen from most hydrochloric-acid pickles [LIT: MIL-HDBK-205A §2.1.7]. **This does not replace the HE relief bake** required by MIL-DTL-13924F §3.10 for parts at 39 HRC and above.

> ⚠ **WARNING — Acid and caustic.** Acid dragged into a hot caustic bath reacts violently; never carry acid-wet parts directly to the black oxide tank. Always rinse after pickling. Store and handle acids and caustics apart (Chapter 15) [PRACTICE].

### 5.4.3 Abrasive blasting

Blasting removes scale, rust and old coatings without hydrogen. MIL-DTL-13924F allows it only where the drawing or contract permits and dimensional tolerances are maintained [SPEC: MIL-DTL-13924F §3.2]. Du-Lite prefers glass-bead blasting for weld scale, rust and heat discolouration [SUPPLIER: Du-Lite].

- Blasting changes the surface texture, and black oxide reproduces the substrate's lustre: matte stays matte, gloss stays gloss [SUPPLIER: Hubbard-Hall]. Agree the appearance with the customer.
- Remove all abrasive and dust before coating. MIL-HDBK-205A gives this caution for aluminium-oxide grit before phosphating [LIT: MIL-HDBK-205A §2.1.8]; the same principle applies here [PRACTICE].
- Protect workers from dust, especially silica abrasives [LIT: MIL-HDBK-205A §2.1.8].

### 5.4.4 Stripping old black oxide

Old oxide left on a part causes a blotchy finish [SUPPLIER: Du-Lite]. Du-Lite strips old black oxide with a 50/50 mixture of hydrochloric acid (20 °Bé) and water at room temperature for about 10 s. It warns that longer exposure etches the part and dulls the new finish [SUPPLIER: Du-Lite]. On hardened parts, the same hydrogen controls apply as for pickling. Stripping and reprocessing nonconforming coated parts is covered in Chapter 6 (6.9).

## 5.5 Verifying Cleanliness — the Water-Break Test

MIL-DTL-13924F requires cleaned surfaces to pass the water-break test per ASTM F22, and its §4.4.5 allows either ASTM F21 or F22 [SPEC: MIL-DTL-13924F §3.2, §4.4.5].

**Principle.** A clean, high-energy metal surface holds a continuous film of water. Oil or organic contamination makes the film break into islands or droplets ("water break").

**Procedure outline** (follow the method in ASTM F22 for the exact procedure) [SPEC: ASTM F22 — licensed copy required]:

1. After cleaning and rinsing, withdraw the part (or a test panel processed with it) and hold it so the surface drains.
2. Observe the water film for the period specified by the method.
3. **Pass:** the film stays continuous. **Fail:** the film breaks, beads or pulls back from areas.
4. On failure, clean again. MIL-DTL-13924F states that failure to support an unbroken water film is sufficient cause for additional cleaning, and that multiple cleaning procedures may be needed [SPEC: §4.4.5].
5. **Time limit:** if more than 4 h pass after the water-break test, re-examine for corrosion, foreign matter or oil, and repeat the test before coating [SPEC: §4.4.5].

> ✍ **AUTHOR'S NOTE — GOOD PRACTICE.** Run the water-break check on every load as a habit, not only when a test is "due". It takes seconds and catches cleaner exhaustion before it causes a rejected lot. Record pass/fail on the traveller. On parts where the water-break test is not meaningful (low-surface-energy coated areas), MIL-DTL-13924F §6.3.8 allows visual verification instead.

[FIG-05-01] Water-break test: left, clean steel panel with a continuous sheet of water; right, contaminated panel with water broken into islands and beads, with the oily area marked.
<small>AI prompt: "Two side-by-side photographs-style illustrations of a vertical steel test panel just withdrawn from water. Left labelled 'PASS – continuous water film': a uniform glossy water sheet covering the whole panel. Right labelled 'FAIL – water break': water retracted into irregular islands and droplets around an oily patch. Neutral grey background, realistic but clean rendering, sans-serif labels."</small>

## 5.6 Activation

Some processes need an activation step after cleaning:

- **Stainless steels** need their passive film broken to blacken (2.6). Activation chemistry is specific to the blackening system used (Chapter 8) [SUPPLIER].
- **Mid-temperature systems** may include an acid activation step in their sequence (Chapter 7) [SUPPLIER: Birchwood].

Follow the supplier's sequence. After activation, transfer quickly; the activated surface is meant to react in the next tank, not in air [PRACTICE].

## 5.7 Masking and Selective Blackening

Sometimes a drawing requires areas to stay uncoated — for example bores, threads, electrical contact faces or datum surfaces. Black oxide masking must survive boiling concentrated caustic at 141–152 °C for up to an hour, and it must not leave residues that contaminate the bath.

The sources reviewed in Phase 2 give no masking guidance specific to hot black oxide. The following points are general practice and are logged for practitioner review (open question E13):

- Confirm with the masking-material supplier that the material is rated for the bath temperature and for hot caustic [PRACTICE].
- Mechanical masks (plugs, caps) of mild steel are compatible with the bath; non-ferrous or polymer masks must be checked for compatibility [PRACTICE — to confirm].
- Agree with the customer how a masked area will be inspected, and whether the uncoated margin at the edge of the mask is acceptable [PRACTICE].
- An alternative is to coat the whole part and remove the coating locally by machining or lapping, where the drawing allows [PRACTICE — to confirm].

## 5.8 Pre-treatment Records

For each lot, the traveller should record at least:

- receipt and contract-review sign-off;
- material, condition and hardness basis (certificate or test);
- stress-relief decision, and the chart reference if performed;
- cleaning method, cleaner bath log reference and time;
- descaling, pickling or blasting (method, time), if any;
- water-break result and time;
- time from water-break check to coating (must be ≤ 4 h, or the test repeated) [SPEC: MIL-DTL-13924F §4.4.5].

These records are OQE under MIL-DTL-13924F §4.1 [SPEC].

## Chapter 5 — Key Points

- Most defects start in pre-treatment. Inspect material, hardness, assemblies and surface condition on receipt.
- Stress relief before cleaning is required at ≥ 39 HRC (MIL) or ≥ 36 HRC with conditions (AMS). It must not soften the part.
- Clean in the right order: oils first, then scale and rust; remove buffing compound fully.
- Pickle only when needed; inhibit the acid; limit time on hardened parts; rinse before the caustic tank.
- Blasting needs drawing permission and changes the final lustre.
- Every load must pass the water-break test; repeat it if more than 4 h pass before coating.
- Masking for hot caustic needs practitioner-confirmed methods.

## Chapter 5 — Sources

- MIL-DTL-13924F (2023) §3.2, §3.3, §4.2.1, §4.4.5, §6.1, §6.3.6, §6.3.8.
- SAE AMS2485M (2024) §3.1.2 — as reported; SAE AMS2759/9E ordering information.
- MIL-HDBK-205A (1985) §2.1, §2.1.7, §2.1.8, §5.3.2.2.6.
- Du-Lite, *Oxiblak Operating Instructions*.
- Hubbard-Hall, *Liquid Black Magic ABM TDS*; *Off-Colored Black Oxide Finishes* white paper; *Bob's Brain: Black Oxide*.
- ASTM F21, ASTM F22 (methods — licensed copies required).
