# Chapter 14 — Quality Assurance and Testing

This chapter turns the requirements of Chapter 3 into a working quality system: how lots are defined and traced, what is controlled during processing, how each test is carried out step by step, how samples are chosen and lots accepted or rejected, how nonconformances are handled, and what records must be kept. It applies to all processes. Process-specific tests for Class 5 (metallography, microhardness) are summarized here, with details in Chapters 11A and 11B.

> ℹ **NOTE.** MIL-DTL-13924F makes the contractor responsible for all inspections and requires every result to be recorded as Objective Quality Evidence (OQE) [SPEC: MIL-DTL-13924F §4.1, §4.1.1]. The government reserves the right to perform or review any inspection [SPEC: §4.1]. Design the quality system on the assumption that an auditor will ask to see the evidence for any lot.

## 14.1 The Quality System

### 14.1.1 Documents

| Document | Purpose | Owner |
|---|---|---|
| Quality manual / procedures | Contract review, control of documents and records, calibration, NCR/CAPA, training | Quality |
| **Process specification (internal)** | The shop's controlled description of each process and class: sequence, parameters, limits, tests | Process engineering |
| **Work instructions (WI)** | Step-by-step operator instructions for each line operation | Process engineering |
| **Traveller (router)** | Follows each lot: operations, parameters, sign-offs, test results | Production / Quality |
| Bath logs (FORM-02) and analysis worksheets (FORM-03) | Bath condition and additions | Production / Laboratory |
| Inspection and test records (FORM-04 onwards) | OQE for each test | Quality |
| Calibration records | Measuring equipment status (Chapter 16) | Quality |
| Training records | Operator and inspector qualification (Chapter 15.5) | Quality / HR |

### 14.1.2 Lot definition and traceability

- **MIL-DTL-13924F lot:** coated parts of the same class and basis metal, of approximately the same size and shape, coated under similar conditions; **maximum 8 h of continuous production** [SPEC: §4.2.1].
- Give every lot a unique number on the traveller. It links the customer order, the part number, the material certificate, the bath log entries for the processing period, the oven or furnace chart and all test records.
- Keep the customer's part identification (marks, tags) through the process. Where marks would be lost, re-identify immediately after processing [PRACTICE].
- If a customer batch spans more than 8 h of production, split it into separate MIL lots for sampling and acceptance (5.1.2).

> ✍ **AUTHOR'S NOTE — GOOD PRACTICE.** Record clock times on the traveller — water-break check, immersion start and end, transfer to rinse, start of bake, application of preservative. Several requirements are time-based: the 8 h lot, the 4 h water-break limit, "immediately" for the preservative, and the bake start limit. Without clock times you cannot prove compliance afterwards.

## 14.2 Process Control Plan

A process control plan lists every controlled characteristic, its limits, how it is measured, how often, and what happens when it is out of limits. TAB-14-01 is a starting template for Class 1. The limits marked "per supplier" or "per qualification" must be filled in from the chemistry TDS and the shop's qualification results.

**TAB-14-01 — Process control plan template, Class 1 hot black oxide**

