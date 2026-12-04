# Review Report v0.2 — Whole Book (Chapters 0–16, incl. 11A, 11B, 15.9)

**Date:** 2026-12-05. **Manuscript:** ~58,700 words (≈ 140–150 pages with tables and figures, before appendices).
**Builds on:** REVIEW_REPORT_v0.1 (Ch 0–13). This pass adds Part V (Ch 14–16), Chapter 11B, the Diphoterine policy and the Hebrew section 15.9, and re-checks the whole book.

**Method:**
1. Automated checks over all chapter files:
   - spelling (codespell);
   - every internal section reference (e.g. "(6.9)", "11B.7") resolved against actual headings;
   - FIG/TAB ID uniqueness and resolution;
   - repeated sentences;
   - leftover "will/to come" wording;
   - °F-first values;
   - bare "Chapter 11" references after the 11A/11B split;
   - FORM and Appendix references.
2. Cross-chapter consistency of key values: 39/36 HRC, 141–152 °C, 0.06 % chromic dip, 96 h, 8 h lot, 4 h water-break, 570/590 °C, 540/580 °C, 350–400 °C, 0.2 mL, 30 s–8 min, 10 s/15 min eyewash.
3. Author read-through of Ch 11B, 14, 15 (incl. 15.9) and 16.

**Limitation (unchanged):** this is a self-review. An independent reviewer and the practitioners remain the necessary next step.

**Census:**

| Item | Count |
|---|---|
| Source tags [PRACTICE] (unconfirmed general practice) | 126 |
| UNVERIFIED / to verify | 61 |
| Figures | 28 |
| Open questions | ≈ 75 |

---

## 1. Results of the Automated Checks

| Check | Result |
|---|---|
| Spelling | **No real errors.** Hits were proper names/terms only (Tru Temp, *Mater.*, bund, IST) |
| Internal section references | **All resolve.** The only "unresolved" hits are specification clause numbers (MIL §3.4.3, MIL-STD-171 codes 3.3.1) and plain numbers |
| FIG / TAB IDs | No duplicates. One reference (FIG-06-04) is the numbering *example* in Ch 0, by design |
| Repeated sentences | One — a bibliography line (Zhongcheng 2003) in Ch 2 and Ch 13; acceptable |
| Leftover future-tense wording | One — Ch 3 note "Chapter 11A will summarize … after a licensed copy". Correct as a pending action |
| °F-first values | None in body text (one hit is inside a spec quotation) |
| Bare "Chapter 11" references | Generic Class 5 references are fine. **Three in Ch 1 were gas-only — fixed** (now 11A/11B) |
| FORM / Appendix references | FORM-01…09 and Appendices A–G are referenced but **not yet written** (planned). The FORM numbering is now fixed in STRUCTURE.md so the appendices match the text |

## 2. Cross-Chapter Consistency of Key Values

| Value | Status |
|---|---|
| Stress-relief / HE thresholds (MIL ≥ 39 HRC; AMS ≥ 36 HRC; ISO Rm > 1000 MPa) | Consistent in Ch 1, 2, 3, 5, 9, 14 |
| Class 1 bath 141–152 °C (285–305 °F); supplier windows 141–146 °C | Consistent (Ch 1, 3, 6, 14) |
| Chromic dip 0.06 %, 66–88 °C, pH 2–3, ≥ 30 s, no rinse | Consistent (Ch 3, 8, 9) |
| Lot ≤ 8 h; water-break re-test after 4 h; any failure rejects the lot | Consistent (Ch 3, 5, 14) |
| 96 h salt spray Class 4 300-series, before preservative | Consistent (Ch 3, 8, 14) |
| Oxalic test: 3 drops × 0.2 mL, 5 %, 30 s – 8 min | **Inconsistency found.** MIL: 0.2 mL *per drop*. ISO 11408 is reported as "3 drops (≈ 0.2 mL)", which could mean 0.2 mL in total. **Flagged in Ch 3 and Ch 14; open question E39** |
| Steam window: envelope 300–600 °C; processing 430–590 °C (B935); 570 °C wüstite | Consistent (Ch 1, 2, 10) |
| Salt bath: TF1 ≈ 580 °C (≥ 540 °C); AB1 350–400 °C | Consistent (Ch 1, 11A table, 11B) |
| Ammonia limits (REL 25 ppm, IDLH 300 ppm, LEL 15 %) | Consistent (Ch 11A, 15) |
| Eyewash 10 s / 15 min / tepid 16–38 °C | Consistent (Ch 15, 16) |
| First aid for caustic splash | **Changed this pass:** Diphoterine® first, then rinse, then medical. Vinegar removed. Ch 15 tables, controls and key points updated; nothing elsewhere referred to vinegar |

