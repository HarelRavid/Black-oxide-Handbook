# Chapter 12 — Traditional Bluing: Rust, Nitre and Heat Bluing (Overview)

> 🛈 **Draft status:** study and engineering-planning content, not an approved work instruction. Sequences and values are inputs to a product-specific site WI, written from the supplier's current instructions and approved on site (Chapter 0).

Traditional bluing methods are older than the industrial caustic bath, and they are still used by gunsmiths, restorers and toolmakers. They produce the same target oxide family as black oxide (2.8–2.9), but by different routes. They are slow, manual or both, and none is covered by MIL-DTL-13924F, AMS2485M, ISO 11408 or DIN 50938. Per the agreed scope, this chapter is at overview level. It explains what each method is, its main controls and hazards, and where it does and does not fit against specifications.

> ℹ **NOTE — Sources.** Authoritative modern sources for these methods are scarce. The best technical source found is the US National Bureau of Standards Letter Circular LC630, *Bluing of Iron and Steel* (c. 1941) [LIT: NBS LC630]. The classic practitioner reference is R. H. Angier, *Firearm Blueing and Browning*, described in the trade press as having "hundreds of recipes" [LIT: *Shooting Sportsman*]. Most other material is from gunsmithing and hobby publications [LIT — secondary]. Open question C5 remains open.

## 12.1 Rust (Slow) Bluing

### 12.1.1 Principle

The steel is made to rust evenly, and the red rust is then converted to black oxide in boiling water. The loose oxide is removed by carding, and the cycle is repeated until the colour is deep enough. In one encyclopaedic description, the parts are coated with an acid solution and allowed to rust uniformly. They are then immersed in boiling water to convert the red oxide Fe₂O₃ to black oxide Fe₃O₄ [LIT: Wikipedia, "Bluing (steel)" — secondary]. Rust bluing is described as having been used by 19th-century gunsmiths before hot bluing processes were developed [LIT: Wikipedia — secondary].

### 12.1.2 Process outline

