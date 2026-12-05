# Review Disposition Log — External Reviews of v0.2

**Date:** 2026-12-05. **Baseline:** commit `74ec6c9` — the same SHA the independent review examined, so no fix had been made after that review. **Result:** draft v0.3.

**Reviews handled:**
- **R1 — Independent review (Hebrew), "ביקורת עצמאית והשוואתית", Review 1.0**: F01–F34.
- **R2 — GPT/Gemini "Engineering & Editorial Review Brief"**: sections 1–5.

**Dispositions:**
- **A** = accepted and fixed.
- **M** = accepted with modification (reason given).
- **R** = rejected, with evidence.
- **N** = needs source or specialist; open question raised.
- **D** = deferred to a later phase.

A comment counts as closed only where every instance was changed: text, tables, figure descriptions, prompts and forms. A comment that needs human authority (medical, safety, metallurgical, contractual) stays **N** even after the text was fixed.

**Spot-checks before acting.** Several R1 claims were re-checked against primary sources rather than taken on trust:

| Claim | Source checked | Result |
|---|---|---|
| Phase sequences and Lehrer applicability | Somers, DTU, pp. 1–4 | Confirmed |
| Oxalic test wording (§4.4.2) and HE sequence (§3.10) | MIL-DTL-13924F | Confirmed |
| TRU TEMP 2nd Gen control method | Birchwood instructions, 01/2023 | Confirmed |
| B117-26a status | ASTM store edition page | Active; updated 22 Sep 2026 — confirmed |
| DIN 50938:2025-06 scope | DIN Media | Fasteners and semi-finished products excluded — confirmed |
| ISO 11408 reconfirmation on 9 Sep 2026 | ISO page | **Not confirmed**: the page read "last reviewed and confirmed in 2021". Recorded as a conflict |

## Part 1 — Independent review (R1)

### P0 — release blockers

| ID | Disposition | What changed | Files | Residual |
|---|---|---|---|---|
| F01 | A | Status banner "study and engineering-planning draft, not an approved work instruction" added to the README, to the top of Ch 0 and to every operational chapter (Ch 4–16). Learning objectives reworded from "operate" to "understand, plan, brief". New §0.1.1 sets out three layers: handbook / site documents / evidence | README, Ch 0, Ch 4–16 | Release gates (R1 §9) not met; stated as such |
| F02 | M | 15.5.1 rewritten around four principles: **never delay decontamination**; rinse and remove clothing; call medical help in parallel; no acid neutralizers. Diphoterine® is kept as **the project owner's preferred product**, used first only where it is within reach and the medically approved site procedure provides for it. Superiority claims and Wikipedia/manufacturer-based evidence statements removed. The emergency table, key points and the Hebrew checklist (15.9.7) are aligned. *Modification:* the owner's preference for Diphoterine (and "no vinegar") is retained, not removed | Ch 15 | **N — E40**: occupational-physician approval |
| F03 | A | TAB-15-03 now reads goggles **and** face shield for hot-black operation. Rule added: a face shield goes **over** primary eye protection. Acid, molten-salt, furnace and salt-bath rows corrected. Figure prompts in Ch 4 and Ch 6, and the Ch 8 and 11B text, aligned | Ch 15, 4, 6, 8, 11B | Safety-officer sign-off |
| F04 | A | One **master sequence** (TAB-04-01) with Branch A (< 39 HRC) and Branch B (≥ 39 HRC: dry → sample → bake → preservative), a sampling point and the surface state at each step. Sealer and preservative separated. FIG-04-01, FIG-04-02 and FIG-09-01 are redrawn from it; §9.1, §14.3.7 and FORM-07 reference it. No oiled or sealed part goes into an HE oven without sealer-manufacturer confirmation | Ch 4, 9, 14; App. A | **N — E41**: sealer position relative to the bake (not stated by MIL-DTL-13924F) |
| F05 | A | §6.2–6.3 retitled as **source comparisons**, with a SAFETY GATE ("a comparison, not a procedure"). New **TAB-06-04 — process states** (make-up, heat-up, production, hot-not-boiling, idle, abnormal) records what each source says. FIG-06-01 reduced to the principles common to all sources. The invented "interlock" wording was removed from Ch 4 and Ch 15: the control design belongs to the equipment and chemistry suppliers | Ch 4, 6, 15 | **N — E43** |
| F06 | A | 15.7 replaced with a SAFETY GATE and **TAB-15-04 waste-stream planning matrix** (stream, concern, segregation, information needed, who decides). Generic dilution and neutralization instructions removed; MIL-HDBK-205A is cited as history only. Planning-only gates added to Ch 11B (salt bath) and Ch 8 (Classes 2–3, chromic dip). Cyanide row tied to E31 | Ch 15, 11B, 8 | E31, E34 (Israeli limits) |

