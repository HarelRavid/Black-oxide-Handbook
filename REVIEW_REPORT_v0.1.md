# Review Report — Draft v0.1, Chapters 0–13 (incl. 11A and 11B)

**Date:** 2026-12-05. **Scope:** all chapter files in `chapters/` (~50,000 words).
**Method:**
- Automated checks: spelling (codespell), figure/table ID uniqueness and references, cross-references, and counts of source tags and unverified items.
- A chapter-by-chapter author read-through for duplication, contradiction, inaccuracy and wording.

**Limitation:** this is a self-review by the author of the draft. For a defense/aerospace handbook, the review phase (Phase 5) should also include an independent reader and the practitioners listed in OPEN_QUESTIONS.md.

**Source-tag census:**

| Tag | Count |
|---|---|
| [SPEC] | 265 |
| [LIT] | 381 |
| [SUPPLIER] | 230 |
| [PRACTICE] | 86 |
| UNVERIFIED / to verify | 60 |

---

## Part 1 — Issues Found and Fixed in This Pass

| # | Type | Location | Issue | Fix |
|---|---|---|---|---|
| 1 | Inaccuracy (tag definition) | Ch 0 §0.3 | `[PRACTICE]` was defined as "confirmed by practitioners consulted", but no practitioner has been consulted yet (86 items) | Definition changed: general practice, **not yet confirmed** in v0.1 |
| 2 | Contradiction (suppliers) | Ch 2 §2.2 note; Ch 6 TAB-06-03 | Green colour: Du-Lite says the bath is too **hot**; Hubbard-Hall says too **cold** (≤ 135 °C). The text sided with one | Both shown, with a warning in the table; open question E32 |
| 3 | Contradiction (supplier documents) | Ch 4 §4.4.1 | Two Hubbard-Hall TDSs differ on immersion-heater material (mild or stainless vs mild only) | Both cited |
| 4 | Structure / misplaced text | Ch 3 §3.5 | Sub-sections numbered "3.5a/3.5b". The AMS2759/12C note had ended up under the steam heading | Renumbered 3.5.4 / 3.5.5; note moved back under 3.5.4; cross-reference fixed |
| 5 | Missing table ID | Ch 4 §4.2.1; Ch 6 §6.1.4 | The process-sequence table had no ID; Ch 6 pointed to "TAB in 4.2.1" | Named TAB-04-01; laboratory table renumbered TAB-04-02 |
| 6 | Duplication | Ch 2 §2.14.1 vs Ch 5 §5.2.1 / Ch 9 §9.5.1 | The HE-threshold table appeared in three chapters | Ch 2 table replaced by one sentence with cross-references |
| 7 | Outdated forward reference | Ch 2 §2.3 caution | "Chapter 10 will set …" — Chapter 10 now exists and uses ASTM B935-20 | Text updated with the B935 window |
| 8 | Vague / imprecise wording | Ch 2 §2.10.1 | "570–592 °C region where the iron phases change character" was not supported as written | Reworded to the two sourced boundaries (570 °C Fe–O; 592 °C ε in Lehrer) |
| 9 | Possible misreading of source | Ch 11A §11.12.2 | RX gas "LEL relates to 760 °C" — the source gives a temperature labelled LEL; the meaning is unclear | Reworded as reported; open question E33 |
| 10 | Stale data | Ch 1 TAB-01-01 | Bluing temperatures shown as [UNVERIFIED] although NBS LC630 (used in Ch 2/12) gives them; Class 5 row was gas-only | Row updated (NBS LC630); Class 5 row covers gas and salt bath, with AMS2759/12C and AMS2753D |
| 11 | Ambiguous wording | Ch 5 §5.4.4 | "50 % hydrochloric acid (20 °Bé) in water" could be read as 50 % HCl | Reworded: 50/50 mixture of 20 °Bé HCl and water (matches Ch 6.9) |
| 12 | Missing abbreviations | Ch 0 §0.4 | FNC, HV, MFC, RX/DX, XRD were used but not defined | Added |
| 13 | Scope statement | Ch 0 §0.1 | Did not mention the salt-bath/QPQ route added at Harel's request | Updated |
| 14 | Missing standard | Ch 3 §3.5.4, Ch 11A §11.2.2 | AMS2753D (salt-bath FNC) not listed | Added |

Spelling: codespell found **no real typos**. All its hits are proper names or technical terms (Tru Temp, *Mater.* Trans., "bund").

---

## Part 2 — Open Issues (Not Yet Fixed — for Phase 5/6)

### 2.1 Duplication (deliberate but heavy)

