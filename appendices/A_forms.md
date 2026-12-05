# Appendix A — Forms (Templates)

> 🛈 **Draft status:** blank templates for adaptation into the site's quality system. They contain **no acceptance values**: every limit field is filled from the invoked specification, the supplier's instructions or the qualified process. A blank limit is a HOLD, not a field to complete by judgement. Field lists follow the requirements cited in Chapters 3, 9, 14 and 16; where a field is good practice rather than a requirement, it is marked (GP).

Numbering follows Chapter 0: FORM-01 contract review · FORM-02 bath log · FORM-03 titration worksheet · FORM-04 test record · FORM-05 HE bake record · FORM-06 calibration register · FORM-07 traveller · FORM-08 NCR · FORM-09 CAPA.

---

## FORM-01 — Contract Review

| Field | Entry |
|---|---|
| Customer / PO / line item | |
| Part number and revision; drawing revision | |
| Coating specification, **revision**, class (and grade/type if any) | |
| Other invoked documents (prime process spec, heat-treat spec, test methods) with revisions | |
| Material (alloy) and condition; **hardness** (HRC) and source of the value | |
| Heat-treat / tempering temperature (needed for Classes 3 and 5, and for bake selection) | |
| HE relief required? (≥ 39 HRC per MIL-DTL-13924F §3.10, or per invoked spec) — bake spec and cycle | |
| Stress relief before cleaning required? | |
| Supplementary preservative: specification and grade | |
| Sealer (Class 1): product and TDS revision; position relative to HE bake confirmed? (E41) | |
| Tests required, sampling plan, who tests (in-house / external lab) | |
| Test panels or production parts for destructive tests (agreed in writing?) | |
| Conflicts between documents found? → description, query sent, **documented decision** (Ch 0 §0.2.1) | |
| Missing information → HOLD until supplied (list) | |
| Certification and records required (CoC content, test reports, retention) | |
| Accepted by (name, function, date) | |

## FORM-02 — Bath Log (one per bath, per day)

| Field | Entry |
|---|---|
| Bath ID; product and **TDS revision**; applies-to code (B / M, TAB-16-01) | |
| Date; operator | |
| Start-up: crust mixed (B), level, exhaust on, water feed state | |
| Operating reading (boiling point for B; temperature for M) — time, value, instrument ID | |
| Operating window (from the product instructions / qualified process) | |
| Water additions: time, quantity, state of bath (must match TAB-06-04) | |
| Salt / concentrate additions: time, quantity, lot number | |
| Loads: time in, time out, load ID, return-to-boil time (B) | |
| Skimming / desludging: time, amount | |
| Abnormal events (foaming, eruption, contamination) → reference to NCR or incident report | |
| End of day: final reading, additions, cover on | |
| Reviewed by (supervisor), date | |

## FORM-03 — Bath Analysis (Titration) Worksheet

| Field | Entry |
|---|---|
| Bath ID; product; **supplier analysis method** reference and revision | |
| Sample: date, time, taken by, sampling point and temperature | |
| Analyte(s) as named by the supplier method | |
| Reagents: ID, concentration, standardization date, expiry | |
| Burette / pipette / balance IDs and calibration status | |
| Raw readings and calculation (show units) | |
| Result | |
| Control limits (from supplier — **blank = HOLD**, Ch 6 §6.4.3) | |
| Action taken (addition, quantity) and re-analysis result | |
| Analyst; reviewer; date | |

## FORM-04 — Test Record (per lot)

| Field | Entry |
|---|---|
| Lot number; traveller reference; spec, revision, class | |
| Sample size and selection (per sampling plan) | |
| Visual / coverage / colour — reference sample ID — result per sample | |
| Smut test — medium (white cloth / Whatman 40 per invoked spec) — result | |
| Oxalic acid test — reagent batch, preparation recipe reference, drop volume, observation time, result category vs the spec's own Figures 1–3 — photo ID | |
| Surface attack at 10× — result | |
| Salt spray (if required) — lab, accreditation, edition of method, hours, result, report no. | |
| HE test (if required) — ASTM F519 report no. | |
| Other tests (coating mass, condensation, Class 5 layer tests) — method, result | |
| Test state: before preservative / after degreasing (confirm) | |
| Accept / reject; inspector; date | |

## FORM-05 — HE Relief Bake Record

| Field | Entry |
|---|---|
| Lot(s) and part numbers; hardness | |
| Bake specification and cycle (temperature, time) as invoked | |
| Time coating completed (end of final rinse); time bake started; elapsed time vs the spec's limit | |
| Parts dry and **unoiled** at loading? Sealer applied? (only if approved — E41) | |
| Oven ID; TUS/SAT status (where required); chart / log reference | |
| Time at temperature achieved; deviations | |
| Springs / flexure parts not flexed before bake (MIL-DTL-13924F §3.10) | |
| Operator; reviewer; date | |

