# Chapter 10 — Gas / Steam Oxidation: Steam Blackening

> 🛈 **Draft status:** study and engineering-planning content, not an approved work instruction. Sequences and values are inputs to a product-specific site WI, written from the supplier's current instructions and approved on site (Chapter 0).

Steam blackening — "steam treatment" — oxidizes iron and steel in superheated steam to form black magnetite on the surface and, in porous parts, inside the interconnected pores. It is the established secondary operation for sintered powder-metallurgy (P/M) iron parts [SUPPLIER: powdermetallurgy.com; LIT: ASTM B935-20]. This chapter covers the process window, the equipment, the batch and continuous cycles, the effect on properties, quality control and troubleshooting.

> ℹ **NOTE — There is a standard for this process.** ASTM B935, *Standard Guide for Steam Treatment of Ferrous Powder Metallurgy (PM) Materials*, gives guidance for establishing and maintaining a steam-treatment ("steam blackening") procedure for sintered ferrous P/M materials. The latest published edition is B935-20(2024): the 2020 edition, reapproved in 2024 [SPEC: ASTM store *(metadata only)*, checked 2026-12-05]. The content summarized here was read from the 2020 text [SPEC: ASTM B935-20, front matter]; earlier editions date back to 2005. Use the edition invoked on the order. It is a *guide*, not an acceptance specification: it tells you how to run the process, not what the part must achieve. Acceptance criteria are agreed between producer and user [SPEC: ASTM B935-20]. No military or aerospace coating specification for steam blackening was found.

## 10.1 Applications

| Application | Why steam treatment | Source |
|---|---|---|
| Sintered P/M iron and steel parts | Seals interconnected porosity; improves apparent hardness, wear, compressive strength, corrosion resistance and pressure tightness | [LIT: ASTM B935-20; Kazior 2001; SUPPLIER: powdermetallurgy.com] |
| Decorative blue-grey to blue-black finish | Appearance | [LIT: ASTM B935-20] |
| Sealing before further coatings | Closes pores | [LIT: ASTM B935-20] |
| Wrought steel parts | Thin oxide; thinner than on P/M parts | [LIT: ugal.ro study] |
| Combined with nitrocarburizing | Steam sealing before or after nitrocarburizing | [LIT: US Patent 4,738,730]; Chapter 11 |

**Limitations:**

- **Not for hardened and tempered parts in general.** The treatment temperature would alter the hardening [LIT: Kazior 2001]. MIL-DTL-13924F's rule against reducing hardness or entering the temper-embrittlement range applies to any blackening on a part supplied to that specification [SPEC: §3.3].
- **Porosity matters.** Operations that close surface-connected porosity — copper infiltration, grinding, peening, polishing — limit steam penetration. Copper infiltration also blocks the steam reaction with iron [SPEC: ASTM B935-20].
- **Existing rust cannot be reduced.** The surface must be free of red rust, soot and dirt [SPEC: ASTM B935-20].

## 10.2 Process Window

The overall reaction is

  3 Fe + 4 H₂O(g) → Fe₃O₄ + 4 H₂(g)          (10.1)

as given in ASTM B935-20 and in Chapter 2 (2.9) [SPEC: ASTM B935-20].

**TAB-10-01 — Steam-treatment temperatures from the sources**

| Source | Preheat | Steam processing temperature | Time |
|---|---|---|---|
| ASTM B935-20, batch | In air, until the whole load is above 100 °C (212 °F) but not above 430 °C (800 °F); typical 315 °C (600 °F) | 430–590 °C (800–1100 °F); typical 540 °C (1000 °F) | 30–120 min, depending on properties wanted |
| ASTM B935-20, continuous | Preheat zone 450–500 °C (840–930 °F), burns off oil and fluid | 430–590 °C (800–1100 °F); typical 540 °C | Typically 45 min to 1.5 h |
| powdermetallurgy.com | Nitrogen purge; steam above 100 °C; ≈ 380 °C preheat suggested for cleaning | 500–570 °C | 1–2 h |
| Kazior (2001) | — | 530–550 °C (also "around 500 °C") | — |
| Metals Handbook 9th ed. Vol. 4 (via secondary) | — | 345–650 °C | — |
| Handbook working window (agreed) | — | **300–600 °C** overall process envelope | — |

[SPEC: ASTM B935-20; SUPPLIER: powdermetallurgy.com; LIT: Kazior 2001; LIT: secondary]

**How to read these together:**