## 3. Fixes Made in This Pass

| # | Location | Fix |
|---|---|---|
| 1 | Ch 1 §1.1, §1.4, §1.5 | Class 5 references now cover both gas (11A) and salt bath/QPQ (11B) |
| 2 | Ch 3 TAB (ISO 11408) and Ch 14 §14.3.4 | Oxalic drop-volume ambiguity flagged (E39) |
| 3 | Ch 0 §0.4 | Added missing abbreviations used in Part V: ANSI/ASQ, CAPA, CFR, IDLH, LEL/UEL, NIOSH/OSHA, PDREP, PEL/REL, TWA/STEL |
| 4 | Ch 15 | Diphoterine® policy (15.5.1); vinegar warning; emergency table and controls updated; Hebrew section 15.9 added (RTL) |
| 5 | STRUCTURE.md | Ch 15 outline updated (15.1–15.9); FORM-01…09 numbering fixed for the appendices |
| 6 | REVIEW_NOTES | Figure count corrected to 28 (was stated as "about 35") |

## 4. Deep-Read Findings — New Material

### Chapter 11B (salt bath / QPQ)
- **Strength:** the control variables (cyanate 35–38 %, CN⁻ ≤ 5 %, Fe ≤ 0.02 %, AB1 oxidation potential) give a newcomer a concrete picture of the process. The gas-vs-salt table supports a real decision.
- **Weakness:** relies on one licensor's slide deck plus encyclopaedic sources for QPQ times and oxide thickness. AMS2753D has not been read (E28). The crucible/equipment section is thin (E30).
- **Accuracy watch:** the "non-cyanide" title of AMS2753 vs a ≤ 5 % CN⁻ bath is correctly flagged, not resolved.

### Chapter 14 (QA)
- **Strength:** the step-by-step test procedures (especially oxalic and smut) track the MIL text closely. The time-stamp advice on the traveller is practical. The NCR flow is complete.
- **Weakness:** TAB-14-01 contains several "per supplier" limits that remain empty until supplier data arrive (C2). The DIN tests (14.3.8–9) are placeholders until the licensed DIN 50938 is read.
- **Accuracy watch:** sampling-plan names (Z1.4, ISO 2859-1) appear only as examples of what a customer might instruct — worded correctly, not as a recommendation.

### Chapter 15 (Safety) incl. 15.9
- **Strength:**
  - one master hazard inventory;
  - traceable exposure limits;
  - a segregation table that a newcomer can act on;
  - a clear Diphoterine policy;
  - the Hebrew Israeli overview with a 12-step pre-start checklist.
- **Weakness:**
  - Israeli exposure values, toxins-permit thresholds and wastewater limits are pointed to but not tabulated (E34, E38);
  - the cyanide row in TAB-15-02 is incomplete (E31).
- **Language:** 15.9 is the only Hebrew section in an English book, as requested. Mark it in the final layout with an RTL page style and a short English abstract for non-Hebrew readers [suggestion].

### Chapter 16 (Maintenance)
- **Strength:** the PM tables are usable as-is; the aqueous-bath calibration discipline is tied to the government checklist (SAT twice a month).
- **Weakness:** bath-life and desludge frequency for large tanks are still open (C2); AMS2750 applicability to aqueous tanks is unconfirmed (B6).

