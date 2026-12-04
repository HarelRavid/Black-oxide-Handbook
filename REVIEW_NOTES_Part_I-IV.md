# Review Notes — Parts I–IV (Chapters 0–13), Draft v0.1

Prepared for Harel's concentrated review. For each chapter: what it contains, the points most worth reviewing in depth, and the open questions (OPEN_QUESTIONS.md) that block a final version.

**Status:** all 14 files drafted (~47,000 words ≈ 105–115 pages with tables and figures; Part V and the appendices are still to be written).

**Cross-cutting items to review first:**

1. **Source hierarchy.** MIL-DTL-13924F is read from the primary PDF. AMS2485M, ISO 11408, DIN 50938, AMS2759/x and AMS2750 are only summarized "as reported" — no licensed copies yet. Every clause tagged *(to verify)* depends on getting them.
2. **Supplier conflicts are shown, not resolved.** The main ones are:
   - tank material (Hubbard-Hall "never stainless" vs Du-Lite "either");
   - rinse temperature after the cleaner (warm vs cold);
   - wet vs dry parts entering the bath;
   - gas immersion-tube heating.
3. **Figure placeholders.** About 35 figures, each with an AI prompt, are numbered FIG-CC-NN. Phase 7 will generate them.
4. **Units.** °C throughout; the original °F is kept only where a spec or supplier states °F.

---

## Ch 0 — Front Matter
**Content:** purpose; order of authority; conventions (source tags, call-out boxes, numbering, units); abbreviations.
**Review in depth:**
- Is the order of authority (contract → drawing → spec → supplier → handbook) right for your customers?
- Is the source-tag system usable for the target reader, or too heavy?

## Ch 1 — Introduction
**Content:** what black oxide is and is not; history (dated items only); family comparison table TAB-01-01; applications; selection decision tree; boundary processes.
**Review in depth:**
- TAB-01-01 values — especially the thickness column (several entries are [UNVERIFIED], see E2).
- The selection guide in 1.5: is the question order how practitioners actually decide?
**Blocking questions:** E1, E2, E4.

## Ch 2 — Science
**Content:** redox basics; iron oxides; Fe–O system (570 °C); hot-bath mechanism (Schikorr) and the classic ferrite scheme; mid-temperature gap; stainless; cold Cu–Se; steam; interference colours; rust and nitre bluing; nitrocarburizing (K_N, Lehrer, compound layer, porosity, post-oxidation); structure; corrosion; substrate; HE vs caustic embrittlement.
**Review in depth:**
- Equations (2.4)–(2.6), the ferrite scheme — marked UNVERIFIED, primary source needed (E6).
- The 2.4.4 table that converts the science into line rules — practitioners should confirm each line.
- The caustic- vs hydrogen-embrittlement distinction in 2.14 — confirm with a metallurgist.
**Blocking questions:** E6, E7, E8, E9, E10, E12, C4, C6.

## Ch 3 — Standards
**Content:** how to read a spec; MIL-DTL-13924F clause by clause; AMS2485M; ISO 11408; DIN 50938; supporting standards (B117, F519, AMS2759/9, MIL-PRF-16173, MIL-STD-171F); Class 5 heat-treat specs; ASTM B935 for steam; mis-cited standards and 13924F editorial issues; **master requirements matrix (TAB-03-02)**; **master test matrix (TAB-03-03)**; contract review checklist (TAB-03-04); Nadcap; PDREP/DCMA; Israeli context.
**Review in depth:**
- TAB-03-02 and TAB-03-03 — the core compliance tables. Every "[to verify]" cell needs a licensed spec.
- The PDREP checklist excerpt: SAT twice a month on bath controllers. Is this what your customers' quality reps actually check?
- The 3.10.3 Israeli context: are there IDF, IMI, Elbit or Rafael process specs that should be added?
**Blocking questions:** B2–B12, E5.

## Ch 4 — Facility and Line Design
**Content:** design basis; layout and sequence; tanks (size, freeboard, load density, material conflict); heating (methods, heat-load equations); water feed and automatic boiling-point control; temperature measurement; exhaust; rinse design; fixtures; drying, oiling, HE oven; utilities; lab and test equipment (TAB-04-01); commissioning and qualification.
**Review in depth:**
- **4.3.2 tank material conflict** — practitioner decision needed (C7).
- **4.5.2 water-feed interlock logic** (C8) — safety-critical.
- 4.4.2 heat-load method — needs real data (C3). Martech gives 0.084 kW/L (0.317 kW/gal) for a 2 h electric heat-up; it could be added as an example.
- The MIL-HDBK-205A exhaust rate — its SI conversion looks like an OCR error (C9).
**Blocking questions:** C1, C3, C7, C8, C9, C10, E14.

## Ch 5 — Pre-treatment
**Content:** incoming inspection (TAB-05-01); stress relief (MIL 39 HRC vs AMS 36 HRC); cleaning methods (TAB-05-02); pickling, blasting, stripping; water-break test; activation; masking; records.
**Review in depth:**
- 5.2.3 rule 1, "apply the more stringent condition when both specs apply". This is a [PRACTICE] position — confirm with customers.
- 5.7 masking — no source; needs practitioner input (E13).
**Blocking questions:** B4, E13.