| Repeated content | Where | Recommendation |
|---|---|---|
| MIL-DTL-13924F requirements and tests | Ch 3 (§3.2, TAB-03-02, TAB-03-03); again in Ch 6, 8, 9, 11A §11.2.1 / §11.9.1 | Keep the full text only in Ch 3; in the process chapters use a short "applicable requirements" box with clause numbers |
| Water-addition / eruption warnings | Ch 4 §4.5, Ch 6 §6.2–6.3, Ch 8 §8.5 (and Ch 15 to come) | Keep one master WARNING in Ch 15; process chapters keep a short warning and cross-reference |
| Rinse rules | Ch 4 §4.7, Ch 6 §6.6.1, Ch 9 §9.2 | Ch 9 §9.2 is already a summary; trim Ch 6 §6.6.1 to process-specific points |
| Mid-temperature mechanism (patents) | Ch 2 §2.5 and Ch 7 §7.1.2 | Acceptable (science vs process view); shorten Ch 7 §7.1.2 to two sentences |
| Ammonia / gas hazards | Ch 11A §11.12 (and Ch 15 to come) | Move numbers to Ch 15; keep process-specific controls in 11A |

### 2.2 Contradictions remaining in the sources (shown, not resolved)

| Topic | Positions | Question |
|---|---|---|
| Black oxide tank material | Hubbard-Hall: never stainless. Du-Lite: stainless or plain steel | C7 |
| Rinse after cleaner | Du-Lite: warm ≈ 66 °C. Hubbard-Hall: cold | — |
| Wet vs dry parts into the bath | AMS2485: immersed wet. Altmayer: blow dry. MIL-HDBK-205A: wet OK, careful with tubes | E15 |
| Gas fire-tube heating | Du-Lite: never. Hubbard-Hall: enlarge flue area | — |
| Green colour cause | Du-Lite: too hot. Hubbard-Hall: too cold | E32 |
| Stress-relief threshold | MIL 39 HRC; AMS 36 HRC; ISO 1000 MPa | B4 |
| Steam upper limit | ASTM B935: 590 °C. Fe–O: wüstite above ≈ 570 °C | E22 |
| Mid-temperature thickness | Supplier page: 0.000020 in labelled "1 µm" (≈ 0.5 µm) | E18 |

### 2.3 Accuracy risks

- **Paid standards summarized "as reported"**: AMS2485M, ISO 11408, DIN 50938, AMS2759/9, /10, /12C, AMS2750, AMS2753D. About 60 places are marked to verify. **This is the largest accuracy risk in the book.**
- **Secondary sources used for some numbers** (Wikipedia for QPQ oxide thickness and AB1 time; forums for a bath formula; a trade article for the 25–50 % impact loss). All are tagged, but they should be replaced with primary sources before release.
- **MIL-HDBK-205A was read from an OCR copy.** Some values were garbled (e.g. Class 1 "265–290 °F"; the exhaust SI figure). Obtain a clean copy from ASSIST.
- **Supplier claims** (compliance, "no effluent treatment", 1,000 h salt spray) are tagged [SUPPLIER] and worded as claims. Keep it that way.

### 2.4 Wording and readability

1. **Tag density.** Some paragraphs carry three or four source tags per sentence (especially Ch 4 and Ch 6), which slows a first-time reader. Proposal for the final layout: keep tags, but set them in small grey type, and use superscript references for long chains.
2. **"As reported"** appears very often. Once the licensed standards are in hand, most occurrences will disappear.
3. **Section numbering in Chapter 11A** still uses "11.x" while the file is "11A". Decide on 11A.x / 11B.x numbering in Phase 6.
4. **Table IDs.** About 60 tables carry no TAB-ID (only 24 do). The convention in Ch 0 says every table has one. Assign them in Phase 6.
5. **Terminology.** "Black nitriding", "Class 5", "FNC + post-oxidation" and "oxi-nitrocarburizing" are all used. Define the hierarchy once (Ch 1.3/Ch 11A intro) and use "Class 5" consistently in compliance contexts.
6. **Long tables in prose chapters** (Ch 3, Ch 4) — consider moving the master matrices to an appendix with a summary in the chapter.
7. **Missing forms and figures referenced.** FORM-01/02/03, and Appendix B/C, are referenced but not yet written (Part V / appendices).

### 2.5 Gaps a first-time reader will notice

- No worked example yet: a complete traveller for one real-looking Class 1 part (from receipt to CoC). Recommend adding it as a case study at the end of Ch 6 or in Appendix A.
- Bath analysis (Ch 6.4.3) has no method yet. This is the most obvious practical hole for someone setting up a line.
- No costs or capital estimates (Ch 4). Asked as question C3.