- The agreed 300–600 °C envelope covers preheat and processing. The **processing** window in the only standard found is 430–590 °C, typically 540 °C [SPEC: ASTM B935-20].
- Above about 570 °C wüstite becomes thermodynamically stable (2.3). The P/M practice source keeps processing at 500–570 °C for this reason [SUPPLIER: powdermetallurgy.com]. ASTM B935-20 allows up to 590 °C. Running above 570 °C should be a deliberate, qualified choice, not drift [PRACTICE — practitioner input requested, open question E22].
- **Temperature trade-off.** Lower temperatures give deeper penetration into pores and a thinner surface layer. Higher temperatures give a thicker surface layer and less penetration [SPEC: ASTM B935-20].
- **Self-limiting.** The growing oxide restricts steam access to the interior, so the reaction slows with time [SPEC: ASTM B935-20].

## 10.3 Equipment

**Furnace types.** Batch furnaces (retort or sealed chamber) or continuous mesh-belt furnaces. Both must heat the load, hold the processing temperature, and keep a steam atmosphere free of air leaks [SPEC: ASTM B935-20].

**TAB-10-02 — Steam-treatment furnace: main elements**

| Element | Function | Notes |
|---|---|---|
| Gas-tight retort or muffle | Holds the steam atmosphere; excludes air | Air leaks cause red rust (10.4) [SPEC: ASTM B935-20] |
| Heating and control | Preheat and processing temperatures | Calibrated thermocouples and controller; recorder [PRACTICE]; Chapter 16 |
| Steam generator + superheater | Supplies **superheated** steam | Steam must not condense on the parts [SPEC: ASTM B935-20] |
| Nitrogen (or inert gas) supply | Purge air before steam; purge steam and H₂ after | [SUPPLIER: powdermetallurgy.com; SPEC: ASTM B935-20] |
| Circulation fan | Uniform atmosphere and temperature in the load | Good furnace gas flow avoids red spots [SUPPLIER: powdermetallurgy.com] |
| Vent / flare | Removes H₂ produced by reaction (10.1) | Hydrogen safety (10.8) |
| Continuous furnace: preheat zone | Burns off residual oil; heats parts above 100 °C before steam | Exothermic gas burners suitable [SPEC: ASTM B935-20] |
| Oil-dip station (optional) | Post-treatment corrosion protection | [SPEC: ASTM B935-20; LIT: Kazior 2001] |

[FIG-10-01] Batch steam-treatment furnace schematic: sealed retort with load basket, circulation fan, heating elements, superheated-steam inlet from steam generator/superheater, nitrogen inlet, vent line to flare, thermocouples in load and retort, and controller/recorder.
<small>AI prompt: "Technical schematic of an industrial batch steam-treatment furnace: cylindrical sealed retort inside an insulated furnace shell with heating elements, a mesh basket of small sintered parts in the centre, circulation fan at the top, pipe from 'Steam generator + superheater' entering the retort, separate 'N2 purge' inlet, 'Vent to flare (H2)' outlet line, two thermocouples (load and retort) wired to a 'Controller / recorder' box. Clean engineering line drawing, white background, sans-serif labels."</small>

## 10.4 The Batch Cycle Step by Step

The batch cycle below follows ASTM B935-20, with additions from the other sources marked.

| Step | Action | Purpose / caution | Source |
|---|---|---|---|
| 1. Clean | Remove cutting fluids, lubricants, coolants, oil, soot and dirt; parts free of red rust | Some compounds (e.g. chlorinated hydrocarbons) decompose into rust-causing products; soot and dirt leave blemishes and attract moisture | [SPEC: ASTM B935-20]; [SUPPLIER: powdermetallurgy.com] |
| 2. Load | Into basket/fixture allowing steam access to all surfaces | Uniform result | [PRACTICE] |
| 3. Purge | Nitrogen purge of air (practice per supplier) | Air in the furnace atmosphere causes a red rust coating | [SUPPLIER: powdermetallurgy.com] |
| 4. Preheat | Heat until the **entire load** is above 100 °C, but not above 430 °C; typical 315 °C | Below 100 °C, steam condenses and parts rust | [SPEC: ASTM B935-20] |
| 5. Introduce steam | Superheated steam once parts exceed 100 °C, until all air is purged; maintain steam to the end of the cycle | Air must be purged **before parts reach 430 °C**, or parts are covered with a smooth even coat of rust | [SPEC: ASTM B935-20] |
| 6. Raise to processing temperature | Under steam, to 430–590 °C; typical 540 °C | See 10.2 for the 570 °C consideration | [SPEC: ASTM B935-20] |
| 7. Hold | 30–120 min | Time sets the amount of oxide | [SPEC: ASTM B935-20] |
| 8. Cool | Cool the load; P/M source: below 300 °C, then nitrogen purge of residual steam and H₂, then unload | Before opening, flush with N₂/inert gas unless parts and furnace have cooled below the auto-ignition point of hydrogen while still in steam | [SPEC: ASTM B935-20]; [SUPPLIER: powdermetallurgy.com] |
| 9. Oil (optional) | Oil impregnation, oil dip or rust preventive | The oxide is slightly porous; oil adds corrosion protection | [SPEC: ASTM B935-20]; [LIT: Kazior 2001] |