## FORM-06 — Measuring Equipment Register

| ID | Description | Range | Accuracy needed | Used for (process control / acceptance) | Calibration interval and basis | Last cal. | Next cal. | Status | Lots using it since last cal. (for containment, Ch 14.5) |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

## FORM-07 — Traveller (Process Route)

Steps follow master sequence TAB-04-01; strike out the branch not used.

| Step | Operation | Branch | Parameters (from WI) | Actual | Time | Operator |
|---|---|---|---|---|---|---|
| 0 | Incoming inspection; stress relief if required | Both | | | | |
| 1–3 | Clean, rinse, (pickle, rinse); water-break result and time | Both | | | | |
| 4 | Black oxide — bath ID, reading, immersion time | Both | | | | |
| 5 | Rinse | Both | | | | |
| 6A | Sealer | A | | | | |
| 6B | Dry | B | | | | |
| 7 | Samples pulled for smut / oxalic (no preservative) | Both | | | | |
| 8B | HE bake — FORM-05 reference | B | | | | |
| 9B | Sealer (only if approved — E41) | B | | | | |
| 10 | Preservative — spec and grade | Both | | | | |
| 11 | Final inspection — FORM-04 reference | Both | | | | |

## FORM-08 — Nonconformance Report (NCR)

| Field | Entry |
|---|---|
| NCR no.; date; raised by | |
| Lot(s), part numbers, quantity | |
| Requirement (document, revision, clause) and what was found | |
| Segregation / tagging done | |
| **Suspect period** — from last control proven good to detection (Ch 14.5) | |
| Other lots in the suspect period (including shipped) and their status | |
| Disposition (reprocess / scrap / return / use-as-is with customer approval) — MRB members | |
| Customer notification / approval reference | |
| Release to resume production — evidence and authorized person | |
| CAPA required? → FORM-09 no. | |

## FORM-09 — Corrective and Preventive Action (CAPA)

| Field | Entry |
|---|---|
| CAPA no.; source (NCR, audit, complaint) | |
| Problem statement | |
| Root-cause analysis (method and result) | |
| Corrective action(s), owner, due date | |
| Documents changed (WI, PM plan, training) | |
| Effectiveness check — criterion, date, result | |
| Closed by; date | |

---

## A.10 End-to-End Example — Illustrative, Synthetic Data

> ℹ **This example uses invented data to show how the forms connect. It is not a qualified process, and its numbers are not limits.** Blank limits stay blank because they come from documents the example does not have.

1. **Contract review (FORM-01).** PO for 200 gear shafts, drawing calls "BLACK OXIDE PER MIL-DTL-13924, CLASS 1". The drawing gives material 4140, but no hardness. → HOLD: query sent for hardness and the revision of MIL-DTL-13924. Customer replies: Rev F; hardness 40–44 HRC. → HE relief required (§3.10). The bake spec is not named → second query; customer names AMS2759/9 and confirms the sealer-before-bake question is to be answered by the sealer manufacturer (E41). Contract review signed only after both answers.
2. **Traveller (FORM-07).** Branch B. Steps 6A and 9B struck out (the sealer manufacturer has not confirmed bake compatibility, so no sealer is applied before the bake; whether it is applied after is the customer's decision, recorded).
3. **Processing (FORM-02).** Bath reading logged at each load; one load's return-to-boil time exceeded the qualified limit → load held; NCR-001 raised.
4. **NCR-001 (FORM-08).** Suspect period: that single load (later loads returned to boil normally; heater log shows a burner trip at that time). Disposition: strip and reprocess per 6.9. Root cause → CAPA-001 (burner flame-failure alarm not audible at the line).
5. **Bake (FORM-05).** Parts dried, unoiled, loaded; elapsed time between end of rinse and start of bake recorded against the AMS2759/9 limit (limit field filled from the licensed spec, not from this example).
6. **Tests (FORM-04).** Smut and oxalic samples pulled at step 7, before the bake and before any preservative. Oxalic results judged against MIL-DTL-13924F Figures 1–3.
7. **Calibration finding (FORM-06).** A week later the bath controller is found out of tolerance at calibration. FORM-06 lists every lot whose process control used it since the last in-tolerance calibration — including this lot, already shipped → NCR-002, customer notified per contract, impact assessed from the reference-thermometer readings logged on FORM-02.

What the example shows: every decision rests on a document or a recorded answer, and every missing value produced a HOLD rather than a guess.
