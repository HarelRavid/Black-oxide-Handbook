# Handbook Structure and Table of Contents — DRAFT v0.1 (Phase 3)

**Working title:** *Black Oxide Handbook — Nitrate Blackening of Ferrous Metals: Science, Line Set-up, Process Control and Compliance*
**Target:** ~155 pages (A4, 11 pt body). Page budgets are estimates for balancing, not limits.
**Ratio:** ~20 % science/background, ~80 % practice (from the MIL-HDBK-205A model and the research recommendation).

## Scope
In scope (one family — conversion of the steel surface to dark iron oxide):
- **Hot alkaline nitrate/nitrite black oxide** (~141–152 °C) — the core (MIL-DTL-13924F Class 1, AMS2485, ISO 11408, DIN 50938).
- **Mid-temperature** black oxide (~90–120 °C) — as a variant of the core.
- **Stainless steel blackening** (13924F Classes 2, 3, 4).
- **Cold (room-temperature) blackening** — a selenium–copper deposit, **not** a true oxide; clearly marked as outside the black-oxide specs.
- **Gas / thermal oxidation** — steam treatment (steam blackening) as practised in powder metallurgy and on wrought steel (OPEN_QUESTIONS A2).
- **Bluing** — rust, nitre (molten nitrate) and heat (temper) bluing.

- **Gas nitrocarburizing with post-oxidation (black nitriding, 13924F Class 5)** — full process chapter, including line set-up and operation (Harel, 2026-12-04). Salt-bath (QPQ/Tenifer/Melonite) in full depth (Chapter 11B); plasma at comparison level.

Boundary only: phosphate, black chrome. Non-ferrous blackening (copper alloys MIL-F-495, zinc) — appendix pointer.

## Conventions (apply to every chapter)

**Source tags** on every requirement or number:
`[SPEC: MIL-DTL-13924F §3.8]` · `[GOV-CHECKLIST]` · `[SUPPLIER: name]` · `[PRACTICE]` (practitioner-confirmed) · `[LIT]` (textbook/paper) · `[UNVERIFIED]` (must go to OPEN_QUESTIONS before release).

**Call-out boxes:**
- ⚠ **WARNING**: risk of injury or death.
- ⚡ **CAUTION**: risk of damage to parts, equipment or compliance.
- ℹ **NOTE**: clarification.
- ✍ **AUTHOR'S NOTE / GOOD PRACTICE**: tips, lessons, good practice.

**Figures:** `FIG-CC-NN` (CC = chapter, NN = running number), e.g. `FIG-07-03`. Each figure placeholder:
```
[FIG-07-03] Title — what the figure must show
<small>AI prompt: "..."</small>
```
Tables: `TAB-CC-NN`. Forms: `FORM-NN` (Appendix). Equations: `(CC.N)`.

**Units:** °C always. Where a spec states a value in °F, the original °F value is kept in parentheses after the °C conversion so the requirement can be traced exactly, e.g. "141–152 °C (285–305 °F) [SPEC]". Other units SI (g/L, µm, mm).

**Requirement language:** "shall" is used only when quoting a spec. The handbook's own guidance uses "should" / "recommended".

**Repo layout:** `chapters/CC_name.md` (one file per chapter), `figures/` (prompts + images), `appendices/`, `research/`, `sources/`.

## Table of Contents

### Front matter (≈4 pp)
0.1 Purpose, audience, how to use this handbook
0.2 What this handbook is not (it does not replace the contract/drawing/spec)
0.3 Conventions: source tags, call-out boxes, figure numbering, units
0.4 Abbreviations

### Part I — Foundations
**1. Introduction to Black Oxide and Nitrate Blackening (≈6 pp)**
1.1 What black oxide is — and is not (conversion vs. deposited coatings)
1.2 Brief history: from rust bluing to the caustic-nitrate bath (AMS2485 issued 1948)
1.3 The process family at a glance — comparison table (temperature, chemistry, layer, thickness, corrosion performance, spec coverage) `TAB-01-01`
1.4 Typical applications: defense, aerospace, tooling, fasteners, optics
1.5 Selection guide — which process for which part `FIG-01-01` (decision tree)
1.6 Boundary processes: phosphate, black chrome — what they are and where they sit

