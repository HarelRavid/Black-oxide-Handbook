# Phase 2 — Preliminary Research Report (archived)

> Status: archived research output, dated 2026-12-04. Where this report relied on **MIL-DTL-13924E**, the verified Revision F text in `02_MIL-DTL-13924F_verified_findings.md` takes precedence. Supplier data marked [SUPPLIER] are marketing/technical-data claims, not specification values.

## 1. Standards landscape

| Document | Status (as found) | Role in handbook |
|---|---|---|
| MIL-DTL-13924F, "Coating, Inorganic, Black, for Ferrous Metals" | Active, 10 May 2023; supersedes E (2018), D (1999) | Primary defense acceptance spec |
| SAE AMS2485M "Coating, Black Oxide" | Revised 2024-09; supersedes L (2016) | Primary aerospace spec |
| ISO 11408:1999 | Current (BSI confirmed 2015, "under review") | International spec; includes stainless |
| DIN 50938:2025-06 | Current (supersedes 2018, 2016, 2000, 1987, 1973) | German spec; condensation, acetic acid, coating-mass tests |
| MIL-HDBK-205A | 1985; Notice 1 (2013) inactive for new design | Process guidance; cited by 13924 §6.3.2 |
| MIL-STD-171F | 2011 | Finish codes (Table III) |
| ASTM D769 | Pigment spec ("Black Synthetic Iron Oxide") | **Not a coating spec** — exclude/explain |
| ASTM B117 / ISO 9227 | Salt spray methods | Class 4 / austenitic stainless test |
| ASTM F519, SAE AMS2759/9 | HE test and HE relief bake | Referenced by 13924 |
| ISO 9587 / ISO 9588 | Pre-/post-coating HE heat treatments | Referenced by ISO 11408 |
| ASTM F22 (F21) | Water-break test | Referenced by 13924 |
| ASTM G46 | Pitting evaluation | Referenced by AMS2485L/M |
| SAE ARP4992 | Periodic test of processing solutions | Referenced by AMS2485M |
| Nadcap AC7108 (Rev J), AC7108/4, AC7108/11 | Chemical processing; solution analysis; conversion coating | Accreditation audit criteria |

## 2. Requirements and tests

### 2a. MIL-DTL-13924 — see `02_MIL-DTL-13924F_verified_findings.md` (Rev F, verified).

### 2b. SAE AMS2485M (2024) — confirmed elements
- Ordering data: basis metal; tensile strength/hardness; pre-treatment stress relief if different; special features; optional periodic test frequency and sample quantity; quantity.
- References: ARP4992, AS7766, ASTM G46.
- Cleaning (3.1.1): water-break-free; no pitting or intergranular attack; dimensions preserved.
- Pre-coat stress relief (3.1.2): steel ≥ 36 HRC that is machined, ground, cold-worked or straightened. ≥ 55 HRC (incl. carburized/induction hardened, excl. nitrided): 275 ± 25 °F (135 ± 14 °C) ≥ 4 h. < 55 HRC (incl. nitrided): 375 ± 25 °F (191 ± 14 °C) ≥ 4 h.
- Procedure (3.2.1): parts immersed while still wet; aqueous alkali oxidizing bath(s), time/temperature per chemistry manufacturer. **Change from L:** L required "boiling" baths; M does not.
- Post-processing (Rev L 3.2.2–3.2.4): thorough running-water rinse, parts never allowed to dry before the rinse is complete; dry unless water-displacing oil is used; dip in corrosion-preventive oil.
- Appearance: polished surfaces uniformly lustrous black; others black or dark grey, uniform on equivalent roughness; no red oxide spots or overall reddish-brown; a reddish-brown cast on basically black is permissible; continuous, smooth, dense, adherent, no rub-off in normal handling.
- QA: acceptance and periodic tests; failure of a periodic test makes the process nonconforming (4.6.2).
- **Not obtained:** test-frequency table, sample quantities, revised oxalic acid clause (3.3.3), sample configuration (4.3.3).

### 2c. ISO 11408:1999
- Scope: cast and wrought iron, carbon, low-alloy and stainless steel.
- Purchaser info: essential — significant surface, substrate, sampling, appearance sample. Optional — neutral surface reaction, porosity/continuity, preservative and humidity test, heat treatment, oxalic test, wear, friction, salt spray, adhesion.
- HE: pre-treatment per ISO 9587; post-treatment per ISO 9588; surface-hardened parts 190–220 °C ≥ 2 h; caution for Rm > 1000 MPa (caustic embrittlement).
- Appearance (7.1): no red oxide spots or overall reddish-brown; Whatman 40 filter-paper wipe shows no reddish-brown or green smut.
- Oxalic acid (7.2): 50 g/L, 3 drops (≈ 0.2 mL), ambient, 30 s–8 min, compare with Figure 3.
- Salt spray (7.3): austenitic stainless only, 96 h NSS per ISO 9227, no preservative.
- Sampling (8): ISO 4519 attribute plans. Annex A: processing procedures (informative). Annex B: neutral surface reaction, porosity/continuity tests.

