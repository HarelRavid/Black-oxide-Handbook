# Front Matter

> ⚠ **DOCUMENT STATUS — DRAFT v0.3. A study and engineering-planning draft, not an approved work instruction.** This handbook has not been validated on a production line, and its safety, first-aid and waste content has not been approved by a safety officer, an occupational physician or an environmental authority. Do not operate a line, release product or train operators from this text alone. Before any operational use, a process needs: the supplier's current TDS and SDS for the specific product, contract review against the invoked specifications at their invoked revisions, site-approved safety, emergency and waste procedures, a qualified process, and sign-off by the people who hold that authority on site (§0.2.1).

## 0.1 Purpose and Audience

This handbook explains how a production capability for blackening ferrous metals by conversion processes is established, operated and maintained, and how compliance with the governing specifications is demonstrated. It is written for a reader who has never worked with these processes: a process engineer, a quality engineer, a production manager or a technician who has been asked to plan a line from scratch.

By the end of the handbook the reader should be able to:

- explain what each blackening process produces, chemically and metallurgically, and why;
- shortlist processes for a given part and specification, and list the information still missing before a choice can be made;
- plan a production line and brief the equipment supplier, safety officer and quality function on what it needs;
- understand how the process is operated and controlled, so that the supplier's product instructions can be turned into a site work instruction;
- know which tests the governing specifications require and what a test record must show;
- plan maintenance and calibration for the line and its measuring equipment.

### 0.1.1 Three layers: handbook, site documents, evidence

The handbook is the first of three layers. It explains, compares and points to sources. It does not create requirements: the word *shall* here only reports what a cited document says.

| Layer | What it is | Who owns it |
|---|---|---|
| 1. This handbook | Knowledge, mechanisms, comparisons, open questions | Author |
| 2. Site process documents | Process specification and work instructions (WI/SOP) for **one** product, one item of equipment, one substrate family and one revision of the supplier's instructions. Any unverified value is a HOLD, not a field to fill in by judgement | Site process, quality and safety owners |
| 3. Evidence | Filled forms, test results, calibration certificates, qualification reports, real photographs, training records | Site quality function |

Chapters 6–13 describe processes at layer 1. Where a chapter gives a sequence, it is a planning outline. A layer-2 WI is written from the supplier's instructions for the specific product, not by combining steps from different suppliers (see the comparisons in Chapters 4 and 6).

The core subject is hot alkaline nitrate blackening — the "black oxide" of MIL-DTL-13924F Class 1 and SAE AMS2485 — together with the processes that belong to the same family: mid-temperature and stainless steel black oxide, steam blackening, gas and salt-bath nitrocarburizing with post-oxidation, including QPQ (MIL-DTL-13924F Class 5), traditional bluing and room-temperature blackening.

## 0.2 What This Handbook Is Not

This handbook supplements the specifications; it does not replace them. The approach follows MIL-HDBK-205A, which presents itself as process guidance alongside, not instead of, the coating specification [SPEC: MIL-DTL-13924F §6.3.2]. MIL-HDBK-205A (1985) is listed by DLA ASSIST as **Inactive** (inactivation notice 2013, validated 2023); it is used here for historical and practical context, and none of its safety, waste or equipment guidance is presented as current authority on its own.

### 0.2.1 When documents disagree

There is no universal order of precedence. Precedence is set by the contract documents that apply to the order, and some documents state their own rule — for example, MIL-DTL-13924F states that its own text takes precedence over the documents it references [SPEC: MIL-DTL-13924F §2.4]. Law and regulation (safety, environment) apply regardless of the contract. This handbook ranks below all of them.

Requirements from two systems can also be incompatible rather than "stricter" and "looser" — for example, two hydrogen-embrittlement bake cycles with different temperatures, one of which may temper the part. Combining or "taking the most stringent" condition is not a decision this handbook, or an operator, can make.

| Situation | Action |
|---|---|
| Handbook differs from an invoked specification | Follow the specification; record the difference as a comment on the handbook |
| Two invoked documents conflict | **Stop.** Raise the conflict at contract review; obtain a documented decision from engineering and the customer before processing |
| Specification delegates to the supplier's instructions | Follow the current instructions for that specific product; record the revision |
| Information missing (heat-treat state, hardness, revision) | HOLD until the customer supplies it; do not assume |
| Legal or permit requirement differs from contract | The legal requirement applies; raise it with the customer if it affects the work |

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
| `[PRACTICE]` | General industrial practice. **In this draft these items have not yet been confirmed by practitioners**; each will be confirmed, corrected or removed in the review phase | Recommended, not mandatory |
| `[UNVERIFIED]` | Value or statement not yet confirmed by a reliable source | Must not be used for production; listed in Appendix G |