**2. Science of the Process (≈16 pp)**
2.1 Basics for the newcomer: oxidation–reduction, oxidation states of iron
2.2 Iron oxides: magnetite Fe3O4, hematite Fe2O3, wüstite FeO; why black vs. red
2.3 The Fe–O system: phase stability vs. temperature (wüstite above ~570 °C) `FIG-02-xx`
2.4 Hot alkaline chemistry: role of NaOH, NaNO3, NaNO2; reaction mechanism (Fe(OH)2 → Schikorr → Fe3O4); boiling point vs. concentration
2.5 Mid-temperature chemistry — what is known and what is not
2.6 Stainless steel: the passive film, activation, oxide–sulfide/chromate layers
2.7 Cold blackening: copper displacement + copper selenide — why it is not an oxide
2.8 Gas/steam oxidation: thermodynamics and kinetics; interference colours of heat bluing (thin-film optics)
2.9 Rust bluing and nitre bluing chemistry
2.9a Nitrocarburizing science: ammonia dissociation, nitriding (KN) and carburizing (KC) potentials, Fe–N and Fe–N–C phases (γ′-Fe4N, ε-Fe2-3(N,C)), compound layer and diffusion zone, porosity, post-oxidation to magnetite on the compound layer
2.10 Coating structure: thickness, porosity, dimensional change, optical properties
2.11 Corrosion protection mechanism: porous oxide + supplementary preservative as a system
2.12 Effect of substrate: alloying elements, heat treatment, surface condition, cast iron
2.13 Embrittlement: hydrogen embrittlement vs. caustic embrittlement

### Part II — Standards and Compliance
**3. Standards Landscape and Requirements (≈16 pp)**
3.1 How to read a process specification (classes, "shall", ordering data, OQE)
3.2 MIL-DTL-13924F — clause-by-clause walkthrough (classes 1–5, Table I, verification)
3.3 SAE AMS2485M — requirements and differences from MIL
3.4 ISO 11408 and DIN 50938 — international requirements, coating-mass test
3.5a Heat-treat specifications for Class 5: AMS2759 (general), AMS2759/12 (gaseous nitrocarburizing), AMS2759/10 (automated gaseous nitriding), AMS2759/6 (gas nitriding) — to be verified; AMS2750 pyrometry; Nadcap AC7102 (heat treating)
3.5 Supporting standards: MIL-STD-171F finish codes, MIL-PRF-16173, ASTM B117, F519, F22/F21, AMS2759/9, ISO 9587/9588, ASTM G46, ARP4992
3.6 Standards that are often mis-cited (ASTM D769) and editorial issues in 13924F
3.7 **Master requirements matrix** — every requirement × every standard `TAB-03-xx`
3.8 **Master test matrix** — test, method, class, NDT/DT, sample, acceptance, record `TAB-03-xx`
3.9 Drawing callouts and purchase-order requirements (what the customer must state)
3.10 Accreditation and audits: Nadcap AC7108 / AC7108/11, prime-contractor approvals, DCMA

### Part III — Setting Up the Line
**4. Facility and Line Design (≈14 pp)**
4.1 Planning: throughput, part mix, processes, space
4.2 Line layout and process flow `FIG-04-01` (plan view), `FIG-04-02` (sequence)
4.3 Tanks: materials of construction (mild steel for hot black; never stainless), sizing, insulation, covers
4.4 Heating: gas, electric immersion, steam; heat-load estimation; temperature control and recording
4.5 Water additions: automatic boiling-point control, wall-directed feed `FIG-04-xx`
4.6 Ventilation, exhaust and scrubbing
4.7 Rinse design: counter-flow, spray + immersion, water quality
4.8 Racks, baskets, barrels; contact and drainage
4.9 Drying, oiling and HE-bake ovens
4.10 Utilities, laboratory and test equipment list (salt spray, titration, oxalic test kit)
4.11 Commissioning and first-article / process qualification