## Ch 6 — Hot Alkaline Black Oxide (Class 1) — core chapter
**Content:** parameters and supplier windows (TAB-06-01); bath composition examples; make-up step by step (three sources compared); break-in; cold start; boiling-point control; loading; single vs two-bath (TAB-06-02); end of day; replenishment and analysis; bath life; sludge/scum; rinsing, sealing, HE bake; difficult materials; troubleshooting matrix (TAB-06-03, about 22 rows); stripping and reprocessing.
**Review in depth (highest priority in the book):**
- **6.2 make-up and 6.3 operation** — walk through them with an experienced black-oxide operator.
- **6.4.3 bath analysis** — no titration method found; supplier methods and limits needed (C2).
- **TAB-06-02** — some second-bath temperatures (154–157 °C) exceed MIL Table I guidance.
- **TAB-06-03** — validate each row with practitioners.
- 6.3.3 wet vs dry parts at entry (E15); immersion timing convention (E16); reprocess limits (E17).
**Blocking questions:** C1 (partly answered), C2, E15, E16, E17.

## Ch 7 — Mid-Temperature
**Content:** supplier statements (TAB-07-01); patent mechanism (hybrid coating); line differences; **compliance position** (MIL "boiling" vs AMS2485M).
**Review in depth:**
- 7.3, the compliance position. Is it acceptable to your customers to treat a 93–99 °C bath as non-compliant with 13924F Class 1 unless they accept it in writing?
- The chapter rests on one supplier's literature. The operating instructions and SDS are needed (E19).
**Blocking questions:** B3, C6, E18, E19.

## Ch 8 — Stainless (Classes 2, 3, 4)
**Content:** class selection (TAB-08-01); activation; Class 2; Class 3 overview with MIL-HDBK-205A warnings; Class 4 with supplier data (TAB-08-02); chromic dip; chrome-free alternatives; 96 h salt spray; troubleshooting.
**Review in depth:**
- Class 2 operating data — no source found (E20).
- Whether your customers accept chrome-free dips on Classes 2/3.
- The Martech text's 285 °F inconsistency (E21).
**Blocking questions:** E20, E21.

## Ch 9 — Post-Treatment
**Content:** fixed sequence (rinse → seal/dip → test → HE bake → preservative); the wet-to-oil conflict for hardened parts; sealers; drying; HE relief (AMS2759/9, historical values); MIL-PRF-16173 grades (TAB-09-01); film weight; handling, storage, packaging.
**Review in depth:**
- 9.1 caution: hardened parts cannot go wet into the oil. Confirm that this matches practice.
- Grade 3 vs Grade 4 preservative practice (B8); MIL-STD-171 film weight (B9); AMS2759/9 time-to-bake limit (E14).
**Blocking questions:** B8, B9, E14.

## Ch 10 — Steam Blackening
**Content:** ASTM B935-20 as the governing guide; process window (TAB-10-01, reconciled with your 300–600 °C envelope); furnace (TAB-10-02); batch cycle step by step; continuous furnaces; properties; QC; troubleshooting; hydrogen safety.
**Review in depth:**
- The 570 °C wüstite boundary vs B935's 590 °C upper limit (E22).
- Whether steam blackening is used in your customer base on wrought (non-P/M) parts — the sources focus on P/M.
**Blocking questions:** E11, E22, E23.

## Ch 11 — Gas Nitrocarburizing + Post-Oxidation (Class 5) — in-depth chapter
**Content:** definition and comparison with Class 1 (TAB-11-01); compliance map (what 13924F does and does not cover); materials and tempering limits; furnace types (TAB-11-02); atmospheres (TAB-11-03); gas train; K_N and K_C control instruments; exhaust and burn-off; washing and fixtures; process cycle (TAB-11-04); recipe content; operation and AMS2750 pyrometry; post-treatment; quality (13924F tests + metallography, microhardness, coupons); salt-bath and plasma comparison (TAB-11-05); troubleshooting; ammonia and gas safety.
**Review in depth:**
- **11.2.2: Class 5 layer requirements must come from the drawing or a heat-treat spec.** Ask what your customers actually call out.
- **11.6: no production recipe is published.** Confirm this is the right approach; the licensed AMS2759/12C is needed (E27).
- 11.8: the HE bake after a 540–590 °C process (E24).
- 11.11 troubleshooting is thin; practitioner input needed (E25).
- Whether to extend salt-bath QPQ from comparison level to full depth.
**Blocking questions:** B12, E8, E9, E24, E25, E26, E27.

## Ch 12 — Traditional Bluing (overview)
**Content:** rust bluing (process table); nitre bluing (NBS LC630 baths, overview only); heat bluing (colour sequence, tempering warning); acceptability vs specs; warning on historical toxic formulations.
**Review in depth:**
- The level of detail is right for "overview"?
- The source base is weak (C5). Do you know a gunsmith or restorer who could review it?
**Blocking questions:** C5, E1.

## Ch 13 — Cold Blackening
**Content:** compliance notice; chemistry and products; procedure; performance limits; touch-up rules; selenium safety (NIOSH limits, H₂Se).
**Review in depth:**
- 13.5 touch-up policy — confirm with your customers' quality requirements.
**Blocking questions:** C4.

---

## Suggested review order

1. Ch 6 (core process) together with Ch 4 (line) — with a black-oxide practitioner.
2. Ch 3 (compliance matrices) — with a quality engineer who knows your primes.
3. Ch 11 (Class 5) — with a heat-treat / nitriding practitioner.
4. Ch 2 (science) — with a metallurgist or chemist.
5. Others.
