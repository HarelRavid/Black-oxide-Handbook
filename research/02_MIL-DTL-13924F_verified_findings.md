# MIL-DTL-13924F — Verified Findings (from the primary PDF)

Source: `sources/standards/MIL-DTL-13924F_2023-05-10.pdf` (ASSIST download 2026-09-15, Distribution A).
This file supersedes every statement in `01_preliminary_research_report.md` that was based on Revision E.

## 1. Resolved questions

| Topic | Rev F text (clause) | Note vs. research report |
|---|---|---|
| Title | "Coating, Inorganic, Black, for Ferrous Metals" | Confirmed |
| Class 5 | "Black nitriding processes as appropriate" (1.2) | **Resolved.** Class 5 = black nitriding. Table I: process, temperature and time "in accordance with manufacturer's process". 6.3.9: process steps and OQE "will be further defined in future revisions". |
| Applicable documents | MIL-DTL-53072, ASTM B117, F519, D1735, F22, SAE AMS2485, AMS2759/9 (2.2–2.3) | AMS2485 is now a normative reference (for the oxalic acid test) |
| Materials | Contractor selects materials from manufacturers with demonstrated performance (3.1) | Same as E |
| Cleaning | Free of rust, scale, grease, oil, paint, other matter; pass ASTM F22 water-break; no measurable abrasion unless blasting is permitted by the drawing/contract (3.2) | Same as E, plus a cross-reference to 4.4.5 |
| Pre-coat stress relief | ≥ 39 HRC (3.2.1): "Rockwell C 39 or greater" | E report said ">39". F is **≥ 39**. 90-day qualitative HE testing waiver retained; still cites "ASTM A519" (apparent typo for F519) |
| Coating as final process | After all machining, forming, welding, cold straightening and heat treatment (3.2.2) | Same |
| Process control | Time/temperature per coating manufacturer; must not reduce hardness, enter the temper-embrittlement range, or embrittle (3.3); no pitting or intergranular attack (3.3.1) | Same |
| Class 1 bath | "boiling chrome-free alkaline oxidizing solution" (3.4) | "Boiling" is retained (relevant to the mid-temperature question) |
| Rinse / seal | Ambient water rinse, all classes (3.4.1); Class 1 sealed with non-chromated sealers per sealer manufacturer (3.4.2) | Clause headings are mislabelled in F (3.4.1 titled "Class 1 ... Rinsing" but applies to all classes; 3.4.2 titled "Class 2 ... Sealing" but the text is about Class 1) |
| Chromic dip (Classes 2, 3) | ≥ 30 s, 0.06 % CrO3 (8 oz/100 gal), 150–190 °F (66–88 °C), pH 2–3; dry without rinsing, warm dry air (3.4.3) | Same |
| Class 3 | Molten salt ≤ 900 °F (482 °C); cool 8–10 min; hot rinse 190 °F (88 °C), then cold; dry; chromic dip (3.5) | Same |
| Class 4 | Per raw-material supplier instructions (3.6) | Same |
| Coverage & colour | **All five classes**: complete coverage, pass the smut test, colour "similar to charcoal or soot black"; slight inherent smut acceptable; no reddish-brown or green smut; spottiness/streaking → reprocess (3.7) | "Charcoal or soot black" wording to be quoted in the compliance chapter |
| Oxalic acid spot test | **Classes 1, 2, 3 and 5**, before preservative, "in accordance with SAE AMS2485 and as described in 4.4.2" (3.8) | Class 5 added. Procedure 4.4.2: cotton gloves; 3 drops × 0.2 mL 5 % oxalic acid on a flat spot; observe 30 s to 8 min; rinse; compare with Figs 1–3 (poor / borderline / good); good = black or dark-brown centre, light border allowed |
| Salt spray | Class 4, AISI 300-series only: 96 h ASTM B117, no corrosion, before preservative or after vapour degreasing (3.9, 4.4.3) | Same |
| Post-coat HE relief | All classes, parts surface- or through-hardened at ≥ 39 HRC; after final water rinse, before preservative; springs not flexed before relief (3.10); bake per AMS2759/9 Table 1 unless otherwise specified (4.4.4) | Same |
| HE test | ASTM F519 notched round bar under load control (4.4.4.1); any crack or fracture rejects the lot | Internal inconsistency remains: 4.4.4.1 says "table I ... of ASTM F519"; 6.2(e) says "annex A1" |
| Preservative | Per end-item spec; applied immediately after the final stage or HE bake (3.11). 6.1 suggests MIL-PRF-16173 Grade 3 "or comparable" | Same |
| Workmanship | Uniform; free of blisters, pits, roughness, nodules, burning, cracks, uncoated areas (3.12) | Same |
| Inspection | Contractor responsible; all tests recorded as OQE (4.1, 4.1.1); no separate qualification inspection | Same |
| Lot | Same class, basis metal, ~same size/shape, similar conditions; **max 8 h continuous production** (4.2.1) | Same |
| Sampling | Sample numbers for NDT (visual, coverage, colour, smut, workmanship) and destructive tests (oxalic, salt spray, HE) defined by the procuring activity (4.2.2, 6.2c) | Still open: what primes actually specify |
| Acceptance | Any sample failure rejects the whole lot; tests accepted before shipment (4.3); surface attack checked at 10× (4.3.1) | Same |
| Water-break test | **New 4.4.5**: "As specified in MIL-DTL-53072"; F21 or F22; re-check if > 4 h elapse before pretreatment/coating; 6.3.8: water-break not appropriate on low-surface-energy substrates | Text was imported from a CARC painting spec ("immediately prior to painting") — flag as an editorial oddity |
| Table I | Class 1: NaOH + NaNO3, 1 or 2 tanks boiling at 285–305 °F (141–152 °C), 5–60 min. Class 2: NaOH + NaNO3 + Na2Cr2O7, 250 ± 10 °F, 30–45 min. Class 3: Na/K dichromate, molten 750–850 °F, 30 min. Class 4: proprietary, 250–265 °F, 15–30 min. Class 5: per manufacturer | Table I is in section 4 but reads as guidance ("approximate") |
| Class usage notes | Class 2 → 4XX CRES; Class 3 → 3XX and 4XX; Class 4 → 300-series that can meet salt spray, and 4XX without a salt-spray requirement (6.3.2); martensitic 400 and cast/malleable iron can be done in Class 4 baths but will not meet salt spray (6.3.3); ≥ 17Cr-7Ni effective (6.3.4) | Same |
| Caustic embrittlement | CAUTION at 6.1: ≥ 39 HRC may suffer caustic embrittlement, with spontaneous cracking under stress | Same |
| Changes from E | "Marginal notations are not used ... due to the extensiveness of the changes" (6.5) | Must diff E vs F ourselves |
| Project number | PDF: MFFP-2023-**001**. Research report (ASSIST record): MFFP-2023-**006** | Minor; quote the PDF |
| Amendment | None in the PDF | Cleveland Black Oxide's "Amendment 1" claim remains unexplained |

## 2. Consequences for handbook scope

1. **Black nitriding is now inside the governing military spec (Class 5).** The user's "gas" process family therefore maps naturally to Class 5 (gas/salt nitrocarburizing + post-oxidation). This aligns with the earlier (Hebrew) course work on nitriding/nitrocarburizing. Scope decision required — see `OPEN_QUESTIONS.md`.
2. Class 5 has **only** coverage/colour/smut (3.7), oxalic acid (3.8), HE (3.10, if ≥ 39 HRC) and workmanship requirements in F. Case depth, compound-layer thickness and hardness are **not** covered by 13924F. They come from heat-treat specs (AMS2759/x) and must be flagged as such.
3. The hot-alkaline core (Class 1) and its test set are unchanged in substance from E.