| Step | Characteristic | Limit | Method | Frequency | Reaction plan | Basis |
|---|---|---|---|---|---|---|
| Receipt | Hardness / heat-treat condition | Per order; ≥ 39 HRC → stress relief + HE | Certificate / hardness test | Each lot | Hold; contract review | MIL §3.2.1, §3.10 |
| Stress relief | Temperature, time | Per procedure | Oven chart | Each load | NCR | MIL §3.2.1 |
| Cleaner | Concentration, temperature | Per supplier | Titration / thermometer | Per shift (concentration per supplier) | Adjust; re-clean affected parts | MIL §3.2 |
| Cleaned parts | Water-break | Continuous film | ASTM F22/F21 | Every load | Re-clean | MIL §3.2, §4.4.5 |
| Cleaned parts | Time to coating | ≤ 4 h, or repeat water-break | Clock | Every load | Repeat check | MIL §4.4.5 |
| Black bath | Boiling point | Per supplier (e.g. 141–143 °C) | Calibrated thermometer/controller | Continuous + logged each load | Water/salt adjustment (6.3.2) | MIL §3.3, §3.4 |
| Black bath | Rolling boil under load | Back to boil within ≈ 2 min | Visual / timer | Each load | Reduce load / increase heat | [SUPPLIER: Hubbard-Hall] |
| Black bath | Chemistry | Per supplier method and limits | Titration | Per supplier / ARP4992 schedule | Additions; hold parts | AMS2485M periodic tests |
| Black bath | Sludge / scum | No build-up | Visual / depth check | Daily | Desludge / skim | [LIT: MIL-HDBK-205A] |
| Immersion | Time | Per qualification | Timer | Each load | Evaluate; NCR | MIL §3.3 |
| Transfer | Bath to rinse | As short as possible; set a maximum | Timer / observation | Each load | Evaluate colour | [SUPPLIER] |
| Rinse | Overflow, cleanliness | Running; per schedule | Visual / conductivity [PRACTICE] | Per shift | Change rinse | MIL §3.4.1 |
| Sealer/oil | Condition; water drained | Per sealer supplier | Visual / supplier test | Daily | Drain / replace | MIL §3.4.2, §3.11 |
| HE bake | Temperature, time, start delay | AMS2759/9 | Oven chart; clock | Each load | NCR; HE test | MIL §3.10, §4.4.4 |
| Final | Tests per 14.3 | Per spec | — | Per sampling plan | Reject lot (14.4) | MIL §4.3 |

Equivalent plans are needed for each class and process: Classes 2–4 (Ch 8), mid-temperature (Ch 7), steam (Ch 10), and Class 5 gas and salt bath (Ch 11A, 11B).

## 14.3 Test Procedures — Step by Step

The procedures below follow the specification text. Where a standard is paid (ASTM, ISO, SAE), the procedure here is a working outline. The licensed standard governs.

### 14.3.1 Visual inspection, coverage and colour

**Requirement:** complete coverage; colour similar to charcoal or soot black; no reddish-brown or green smut; spottiness or streaking → reprocess [SPEC: MIL-DTL-13924F §3.7]. AMS2485M: polished surfaces uniformly lustrous black; others black or dark grey, uniform on equivalent roughness; no red oxide spots or overall reddish-brown; a reddish-brown *cast* on a basically black coating is permissible [SPEC: AMS2485M, as reported].

**Procedure:**

1. Inspect before any preservative is applied, or after degreasing to remove it [SPEC: MIL §4.4.1].
2. Use strong light [SPEC: MIL §4.4.1]. Define the lighting in the WI (e.g. a fixed inspection booth) and keep it constant [PRACTICE].
3. Examine all significant surfaces for coverage, colour, spottiness, streaking and workmanship defects: blisters, pits, roughness, nodules, burning, cracks, uncoated areas [SPEC: MIL §3.12].
4. Compare with approved reference samples (customer appearance sample, if any — ISO 11408 [SPEC: as reported]) and the shop's photographic defect atlas (FIG-06-03).
5. Record the result per sample; photograph rejects.

### 14.3.2 Smut test

**Requirement:** slight inherent smut acceptable; no reddish-brown or green smut [SPEC: MIL §3.7, §4.4.1].

**Procedure (MIL-DTL-13924F §4.4.1):**

1. Before preservative, or after degreasing.
2. Wipe each sample with a **clean white cloth**.
3. Examine the cloth: a slight black/grey smudge is acceptable; any reddish-brown or green smut fails.
4. ISO 11408 uses **Whatman No. 40 filter paper** for the same check [SPEC: ISO 11408 §7.1, as reported]. Use the medium the governing specification names.
5. Keep the cloth or paper with the record, or photograph it.

### 14.3.3 Surface attack (10×)

**Requirement:** no pitting or intergranular attack [SPEC: MIL §3.3.1]; a sampling of parts is examined at 10× [SPEC: MIL §4.3.1]. AMS2485 refers to ASTM G46 for pitting evaluation [SPEC: AMS2485, as reported].