### P1 — substantive

| ID | Disposition | What changed | Files | Residual |
|---|---|---|---|---|
| F07 | A | Wüstite: ideal FeO = Fe(II); real Fe₁₋ₓO contains Fe(II) + some Fe(III), with no fixed percentage. The FIG-02-01 prompt was corrected | Ch 2 | — |
| F08 | A | §2.10.4 split into nitriding of pure Fe (γ′ first, then ε) and nitrocarburizing of pure Fe (cementite first, γ′ suppressed, ε later). Notes added on alloy-steel dependence and on K_N **and** K_C. FIG-02-06 no longer draws a phase order | Ch 2 | E45 metallurgist |
| F09 | A | The Lehrer diagram is labelled Fe–N, pure iron. 592 °C is explained in context; "ε only below 592 °C" was removed. An applicability paragraph covers Fe–N–C and alloys. FIG-02-05 is to be redrawn from published data and is held pending approval. Ch 11A "ferritic" redefined (core vs surface); 760 °C is attributed as a supplier's round figure, not replaced by another number | Ch 2, 11A, IMAGE_PLAN | **N — E45** |
| F10 | A | "Black means magnetite" replaced: colour is a diagnostic clue, not an identification, and other black finishes are named. XRD only where justified. Defect atlas captions now say "possible causes" | Ch 2, 6 | — |
| F11 | A | Sulfamic acid identified as inorganic (NH₂SO₃H), citing IUPAC and PubChem. The selenium/H₂Se generalization is flagged for SDS check, with no reduction in controls | Ch 13 | E46 |
| F12 | A | Boiling point described as an operational indicator for one chemistry that tracks total concentration only, with no separation of components and pressure-dependent. Water vs salt additions distinguished. Analysis still required. FIG-06-02 has no numeric axes | Ch 2, 4, 6 | — |
| F13 | A | Eq. 4.3 written with units and /3600; installed rating distinguished from heat delivered; illustrative check (≈ 3.2 kW, load term only) labelled "not a line design"; warning not to use water's c_p | Ch 4 | C3 |
| F14 | A | Four quantities defined: thickness, mass/area, metal consumed, dimensional change. "No appreciable" stated as guidance, not zero. Thickness-gauge statement reworded around demonstrated capability; mass is not substituted for thickness without customer agreement; before/after dimensional check | Ch 1, 2, 3, 14 | — |
| F15 | A | Second axis, **verification status** (text-verified / metadata only / secondary / conflict), defined in Ch 0 and applied where it matters (Ch 3, 9, 14, 16). Unmarked paid standards default to "secondary" | Ch 0 and others | Full sentence-level application in Phase 5 |
| F16 | M | **SOURCES.md** register created (standards, supplier documents, literature, checklists, with ID, revision, status and access). Supplier material retagged `[SUPPLIER]` (TF-GR slides, Härtecenter, Surface Combustion, UPC/Nitrex, HEF Durferrit, Prevor, CLIN trade article). *Modification:* claim-level linking is not done yet; the register is source-level | SOURCES.md, Ch 11A, 11B, 15, 16, 1 | E44 (TF-GR owner/pages) |
| F17 | M | B935-20(2024), B117-26a (with "latest published ≠ invoked"), DIN 2025 scope and MIL-HDBK-205A status recorded with check dates. *Modification:* the ISO 11408 date of 9 Sep 2026 could not be confirmed (ISO page reads 2021) and is recorded as a **conflict** | Ch 3, 10, 14, SOURCES | — |
| F18 | A | DIN 50938:2025-06 exclusions (fasteners, semi-finished products, room-temperature) added. 2016 content explicitly not treated as 2025 | Ch 3 | B10 |
| F19 | A | MIL-HDBK-205A Inactive status (2013) and validation (2023) noted in Ch 0 and Ch 3; its safety, waste and equipment guidance is not presented as current authority | Ch 0, 3, 15 | — |
| F20 | A | Fixed order of authority replaced by §0.2.1 *When documents disagree* (situation → action; stop on conflict). The Ch 5 "more stringent condition" rule removed | Ch 0, 5 | B4 |
| F21 | A | Oxalic test: MIL wording quoted exactly (text-verified); unresolved points listed (reagent basis, hydrate, drop volume per ISO); MIL and ISO not averaged; SAFETY GATE: not a WI until E39 closes. FIG-14-01 AI "photo" prompt removed; real photos only | Ch 14, IMAGE_PLAN | **N — E39** |
| F22 | A | Salt-spray table marked secondary; pH measurement temperature marked unconfirmed; SAFETY GATE requires a checklist built from a licensed copy of the invoked edition | Ch 14 | **N — E42** |
| F23 | A | Calibration / verification / SAT / TUS distinguished. PDREP "twice a month" marked as a checklist question of unconfirmed applicability. The "±X or ±Y %" rule deferred to licensed AMS2750. Boiling-water check is a verification, not a calibration | Ch 4, 16 | **N — E48** |
| F24 | A | Cr(VI) monitoring: at least every 6 months at or above the action level; **at least every 3 months above the PEL** [1910.1026(d)(2)(iii)–(iv)]. Marked US reference only | Ch 15 | E34 |
| F25 | A | TAB-16-01 now has an applicability column (B / M / All). Boiling tasks do not apply to mid-temperature. TRU TEMP 2nd Gen instructions (01/2023) summarized in Ch 7, including what they leave out | Ch 16, 7 | E47 |
| F26 | A | Three temperatures separated: reported family envelope 480–630 °C (background), licensor working value ≈ 580 °C and not below 540 °C, and the qualified window (site). No intermediate value chosen | Ch 11B | **N — E44** |
| F27 | A | Containment rebuilt on the **suspect period** from the last control proven good, by failure type, including shipped lots. Resumption criteria given; "calibrate and carry on" rejected. FORM-06 and FORM-08 carry the fields | Ch 14; App. A | — |
| F28 | A | **Appendix A forms** FORM-01…09 delivered as blank templates with no acceptance values, plus an end-to-end example (synthetic data, labelled) from contract review to NCR and recall | appendices/A_forms.md | Other appendices D |
| F29 | A | AI prompts for FIG-06-03 and FIG-14-01 removed (real photographs only). IMAGE_PLAN synced: rule "no figure before its claim is closed", explanatory vs evidence types, sidecar records claims and status | Ch 6, 14, IMAGE_PLAN | — |

