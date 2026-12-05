# Chapter 7 — Mid-Temperature Black Oxide

> 🛈 **Draft status:** study and engineering-planning content, not an approved work instruction. Sequences and values are inputs to a product-specific site WI, written from the supplier's current instructions and approved on site (Chapter 0).

Mid-temperature black oxide systems operate below the boiling point of a conventional hot black bath: about 93–99 °C (200–210 °F) according to the supplier literature reviewed [SUPPLIER: Birchwood Technologies, Tru Temp 2nd Gen]. They are offered as a safer, simpler alternative to the 141–152 °C caustic bath. This chapter covers what the sources say about them, how a line differs from a hot black line, and — most important for a defense or aerospace shop — their specification status.

> ℹ **NOTE — Source base.** At the time of writing, almost all available information about mid-temperature systems comes from a single supplier's product pages and related patents. Claims are tagged [SUPPLIER] and are not repeated as fact. Before adopting such a system, obtain the full operating instructions, the SDS and independent test results (Chapter 14).

## 7.1 Chemistry and Supplier Systems

### 7.1.1 What the supplier states

**TAB-07-01 — Mid-temperature systems: supplier statements**

| Item | Tru Temp 2nd Gen (steel) | Tru Temp Stainless |
|---|---|---|
| Operating temperature | 93–99 °C (200–210 °F) | 93–99 °C (200–210 °F); supplier compares with 121–127 °C (250–260 °F) for traditional hot stainless black and says the bath "never reaches boiling/splattering temp" |
| Coating | "True magnetite"; "non-dimensional, 1 micron thick" | Black magnetite finish; ≈ 0.5 µm (0.000020 in) stated as "1 micron" on the page — see note below |
| Time | 30–35 min for the most common line | Under 1 h for the most common line |
| Line | 7 steps: clean, rinse, **activation**, rinse, blackening, rinse, sealing | 7 steps: clean, rinse, activation (dilute muriatic acid), rinse, blackening, rinse, sealing (rust-preventive topcoat) |
| Caustic | Claimed 80 % less caustic than competitors | Claimed 30–40 % less caustic; zero chrome |
| Water additions | "No violent reaction when water is added" | — |
| Sludge | "No salt blooming, sludge, or salt buildup around the tank" | — |
| Environmental | No EPA-regulated metals/ingredients; rinse waters generally sewerable after neutralization to pH 7–11; "no effluent treatment required" | SDS on page |
| Specification claims | MIL-DTL-13924F Class 1 (product page); MIL-DTL-13924E Class 1 and Class 4 (solution page); "AMS and MIL spec certifiable" | MIL-DTL-13924F Class 4 |
| Patent | US 12,497,684 B2 | — |

[SUPPLIER: Birchwood Technologies product and solution pages for Tru Temp 2nd Gen and Tru Temp Stainless]

> ℹ **NOTE — Thickness figure.** The stainless product page gives "0.000020" (1 micron)". 0.000020 in is about 0.5 µm, not 1 µm. One of the two figures is wrong. Treat thickness as unknown until confirmed by test (open question E18).

### 7.1.2 What the patents say about the mechanism

Patents associated with the mid-temperature technology describe a **hybrid conversion coating**: an iron/oxygen-rich intermediate coating, topped by a layer of magnetite. The second step is a reaction of the intermediate coating with nitrate or nitrite. The result is a brown or black finish formed under milder and safer conditions than conventional caustic blackening [LIT: US Patents 6,309,476; 6,576,346; 6,899,769]. This differs from the hot-bath route, in which magnetite forms directly at the steel surface via the Schikorr reaction (2.4).

The scientific gap identified in Chapter 2 remains: the direct Schikorr route to magnetite is kinetically hindered below about 100 °C [LIT: *Surfaces* 2019]. The handbook does not state that mid-temperature coatings are structurally or functionally equivalent to hot black oxide. That has to be shown by testing against the governing specification (open question C6).

## 7.2 Line Differences from Hot Black Oxide