**Procedure:** examine the sampled parts with a 10× magnifier or stereo microscope, concentrating on edges, holes and previously pickled areas. Record "no attack observed" or describe and photograph the findings.

### 14.3.4 Oxalic acid spot test

**Applies to:** MIL-DTL-13924F Classes 1, 2, 3 and 5 [SPEC: §3.8]; AMS2485M [SPEC]; ISO 11408 optional [SPEC]; DIN 50938 [SPEC: as reported].

**Reagent:** 5 % oxalic acid solution [SPEC: MIL §4.4.2]. ISO 11408 specifies 50 g/L in distilled or deionized water [SPEC: as reported]. Prepare fresh to a written recipe, label with date, and define a shelf life [PRACTICE].

**Procedure (MIL-DTL-13924F §4.4.2):**

1. Test **before** any preservative is applied.
2. Handle samples with **clean cotton gloves** or equivalent.
3. Choose **one flat spot** on the coated surface.
4. Deposit **three drops** (0.2 mL per drop) of the oxalic acid solution on the spot. (The ISO 11408 drop volume is reported as ≈ 0.2 mL; whether that is per drop or in total must be verified — E39. Use the volume of the governing specification.)
5. Observe the reaction from **30 s** up to **8 min**.
6. After 8 min, **rinse** with water.
7. **Compare** with the specification's Figures 1–3:
   - Figure 1, **poor**: light grey centre with a lighter border;
   - Figure 2, **borderline / marginal**: grey-black centre with a light border;
   - Figure 3, **good**: black or dark-brown centre with a light border.
8. **Only "good" is acceptable.** A good coating may show a light border where metal is exposed around the drops; judge **only on the colour and exposure of the metal under the drops**.
9. Photograph the spot next to a colour reference and record.

[FIG-14-01] Oxalic acid spot test — reference panel: three circular spots on black oxide test panels showing (1) poor: light grey centre, lighter border; (2) marginal: grey-black centre, light border; (3) good: black/dark-brown centre, light border. Include a scale bar and a dropper icon "3 drops × 0.2 mL, 5 % oxalic acid, 30 s – 8 min".
<small>AI prompt: "Three close-up photographs side by side of round test spots on matte black-oxided steel panels. Left labelled 'POOR': spot with light grey centre and paler ring. Middle labelled 'MARGINAL': grey-black centre with light ring. Right labelled 'GOOD': black to dark-brown centre with thin light ring. Small dropper icon and caption '3 drops × 0.2 mL 5% oxalic acid, observe 30 s–8 min, rinse'. Neutral grey background, documentary lab-photo style, sans-serif labels."</small>

> ⚡ **CAUTION — The oxalic test is destructive at the spot.** Government checklists note that it is destructive [GOV-CHECKLIST: PDREP Addendum 1]. Agree with the customer whether production parts or process test panels are used. If panels are used, they must be of the same material and condition, processed in the same load.

### 14.3.5 Salt spray (ASTM B117 / ISO 9227)

**Applies to:** MIL-DTL-13924F Class 4 on AISI 300-series CRES: 96 h, no corrosion, before preservative or after vapour degreasing [SPEC: §3.9, §4.4.3]. ISO 11408: austenitic stainless, 96 h NSS per ISO 9227, no preservative, no rust on significant surfaces [SPEC: as reported]. Other uses only if the drawing specifies them.

**Cabinet conditions (ASTM B117 outline):**

| Parameter | Value | Source |
|---|---|---|
| Solution | 5 % NaCl in distilled or deionized water | [LIT: CASRAI guide to ASTM B117; Wikipedia] |
| pH of collected solution | 6.5–7.2 (measured at the collection temperature) | [SPEC: ASTM B117 — via CASRAI guide and edition excerpts] |
| Chamber temperature | 35 °C ± 2 °C | [LIT: CASRAI guide] |
| Fog collection rate | 1–2 mL per hour per 80 cm² horizontal collection area | [LIT: CASRAI guide; Wikipedia] |
| Specimen position | Unless otherwise specified, 15–30° from the vertical; unobstructed exposure; no dripping from one specimen to another | [SPEC: ASTM B117-03 / B117-07 excerpts] |
| Current edition | B117-26 listed on the ASTM store as of November 2026 | [LIT: CASRAI guide] |