Manufacturer material is tagged `[SUPPLIER]` even when it appears as a conference paper or trade article, because it is not independent evidence.

### Verification status — a second, separate axis

A tag says **who** the source is. It does not say **whether this handbook has checked the clause**. A specification can be binding while the handbook's paraphrase of it has not been checked against the text. The status markers below are added where they matter:

| Marker | Meaning | Operational use |
|---|---|---|
| *(text-verified)* | Read in the primary text, clause and revision recorded (e.g., MIL-DTL-13924F, which is public) | May be used, subject to the revision invoked on the order |
| *(metadata only)* | Only the publisher's catalogue entry was checked: title, revision, date, scope | Revision and scope only; clause content is **not** verified |
| *(secondary)* | Taken from a summary, a supplier document or a third-party guide that quotes the standard | Not for operational use until checked against a licensed copy |
| *(conflict)* | Sources disagree; both are shown | Not for operational use; open question raised |

Where no marker appears on a paid standard (SAE, ISO, DIN, ASTM), treat it as *(secondary)*. The full list of sources, with identifiers and access level, is in `SOURCES.md`.

### Call-out boxes

> ⚠ **WARNING** — A hazard that can cause injury or death. Read before carrying out the step.

> ⚡ **CAUTION** — A condition that can damage parts or equipment, or cause a nonconformance.

> ⚠ **SAFETY GATE** — A point at which the handbook stops being usable on its own: what follows is planning information, and named approvals or documents are needed before the content can be used operationally.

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

## 0.5 Process Families and Reading Routes

"Black" is an appearance, not a process, a mechanism or a standard. The processes in this handbook produce a dark surface by different mechanisms, and the difference decides the specification, the test and the hazard:

| Family | Mechanism | Main documents | Chapter |
|---|---|---|---|
| Hot alkaline nitrate black oxide | Conversion to magnetite in a boiling caustic–nitrate solution | MIL-DTL-13924F Class 1, AMS2485, ISO 11408, DIN 50938 | 6 |
| Mid-temperature black oxide | Conversion below the boiling regime; product-specific chemistry | Supplier claims; check against the invoked specification | 7 |
| Stainless black oxide | Chromated alkaline, molten-salt or alkaline-oxidizing conversion of Cr-bearing alloys | MIL-DTL-13924F Classes 2–4 | 8 |
| Steam oxidation | Gas–solid reaction of iron with steam at 300–600 °C | ASTM B935 (P/M) | 10 |
| Gas nitrocarburizing + post-oxidation | Diffusion layer (compound layer) plus a thin oxide | MIL-DTL-13924F Class 5, AMS2753, AMS2759/12 | 11A |
| Salt-bath nitrocarburizing (QPQ) | Diffusion layer from a molten salt, then oxidizing quench | MIL-DTL-13924F Class 5, AMS2753 | 11B |
| Traditional bluing (rust, nitre) | Controlled rusting and conversion, or molten-nitrate oxidation | Historical; overview only | 12 |
| Room-temperature ("cold") blackening | Copper–selenium deposit; **not an oxide** | Not a black oxide under MIL/AMS/ISO | 13 |

Plasma nitriding and low-temperature stainless surface hardening are outside the scope; they are mentioned only for comparison.

**Reading routes.** A reader new to the field should read Chapters 1–3, then the process chapter that applies, then Chapters 9, 14 and 15. A reader planning a line adds Chapters 4, 5 and 16. Chapter 2 sections 2.10–2.11 (nitrocarburizing) are needed only for Chapters 11A–11B.

### Hebrew–English terms

| עברית | English | Note |
|---|---|---|
| השחרה ניטרית / השחרה חמה | Hot alkaline (nitrate) black oxide | "Nitrate" here refers to the oxidizer in the bath, **not** to nitriding |
| השחרה קרה | Room-temperature (cold) blackening | A Cu–Se deposit, not an oxide |
| ניטרוקרבוריזציה פריטית | Ferritic nitrocarburizing (FNC) | Diffusion treatment; post-oxidation gives the black colour |
| חנקון / ניטרידציה | Nitriding | Diffusion of nitrogen only |
| כחלה (Bluing) | Bluing | Traditional processes, Chapter 12 |
| שכבת תרכובת | Compound (white) layer | ε / γ′ iron nitrides |
| אפיית שבירות מימן | Hydrogen-embrittlement relief bake | Chapter 9 |
| שמן מגן / חומר שימור | Supplementary preservative (oil, wax) | Not the same as a process sealer |