---

## Part 3 — Reader's View: What Each Chapter Gives a First-Time Reader

**Chapter 0 — Front Matter.** A newcomer finishes these pages knowing how to *read* the book before learning anything about blackening. The order of authority (contract → drawing → spec → supplier → handbook) is the first professional reflex the book installs. The source tags make clear from the start that not every number has the same weight. The reader may find the tag system a little heavy at first, but should come away understanding that this handbook separates "what the spec demands" from "what a supplier says" from "what is still unconfirmed". That distinction is the backbone of compliance work.

**Chapter 1 — Introduction.** This is the chapter where the reader gets the "map". After it, a newcomer understands that black oxide is a thin conversion of the steel surface into magnetite, not a coating on top, and that on its own it protects poorly — the oil does most of the work. The comparison table shows that "blackening" covers a family of processes at very different temperatures and with different spec standing. The cold-black caution plants an early, important warning. The likely feeling is orientation and relief: the field is broad but has a clear structure. The selection tree also teaches a key habit: start from the drawing and the hardness, not from the chemistry.

**Chapter 2 — Science.** The densest chapter, and the one that turns rules into understanding. A first-time reader may find 2.10 (nitriding potentials, Lehrer diagram) demanding. They will come away with the key mental models:
- colour is chemistry: black is mixed Fe(II)/Fe(III) magnetite, red is over-oxidized Fe(III);
- the hot bath must boil because the magnetite reaction is too slow below about 100 °C, and the boiling point *is* the concentration;
- 570 °C is where steam chemistry changes;
- K_N controls the nitride layer;
- hydrogen embrittlement and caustic embrittlement are two different dangers with different cures.

The 2.4.4 table, which turns the science into line rules, is likely to be the "aha" moment of the chapter.

**Chapter 3 — Standards.** For someone with no compliance background, this chapter changes the perspective from "how do I make it black" to "how do I prove it is right". The reader learns to read a specification's anatomy, and learns the uncomfortable facts:
- the military spec leaves sample sizes to the buyer;
- the specs disagree on hardness thresholds and on what "boiling" means;
- some commonly cited standards (ASTM D769) are simply wrong for this purpose.

The two master matrices will feel heavy on first reading, but they become the reference the reader returns to. The contract-review checklist gives a concrete first task. The likely feeling is sobering but empowering: compliance is manageable if you ask the right questions before the first lot.

**Chapter 4 — Facility and Line Design.** This is where the reader starts to "see" the line: tanks in a row, a short distance from the black tank to the rinse, a water pipe on the back wall, hoods venting outdoors, a bund around everything. After reading, a newcomer can sketch a credible layout and list the equipment to buy, including the laboratory items the specs require. The chapter also teaches that equipment details are safety and quality decisions — the water-feed interlock, mixed metals in the bath. The honest display of supplier disagreements (tank material) may surprise a newcomer. It teaches the right lesson: decide with your chemistry supplier, in writing.

**Chapter 5 — Pre-treatment.** The reader learns that most defects are made before the part reaches the black tank. After this chapter they know what to check at receipt (hardness, assemblies with aluminium or solder, castings with high silicon), why stress relief must come before cleaning, how to clean in the right order, why pickling is a hydrogen trade-off, and how to run a water-break test and why the 4-hour limit exists. The feeling is practical and checklist-driven. The newcomer gets a routine that can be followed from day one, plus an honest note that masking for hot caustic still needs expert input.

**Chapter 6 — Hot Alkaline Black Oxide (Class 1).** The heart of the book and the most "hands-on" chapter. A first-time reader learns:
- how to make up a bath without an eruption;
- the central habit, "set the heat, don't chase the temperature";
- what a true rolling boil looks like;
- when to add water and when to add salt;
- why fast transfer to the rinse prevents red finishes.

The troubleshooting matrix turns colours and symptoms into causes and actions. After reading, the newcomer should feel ready to stand beside an experienced operator and understand what they are doing and why. The open gap in bath analysis (no published titration method) will be noticed. That is useful, because it tells the reader exactly what to ask the chemistry supplier for.

**Chapter 7 — Mid-Temperature Black Oxide.** Short, and deliberately careful. The reader learns that lower-temperature systems exist and look safer and simpler, but that their science below 100 °C is not fully explained. The most important insight is a compliance one: the military spec still says "boiling", while the latest aerospace spec no longer does. The likely feeling is healthy scepticism toward attractive supplier claims, and an understanding that switching processes on a military job is the customer's decision, documented in writing.