| Aspect | Hot black (Chapter 6) | Mid-temperature (supplier statements) |
|---|---|---|
| Bath temperature | 141–152 °C, boiling | 93–99 °C, below boiling of the bath [SUPPLIER] |
| Control principle | Boiling point = concentration | Thermostatic temperature control (bath does not boil) — control method for concentration to be obtained from supplier [UNVERIFIED] |
| Activation | Usually none on carbon steel; Hubbard-Hall notes acid activation "usually omitted when meeting specs" [SUPPLIER: Hubbard-Hall, Black-Magic Infusion TDS] | Required step (acid activation) [SUPPLIER: Birchwood] |
| Water-addition hazard | Eruption hazard; engineered water feed | Supplier states no violent reaction with water additions [SUPPLIER] — still treat as hot caustic (Chapter 15) |
| Sludge | Regular desludging | Supplier claims none [SUPPLIER] |
| Heating | Large heat input; insulation; burner or heaters for 141–152 °C | Lower temperature; smaller heat input. The supplier's mini kit uses 1100 W hot plates and steel pails [SUPPLIER] |
| Effluent | Caustic, nitrite/nitrate; treatment per permit | Supplier claims sewerable after neutralization; local permit governs regardless |

> ⚠ **WARNING — Lower temperature is not low hazard.** A 95 °C alkaline oxidizing solution still causes serious thermal and chemical burns, and the activation step adds an acid. Apply the same PPE, eyewash and segregation rules as for hot black oxide (Chapter 15) until the SDS and a risk assessment justify any relaxation.

[FIG-07-01] Side-by-side comparison of a hot black line and a mid-temperature line: tank sequence, temperatures, and the extra activation step in the mid-temperature line.
<small>AI prompt: "Two horizontal process strips, one above the other. Top labelled 'Hot black oxide (Class 1)': tanks 'Clean' → 'Rinse' → '(Pickle)' → 'Rinse' → 'Black oxide 141–152 °C boiling' (shown with bubbles, red-orange) → 'Rinse' → 'Seal'. Bottom labelled 'Mid-temperature black oxide': 'Clean' → 'Rinse' → 'Activation (acid)' highlighted → 'Rinse' → 'Blackening 93–99 °C' (no bubbles, amber) → 'Rinse' → 'Seal'. Flat infographic style, white background, sans-serif labels."</small>

## 7.3 Compliance Position

This is the critical question for a shop serving defense and aerospace customers.

| Specification | Relevant wording | Implication for mid-temperature |
|---|---|---|
| MIL-DTL-13924F Class 1 | "Class 1 coatings shall be formed from a **boiling** chrome-free alkaline oxidizing solution" [SPEC: §3.4]; Table I: "1 or 2 tanks **boiling** at 285–305 °F (141–152 °C)" (approximate) | A bath operating at 93–99 °C that "never reaches boiling" [SUPPLIER] does not on its face meet "boiling". Table I is guidance, but §3.4 is a requirement |
| MIL-DTL-13924F Class 4 | Processed per the raw-material supplier's instructions; coating must meet the spec [SPEC: §3.6] | No temperature requirement in §3.6. Class 4 300-series must still pass 96 h salt spray before preservative [SPEC: §3.9] |
| SAE AMS2485M | Immersion "in one or more aqueous alkali oxidizing baths for times and at temperatures recommended by the chemistry manufacturer" (Rev L required boiling) [SPEC: AMS2485M §3.2.1, as reported] | The revision appears to admit non-boiling chemistries. A supplier states it collaborated with the SAE Council in 2024 to modernize AMS2485 [SUPPLIER: Birchwood] |
| ISO 11408 / DIN 50938 | Not reviewed in sufficient detail | To be checked |