**5. Pre-treatment (≈10 pp)**
5.1 Incoming inspection: material, hardness, heat-treat history, surface condition
5.2 Stress relief before coating (≥ 39 HRC per 13924F; 36 HRC per AMS2485M)
5.3 Cleaning: alkaline soak, electro-cleaning, solvent; water-break test (ASTM F22/F21)
5.4 Descaling and pickling: inhibited acids, hydrogen pick-up
5.5 Activation (stainless, mid-temperature)
5.6 Masking and selective blackening

### Part IV — Process Chapters
**6. Hot Alkaline Black Oxide — Carbon and Low-Alloy Steel (Class 1) (≈18 pp)**
6.1 Process sequence and parameters (Table I; supplier windows)
6.2 Bath make-up — step by step, with safety
6.3 Operation: boiling-point control, loading, immersion time, single- vs. two-bath practice
6.4 Bath analysis and replenishment (titration, boiling point, iron/sludge)
6.5 Sludge and skim management; bath life
6.6 Rinsing, sealing, drying, oiling
6.7 Cast iron, high-alloy steels, mixed loads, assemblies
6.8 Troubleshooting matrix `TAB-06-xx`
6.9 Stripping and reprocessing

**7. Mid-Temperature Black Oxide (≈6 pp)**
7.1 Chemistry and supplier systems; 7.2 line differences; 7.3 compliance position (13924F "boiling" vs AMS2485M); 7.4 troubleshooting

**8. Black Oxide on Stainless Steel (Classes 2, 3, 4) (≈9 pp)**
8.1 Alloy selection per class; 8.2 activation; 8.3 Class 2 alkaline-chromate; 8.4 Class 3 fused salt (overview level); 8.5 Class 4 proprietary; 8.6 chromic-acid dip and chrome-free alternatives; 8.7 96 h salt spray compliance; 8.8 troubleshooting

**9. Post-Treatment (≈7 pp)**
9.1 Rinsing requirements; 9.2 sealers and chromic/chrome-free dips; 9.3 HE relief bake (AMS2759/9) — timing and records; 9.4 supplementary preservatives (MIL-PRF-16173 grades, oils, waxes); 9.5 drying, handling, packaging

**10. Gas / Steam Oxidation — Steam Blackening (≈7 pp)**
10.1 Applications (P/M parts, tools); 10.2 furnace equipment and atmosphere; 10.3 process cycle (steam entry > 100 °C, air purge); 10.4 effect on properties; 10.5 QC; 10.6 troubleshooting

**11A. Gas Nitrocarburizing with Post-Oxidation — Black Nitriding, MIL-DTL-13924F Class 5 (≈16 pp)**
11.1 What it is; where it is used (firearms, hydraulics, automotive); comparison with Class 1 `TAB-11-01`
11.2 Compliance map: what 13924F requires for Class 5 and what comes from heat-treat specs (AMS2759/12 etc.) and the drawing
11.3 Materials: suitable steels, prior heat treatment, tempering temperature vs. process temperature, distortion and growth
11.4 Line design: furnace types (sealed-quench, pit/retort, fluidized bed), gas supply (NH3, N2, CO2/endo, N2O, air/steam for oxidation), mass-flow control, atmosphere analysis (H2 probe, NH3 analyzer), KN/KC control, exhaust/burn-off, washing and fixturing `FIG-11-xx`
11.5 Process cycle step by step: cleaning/pre-oxidation, purge, heat-up, nitrocarburizing, post-oxidation, cool-down `FIG-11-xx` (cycle chart)
11.6 Process parameters and control windows (from specs and furnace suppliers)
11.7 Operation: loading, recipes, records, AMS2750 pyrometry (TUS, SAT, instrument class)
11.8 Post-treatment: oil/wax impregnation, polishing (QPQ concept)
11.9 Quality: metallography (compound layer thickness, porosity, diffusion depth), microhardness profile, surface hardness, colour/smut/oxalic per 13924F, corrosion tests
11.10 Salt-bath and plasma comparison (salt bath in full in 11B)
11.11 Troubleshooting matrix `TAB-11-xx`
11.12 Safety: ammonia, flammable/toxic atmospheres (H2, CO), N2O, burn-off, explosion protection, gas detection