**Procedure outline:**

1. Prepare specimens without preservative (or vapour-degrease them).
2. Protect cut edges, identification marks and contact points as the standard requires [SPEC: ASTM B117 excerpt].
3. Expose for the specified time (96 h). Record cabinet conditions daily, including the collection rate and pH.
4. Record any interruption in exposure, its cause and length, and the specimen angle; the government checklist asks for these [GOV-CHECKLIST: PDREP Addendum 2].
5. Evaluate per the acceptance criterion (no corrosion / no rust on significant surfaces). Photograph.

> ℹ **NOTE.** ASTM B117 describes how to run the cabinet. It does not say how many hours a coating must survive; that comes from the coating specification or drawing (3.6.1). If the shop does not run its own cabinet, use an accredited external laboratory and keep its accreditation certificate with the report.

### 14.3.6 Water-break test

See 5.5. Record pass/fail and the clock time for every load [SPEC: MIL §3.2, §4.4.5].

### 14.3.7 Hydrogen-embrittlement relief and HE test

- **Bake record:** oven chart showing temperature, time at temperature, load ID and start time [SPEC: MIL §3.10, §4.4.4; AMS2759/9].
- **HE test:** ASTM F519, standard notched round bar under load control, unless otherwise specified [SPEC: MIL §4.4.4.1]. Specimens are processed with the production parts. Any crack or fracture rejects the lot [SPEC: MIL §4.4.4.1].
- In practice, F519 testing is usually done by an accredited external laboratory, on a schedule agreed with the customer [PRACTICE].

### 14.3.8 Coating mass (DIN 50938)

Where DIN 50938 applies, the coating mass per unit area is determined by weighing a specimen, stripping the coating in the solution specified by DIN, and weighing again [SPEC: DIN 50938, as reported]. Details of the stripping solution and the acceptance values must be taken from the licensed standard (B10).

### 14.3.9 Condensation and acetic acid tests (DIN 50938)

Protective value in condensation climate per DIN EN ISO 6270-2 CH, and an acetic acid test, on the unsealed coating [SPEC: DIN 50938, as reported]. Procedures and criteria are to be taken from the licensed standard.

### 14.3.10 Class 5 layer tests

- **Metallography** of coupons: compound-layer thickness and porosity, oxide layer [LIT: Surface Combustion; SPEC: AMS2753 Table 3, as reported].
- **Microhardness profile** and surface hardness per the heat-treat specification or drawing.
- Details: 11.9 and 11B.7.

### 14.3.11 Steam blackening tests

Visual; mass gain; apparent hardness; metallography for oxide penetration. ASTM B935-20 does **not** recommend microindentation or file hardness [SPEC: ASTM B935-20]. Details: 10.6.

## 14.4 Sampling, Acceptance and Rejection

### 14.4.1 Sample sizes

MIL-DTL-13924F does **not** set sample sizes. The procuring activity defines the number of samples for the nondestructive tests (visual, coverage, colour, smut, workmanship) and the destructive tests (oxalic acid, salt spray, HE) [SPEC: §4.2.2, §6.2(c)]. ISO 11408 refers to ISO 4519 attribute sampling plans [SPEC: as reported]. AMS2485M has its own ordering data for periodic test frequency and sample quantity [SPEC: as reported].

**Procedure when the contract is silent:**

1. Ask the customer in writing for the sampling plan (TAB-03-04).
2. If the customer instructs you to use a standard plan (e.g. ANSI/ASQ Z1.4 or ISO 2859-1 attribute plans, or ISO 4519), record the plan, the inspection level and the acceptance number on the traveller.
3. Never present a self-chosen plan as "per MIL-DTL-13924F" (open question B5).

