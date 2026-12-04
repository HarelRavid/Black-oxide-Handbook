# Front Matter

## 0.1 Purpose and Audience

This handbook explains how to establish, operate and maintain a production capability for blackening ferrous metals by conversion processes, and how to demonstrate compliance with the specifications that govern them. It is written for a reader who has never worked with these processes: a process engineer, a quality engineer, a production manager or a technician who has been asked to set up a line from scratch.

By the end of the handbook the reader should be able to:

- explain what each blackening process produces, chemically and metallurgically, and why;
- choose the right process for a given part and specification;
- plan and commission a production line, including utilities, safety systems and test equipment;
- operate the process, control it and correct deviations;
- perform and record every test the governing specifications require;
- maintain the line, its baths or furnaces and its measuring equipment.

The core subject is hot alkaline nitrate blackening — the "black oxide" of MIL-DTL-13924F Class 1 and SAE AMS2485 — together with the processes that belong to the same family: mid-temperature and stainless steel black oxide, steam blackening, gas and salt-bath nitrocarburizing with post-oxidation, including QPQ (MIL-DTL-13924F Class 5), traditional bluing and room-temperature blackening.

## 0.2 What This Handbook Is Not

This handbook supplements the specifications; it does not replace them. The approach follows MIL-HDBK-205A, which presents itself as process guidance alongside, not instead of, the coating specification [SPEC: MIL-DTL-13924F §6.3.2].

> ℹ **NOTE — Order of authority.** When this handbook and a governing document disagree, the order of authority is: (1) the contract or purchase order, (2) the drawing, (3) the specification cited on the drawing, at the revision cited, (4) the chemistry or furnace supplier's written instructions, where the specification delegates to them, (5) this handbook. MIL-DTL-13924F states that its own text takes precedence over the documents it references [SPEC: MIL-DTL-13924F §2.4].

The handbook does not reproduce paid standards (SAE AMS, ISO, DIN). It summarizes their requirements and cites the clause; the reader must hold a licensed copy of each standard against which the shop certifies.

Operating values quoted from suppliers are typical windows, not recipes. Before production, every bath or furnace cycle must be set up from the supplier's current technical data sheet and validated by the shop's own qualification tests.

## 0.3 Conventions

### Source tags

Every requirement, number or procedure carries a tag that tells the reader where it comes from and how much weight it carries:

| Tag | Meaning | Weight |
|---|---|---|
| `[SPEC: doc §clause]` | Requirement or value stated in a specification or standard | Binding when the document is invoked |
| `[GOV-CHECKLIST]` | Government audit or surveillance checklist (DCMA, DLA, PDREP) | What auditors will check |
| `[SUPPLIER: name]` | Technical data sheet or literature from a chemistry or equipment supplier | Typical value; verify against the current TDS |
| `[LIT]` | Textbook, handbook or peer-reviewed paper | Background and explanation |
| `[PRACTICE]` | General industrial practice. **In draft v0.1 these items have not yet been confirmed by practitioners**; each will be confirmed, corrected or removed in the review phase | Recommended, not mandatory |
| `[UNVERIFIED]` | Value or statement not yet confirmed by a reliable source | Must not be used for production; listed in Appendix G |

### Call-out boxes

> ⚠ **WARNING** — A hazard that can cause injury or death. Read before carrying out the step.

> ⚡ **CAUTION** — A condition that can damage parts or equipment, or cause a nonconformance.

> ℹ **NOTE** — A clarification or cross-reference.

> ✍ **AUTHOR'S NOTE — GOOD PRACTICE** — Advice, lessons from practice and recommended habits that no specification requires but that save parts, time and audits.

### Requirement language

The words *shall* and *shall not* appear only in direct quotations or close paraphrases of a specification. The handbook's own guidance uses *should*, *recommended* and *avoid*.

### Numbering

| Item | Format | Example |
|---|---|---|
| Section | Chapter.Section.Subsection | 6.3.2 |
| Figure | FIG-CC-NN | FIG-06-04 |
| Table | TAB-CC-NN | TAB-03-02 |
| Equation | (CC.N) | (2.3) |
| Form (Appendix A) | FORM-NN | FORM-05 |

Each figure placeholder states what the figure must show, followed by a prompt in small type for generating a draft illustration with an AI image model. Final figures are to be reviewed for technical accuracy before publication.

### Units

Temperatures are always given in degrees Celsius. Where a specification states a value in °F, the original value is kept in parentheses so that the requirement can be traced exactly — for example 141–152 °C (285–305 °F) [SPEC: MIL-DTL-13924F Table I]. Other quantities use SI units: g/L, µm, mm, L, kW, Pa.

## 0.4 Abbreviations

| Abbreviation | Meaning |
|---|---|
| AISI | American Iron and Steel Institute |
| ANSI / ASQ | American National Standards Institute / American Society for Quality |
| CAPA | Corrective and preventive action |
| CFR | US Code of Federal Regulations |
| AMS | Aerospace Material Specification (SAE International) |
| ASTM | ASTM International |
| CoC | Certificate of Conformance |
| CRES | Corrosion-resistant (stainless) steel |
| DCMA | Defense Contract Management Agency (US) |
| DIN | Deutsches Institut für Normung |
| DLA | Defense Logistics Agency (US) |
| DT / NDT | Destructive test / nondestructive test |
| FNC | Ferritic nitrocarburizing |
| HE | Hydrogen embrittlement |
| IDLH | Immediately dangerous to life or health (NIOSH) |
| HV | Vickers hardness |
| HRB / HRC | Rockwell hardness, B and C scales |
| K_N / K_C | Nitriding potential / carburizing potential |
| LEL / UEL | Lower / upper explosive limit |
| MFC | Mass-flow controller |
| MRB | Material Review Board |
| NCR | Nonconformance report |
| NSS | Neutral salt spray |
| OQE | Objective Quality Evidence [SPEC: MIL-DTL-13924F §4.1] |
| NIOSH / OSHA | US National Institute for Occupational Safety and Health / Occupational Safety and Health Administration |
| P/M | Powder metallurgy |
| PDREP | Product Data Reporting and Evaluation Program (US DoD) |
| PEL / REL | Permissible exposure limit (OSHA) / recommended exposure limit (NIOSH) |
| PPE | Personal protective equipment |
| QPQ | Quench–Polish–Quench (salt-bath nitrocarburizing sequence) |
| RX / DX | Endothermic / exothermic generated gas |
| SAT | System accuracy test (pyrometry) |
| SDS | Safety data sheet |
| TDS | Technical data sheet |
| TUS | Temperature uniformity survey (pyrometry) |
| TWA / STEL | Time-weighted average / short-term exposure limit |
| XRD | X-ray diffraction |
