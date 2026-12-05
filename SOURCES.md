# Source and Standards Register

**Version:** v0.3, 2026-12-05. **Purpose:** let a second reviewer find each source and see how far this handbook has checked it (Chapter 0, "Verification status"). Chapter source lists remain; this register adds identifiers, revision, access level and status for the sources that carry requirements or operating values.

**Status codes:** **TV** = text-verified (primary text read, clause recorded) · **MO** = metadata only (catalogue entry: title, revision, date, scope) · **SEC** = secondary (summary, supplier document or third-party guide quoting it) · **CONF** = sources conflict.

"Latest published" is not "contractually invoked": the revision on the order governs, and a new revision changes nothing in an accepted process without impact review and customer agreement.

## 1. Standards and specifications

| ID | Document | Latest published (checked) | Status in this handbook | Access | Notes |
|---|---|---|---|---|---|
| STD-01 | MIL-DTL-13924F, Coating, Oxide, Black, for Ferrous Metals | Rev F, 10 May 2023, Active (DLA ASSIST, 2026-12-05) | **TV** | Public; PDF in `sources/standards/` | Editorial issues in OPEN_QUESTIONS D |
| STD-02 | MIL-HDBK-205A, Phosphatizing and Black Oxide Coating of Ferrous Metals | Rev A, 1985; **Inactive** (notice 2013; validated 2023) | SEC (OCR excerpts) | Public | Historical context; safety/waste content not current authority |
| STD-03 | SAE AMS2485M, Coating, Black Oxide | Rev M, Sep 2024 (SAE MOBILUS) | MO + SEC | Paid | **No Types** in the reviewed summaries; licensed copy needed for clause content |
| STD-04 | ISO 11408:1999, Black oxide coating on iron and steel | 1999 (Ed. 1, 1999-08), current. Last confirmation: **CONF** — 9 Sep 2026 per external review; "2021" on the ISO page as fetched 2026-12-05 | MO + SEC | Paid | Reconfirmation ≠ new requirements |
| STD-05 | DIN 50938:2025-06, Black oxide coatings on iron materials | 2025-06 (DIN Media) | MO (2025 scope) + SEC (2016 content) | Paid | 2025 scope excludes fasteners and semi-finished products; 2016 content not compared (B10) |
| STD-06 | ASTM B935-20(2024), Steam Treatment of Ferrous PM Materials | 2020, reapproved 2024 (ASTM store) | TV (2020 text) + MO (2024) | Paid | Guide, not acceptance spec |
| STD-07 | ASTM B117-26a, Operating Salt Spray (Fog) Apparatus | 26a, Active, updated 22 Sep 2026 (ASTM store, edition page) | MO + SEC | Paid | Cabinet checklist to be built from licensed copy (E42) |
| STD-08 | ASTM F519, Mechanical HE testing | Edition per order | SEC | Paid | Invoked by MIL §4.4.4.1 |
| STD-09 | ASTM F22 / F21, water-break / atomizer test | Edition per order | SEC | Paid | |
| STD-10 | SAE AMS2759/9 (HE relief) | Edition per order | SEC | Paid | |
| STD-11 | SAE AMS2759/10, /12C (gas nitriding, nitrocarburizing) | /12C 2025, active (record) | MO + SEC | Paid | |
| STD-12 | SAE AMS2753D, Liquid Salt Bath FNC, Non-Cyanide | Rev D 2019, **stabilized** | MO + SEC | Paid | "Non-cyanide" vs licensor CN⁻ ≤ 5 % (E28) |
| STD-13 | SAE AMS2750 (pyrometry) | Rev H (supplier summaries) | SEC | Paid | Applicability to aqueous baths open (B6, E48) |
| STD-14 | MIL-PRF-16173 (preservatives) | Edition per order | SEC | Public | |
| STD-15 | 29 CFR 1910.1026 (Cr(VI)); 1910.133; Subpart I App. B | Current eCFR | TV (clauses cited) | Public | US reference only |
| STD-16 | ANSI/ISEA Z358.1 (eyewash/shower) | — | SEC (institutional summaries) | Paid | |
| STD-17 | Israeli regulations cited in 15.9 | As cited | SEC / partial TV | Public (Nevo, gov.il) | Numerical limits open (E34, E38) |

