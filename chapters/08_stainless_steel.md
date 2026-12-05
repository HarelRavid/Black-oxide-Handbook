# Chapter 8 — Black Oxide on Stainless Steel (Classes 2, 3 and 4)

> 🛈 **Draft status:** study and engineering-planning content, not an approved work instruction. Sequences and values are inputs to a product-specific site WI, written from the supplier's current instructions and approved on site (Chapter 0).

Stainless steels resist ordinary black oxide baths because of their chromium-rich passive film (2.6). MIL-DTL-13924F provides three classes for them, each with a different chemistry. This chapter explains how to choose the class, then covers each process, the chromic-acid dip and its chrome-free alternatives, and salt-spray compliance. Per the agreed scope, Class 3 (fused salt) is covered at overview level.


> ⚠ **SAFETY GATE — Classes 2 and 3 and the chromic dip are planning information only.** They involve hexavalent chromium and, for Class 3, molten salt. The make-up, operating and waste details in this chapter explain the process; they are not an operating procedure. Before operation: the supplier's current instructions and SDS for the specific product, a Cr(VI) exposure assessment under the law that applies (15.9.3), an approved waste route (TAB-15-04) and an approved emergency procedure.

## 8.1 Selecting the Class

**TAB-08-01 — Class selection for corrosion-resistant steels (MIL-DTL-13924F)**

| Class | Defined for (§1.2) | Usage guidance (§6.3.2–6.3.4) | Process (Table I, approximate) | Chromium compounds |
|---|---|---|---|---|
| 2 | Certain CRES tempered below 482 °C (900 °F) | 4XX series | Alkaline chromate: NaOH, NaNO₃, Na₂Cr₂O₇; 121 ± 5 °C (250 ± 10 °F); 30–45 min | Yes (bath and chromic dip) |
| 3 | CRES tempered at 482 °C (900 °F) or higher | 3XX and 4XX series | Fused salt: Na₂Cr₂O₇ and/or K₂Cr₂O₇; molten 399–454 °C (750–850 °F); 30 min | Yes (bath and chromic dip) |
| 4 | Other CRES | 300-series that can meet the salt-spray requirement; 4XX without a salt-spray requirement; effective on CRES of minimum 17Cr–7Ni; martensitic 400 and cast/malleable iron can be treated but will not meet salt spray | Proprietary alkaline compounds + water; 121–130 °C (250–265 °F); 15–30 min | No (chrome-free possible) |

[SPEC: MIL-DTL-13924F §1.2, §6.3.2–§6.3.4, Table I]

Decision guidance:

1. **The drawing decides.** If the class is specified, use it.
2. **Tempering temperature matters.** Class 3's molten bath at 399–454 °C must not exceed the part's tempering temperature. That is why Class 3 is restricted to CRES tempered at 482 °C or higher. The process may not reduce hardness or expose parts to their temper-embrittlement range [SPEC: §3.3]. MIL-HDBK-205A notes that Class 3 can be combined with tempering up to 482 °C (900 °F) [LIT: MIL-HDBK-205A §1.5].
3. **Chrome-free preference.** MIL-DTL-13924F prefers chrome-free finishes where all performance criteria can be met and documented [SPEC: §1.1]. Class 4 is the only stainless class that can be chrome-free.
4. **Salt-spray requirement.** Class 4 on AISI 300-series must pass 96 h salt spray before preservative [SPEC: §3.9]. This is the main qualification hurdle for Class 4 (8.7).

> ℹ **NOTE.** MIL-HDBK-205A (1985) describes only Classes 1, 3 and 4. Class 2 is not covered there [LIT: MIL-HDBK-205A §5.1]. Process guidance for Class 2 comes from the chemistry supplier.

## 8.2 Pre-treatment and Activation

Clean, rinse and descale per Chapter 5. For stainless:

- **Supplier sequences.** Martech's stainless/cast-iron product uses alkaline soak clean, rinse, acid pickle, rinse, then blacken [SUPPLIER: Martech, Blackon SS-C]. Birchwood's mid-temperature stainless process uses clean, rinse, activation in dilute muriatic acid, rinse, then blacken [SUPPLIER: Birchwood, Tru Temp Stainless].
- **Transfer.** After activation, move parts promptly to the blackening bath, before the passive film re-forms [PRACTICE — to confirm timing with supplier].
- **Class 3.** Parts must be completely dry before entering molten salt. MIL-HDBK-205A prefers abrasive blasting as the final cleaning step for this reason, or holding parts near the pot until the last moisture evaporates [LIT: MIL-HDBK-205A §5.3.3.2].
- **Fixtures.** Stainless fixtures may be used for acid steps [SUPPLIER: Hubbard-Hall white paper]. In mild-steel blackening tanks, insulate stainless baskets and barrels from the tank to avoid a galvanic cell [SUPPLIER: Martech].