## 5. Remaining Open Items (Whole Book)

1. **Licensed standards** (AMS2485M, ISO 11408, DIN 50938, AMS2759/9 and /12C, AMS2753D, AMS2750, clean MIL-HDBK-205A): about 61 "to verify" points depend on them. **This is still the largest accuracy risk.**
2. **126 [PRACTICE] items** need practitioner confirmation in Phase 5.
3. **Duplication** (see v0.1 §2.1): MIL requirements are repeated in Ch 3/6/8/9/11A/14, and safety warnings in Ch 4/6/8/11A/15. Consolidate in Phase 5. Ch 15 is now the master for safety; Ch 3 and Ch 14 are the masters for requirements and tests.
4. **Appendices** (FORMs, calculations, checklists, glossary, standards list) are not yet written.
5. **Table IDs** (≈ 60 untagged tables) and 11A/11B section numbering — Phase 6.
6. **Figure coverage is uneven:** Ch 3, 8, 12, 15 and 16 have no figures. Ch 14 has one. See IMAGE_PLAN.md for proposed additions.
7. **Real-world gaps a first-time reader will feel:**
   - no bath titration method;
   - no worked example traveller;
   - no cost data;
   - no Israeli numerical limits.

## 6. Reader's View — New and Changed Chapters

**Chapter 11B — Salt-Bath Nitrocarburizing and QPQ.** A first-time reader finally understands what "Tenifer", "Melonite" and "QPQ" actually mean: dry parts preheated in air, a molten cyanate bath at about 580 °C, an oxidizing salt bath that both blackens and detoxifies, then polishing and re-oxidizing. The control variables become concrete, and the comparison with the gas route helps the reader choose. The lasting impression is of the hazards and the licensing. This is a process you buy into with a licensor, not one you improvise.

**Chapter 14 — Quality Assurance and Testing.** This chapter turns compliance from an abstract obligation into a daily routine. The reader learns to think in lots of at most 8 hours, to time-stamp every critical step, and to carry out the oxalic and smut tests exactly as the spec words them. Most importantly, they learn that one failed sample rejects the whole lot, and that sample sizes come from the customer, never from the shop. The feeling is "now I know how to prove it". The empty "per supplier" cells also show the reader what to demand from the chemistry supplier.

**Chapter 15 — Safety, Health and Environment.** The reader comes away with a sober, complete map of what can hurt people on this line: eruptions, caustic, Cr(VI), selenium, ammonia and cyanide. They also get the few rules that prevent most accidents: water only into a boiling bath, dry parts only into molten salt, acids kept away from nitrite, selenium and cyanide, and Diphoterine at every workstation. For an Israeli reader, the Hebrew section is the bridge from US reference numbers to local obligations. It lists:
- the safety management plan;
- the safety officer;
- monitoring under the 2011 regulations;
- the toxins permit;
- the business licence;
- the wastewater rules.

The 12-step checklist gives a clear starting point, together with honest notice that the numbers still have to be pulled from the regulations' schedules.

**Chapter 16 — Maintenance and Calibration.** Short and practical. The reader learns that a black oxide bath is kept safe and in control by unglamorous daily habits: mix before heating, skim, desludge with the heat off, log every addition. They also learn that auditors will ask for calibration and SAT records for the bath controllers, not just for furnaces. The newcomer finishes with a schedule they can pin on the wall and a clear link between maintenance records and lot acceptance.

**Book as a whole (after v0.2).** Read end to end, the handbook now takes a newcomer from "what is black oxide" through science, standards, line design, every process route, quality, safety, Israeli regulation and maintenance. The structure is sound and the compliance logic is consistent across chapters. The voice is honest about what is not yet known. What will most shape the final quality is not more writing: it is the licensed standards, practitioner confirmation of the [PRACTICE] items, real photographs for inspection references, and the appendices that turn the text into working forms.