**Chapter 8 — Stainless Steel.** The reader learns why stainless resists blackening (its passive film), and how the three stainless classes differ in chemistry, temperature and hazard. They see that Classes 2 and 3 carry hexavalent chromium and a mandatory chromic dip, while Class 4 can be chrome-free but must pass 96 h of salt spray on 300-series. A surprising insight for many newcomers: stainless black can slightly *reduce* corrosion resistance and can flake at sharp bends if over-processed. The Class 3 warnings (molten dichromate erupting through its crust) make clear why it is covered only at overview level.

**Chapter 9 — Post-Treatment.** This chapter fixes the order of the last steps in the reader's mind: rinse → seal → test → bake → oil. It also exposes a trap a newcomer could easily fall into: a hardened part cannot go wet into the oil, because the HE bake must come first. The reader learns that the preservative is part of the finish, what the MIL-PRF-16173 grades mean, and why un-oiled parts must not go into storage. The likely feeling is that a few unglamorous steps at the end decide whether a good coating survives in service.

**Chapter 10 — Steam Blackening.** A clean, self-contained chapter that gives the reader a second, very different blackening route: a furnace, superheated steam, nitrogen purges and hydrogen. The key insights:
- there is a recognised guide (ASTM B935-20);
- parts must be above 100 °C before steam enters, and air must be gone before 430 °C;
- the reaction is self-limiting and seals pores in sintered parts.

A newcomer comes away understanding why steam blackening is the standard finish for powder-metallurgy parts and what can go wrong (rust, red spots, brittleness in thin walls).

**Chapter 11A — Gas Nitrocarburizing + Post-Oxidation (Class 5).** This is the chapter where the reader steps from finishing into heat treating. The most important lesson comes first: MIL-DTL-13924F Class 5 only checks how the part looks and how it passes the oxalic test. Everything that makes the layer useful — thickness, porosity, hardness — must come from a heat-treat spec and the drawing. The reader then gets a realistic picture of a gas FNC line:
- furnace types;
- gas systems;
- H₂ analyzers and K_N control;
- effluent burners;
- AMS2750 pyrometry;
- ammonia safety.

The feeling may be "this is a different league", and that is accurate. The chapter gives enough to plan, specify and audit such a line, and is clear that recipes come from specs, suppliers and qualification, not from the book.

**Chapter 11B — Salt-Bath Nitrocarburizing and QPQ.** The reader finally understands what "Tenifer", "Melonite" and "QPQ" actually are:
- dry parts preheated in air;
- a molten cyanate bath at about 580 °C;
- an oxidizing salt bath at 350–400 °C that both blackens the part and destroys cyanide carry-over;
- polishing and re-oxidizing for QPQ.

The control variables (cyanate, cyanide, iron, oxidation potential) become concrete, and the comparison with the gas route helps the reader choose. The strongest impression will be of the hazards and the licensing: this is a process you buy into with a licensor, not one you improvise.

**Chapter 12 — Traditional Bluing.** A short, almost historical chapter, but useful. The reader learns how rust bluing slowly builds a durable black through repeated rust–boil–card cycles, why it is still chosen for soldered firearms, how heat-bluing colours are interference colours, and how nitre bluing works. The practical takeaway is clear: none of these meet the military or aerospace specs, and several historical formulas are toxic. The newcomer finishes with respect for the craft and a firm boundary around it.

**Chapter 13 — Cold Blackening.** The shortest chapter, with one message the reader will not forget: cold black is a copper-selenide deposit, not black oxide. It rubs off with an eraser, needs a topcoat, does not meet the specs, and must never be supplied against a "black oxide" order. The selenium and hydrogen-selenide hazards add a safety reason to keep it away from acids. The likely feeling is clarity: the reader now knows exactly when cold black is acceptable (tooling, approved touch-up) and when it is a nonconformance.

---

## Part 4 — Recommended Next Steps

1. Harel / practitioners: review Ch 6 + Ch 4 first, then Ch 3 and 11A/11B (see REVIEW_NOTES_Part_I-IV.md for per-chapter questions).
2. Obtain licensed copies of AMS2485M, ISO 11408, DIN 50938, AMS2759/9 and /12C, AMS2753D and AMS2750 (current revision), plus a clean MIL-HDBK-205A. Then replace every "as reported" and "to verify".
3. Write Part V (Ch 14–16) and the appendices (forms, calculations, checklists, glossary).
4. Phase 5 consolidation: trim the duplications in 2.1; Phase 6: table IDs, 11A/11B numbering, tag typography.
