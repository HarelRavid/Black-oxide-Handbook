# Chapter 16 — Maintenance and Calibration

> 🛈 **Draft status:** study and engineering-planning content, not an approved work instruction. Sequences and values are inputs to a product-specific site WI, written from the supplier's current instructions and approved on site (Chapter 0).

A blackening line produces conforming parts only while its baths, heaters, controls, rinses and instruments stay within their qualified condition. This chapter gives a preventive-maintenance (PM) schedule, the main maintenance tasks for tanks, furnaces and auxiliaries, and the calibration and pyrometry programme. Supplier manuals govern the details for each piece of equipment.

## 16.1 Preventive Maintenance Schedule

**TAB-16-01 — PM schedule, aqueous lines, with applicability**

Applies-to codes: **B** = boiling-controlled baths (Class 1; Classes 2 and 4 where the product's instructions use boiling-point control). **M** = mid-temperature (non-boiling) products, e.g. TRU TEMP 2nd Gen. **All** = every aqueous line. A task marked B is **not** applied to an M line: a mid-temperature bath is not brought to the boil. Each line's PM plan uses the same product identifier as its WI.

| Frequency | Task | Applies to | Source / basis |
|---|---|---|---|
| Each shift / start-up | Mix settled salts before heating; check probes for crystal build-up; keep automatic water feed disabled until the bath boils | B | [SUPPLIER: Du-Lite; Martech] |
| Each shift / start-up | Check level and freeboard; check exhaust running | All | [SUPPLIER: Du-Lite; Hubbard-Hall; Birchwood] |
| Each shift | Record boiling point and additions on the bath log; skim surface scum (≈ twice a day) | B | [SUPPLIER: Du-Lite; Hubbard-Hall; LIT: MIL-HDBK-205A] |
| Daily | Restore level with clean water (DI or RO preferred), with stirring; record operating temperature (93–99 °C for the product cited) | M | [SUPPLIER: Birchwood, TRU TEMP 2nd Gen instructions, 01/2023] |
| Each shift | Check rinse overflow; drain water from sealer tank petcock (next day) where a water-displacing sealer is used | All | [SUPPLIER: Du-Lite] |
| Daily (end of day) | Heat off, boiling stopped → desludge with hoe/scoop; salt additions; cover tank | B | [SUPPLIER: Du-Lite; Martech] |
| Per supplier | Desludging, filtering and tank cleaning — not covered in the instructions reviewed; obtain from the supplier | M | [SUPPLIER: Birchwood 01/2023 — silent]; E47 |
| Weekly | Activate and log eyewash/shower; inspect racks and baskets (cracks, non-ferrous contamination); inspect hoist; clean exhaust hood slots | All | [LIT: ANSI Z358.1 summaries]; [PRACTICE] |
| Per supplier method | Bath analysis (titration per supplier method); cleaner analysis | B | [SUPPLIER]; AMS2485M periodic tests |
| Per supplier method | Bath strength by total-alkalinity titration or the supplier's go/no-go kit; result sets replenishment. The instructions reviewed give no procedure, limits or frequency — obtain them | M | [SUPPLIER: Birchwood 01/2023]; E47 |
| Per invoked documents | System accuracy test (SAT) on bath temperature control and recording. The PDREP checklist asks about SAT twice a month; applicability to a given line is set by the invoked documents (16.3.2) | All, if invoked | [GOV-CHECKLIST: PDREP Addendum 1 *(applicability to be confirmed)*] |
| Monthly | Inspect tank walls and welds for corrosion/leaks; inspect insulation; inspect heaters (scale, sheath damage); check burner flame and safety valves; inspect bund | All | [PRACTICE]; [LIT: MIL-HDBK-205A] |
| Quarterly | Verify dial thermometers against a reference (16.3.2); calibrate controllers/recorders | All | [SUPPLIER: Du-Lite]; 16.3 |
| Per condition / schedule | Replace warm rinse before it becomes too contaminated; discard sealer/oil per supplier | All | [LIT: MIL-HDBK-205A §5.3.2.3.2] |
| 9–12 months (small tanks) / per analysis | Dump and remake black oxide solution | B | [SUPPLIER: Du-Lite] — large tanks: open question C2 |
| Annually | Inspect eyewash/shower full performance; exhaust airflow measurement at every hood; full electrical safety check | All | [LIT: ANSI Z358.1 summaries]; [PRACTICE] |

**TAB-16-02 — PM schedule, furnaces (steam, gas FNC) and salt pots**

| Frequency | Task | Source / basis |
|---|---|---|
| Each cycle | Purge verification; gas flows; alarms; effluent burner flame; record chart | [SPEC: ASTM B935-20]; [SUPPLIER: Surface Combustion; UPC/Nitrex] |
| Daily | Gas analyzer zero/span checks per manufacturer; gas-detector function check | [SUPPLIER: UPC/Nitrex]; [PRACTICE] |
| Weekly | Inspect fixtures (nitriding embrittles fixtures); door seals and air leaks (main gas-furnace maintenance item) | [SUPPLIER: Surface Combustion: "Gas maintenance: air leaks at seals"] |
| Per AMS2750 class | Instrument calibration; SAT; TUS (16.3) | [SPEC: AMS2750 — via Eurotherm summary] |
| Periodic | Retort/muffle inspection; fan; thermocouple replacement per sensor-life procedure | [SPEC: AMS2750F §3.1.4.4, as excerpted] |
| Salt bath (11B) | TF1: cyanate/cyanide/Fe analysis; regeneration; aeration check; desludge. AB1: nitrate/carbonate analysis; aeration and agitation; crust/sludge removal. Pot inspection | [SUPPLIER: TF-GR slides]; licensor |

## 16.2 Maintenance Tasks

### 16.2.1 Black oxide tanks and baths

- **Desludging.** Insoluble iron oxides settle as sludge; do not let it accumulate; lift it out with a hoe or similar tool [LIT: MIL-HDBK-205A §5.3.2.2.4]. Do it with the heat off and boiling stopped [SUPPLIER: Du-Lite]. Sludge under gas firing can cause overheating and violent eruption [SUPPLIER: Martech]. Record the amount removed; a rising trend shows iron or carbonate build-up.
- **Skimming.** Remove hydrated iron oxide scum with a steel dust-pan-type tool [LIT: MIL-HDBK-205A; SUPPLIER: Hubbard-Hall TDS].
- **Contamination.** Non-ferrous metals contaminate the bath; supplier restoring chemicals are available [LIT: MIL-HDBK-205A §5.3.2.2.6]. Aluminium contamination requires the solution to be discarded and the tank sandblasted [SUPPLIER: Du-Lite].
- **Dump and remake.** Small tanks every 9–12 months [SUPPLIER: Du-Lite]; otherwise on analysis trends and performance (oxalic results, colour). Disposal per 15.7. Never mix chemistries of different suppliers [SUPPLIER: Du-Lite].
- **Probes and heaters.** Remove crystal and scale build-up from probes and heaters [SUPPLIER: Du-Lite]. Scale on heaters reduces heat transfer and can cause local overheating and red film [SUPPLIER: Hubbard-Hall white paper].

### 16.2.2 Rinses and sealer tanks

- Replace rinse water before it is too contaminated to rinse effectively [LIT: MIL-HDBK-205A §5.3.2.3.2]. Define the trigger, e.g. conductivity or a fixed schedule from qualification [PRACTICE].
- Drain displaced water from water-displacing sealer tanks [SUPPLIER: Du-Lite]; replace the sealer per its supplier.

### 16.2.3 Furnaces

- Keep the steam atmosphere free of air leaks [SPEC: ASTM B935-20]. In gas nitriding, air leaks at seals are the main maintenance issue [SUPPLIER: Surface Combustion].
- Ammonia dissociators, effluent burners and analyzers per their manufacturers [SUPPLIER: UPC/Nitrex].

### 16.2.4 Spare parts and consumables

Keep in stock:

- thermocouples and controller spares;
- heater elements;
- water-feed valve and solenoid;
- burner parts;
- the supplier's replenishment salt and iron-control additive [SUPPLIER: Martech, Blackon-S-R];
- oxalic acid reagent;
- white cloths / Whatman 40;
- PPE;
- eyewash cartridges (self-contained units);
- for furnaces: analyzer spares, door seals.

## 16.3 Calibration and Pyrometry

### 16.3.1 Measuring equipment register

Every instrument whose reading affects acceptance must be listed in a calibration register, with a unique ID, range, accuracy, calibration interval, last and next calibration, and status label. Examples: bath controllers and recorders; reference thermometers; oven and furnace instruments; thermocouples; pH meter; balances; hardness tester; timers; salt-spray cabinet instruments; gas analyzers [PRACTICE].

### 16.3.2 Aqueous baths

> ⚠ **SAFETY GATE — Numbers in 16.3.2–16.3.3 are not yet requirements.** They come from a government checklist and from suppliers' summaries of AMS2750 *(secondary)*. A frequency or tolerance applies to a line only when an invoked document requires it, for that instrument type, sensor type and range. Until the applicable clauses are read in a licensed copy and the applicability is decided by the quality/metrology function (B6, E48), treat them as orientation.

Four different activities are often confused:

| Activity | What it checks | Typical evidence |
|---|---|---|
| **Calibration** | An instrument or sensor against a traceable reference, over its range | Calibration certificate |
| **Verification** | A quick check that an instrument still reads correctly at one point (e.g., boiling water) | Log entry; not a calibration |
| **SAT** (system accuracy test) | The whole measuring chain — sensor, lead, instrument — in place, against a test sensor and instrument | SAT record |
| **TUS** (temperature uniformity survey) | Temperature variation across the working volume of a furnace or oven | TUS report |


| Item | Requirement / guidance | Source |
|---|---|---|
| Bath controller and recorder | Calibrate. The PDREP checklist asks about SAT twice a month with a test instrument and sensor meeting specified accuracy tables; it is a surveillance checklist, not a requirement for every line | [GOV-CHECKLIST: PDREP Addendum 1 *(applicability to be confirmed — E48)*] |
| Indicating thermometer | Check frequently against a reference | [LIT: MIL-HDBK-205A §5.2.5] |
| Dial thermometer | Verify every 3 months in boiling water (100 °C at sea level); adjust, or record the offset. A single-point boiling-water check is a verification, **not** a calibration over the working range (≈ 141–152 °C for a hot black bath) | [SUPPLIER: Du-Lite]; [PRACTICE] |
| Automatic controller | Check against a reference thermometer (suppliers cite glass mercury thermometers — use a calibrated non-mercury reference instead) | [SUPPLIER: Hubbard-Hall TDS]; [PRACTICE] |
| AMS2750 applicability to aqueous tanks | Not confirmed | Open question B6 |

> ℹ **NOTE — Boiling-water check and altitude.** A boiling-water check reads 100 °C only near sea level. At altitude, water boils lower (Du-Lite cites 98.3 °C (209 °F) or less as the point at which to adjust the operating range) [SUPPLIER: Du-Lite]. Use a calibrated reference thermometer as the primary standard, and the boiling-water check only as a quick verification [PRACTICE].

### 16.3.3 Ovens and furnaces — AMS2750

AMS2750 covers pyrometric requirements for thermal processing equipment used for heat treatment: temperature sensors, instrumentation, equipment, SAT and TUS [SPEC: AMS2750D scope]. It applies to Class 5 furnaces (Chapter 11A), and typically to HE-bake and stress-relief ovens when an aerospace heat-treat specification invokes it [PRACTICE — confirm per customer].

Key elements (from supplier summaries of AMS2750H *(secondary)*; read the current revision in full). In "±X or ±Y %" tolerances, the governing rule for choosing between the two values is defined in AMS2750 itself and is not reproduced in the summaries; take it from the licensed text (E48):

| Element | Summary | Source |
|---|---|---|
| Furnace class / instrumentation type | Customer specifies instrumentation type and uniformity class; a higher class needs more precise instrumentation | [LIT: Nabertherm summary] |
| Thermocouple accuracy | Base-metal types J, K, N: ±1.1 °C or ±0.4 %; noble R, S: ±0.6 °C or ±0.1 % | [LIT: Eurotherm AMS2750H summary] |
| Control/recording instruments | ±1.1 °C or ±0.2 %; recorders digital, 0.1 °C readability | [LIT: Eurotherm] |
| Instrument calibration interval | Class 1 monthly; Classes 2–4 quarterly; Classes 5–6 semi-annually | [LIT: Eurotherm] |
| Sensor replacement | Procedures limiting sensor life and number of uses, based on SAT, TUS and other data | [SPEC: AMS2750F §3.1.4.4, as excerpted] |
| SAT and TUS | Periodic system accuracy tests and temperature uniformity surveys | [SPEC: AMS2750 scope] |

### 16.3.4 Salt-spray cabinet

Record cabinet temperature, collection rate and pH of the collected solution during each test, and calibrate the cabinet thermometer and pH meter. Target conditions are in 14.3.5 [LIT: CASRAI guide to ASTM B117].

### 16.3.5 Laboratory

- pH meter: calibrate with buffers before use (chromic dip pH 2–3; salt spray pH 6.5–7.2) [PRACTICE].
- Burettes, pipettes, balances: calibration per the laboratory procedure [PRACTICE].
- Reagents: oxalic acid solution prepared to a written recipe, dated, with a defined shelf life [PRACTICE].
- Hardness tester: daily verification on reference blocks; periodic calibration [PRACTICE].

## 16.4 Records

Maintenance and calibration records are OQE for the process (MIL-DTL-13924F §4.1). Auditors (prime, DCMA, Nadcap) commonly check calibration status of every instrument used on a lot, SAT records for bath controllers, and the maintenance history of the line [GOV-CHECKLIST: PDREP Addendum 1; PRACTICE]. Link each lot's traveller to the instruments used.

## Chapter 16 — Key Points

- Daily discipline (mix before heating, skim, desludge with heat off, log every addition) keeps a hot black bath safe and in control.
- Dump and remake on analysis and performance trends (Du-Lite: small tanks 9–12 months).
- Government checklists ask for SAT on bath controllers twice a month. Plan for it even before AMS2750 applicability is confirmed.
- Class 5 furnaces and bake ovens fall under AMS2750: furnace class, instrument calibration intervals, SAT, TUS, sensor-life control.
- Maintain a calibration register and link instruments to lots.

## Chapter 16 — Sources

- MIL-DTL-13924F (2023) §4.1.
- MIL-HDBK-205A (1985) §5.2.5, §5.3.2.
- PDREP Mandatory Process Review checklist, Addendum 1 (2016).
- Du-Lite, Hubbard-Hall, Martech product literature.
- ASTM B935-20; Surface Combustion FNC; UPC/Nitrex.
- AMS2750D/F records and excerpts; Eurotherm AMS2750H summary; Nabertherm AMS2750 summary.
- ANSI Z358.1 summaries (see Chapter 15).
- Tufftride/Tenifer licensor slides, TF-GR series (SRC-TFGR).
- CASRAI guide to ASTM B117.