### 2d. DIN 50938 (2016 contents confirmed; 2025 changes not reviewed)
- Immersion processes only; explicitly excludes room-temperature acidic heavy-metal blackening.
- Designation system (e.g., 2000 ed.: "DIN 50938 – Fe//A/T5").
- Tests on unsealed coating: appearance; condensation climate per DIN EN ISO 6270-2 CH; acetic acid test; oxalic acid test; **mass per unit area by stripping** (the only reviewed standard with a coating-weight method).

### 2e. Hydrogen-embrittlement thresholds (conflict)

| Source | Pre-coat stress relief | Post-coat relief | Basis |
|---|---|---|---|
| MIL-DTL-13924F | ≥ 39 HRC | ≥ 39 HRC, AMS2759/9 Table 1; F519 test | Hardness |
| AMS2485M | ≥ 36 HRC (if machined/ground/cold-worked/straightened); 275 °F or 375 °F, 4 h | Not found | Hardness |
| ISO 11408 | ISO 9587 | ISO 9588; surface-hardened 190–220 °C ≥ 2 h | Rm > 1000 MPa |
| MIL-HDBK-205A | Special provisions ≥ 200 ksi | Bath temperatures "normally drive off" hydrogen from most HCl pickles | UTS |

### 2f. Finish codes and preservatives
MIL-STD-171F Table III: 3.2 copper alloys per MIL-F-495; 3.3 iron/steel per MIL-DTL-13924; 3.3.1/3.3.1.1 Class 1 without/with MIL-PRF-16173 Grade 3; 3.3.2/3.3.2.1 Class 2; 3.3.3/3.3.3.1 Class 3; 3.3.4 Class 4. MIL-STD-171D gave 275–400 mg/ft² dry Grade 3 film for 3.3.1.1 (not confirmed for F).

### 2g. Nadcap
AC7108 (Rev J), AC7108/4 (solution analysis, salt spray, coating weight), AC7108/11 (conversion coating). No black-oxide-specific slash sheet found. AMS2750 linkage and DCMA/DLA SAT requirement not confirmed (but see the PDREP checklists found in the first search: `24A-MPR-MPS-Addendum1-BlackOxideonSteel-MIL-DTL-13924D-Class1` asks about SAT twice/month on temperature control and recording systems).

## 3. Science summary by process family

- **Hot alkaline (140–150 °C):** coating generally held to be Fe3O4 (MIL-HDBK-205A). Accepted two-step model (Eckl et al., *Surfaces* 2019): nitrite oxidizes surface iron to Fe(OH)2, converted to magnetite via the Schikorr reaction, which is kinetically hindered below ~100 °C, explaining > 130 °C baths. Sodium ferrite/ferrate intermediates appear only in secondary sources — verify against ASM/Freeman. Lab study (NaOH–NaNO3): dual growth (direct oxidation + precipitation), best at 140 °C, 25–50 % nitrate, 15–30 min; measured ~3 µm (lab, thicker than industrial). Hematite inclusion and porosity lower corrosion resistance (red smut failure mode).
- **Thickness:** Hubbard-Hall 0.4–2.4 µm [SUPPLIER], plateau beyond ~60–90 min. No spec sets thickness; only DIN 50938 measures coating mass. 13924 §6.3.1: no appreciable dimensional change.
- **Corrosion mechanism:** porous oxide acts as a reservoir for oil/wax. Anecdotal B117 hours [SUPPLIER]. ARL-TR-8809 (2019) on non-Cr(VI) sealers used a 24 h salt-fog objective. Stainless "black oxide" is an oxide-sulfide (MIL-HDBK-205A, Class 4).
- **Mid-temperature (~90–120 °C):** suppliers claim magnetite at 200–210 °F [SUPPLIER]; mechanism below 100 °C not explained in the sources.
- **Cold (room temperature):** SeO2/selenious acid + CuSO4 + acid; Cu displacement then black copper selenide (CuSe vs Cu2Se disputed). Not a true oxide, ~0.4 µm, little corrosion protection [SUPPLIER]. Excluded by DIN 50938; outside 13924 Class 1 "boiling".
- **Steam/thermal:** standard for P/M parts, ~530–550 °C; *Metals Handbook* 9th ed. Vol. 4 (via forum) 345–650 °C, 1–8 µm; steam only above 100 °C, purge air before 425 °C. Impact strength reductions of 25–50 % reported for P/M [trade article]. Fe–O thermodynamics (wüstite above ~570 °C) to be cited from ASM.
- **Traditional bluing (rust, nitre, heat):** only weak sources found (encyclopaedic, hobbyist). Classic reference: R. H. Angier, *Firearm Blueing and Browning*. Needs authoritative sources.
- **Hydrogen vs caustic embrittlement:** distinct mechanisms; both must be explained.