### 14.4.2 Acceptance rule

- **Any failure rejects the lot.** "Failure of any test samples to meet the requirements … shall constitute rejection of the entire lot which they represent" [SPEC: MIL §4.3].
- Tests are conducted and accepted **before shipment**, unless otherwise specified [SPEC: MIL §4.3].
- Under AMS2485M, failure of a **periodic** test makes the **process** nonconforming [SPEC: AMS2485M §4.6.2, as reported]. Production must stop until the cause is corrected and the process is shown to conform again.

## 14.5 Nonconformance, MRB, Reprocessing and CAPA

**TAB-14-02 — Nonconformance flow**

| Step | Action | Record |
|---|---|---|
| 1. Identify | Tag and segregate the rejected lot (red tag / quarantine area) | NCR opened (FORM-08) |
| 2. Contain | Check other lots processed under the same conditions (same bath day, same oven load) | NCR |
| 3. Disposition (MRB) | Reprocess (6.9) / scrap / use-as-is (customer approval only) / return | MRB decision; customer approval where required |
| 4. Reprocess | Strip, re-clean, reprocess, HE controls repeated if ≥ 39 HRC | Traveller (cycle number) |
| 5. Re-test | Treat as a new lot | Test records |
| 6. Root cause | e.g. troubleshooting matrix (TAB-06-03), 5-why | CAPA (FORM-09) |
| 7. Corrective action | Change WI, bath control, training, equipment | CAPA; effectiveness check |

> ⚡ **CAUTION — "Use as is" is not the shop's decision** for specification parts. The customer (and, for government contracts, the government representative where applicable) must approve any acceptance of nonconforming product [PRACTICE].

## 14.6 Certificates of Conformance and Records

**Certificate of Conformance (CoC)** — minimum content [PRACTICE — adapt to customer requirements]:

- customer, purchase order, part number and revision, quantity, lot number(s);
- specification, **revision** and class (e.g. "MIL-DTL-13924F Class 1");
- supplementary preservative (specification and grade);
- HE relief performed (yes/no; specification), if applicable;
- tests performed and results (or reference to the test report);
- statement of conformance, signature, date.

**Record retention:** keep travellers, bath logs, oven or furnace charts, test records, photographs, calibration records and CoCs for the period required by the contract or the quality system (often many years for defense and aerospace) [PRACTICE — confirm contract requirement].

**Qualification / first article package:** process parameters, bath analyses, all test results (including destructive), photos and approvals (4.11). Keep it as the reference for later process changes.

## Chapter 14 — Key Points

- Every result is OQE. Record clock times, because many requirements are time-based.
- A MIL lot is at most 8 h of continuous production; one failed sample rejects the lot.
- Oxalic acid test: 3 drops × 0.2 mL of 5 % oxalic acid, 30 s–8 min, rinse, compare. Only "good" passes.
- Smut: clean white cloth (MIL) or Whatman 40 (ISO); no reddish-brown or green.
- Salt spray: 96 h for Class 4 300-series, before preservative, in a B117 cabinet (5 % NaCl, 35 °C, pH 6.5–7.2, 1–2 mL/80 cm²/h).
- Sample sizes come from the customer, never invented.
- Nonconforming product: tag, contain, MRB, reprocess under control, CAPA. "Use as is" needs customer approval.

## Chapter 14 — Sources

- MIL-DTL-13924F (2023) §3.1–§3.12, §4.
- SAE AMS2485M; ISO 11408; DIN 50938 — as reported.
- ASTM B117 — CASRAI guide (Nov 2026); edition excerpts B117-03, -07, -18 (via Scribd/iTeh); Wikipedia "Salt spray test".
- ASTM F519; SAE AMS2759/9 (records).
- ASTM B935-20.
- PDREP Mandatory Process Review checklists, Addenda 1 and 2 (2016).
- Hubbard-Hall TDS and white paper; MIL-HDBK-205A.