### P2 — improvements

| ID | Disposition | Notes |
|---|---|---|
| F30 | M / D | Reading routes and a Hebrew–English term table added (Ch 0 §0.5). Learning objectives and comprehension questions per chapter are **deferred** to the proofreading phase, to avoid adding volume before the content is closed |
| F31 | M / D | One illustrative heat-load check (Ch 4) and one end-to-end batch example (App. A §A.10) added. The other two worked examples (missing heat-treat information; failed batch after a bath change) are **deferred** to Appendix B |
| F32 | A | Process-family map with mechanisms (Ch 0 §0.5). Explicit note that "nitrate" refers to the bath oxidizer, not to nitriding. Plasma nitriding and low-temperature stainless processes declared out of scope. A subtitle change is left to the owner |
| F33 | A | Ch 1 note: the figures do not rank processes; "not comparable" where conditions are missing; no conversion from salt spray to service life. The Ch 11B gas-vs-salt table is marked not comparable |
| F34 | M | The nitre-bluing °C/°F mismatch is flagged and **not** corrected by conversion (E49). The Ch 14 training cross-reference was corrected (15.5 → 15.6). An automated semantic build check is **deferred** to Phase 5 |

## Part 2 — GPT/Gemini brief (R2)

| Item | Disposition | Reason / evidence |
|---|---|---|
| 1.1 Process windows "Fe₃O₄ ~0.5–2.5 µm" consistent everywhere | M | Consistency checked. The brief's own range was not adopted: the sourced figure is 0.4–2.4 µm [SUPPLIER: Hubbard-Hall], and no specification sets a thickness (Ch 2 §2.11) |
| 1.2 MIL classes mapped to alloys; AMS2485M Type I/II | **R** | MIL-DTL-13924F classes are defined by **process**: 1 boiling alkaline, chrome-free; 2 alkaline-chromate; 3 fused salt; 4 proprietary alkaline; 5 black nitriding. Alloy guidance is in §6.3.2 (text-verified). The brief's mapping (Class 2 = 300-series, etc.) does not match the text. The AMS2485M summaries reviewed show **no Types**. The handbook mapping is unchanged and consistent |
| 1.3 Cold blackening flagged as non-spec | A (already) | Ch 1 caution, Ch 0 §0.5, Ch 13 and TAB-01-01 all state it. No further insertions, to avoid repetition |
| 1.4 HE thresholds ">38–40 HRC / >1,240 MPa"; "≤1–4 h after pickling" | **R** | MIL-DTL-13924F: ≥ 39 HRC (§3.10, text-verified). AMS2485M: 36 HRC with conditions (as reported). The 4 h in MIL is the window from water-break to coating (§4.4.5), **not** a post-pickling limit. Bake start limits come from the invoked bake spec (AMS2759/9). The values were checked and are consistent across Ch 3, 5, 9 and 14 |
| 2.1 SAFETY GATE boxes | M | SAFETY GATE convention defined (Ch 0) and boxes added where content stops being usable on its own (Ch 6, 8, 11B, 14, 15, 16). Content is sourced. Rejected parts: "135–146 °C at 60–70 % caustic" (not in the sources; MIL Table I gives 141–152 °C and suppliers state their own windows); "metered **subsurface** addition" — contradicts Hubbard-Hall ("DO NOT INTRODUCE WATER BELOW THE SURFACE OF THE SOLUTION") and MIL-HDBK-205A §5.2.2 (back-wall diffuser, film down the wall); "scrubber verification" — not a source requirement, so exhaust is per Ch 4.6 |
| 2.2 "Quick-Start Operational Baseline" per chapter | M | Not adopted as an operating recipe: it would combine supplier instructions into one procedure, which R1 F05 identifies as a safety problem. Adopted as **reading routes** (Ch 0 §0.5) and the existing exceptions sections (e.g., Ch 6 §6.7, TAB-06-02) |
| 2.3 "~80 % of failures originate upstream" | **R** | No source found. Ch 5 already states the sourced pre-treatment requirements (water-break, 4 h window, pickling limits per supplier) |
| 3 Appendix A — boiling point vs concentration table + formulas | **R / N** | No supplier data exists in the sources, and the boiling curve is product- and age-specific (F12). A table would be invented. Raised as **E50**; Appendix B will hold the method once supplier data is obtained |
| 3 Appendix B — materials matrix, watt-density limits | D | Tank-material conflicts (stainless vs mild steel) are documented in Ch 4.3.2 with named sources. Watt-density for hot black is not in the sources (mid-temp: 200 W/US gal, Birchwood). Matrix deferred; heat data under C3 |
| 3 Appendix C — troubleshooting incl. "green/yellow = Ni/Cr contamination" | M / **R** | A consolidated matrix is deferred. The Ni/Cr attribution is **rejected**: the sources attribute green to temperature (Hubbard-Hall "too cold", Du-Lite "too hot" — open E32) |
| 3 Appendix D — forms; "crockmeter" wipe test | A / **R** | Forms delivered as Appendix A (the numbering of STRUCTURE.md is kept). Crockmeter rejected: MIL §4.4.1 specifies a clean white cloth and ISO 11408 Whatman No. 40 |
| 3 Appendix E — crosswalk + bilingual glossary | M | A crosswalk already exists in Ch 3. Hebrew–English term table added (Ch 0 §0.5). Full glossary (Appendix D in STRUCTURE.md) is deferred |
| 4.1 Legacy-leak audit | A | Two legacy-sourced statements found (Ch 3: AMS2759/6 title; ASTM E140 scope), retagged `[UNVERIFIED]`. No legacy numbers were found in operating values |
| 4.2 Consolidate unknowns in OPEN_QUESTIONS by chapter | A | Section F (E40–E50) added with chapter reference and "who can answer". The existing structure is kept |
| 5 IMAGE_PLAN additions | M | Added: racking-tilt figure (FIG-05-02) and conversion layer + preservative cross-section (FIG-02-08). The line layout already exists (FIG-04-01, now with the HE branch). The boiling-curve figure (FIG-06-02) is kept **schematic, without numbers** (F12, E50) |

## Part 3 — What is not closed

**Specialist or authority approvals (N):**
- E40: medical — the first-aid procedure.
- E41: sealer vs bake.
- E42: B117 checklist.
- E43: water-feed control.
- E44: licensor slides.
- E45: metallurgist.
- E46: Se species.
- E47: TRU TEMP gaps.
- E48: pyrometry applicability.
- E49: nitre temperatures.
- E50: boiling curve.
- Also: E31, E34, E39.

**Deferred (D):**
- Appendices B, C, D (glossary), E and F, and G (open questions index).
- Learning objectives and questions per chapter.
- The two remaining worked examples.
- Claim-level source linking.
- An automated semantic consistency check.

**Release gates (R1 §9):**
- The **study version** criteria are substantially addressed in the text: P0 items fixed, verified scientific errors corrected, and uncertainty marked at the claim.
- The **engineering-reference** and **site work instruction** levels are **not** reached and are not claimed.