## 4. Process and line set-up (hot black oxide)

Typical sequence: hot alkaline soak/electro clean → rinse → (inhibited HCl pickle → rinse) → black oxide at rolling boil → cold rinse (counter-flow / spray + immersion) → (hot rinse) → seal (oil, wax, non-chromated sealer; chromic dip only Classes 2/3) → dry → HE bake if required → preservative. Stainless and mid-temperature lines add acid activation.

Supplier operating windows [SUPPLIER]:

| Product | Make-up | Temperature | Notes |
|---|---|---|---|
| Liquid Black Magic ABM (Hubbard-Hall) | concentrate as received | rolling boil 285–290 °F | add water above 290 °F |
| Black-Magic Infusion Powder (Hubbard-Hall) | 5.5–6 lb/gal | 280–285 °F | max 1 lb work/gal |
| Blackon-S (Martech) | 5.75 lb/gal (660 g/L) | 285–290 °F | 5–20 min |
| Blackon SS-C, stainless (Martech) | 570–600 g/L | 250–260 °F | 2–15 min |
| So Clean Black N | 6 lb/gal, nickel activator | 290 °F | Ni in waste |
| Oxiblak (Du-Lite) | — | 290–295 °F single; two-bath 283–285 then 300–305 °F | |
| Tru Temp 2nd Gen (Birchwood) | low-caustic mid-temp | 200–210 °F | 15–30 min; claims 13924 Class 1/4 |

Troubleshooting (Hubbard-Hall white paper 2025 + forums): loose red film (bath below boil, scorching, colloidal iron); tenacious red tint (slow transfer); splotchy red-brown (flash-drying); red/mahogany on high-Cr (short immersion / entry too hot); red cast (stainless–mild steel galvanic couple — never build hot black tanks of stainless); green cast (≤ 275 °F); brown-green with specks (poor cleaning); red patches (controlling by heat input instead of concentration).

Equipment: mild steel tanks; gas burners sized ~65 → 300 °F in ~1 h [trade article]; MIL-HDBK-205A lateral slot exhaust 200 cfm/ft² with scrubbing; overhead wall-directed water feed with indicating temperature controller and motorized valve.

## 5. Safety, environment, maintenance
- Eruption hazards (water additions); make-up procedure (half-fill with cold water, exhaust on, add salts gradually, heat off) [SUPPLIER].
- Selenium: OSHA PEL / ACGIH TLV 0.2 mg/m³ (as Se); H2Se liberated with strong acids (TLV 0.05 ppm); segregate from acids.
- Hexavalent chromium (Classes 2/3) — OSHA and REACH status still to be researched.
- Nickel-bearing proprietary salts add a regulated metal; local discharge permits govern.
- Maintenance template: MIL-HDBK-205A phosphate chapter; black-oxide-specific intervals must come from suppliers/practitioners.

## 6. Reference handbook conventions (from MIL-HDBK-205A)
Foreword: supplements, does not replace, specs. Sequence: cleaning → conditioning → coating → tank/equipment → bath preparation → chemical control tables → maintenance → inspection → common difficulties. Line drawings; boxed CAUTION/WARNING; dual units. Black oxide occupies only ~10 of ~70 pages. ASM Vol. 5, Metal Finishing Guidebook, Electroplating Engineering Handbook and Freeman were **not** reviewed yet.

Recommended conventions: ~20 % theory / 80 % practice; source tags [SPEC] [GOV-CHECKLIST] [SUPPLIER] [PRACTICE]; WARNING / CAUTION / NOTE / GOOD PRACTICE boxes; troubleshooting matrix per process; forms in appendices; glossary.

## 7. Open questions (from this report)
See `../OPEN_QUESTIONS.md` (consolidated and updated with Rev F findings).