## 2. Supplier documents (classified `[SUPPLIER]`)

| ID | Owner | Document | Revision / date | Status | Notes |
|---|---|---|---|---|---|
| SUP-01 | Hubbard-Hall | Liquid Black Magic ABM TDS; Black-Magic Infusion TDS; white papers ("Bob's Brain") | Infusion TDS 23 Jun 2020; others to record | SEC → per product | Confirm current revision with supplier |
| SUP-02 | Du-Lite | Oxiblak operating instructions | Revision to record | SEC | Contains the vinegar first-aid advice that this handbook rejects |
| SUP-03 | Martech | Blackon-S; Blackon SS-C | Revision to record | SEC | 660 g/L vs 5.75 lb/gal unit conflict |
| SUP-04 | Birchwood Technologies | TRU TEMP 2nd Gen Operating Instructions (products 611451, 611458, 611490) | 01/2023 | TV (2 pages read) | No limits, frequency or desludging given (E47) |
| SUP-05 | Birchwood Technologies | Tru Temp product and solution web pages | Accessed 2026 | SEC | Compliance claims are the supplier's |
| SRC-TFGR | Tufftride/Tenifer licensor (owner to identify) | TF-GR slide series, hosted by Univ. of Zagreb FSB | 2007 (host date) | SEC | Owner, revision, page numbers to identify (E44); 480–630 °C vs 540 °C (F26) |
| SUP-06 | Härtecenter (licensee) | Tenifer TF1/Q/QP/QPQ web page | Accessed 2026 | SEC | |
| SUP-07 | Surface Combustion | *FNC Processes & Applications* | Revision to record | SEC | "A1 ≈ 760 °C" is the supplier's round figure |
| SUP-08 | UPC/Nitrex | Control brochures | Revision to record | SEC | |
| SUP-09 | HEF Durferrit | QPQ brochure | Revision to record | SEC | |
| SUP-10 | Prevor | Diphoterine® instructions and reviews | — | SEC | Manufacturer-authored literature |
| SUP-11 | powdermetallurgy.com | Steam treatment page | Accessed 2026 | SEC | |

## 3. Literature and public guidance (`[LIT]`)

| ID | Source | Use | Status |
|---|---|---|---|
| LIT-01 | M. A. J. Somers, "Nitriding and Nitrocarburizing: Status and Future Challenges", DTU Orbit PDF (2013) | Lehrer diagram (Fe–N), phase sequences, temperature ranges | TV for pp. 1–4 points cited (checked 2026-12-05) |
| LIT-02 | *Surfaces* 2019, 2(2), 216–228, DOI 10.3390/surfaces2020017 | Schikorr mechanism; post-treatment | TV (open access) |
| LIT-03 | Max-Planck-Institut für Eisenforschung, Fe₁₋ₓO wüstite defect-structure project page | Fe(II)/Fe(III) in wüstite | SEC (project page) |
| LIT-04 | *Acta Materialia* 2013, S1359645413002206 | Ferritic range / Fe–N boundary in nitrocarburized carbon steel | MO (abstract) |
| LIT-05 | IUPAC Gold Book "sulfamic acids"; PubChem CID 5987 | Sulfamic acid is inorganic | TV |
| LIT-06 | NIOSH Pocket Guide (NaOH, NH₃, Se, H₂Se); ATSDR MMG — Sodium hydroxide | First-aid principles, exposure limits | TV (public pages) |
| LIT-07 | NBS LC630 (bluing) | Historical bath data | SEC (OCR) — values conflict (E49) |
| LIT-08 | *Oxidation of Metals* 2013, 2024 (wüstite) | Fe–O 570 °C | MO + abstract |
| LIT-09 | US patents cited in Ch 2, 6, 13 | Formulations (explanatory only) | Per patent |

## 4. Government checklists (`[GOV-CHECKLIST]`)

| ID | Source | Notes |
|---|---|---|
| GOV-01 | PDREP checklist, MIL-DTL-13924 Addenda 1–2 | Surveillance questions (SAT twice a month, salt-spray records). What an auditor may ask — **not** automatically a requirement for every line (F23) |