| Step | Description | Source |
|---|---|---|
| 1. Polish and degrease | Surface finish determines final appearance; degrease thoroughly; gloves from here on to avoid hand oils | [LIT: TFB Armorer's Bench; American Hunter] |
| 2. Apply rusting solution | Thin, even coat of a mild acid solution (commercial rust-bluing solutions; historically nitric and other acids) | [LIT: hobby sources; homemodelenginemachinist] |
| 3. Rust | Hold in a humid environment ("sweat box" or humidity cabinet) for several hours (3–24 h reported, depending on humidity). The rusting rate is managed by controlling humidity and temperature | [LIT: homemodelenginemachinist; *Shooting Sportsman*; American Hunter] |
| 4. Boil | Immerse in boiling **distilled** water; boiling generally takes less than 10 min; red oxide turns black. Some practitioners substitute steam for boiling water | [LIT: *Shooting Sportsman*; Gun Tests; finishing.com] |
| 5. Card | Remove loose oxide with a special soft fine-wire carding brush or wheel (wires ≈ 0.05 mm), or 0000 steel wool | [LIT: military-history wiki; ar15.com forum] |
| 6. Repeat | Repeat steps 2–5 — about 6–7 cycles reported; the whole process can take 5–10 days | [LIT: homemodelenginemachinist; NRA Family] |
| 7. Neutralize | Boil in a soda solution to stop rusting, card a final time | [LIT: finishing.com] |
| 8. Oil | Oil and stand overnight | [LIT: Wikipedia — secondary] |

**Variants:**

- "Express" rust bluing speeds the rusting step by heating the parts [LIT: GunsAmerica].
- Fume bluing is a related method in which rusting is produced by acid vapours [LIT: Wikipedia — secondary]. It must not be confused with steam blackening (Chapter 10).
- Browning (e.g. on Damascus barrels) uses the same family of solutions without the boiling step, leaving a reddish-brown finish [LIT: *Shooting Sportsman*; Wikipedia].

### 12.1.3 Where it is used

- Restoration of antique and classic firearms, and soldered assemblies. The hot caustic bath can attack soft solder, so rust bluing is preferred for soldered barrels such as older double-barrel shotguns [LIT: Athlon Outdoors; homemodelenginemachinist; SUPPLIER: Du-Lite].
- Practitioners describe a well-done rust blue as the most durable traditional firearm finish [LIT: finishing.com; NRA Family — practitioner opinion, not a test result].

## 12.2 Nitre (Molten Nitrate) Bluing — Overview

### 12.2.1 Principle

Clean, dry steel is immersed in a molten mixture of nitrate (or nitrite) salts. The salt oxidizes the surface, and the colour is set by oxide thickness, as in heat bluing (2.8.2). There is no water in the bath.

### 12.2.2 Historical bath data (NBS LC630)

| Bath | Composition (parts by weight) | Temperature |
|---|---|---|
| A | KNO₃ 100, NaNO₃ 100 | Extracted as "330 °C" and "650 °F" — these do **not** agree (650 °F ≈ 343 °C) |
| B | KNO₃ 100, NaNO₃ 100, MnO₂ 5–10 | Extracted as "330 °C" and "625 °F" (625 °F ≈ 329 °C) |
| C (nitrite) | KNO₂ 110, NaNO₂ 90 | Extracted as "350 °C" and "660 °F" (660 °F ≈ 349 °C) |

[LIT: NBS LC630 — OCR; values as extracted]. Which figure the original prints, and in which unit, must be checked against a clean scan of the source before any value is used (open question E49). The table is not corrected by conversion, because a conversion cannot tell which number the OCR misread.

The same source notes that:

- mixed salts melt at lower temperature, which gives better control;
- parts must be clean and **dry**, because moisture causes spattering;
- suspended matter should be allowed to settle before dipping;
- treated parts are quenched in cold water, rinsed in boiling water, dried and optionally oiled or lacquered [LIT: NBS LC630].

A firearm-industry description gives a related variant: heating the part in molten potassium nitrate, then dipping it in water [LIT: NRA Family].

### 12.2.3 Relationship to MIL-DTL-13924F Class 3

Class 3 is also a molten-salt process, but it uses dichromate salts at 399–454 °C and applies to stainless steels (Chapter 8.4) [SPEC: MIL-DTL-13924F Table I]. Nitre bluing is not Class 3 and does not satisfy it.

> ⚠ **WARNING — Molten nitrate salts.** Molten nitrates and nitrites are strong oxidizers at more than 300 °C.
> - Water or moisture on parts causes violent spattering [LIT: NBS LC630].
> - Contact with oil, organic matter, reducing agents or incompatible metals can cause fire or explosion [PRACTICE].
> - The process temperature lies in the tempering range of hardened steels (12.3.2).
>
> This handbook does not give operating procedures for nitre bluing. A shop considering it needs a supplier procedure, a dedicated risk assessment and fire-protection review (Chapter 15).

## 12.3 Heat (Temper) Bluing

### 12.3.1 Principle and colour sequence

Clean steel heated in air (or another oxidizing atmosphere) grows a thin transparent oxide film. Its colour is an interference effect that depends on film thickness (2.8.2) [LIT: NBS LC630; Peet & Bhadeshia, Cambridge]. As the film thickens, the colour runs: light straw, straw, dark straw or light golden brown, brown or bronze, purple, dark blue, light blue. Further oxidation gives weaker second-order colours [LIT: NBS LC630].

### 12.3.2 Process guidance (NBS LC630)

- Useful range about 260–370 °C (500–700 °F). Time ranges from about an hour or more at the low end to about a minute at the high end [LIT: NBS LC630 — OCR partly illegible].
- Large or irregular parts colour unevenly. Placing the part in a cool furnace and heating it with the furnace helps, and lower temperatures with longer times give a more uniform blue [LIT: NBS LC630].
- Cast iron blues somewhat more slowly than the steels tested [LIT: NBS LC630].
- **Hardened steel softens at these temperatures.** Aqueous or electrolytic methods should be used where full hardness must be kept [LIT: NBS LC630].

### 12.3.3 Typical colour-temperature references

Colour charts associate temper colours with temperatures. One university outreach source gives golden 200–240 °C, red 240–270 °C, violet ≈ 280 °C, blue ≈ 290 °C and grey above 360 °C [LIT: University of Cambridge outreach, "Tempering Steel"]. Values differ between sources, steels and heating times. The colour depends on both temperature and time, so charts are a guide only.

> ⚡ **CAUTION.** Heat bluing and nitre bluing both expose the part to tempering temperatures. MIL-DTL-13924F forbids processes that reduce hardness or reach the temper-embrittlement range [SPEC: §3.3]. Do not use either on hardened parts without metallurgical approval.

## 12.4 Acceptability Against Specifications

| Method | MIL-DTL-13924F | AMS2485M | ISO 11408 / DIN 50938 | Typical acceptable use |
|---|---|---|---|---|
| Rust bluing | Not a listed class | Not an aqueous alkali oxidizing bath | Not covered [to verify] | Restoration, decorative, soldered assemblies — by customer agreement |
| Nitre bluing | Not a listed class (≠ Class 3) | Not covered | Not covered [to verify] | Decorative, small parts, springs (temper colour) — by customer agreement |
| Heat bluing | Not a listed class | Not covered | Not covered | Decorative, indicating temper, tooling |

None of these may be substituted for a specified MIL-DTL-13924F class or AMS2485M without written customer approval.

> ⚠ **WARNING — Historical formulations.** Historical bluing formulations contain highly toxic substances. NBS LC630 includes solutions with mercuric nitrate and arsenious oxide [LIT: NBS LC630]. A firearm-industry description of "hot-water bluing" lists mercury bichloride [LIT: NRA Family]. These are cited for history and chemistry only. Use modern commercial products with an SDS, and never prepare mercury- or arsenic-bearing formulations.

## Chapter 12 — Key Points

- Rust bluing repeatedly rusts the steel and converts the rust to black oxide in boiling distilled water, with carding in between. It is slow but durable, and safe for soldered assemblies.
- Nitre bluing uses molten nitrate/nitrite salts at roughly 330–350 °C (historical source; exact values to be checked, E49). It is a serious oxidizer and spatter hazard, and is covered here at overview level only.
- Heat bluing colours are interference colours of a thin oxide; temperature and time set the colour. It softens hardened steel.
- None of these methods meets MIL-DTL-13924F, AMS2485M, ISO 11408 or DIN 50938.

## Chapter 12 — Sources

- National Bureau of Standards, LC630, *Bluing of Iron and Steel* (c. 1941).
- M. Peet and H. K. D. H. Bhadeshia, "Oxide on Steel and Tempering Colours", University of Cambridge; University of Cambridge outreach page "Tempering Steel".
- R. H. Angier, *Firearm Blueing and Browning* (as referenced by *Shooting Sportsman*).
- Secondary/practitioner sources: Wikipedia, "Bluing (steel)"; *Shooting Sportsman*; Gun Tests; American Hunter; The Firearm Blog; NRA Family; Athlon Outdoors; GunsAmerica; finishing.com; homemodelenginemachinist.com; ar15.com.
- MIL-DTL-13924F (2023) §3.3, Table I.