> ⚡ **CAUTION — Do not accept a supplier's compliance claim as your compliance evidence.** The supplier's pages claim compliance with MIL-DTL-13924 Class 1 (E and F) and Class 4. Under MIL-DTL-13924F the *contractor* is responsible for all inspections and OQE [SPEC: §4.1]. For a Class 1 order, the word "boiling" in §3.4 is a requirement that a sub-100 °C bath does not literally meet. Before using a mid-temperature process on a MIL-DTL-13924F Class 1 order:
> 1. obtain written acceptance from the customer (and, where relevant, the government representative); and
> 2. qualify the process with the full test set: appearance, smut, oxalic acid, workmanship, HE where applicable, and any salt-spray or customer tests.
>
> This is open question B3. For AMS2485M orders, the position appears more favourable, but must be confirmed against the licensed text.

## 7.4 Operation, Control and Troubleshooting

**Supplier operating instructions (one product).** Birchwood's operating instructions for TRU TEMP 2nd Gen (document dated 01/2023, product numbers 611451, 611458, 611490) state [SUPPLIER: Birchwood, TRU TEMP 2nd Gen Operating Instructions, 01/2023]:

| Item | Instruction |
|---|---|
| Bath | 50 % concentrate by volume in tap water; operate at 93–99 °C (200–210 °F) |
| Equipment | Mild-steel tank, 25–50 mm insulation; 304 stainless immersion heater sized at 200 W per US gallon of bath; mild-steel or polypropylene racks, baskets and barrels; circulation and ventilation "desirable" |
| Sequence | Clean (supplier cleaner, 10–20 % v/v, ≈ 66 °C, ≈ 8 min) → flowing rinse 30 s → activate (supplier activator, room temperature, 0–10 min) → flowing rinse 30 s → blacken 15–30 min → flowing rinse 30 s → rust-preventive topcoat (solvent-based dry-to-touch, or water-soluble oil at 15 % v/v, ≈ 54 °C) |
| Control | Add clean water daily, with stirring, to restore level (DI or RO preferred). Check bath strength by **total-alkalinity titration** or the supplier's go/no-go test kit; the result sets replenishment |
| Contamination | Keep copper, brass, zinc and aluminium out of the bath |
| Not covered | Titration procedure, numeric control limits, replenishment quantities, analysis frequency, desludging, filtering, tank cleaning — obtain from the supplier (E47) |

The same document lists conformance with MIL-DTL-13924F Class 1, AMS2485L, ASTM D769 and ISO 11408. That is the supplier's statement; for Class 1 the "boiling" requirement of MIL-DTL-13924F §3.4 still applies as discussed in 7.3, and the shop's own OQE is required.

No mid-temperature task in this handbook requires the bath to boil; the maintenance plan for such a line uses the "M" rows of TAB-16-01.

Beyond the supplier's instructions, apply the general disciplines of this handbook:

- Pre-treatment and water-break per Chapter 5, plus the supplier's activation step.
- Fixed, qualified times and temperatures; calibrated temperature control and recording (Chapters 4 and 16).
- Fast transfer and thorough rinsing before sealing.
- The full QA test set per Chapter 14, including the oxalic acid test for Class 1.

## Chapter 7 — Key Points

- Mid-temperature systems operate at about 93–99 °C, with lower caustic content and an acid activation step [SUPPLIER].
- The mechanism below 100 °C is described in patents as a hybrid coating; equivalence to hot black oxide must be proven by test.
- MIL-DTL-13924F Class 1 still requires a *boiling* bath; AMS2485M (2024) appears not to. Get written customer acceptance before using mid-temperature on a Class 1 order.
- Supplier compliance and environmental claims are not OQE.

## Chapter 7 — Sources

- MIL-DTL-13924F (2023) §3.4, §3.6, §3.9, §4.1, Table I.
- SAE AMS2485M (2024) §3.2.1 — as reported.
- Birchwood Technologies: Tru Temp 2nd Gen product page and solution page; Tru Temp Stainless product page.
- Hubbard-Hall: *Black-Magic Infusion Powder TDS* (rev. 2020).
- US Patents 6,309,476; 6,576,346; 6,899,769; 12,497,684 B2 (cited by supplier).
- *Surfaces* 2019, 2(2), 216–228.