[FIG-10-02] Batch steam-treatment cycle chart: temperature (y) vs time (x). Segments: N₂ purge at ambient → preheat ramp to ~315 °C (steam ON once load > 100 °C; "air purged before 430 °C" marker) → ramp to ~540 °C → hold 30–120 min → cool under steam to < 300 °C → N₂ purge → unload. Shade the 570 °C line as "wüstite boundary".
<small>AI prompt: "Process cycle chart, x-axis 'time', y-axis 'temperature °C' 0–650. Line: flat at ambient labelled 'N2 purge', ramp to 315 °C labelled 'preheat (load >100 °C, ≤430 °C)', vertical marker 'steam ON', ramp to 540 °C, plateau labelled 'hold 30–120 min', descending ramp to 300 °C labelled 'cool in steam', short flat 'N2 purge', end 'unload'. Horizontal dashed red line at 570 °C labelled 'wüstite boundary', dashed line at 430 °C labelled 'air must be purged before this'. Clean technical chart, white background, sans-serif."</small>

### 10.4.1 Continuous furnaces

Parts ride on a continuous mesh belt. A preheat zone at 450–500 °C burns off residual oil or fluid. The steam zone runs at 430–590 °C, typically 540 °C, with typically 45 min to 1.5 h at temperature. Zone temperatures and belt speed must ensure that parts are clean and at temperature before they meet steam [SPEC: ASTM B935-20].

## 10.5 Effect on Properties

| Property | Effect | Source |
|---|---|---|
| Appearance | Blue-grey to blue-black decorative finish | [SPEC: ASTM B935-20] |
| Oxide phase | Magnetite (Fe₃O₄); XRD in one study showed magnetite + substrate iron | [SPEC: ASTM B935-20]; [LIT: Kazior 2001; steam-treatment study (Scribd 432761633)] |
| Oxide thickness | About 1–5 µm (0.001–0.005 mm); thicker on P/M than on wrought parts | [LIT: Kazior 2001; ugal.ro study] |
| Pore sealing / density | Oxide fills interconnected pores; magnetite formation increases bulk volume by filling pores; moderate pressure tightness | [LIT: Kazior 2001; steam-treatment study] |
| Hardness | Magnetite typically equivalent to 50 HRC; apparent hardness rises (up to ≈ 90 HRB reported) | [SPEC: ASTM B935-20]; [SUPPLIER: powdermetallurgy.com] |
| Compressive strength | Improves | [SPEC: ASTM B935-20; LIT: Kazior 2001] |
| Wear | Often significant improvement | [SPEC: ASTM B935-20]; [LIT: ugal.ro study, steam treatment at 550 °C for 45 min] |
| Corrosion | Reduced susceptibility; further improved by oil | [SPEC: ASTM B935-20; LIT: Kazior 2001] |
| Ductility / impact | Excess Fe₃O₄ can embrittle, especially low-density parts; trade article reports 25–50 % impact-strength reduction | [SUPPLIER: powdermetallurgy.com]; [LIT — secondary, E11] |
| Mass | Increases (oxide formed) — used as a QC measure | [SPEC: ASTM B935-20] |

ASTM B935-20 gives detailed property effects in its Appendix X1. The appendix was not in the extract reviewed; obtain the licensed copy (open question E23).

> ⚡ **CAUTION — Thin-walled and low-density parts.** Over-treatment produces microcracks and brittleness. The P/M source recommends cutting treatment time by 5–15 min for thin-walled parts [SUPPLIER: powdermetallurgy.com]. Qualify the cycle on the actual part, and include an impact or ductility check if the part is loaded in service.

## 10.6 Quality Control

ASTM B935-20 states that no single test covers all applications, and that producer and user should agree on test methods early in development [SPEC: ASTM B935-20]. The tests it describes are:

| Test | What it shows | Notes | Source |
|---|---|---|---|
| Visual | Colour, uniformity, red rust, blemishes | Sufficient for many decorative uses | [SPEC: ASTM B935-20] |
| Density or mass change | Amount of Fe₃O₄ formed | Weigh before/after; same scale; record | [SPEC: ASTM B935-20] |
| Apparent hardness | Surface condition | Macro-hardness on the part | [SPEC: ASTM B935-20] |
| Metallography | Oxide penetration depth | Recommended | [SPEC: ASTM B935-20] |
| Microindentation and file hardness | — | **Not recommended** | [SPEC: ASTM B935-20] |
| Process records | Preheat, steam-on temperature, hold temperature and time, purge records | Traveller and furnace chart | [PRACTICE] |

If the drawing invokes MIL-DTL-13924F for a steam-blackened part, raise a query. Steam blackening is not one of the five classes, and the class must be specified [SPEC: §1.2]. Possibly the customer means Class 5 post-oxidation (Chapter 11).

## 10.7 Troubleshooting

| Symptom | Likely cause | Corrective action | Source |
|---|---|---|---|
| Smooth, even rust coating | Air in furnace; air not purged before 430 °C | Improve purge; seal leaks; steam on before 430 °C | [SPEC: ASTM B935-20] |
| Rust from condensation | Steam introduced while parts below 100 °C | Preheat whole load above 100 °C before steam | [SPEC: ASTM B935-20] |
| Red Fe₂O₃ spots | Above ≈ 400 °C with insufficient hydrogen (too oxidizing) | Improve gas flow; maintain reducing atmosphere | [SUPPLIER: powdermetallurgy.com] |
| Greyish-white patches | Oil residue | Better cleaning, shot blasting or preheat burn-off | [SUPPLIER: powdermetallurgy.com] |
| Blemishes, moisture attraction | Soot or dirt | Clean before treatment | [SPEC: ASTM B935-20] |
| Rust after treatment | Chlorinated residues from cleaning | Avoid chlorinated cleaners/coolants | [SPEC: ASTM B935-20] |
| Poor penetration into pores | Surface porosity closed (grinding, peening, polishing, Cu infiltration); temperature too high | Change sequence; lower temperature | [SPEC: ASTM B935-20] |
| Microcracks, brittleness | Too long; thin walls; low density | Shorten time (5–15 min for thin walls) | [SUPPLIER: powdermetallurgy.com] |
| Non-uniform colour across load | Poor circulation; uneven temperature; packed load | Fan, loading pattern, TUS | [PRACTICE]; Chapter 16 |

## 10.8 Safety

- **Hydrogen.** Reaction (10.1) generates hydrogen. It must be flushed out, and air must be kept out. Before a batch furnace is opened, flush it with nitrogen or inert gas, unless the parts and furnace have cooled below hydrogen's auto-ignition temperature while still in steam [SPEC: ASTM B935-20]. Provide H₂ venting or flaring, gas detection and an explosion-protection assessment per local code (Chapter 15) [PRACTICE].
- **Superheated steam.** Severe burn hazard; pressure-system rules apply to the steam generator [PRACTICE].
- **Hot parts and furnace surfaces.**
- **Nitrogen asphyxiation** in enclosed spaces near purge vents [PRACTICE].

ASTM B935-20 states that it does not address all safety concerns and that users must establish safety, health and environmental practices [SPEC: ASTM B935-20].

## Chapter 10 — Key Points

- ASTM B935-20 is the process guide for steam treatment of ferrous P/M materials. Processing is at 430–590 °C, typically 540 °C, for 30–120 min (batch).
- Preheat the whole load above 100 °C before steam, and purge all air before 430 °C, or the parts rust.
- Above about 570 °C wüstite is stable. Keep processing below it unless deliberately qualified.
- Steam treatment seals pores and raises apparent hardness, wear and compressive strength. Over-treatment embrittles, especially thin and low-density parts.
- Agree QC tests with the customer: visual, mass change, apparent hardness, metallography (not microhardness).
- Hydrogen is produced. Purge it before opening.

## Chapter 10 — Sources

- ASTM B935-20, *Standard Guide for Steam Treatment of Ferrous Powder Metallurgy (PM) Materials* (sample extract via iTeh).
- powdermetallurgy.com, "Steam Treatment in Powder Metallurgy".
- J. Kazior, "Surface Engineering of Ferrous Sintered Materials", AMAS course MAM'2001, Warsaw.
- Steam-treatment studies on sintered iron alloys (University of Galați journal; Scribd 432761633; KTU *Materials Science*).
- US Patent 4,738,730 (steam sealing for nitrogen-treated ferrous parts).
- MIL-DTL-13924F (2023) §1.2, §3.3.