## 8.3 Class 2 — Alkaline Chromate

**Process.** NaOH, NaNO₃ and Na₂Cr₂O₇ at about 121 ± 5 °C (250 ± 10 °F) for 30–45 min [SPEC: Table I]. The coating is oxidized "using chromated oxidizing compounds" [SPEC: §3.4].

**After blackening:**

1. Ambient water rinse [SPEC: §3.4.1].
2. Chromic-acid dip (8.6) [SPEC: §3.4.3].
3. Dry without further rinsing [SPEC: §3.4.3].
4. HE relief if ≥ 39 HRC [SPEC: §3.10].
5. Supplementary preservative [SPEC: §3.11].

**Tests:** coverage, colour and smut (§3.7); oxalic acid (§3.8); workmanship; HE where applicable [SPEC].

> ⚠ **WARNING — Hexavalent chromium.** The Class 2 bath and the chromic-acid dip contain Cr(VI) compounds. Cr(VI) is toxic and carcinogenic and is subject to strict occupational-exposure and environmental regulation (Chapter 15). Rinse water and spent baths require chromium reduction and precipitation before discharge [LIT: MIL-HDBK-205A §5.1.4 — described for Class 3 rinse].

Operating details for Class 2 (make-up, control, troubleshooting) were not found in the sources reviewed. They must come from the chemistry supplier (open question E20).

## 8.4 Class 3 — Fused Salt (Overview)

**Process.** Molten sodium and/or potassium dichromate at 399–454 °C (750–850 °F), about 30 min [SPEC: Table I]; molten salt not above 482 °C (900 °F) [SPEC: §3.5]. MIL-HDBK-205A gives 440–455 °C (825–850 °F) with potassium dichromate [LIT: MIL-HDBK-205A §5.3.3].

**Sequence** [SPEC: §3.5; LIT: MIL-HDBK-205A §5.3.3]:

1. Clean; parts **completely dry**.
2. Immerse in molten salt, about 30 min.
3. Withdraw, drain, air-cool 8–10 min.
4. Rinse in hot water at 88 °C (190 °F) (MIL-HDBK-205A: non-overflowing, with agitation).
5. Thorough cold rinse.
6. Dry with warm dry air.
7. Chromic-acid dip (8.6).
8. HE relief if required; preservative.

**Equipment notes (overview)** [LIT: MIL-HDBK-205A §5.2, §5.3.3]:

- A pot no larger than needed, with about 15 cm (6 in) of freeboard, inside a furnace.
- **No water feed.** Class 3 baths never receive water [LIT: §5.2.2].
- Ventilation: totally enclosed, with less air movement than aqueous tanks [LIT: §5.3.2.2.2].
- Temperature by thermocouple [LIT: §5.2.5].
- Make-up: charge about one-quarter of the salt, melt, then add similar portions, each only after the previous one has melted [LIT: §5.3.3.1].

> ⚠ **WARNING — Molten dichromate.** MIL-HDBK-205A gives these warnings for Class 3 [LIT: MIL-HDBK-205A §5.1.3, §5.1.4, §5.3.3]:
> - Any moisture on parts causes hazardous spraying or splattering.
> - A Class 3 bath solidifies at room temperature. When reheated, the liquid erupts through the top crust at about 232 °C (450 °F). Keep the furnace door closed until this happens, and open it only to insert or remove work.
> - Cold salts must be handled as toxic hexavalent chromium compounds.
> - For disposal, the molten salt is ladled into shallow trays to cool in thin layers. "THE SOLID SALT SHOULD NEVER BE STRUCK WITH A TOOL."
> - Wear an apron, long sleeves, gloves and a hood-type face shield over primary eye protection.
>
> Class 3 is included at overview level only. Setting up a Class 3 line requires the chemistry supplier's full instructions, a specific risk assessment and regulatory approval for Cr(VI).

## 8.5 Class 4 — Proprietary Alkaline (Chrome-Free Possible)

**Process.** Proprietary alkaline compounds plus water at 121–130 °C (250–265 °F), 15–30 min [SPEC: Table I], processed per the raw-material supplier's instructions [SPEC: §3.6]. MIL-HDBK-205A describes Class 4 as concentrated NaOH with proprietary sulfur compounds, forming an oxide–sulfide coating, at 121–127 °C (250–260 °F) [LIT: MIL-HDBK-205A §1.5].