**11B. Salt-Bath Nitrocarburizing, Oxidizing and QPQ — Tenifer/Tufftride/Melonite (≈8 pp)** — full depth (Harel, 2026-12-05): specs (AMS2753D), sequence, TF1/AB1 chemistry and control, equipment, layer, operation, quality, safety/waste, gas-vs-salt selection

**12. Traditional Bluing — Rust, Nitre and Heat Bluing (≈6 pp)**
12.1 Rust (slow) bluing; 12.2 nitre (molten nitrate) bluing (overview level); 12.3 heat/temper bluing and colour control; 12.4 where these are and are not acceptable against specs

**13. Cold (Room-Temperature) Blackening (≈5 pp)**
13.1 Chemistry and products; 13.2 procedure; 13.3 performance limits; 13.4 **compliance notice** — not black oxide under 13924F, AMS2485, DIN 50938; 13.5 touch-up use; 13.6 selenium safety

### Part V — Quality, Safety and Maintenance
**14. Quality Assurance and Testing (≈15 pp)**
14.1 Quality system: work instructions, travellers, lot definition (≤ 8 h), traceability, OQE
14.2 Process control plan: what is measured, how often, limits `TAB-15-xx`
15.3 Test procedures, step by step: visual/coverage/colour, smut (white cloth / Whatman 40), oxalic acid spot test `FIG-14-xx`, salt spray (ASTM B117 / ISO 9227), water-break, HE relief test (ASTM F519), surface attack at 10×, coating mass (DIN 50938), condensation/acetic acid (DIN), metallography and microhardness (Class 5)
14.4 Sampling plans and acceptance/rejection
14.5 Nonconformance, MRB, reprocessing, CAPA
14.6 Certificates of conformance and records retention

**15. Safety, Health and Environment (≈14 pp)**
15.1 Hazard inventory · 15.2 Chemical hazard data (US reference values) · 15.3 Engineering controls, PPE matrix, eyewash/shower · 15.4 Safe procedures (make-up, loading, furnaces, segregation) · 15.5 Emergency response, incl. 15.5.1 Diphoterine® first-aid policy (no vinegar) · 15.6 Training · 15.7 Waste water, sludge, spent baths · 15.8 Regulatory references · **15.9 סקירה בעברית: בטיחות ודרישות רגולטוריות בישראל** (RTL)

**16. Maintenance and Calibration (≈8 pp)**
16.1 Daily/weekly/monthly/annual PM schedule `TAB-16-xx`
16.2 Tank, heater, coil and sensor maintenance; desludging; bath dump and remake; furnace, retort, fans, gas train, analyzers
16.3 Calibration: thermocouples, controllers, SAT, TUS (AMS2750), gas analyzers/H2 probes, salt-spray cabinet, balances, titration glassware
16.4 Spare parts and consumables

### Appendices (≈12 pp)
Form numbering already referenced in the text: FORM-01 contract review · FORM-02 bath log · FORM-03 titration worksheet · FORM-04 onward test records (oxalic, smut, salt spray) · FORM-05 HE bake record · FORM-06 calibration log · FORM-07 traveller · FORM-08 NCR · FORM-09 CAPA

A. Forms: bath log, titration worksheet, lot traveller, test records (oxalic, smut, salt spray), HE bake record, calibration log, NCR — `FORM-01…`
B. Calculations: bath volume, make-up quantities, water additions, heat load, rinse ratio
C. Checklists: line commissioning, pre-shift, audit readiness (Nadcap/DCMA)
D. Glossary
E. Standards and references list (with edition dates)
F. Non-ferrous blackening (pointer only)
G. Open questions log (snapshot at release)