**TAB-08-02 — Class 4 / stainless supplier data**

| Product | Substrates | Make-up | Temperature | Time | Notes | Source |
|---|---|---|---|---|---|---|
| Blackon SS-C (Martech) | Stainless (unspecified), cast iron, most mild/low-carbon steels | 570–600 g/L (4.75–5 lb/gal) | 120–126 °C (250–260 °F), boiling | 2–15 min | Chromium-free; states MIL-DTL-13924D Class 4. The replenishment text cites "285 °F", which conflicts with the stated range — verify with supplier | [SUPPLIER: Martech] |
| Tru Temp Stainless (Birchwood) | 200, 300, 400 series; 17-4PH | Concentrate | 93–99 °C (200–210 °F) | < 1 h line | Mid-temperature (Chapter 7); zero chrome; states MIL-DTL-13924F Class 4 | [SUPPLIER: Birchwood] |

Make-up and boiling-point control for an aqueous Class 4 bath follow the same principles as Class 1 (6.2, 6.3): cold water first, heat off, exhaust on, salt added slowly with stirring; water valve enabled only at the boil; water to lower and salt to raise the boiling point [SUPPLIER: Martech, Blackon SS-C].

**Coating behaviour** [SUPPLIER: Hubbard-Hall, Bob's Brain]:

- The stainless black is a mixture of oxides and sulfides of the alloying elements.
- It is duller than the base metal, because of the sulfides.
- Its thickness is estimated at about 0.4–0.6 µm.
- **Longer dwell is detrimental.** Over-processing can cause the coating to exfoliate at sharp angles such as a 90° bend.
- It adds no corrosion protection and may slightly reduce it, because of the sulfur. Water-displacing products or water-soluble oils can improve protection.

> ⚡ **CAUTION — Over-processing stainless.** Unlike carbon steel, where longer immersion mainly thickens the coating up to a plateau, stainless black can lose adhesion at sharp bends with excessive dwell [SUPPLIER: Hubbard-Hall]. Qualify the minimum time that gives full colour, and treat it as a maximum as well.

## 8.6 Chromic-Acid Dip and Chrome-Free Alternatives

### 8.6.1 The specified dip (Classes 2 and 3)

MIL-DTL-13924F §3.4.3 [SPEC]:

| Parameter | Requirement |
|---|---|
| Applies to | Classes 2 and 3 |
| When | After the cold-water rinse |
| Solution | 0.06 % chromic acid (8 oz CrO₃ per 100 gal water) |
| Temperature | 66–88 °C (150–190 °F) |
| pH | 2–3 |
| Time | ≥ 30 s |
| After | Dry **without further rinsing**, using warm dry air or a comparable process that prevents flash rusting or staining |

8 oz per 100 gal corresponds to about 0.6 g/L CrO₃ (226.8 g in 378.5 L) — consistent with 0.06 %.

**Equipment:** mild-steel tank heated by gas, electric or steam [LIT: MIL-HDBK-205A §5.2.4]; pH meter; temperature control. **Control:** check pH and temperature at each shift [PRACTICE]; replace when contaminated or out of pH range [PRACTICE].

### 8.6.2 Class 1 and Class 4

Class 1 must be sealed with non-chromated sealers [SPEC: §3.4.2]. MIL-DTL-13924F does not call for a chromic dip on Class 4 [SPEC: §3.4.3]. Class 4 follows the raw-material supplier's instructions [SPEC: §3.6].

### 8.6.3 Chrome-free alternatives

MIL-DTL-13924F's subject-term list includes "non-hexavalent chrome dip" [SPEC: §6.4], and the scope prefers chrome-free finishes where all performance criteria can be met and documented as OQE [SPEC: §1.1]. The Army Research Laboratory evaluated non-hexavalent-chromium alternative sealers for MIL-DTL-13924D black oxide on ferrous substrates, using a 24 h salt-fog performance objective [LIT: ARL-TR-8809, 2019].

> ⚡ **CAUTION — Substituting a chrome-free dip on Class 2 or 3.** §3.4.3 specifies a chromic-acid dip for Classes 2 and 3. The chrome-free preference in §1.1 applies "unless contraindicated by contract" and requires that "all performance criteria herein has been met and documented as OQE". A chrome-free substitute therefore needs (a) customer acceptance and (b) qualification evidence. The ARL report is background evidence, not a qualification of any specific product.

## 8.7 Salt-Spray Compliance (Class 4, 300-Series)

| Item | Requirement |
|---|---|
| Applies to | Class 4 coatings on AISI type 300-series CRES only [SPEC: §3.9, §4.4.3] |
| Condition of specimens | Before preservative, or after vapour degreasing [SPEC: §3.9, §4.4.3] |
| Method | 5 % salt spray (fog) per ASTM B117 [SPEC: §4.4.3] |
| Duration | 96 h [SPEC: §3.9] |
| Acceptance | No signs of corrosion [SPEC: §3.9] |
| ISO equivalent | ISO 11408: austenitic stainless only, 96 h NSS per ISO 9227, no preservative, no rust on the significant surface [SPEC: ISO 11408 §7.3, as reported] |
| Destructive | Yes [GOV-CHECKLIST: PDREP Addendum 2] |

The PDREP Class 4 checklist also asks about the specimen angle, interruptions in exposure and their cause, and the results of all tests [GOV-CHECKLIST: PDREP Addendum 2]. Record these on the salt-spray report (Chapter 14).

**Not covered by salt spray:** martensitic 400-series and cast irons processed in Class 4 baths will not meet the salt-spray requirement of austenitic steels [SPEC: §6.3.3]. MIL-DTL-13924F assigns Class 4 to 4XX steels "which do not have any salt spray requirements" [SPEC: §6.3.2].

> ✍ **AUTHOR'S NOTE — GOOD PRACTICE.** Because stainless black can reduce the base metal's corrosion resistance slightly [SUPPLIER: Hubbard-Hall], a 300-series lot can fail 96 h salt spray even with a uniform black appearance. Include salt-spray panels of the same alloy and surface condition in process qualification. During production, run them at the frequency agreed with the customer.

## 8.8 Troubleshooting (Stainless)

| Symptom | Possible cause | Action | Source |
|---|---|---|---|
| No blackening / patchy | Passive film not removed; delay after activation | Review activation and transfer | [SUPPLIER]; [PRACTICE] |
| Red tint | Slow transfer to rinse | Shorten transfer | [SUPPLIER: Martech] |
| Loose red oxide | Local overheating during heat-up | Mechanical agitation during heat-up | [SUPPLIER: Martech] |
| Coating flakes at sharp bends | Over-processing (dwell too long) | Reduce time to qualified minimum | [SUPPLIER: Hubbard-Hall] |
| Smutty/sooty finish that rubs off (room-temperature black on larger stainless parts) | Bath concentration/dwell | Adjust concentration and time | [SUPPLIER: Hubbard-Hall] |
| Salt-spray failure, 300-series | Alloy below 17Cr–7Ni; surface condition; contamination | Check alloy; review cleaning; requalify | [SPEC: §6.3.4] |
| Stainless part on steel assembly not blackened | Stainless does not blacken in Class 1 bath | Process stainless separately in a stainless process | [SUPPLIER: Du-Lite] |
| Eruption | Water into non-boiling bath; sludge under gas firing | Water only to boiling bath; desludge | [SUPPLIER: Martech] |

## Chapter 8 — Key Points

- Class 2 (alkaline chromate) and Class 3 (fused dichromate salt) contain Cr(VI) and are followed by a chromic-acid dip (0.06 %, 66–88 °C, pH 2–3, ≥ 30 s, no rinse after).
- Class 4 is proprietary, can be chrome-free, and requires 96 h salt spray without preservative on 300-series.
- Class 3 must never see water; it is covered here at overview level only.
- Stainless black is an oxide–sulfide; over-long immersion causes flaking at bends.
- Chrome-free substitutes for the Class 2/3 dip need customer acceptance and OQE.

## Chapter 8 — Sources

- MIL-DTL-13924F (2023) §1.1–§1.2, §3.3–§3.6, §3.9, §4.4.3, §6.3.2–§6.3.4, §6.4, Table I.
- MIL-HDBK-205A (1985) §1.5, §5.1–§5.3.
- Martech: *Blackon SS-C* product page. https://www.martechholdings.com/black-oxides-blackon-ss-c.html
- Birchwood Technologies: *Tru Temp Stainless* product page.
- Hubbard-Hall: *Bob's Brain: Black Oxide*; *Off-Colored Black Oxide Finishes* white paper.
- ARL-TR-8809 (2019).
- PDREP Mandatory Process Review checklist, Addendum 2 (MIL-DTL-13924D Class 4), Dec 2016.
- ISO 11408:1999 §7.3 — as reported.
