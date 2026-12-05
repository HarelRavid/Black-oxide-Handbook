# Chapter 13 — Cold (Room-Temperature) Blackening

> 🛈 **Draft status:** study and engineering-planning content, not an approved work instruction. Sequences and values are inputs to a product-specific site WI, written from the supplier's current instructions and approved on site (Chapter 0).

Room-temperature blackening — "cold black", "cold blue" — darkens steel at ambient temperature in a few minutes, with simple equipment. It is widely used for touch-up, tooling and low-cost decorative finishing. It is **not black oxide**. The black film is a copper selenide deposit, not a conversion of the steel to magnetite (2.7). This chapter explains the chemistry and products, the procedure, the performance limits, its specification status and the selenium hazards.

> ⚡ **CAUTION — COMPLIANCE NOTICE.** Room-temperature selenium–copper blackening does **not** meet:
> - **MIL-DTL-13924F.** Class 1 requires "a boiling chrome-free alkaline oxidizing solution" [SPEC: §3.4]. The other classes are defined by their own oxidizing processes [SPEC: §1.2, Table I].
> - **SAE AMS2485M.** It requires immersion in aqueous **alkali oxidizing** baths [SPEC: §3.2.1, as reported].
> - **DIN 50938.** It explicitly excludes room-temperature blackening with acidic heavy-metal solutions [SPEC: DIN 50938 scope, as reported].
>
> A selenide finish supplied against a purchase order for "black oxide" to these specifications is a nonconformance, however black it looks [LIT: eng-tips practitioner warning, as reported in Phase 2 research]. Never use cold blackening to touch up or rework parts certified to these specifications without written customer approval.

## 13.1 Chemistry and Products

A typical room-temperature blackening solution contains [LIT: EP 0258202 A1]:

- selenium dioxide (selenious acid in solution);
- an inorganic copper salt, such as copper sulfate or copper nitrate;
- an inorganic acid, such as phosphoric, sulfuric, nitric or hydrochloric acid.

Patents describe variants with other acids, for example sulfamic acid (NH₂SO₃H) — an **inorganic** acid, not to be confused with the organic derivatives that IUPAC also groups under "sulfamic acids" [LIT: US Patent 4,728,365; IUPAC Gold Book, "sulfamic acids"; PubChem CID 5987]. One patent example lists, for a concentrate, 25–35 g/L SeO₂, 10–20 g/L CuSO₄·5H₂O, 5–15 g/L ammonium nitrate and 20–30 g/L sulfamic acid, diluted to 5–20 % by volume for use [LIT: Phase 2 research report, patent formulation — primary to verify].

**Film formation** (2.7) [LIT: Zhongcheng, *Plating & Surface Finishing* 2003]:

- either copper is first displaced onto the steel and then converted to selenide;
- or iron reduces selenite and copper ions precipitate black copper selenide directly (equations 2.7–2.8).

The phase is reported as CuSe by one study [LIT: Zhongcheng 2003] and as Cu₂Se by an encyclopaedic source [LIT: Wikipedia, "Black oxide"] (open question C4).

**Solution ageing.** Some iron from the workpiece dissolves into the solution, and a precipitate forms in the working solution as it is used [LIT: US Patent 4,728,365].

**Compound-layer variant.** One study phosphated steel at 30 °C, then blackened it at room temperature in a Se–Cu solution for about 8 min. Adhesion was much better than with single-layer cold blackening, and corrosion resistance was similar [LIT: Zhongcheng 2003].

## 13.2 Procedure (General)

The following outline is general. Always follow the product's instructions and SDS.

1. **Clean.** Degrease completely and remove rust and scale. The deposit forms only on clean, active steel [PRACTICE; LIT: Zhongcheng 2003 used a hot detergent clean and a sulfuric-acid derust].
2. **Rinse.**
3. **Blacken.** Immerse (or apply) at room temperature for the time stated by the supplier. Longer dwell produces smut, not a thicker useful film [SUPPLIER: Hubbard-Hall].
4. **Rinse** thoroughly.
5. **Dry thoroughly** before any heating [SUPPLIER: Hubbard-Hall].
6. **Topcoat — always.** Room-temperature black on steel always requires a topcoat (oil, wax or rust preventive). It can flash-rust after the water rinse [SUPPLIER: Hubbard-Hall].

## 13.3 Performance Limits

| Property | Data | Source |
|---|---|---|
| Nature | Not a true oxide; selenide deposit | [SUPPLIER: Hubbard-Hall]; [LIT: Zhongcheng 2003] |
| Thickness | ≈ 0.4 µm (estimate) | [SUPPLIER: Hubbard-Hall] |
| Abrasion resistance | Much lower than hot black; can be removed with a pencil eraser in a short time | [SUPPLIER: Hubbard-Hall] |
| Corrosion protection | None without a topcoat; can flash-rust after rinsing | [SUPPLIER: Hubbard-Hall] |
| Adhesion (single layer) | Poor in a 200-rub filter-paper test; good when applied over a phosphate layer | [LIT: Zhongcheng 2003] |
| Temperature stability | May be stable to ≈ 120 °C (250 °F) after rinsing and drying; in practice not used above ≈ 38 °C (100 °F) | [SUPPLIER: Hubbard-Hall] |
| On stainless | Rarely used; small parts (fasteners), colour coding, reduced reflectivity; larger stainless parts can give a sooty finish that rubs off | [SUPPLIER: Hubbard-Hall] |

> ✍ **AUTHOR'S NOTE — GOOD PRACTICE.** Treat cold black as a cosmetic touch-up, not a coating. Where a shop keeps cold black for tooling and fixtures, label it clearly, store it away from the production black oxide line and acid tanks, and keep it out of any work instruction for specification parts. That prevents its accidental use on a certified job.

## 13.4 Compliance — Summary

See the compliance notice at the head of this chapter. Legitimate uses:

- in-house tooling, fixtures, gauges (non-deliverable);
- commercial or decorative parts with no specification, where the customer accepts a room-temperature black;
- touch-up only where the customer has approved it in writing for the specific part and specification.

## 13.5 Touch-Up Use

Touch-up of scratches on black oxide parts with cold black is common practice in firearm and tool maintenance [LIT — practitioner sources]. On deliverable specification parts:

1. Check whether the drawing or specification permits touch-up at all. MIL-DTL-13924F contains no touch-up provision [SPEC: MIL-DTL-13924F].
2. If not permitted, the part must be stripped and reprocessed (6.9), or dispositioned through MRB.
3. If touch-up is approved, record the area, the product and the approval on the traveller and the certificate of conformance.

## 13.6 Selenium Safety

| Substance | Limit | Source |
|---|---|---|
| Selenium compounds (as Se) | NIOSH REL 0.2 mg/m³ TWA; OSHA PEL 0.2 mg/m³ TWA; ACGIH TLV (1993–94) 0.2 mg/m³ TWA | [LIT: NIOSH IDLH documentation, selenium compounds] |
| Selenium (as Se) | IDLH 1 mg/m³ | [LIT: NIOSH Pocket Guide, selenium] |
| Hydrogen selenide (H₂Se) | NIOSH REL and OSHA PEL 0.05 ppm (0.2 mg/m³) TWA; IDLH 1 ppm; flammable gas | [LIT: NIOSH Pocket Guide, hydrogen selenide] |

Key hazards:

- **Hydrogen selenide.** Contact of selenium compounds with strong acids can liberate H₂Se, the most toxic selenium compound [LIT: Phase 2 research report *(secondary)*]. Whether a particular product's selenium species releases H₂Se with a particular acid is a question for that product's SDS; the general warning is kept, and segregation and PPE are **not** relaxed on the basis of this note (open question E46). Selenium is listed as incompatible with acids and strong oxidizers, among others [LIT: NIOSH Pocket Guide, selenium]. **Segregate cold-black solutions from acid tanks and acid waste.**
- **Reporting.** Selenious acid is reported to be a SARA 313 reportable substance with a reportable quantity of 10 lb (US) [LIT: Phase 2 research report — verify for Israel].
- **Waste.** Rinse waters and spent solutions contain selenium and copper, both regulated in wastewater. Collect separately and treat or dispose of per local regulation (Chapter 15).
- **PPE.** Gloves and eye protection; ventilation; no eating or drinking in the area; wash hands. Follow the product SDS.

[FIG-13-01] Side-by-side cross-section comparison: (left) hot black oxide — magnetite converted from the steel surface, ≈ 1 µm, integral; (right) cold black — thin copper selenide deposit (≈ 0.4 µm) sitting on the steel, labelled "deposit, not oxide; soft; needs topcoat".
<small>AI prompt: "Two-panel schematic cross-section. Left panel 'Hot black oxide': grey steel with a thin black layer grown into the surface, label 'Fe3O4 conversion layer ~1 µm, integral'. Right panel 'Cold blackening': grey steel with a very thin dark layer sitting on top, label 'CuSe deposit ~0.4 µm — not an oxide, soft, needs topcoat'. Small eraser icon next to the right panel. Clean technical style, white background, sans-serif."</small>

## Chapter 13 — Key Points

- Cold blackening deposits copper selenide. It is not an oxide and not a conversion coating.
- It is thin (about 0.4 µm), soft, and gives no corrosion protection without a topcoat.
- It does not meet MIL-DTL-13924F, AMS2485M or DIN 50938. Using it on a "black oxide" order is a nonconformance.
- Keep selenium solutions away from acids: hydrogen selenide is extremely toxic (REL 0.05 ppm; IDLH 1 ppm).

## Chapter 13 — Sources

- MIL-DTL-13924F (2023) §1.2, §3.4, Table I; SAE AMS2485M §3.2.1 (as reported); DIN 50938 (as reported).
- EP 0258202 A1; US Patent 4,728,365.
- Z. Zhongcheng, "Compound-Layer Blackening of Steel at Room Temperatures", *Plating & Surface Finishing*, Dec. 2003.
- Hubbard-Hall, *Bob's Brain: Black Oxide*.
- NIOSH Pocket Guide (selenium; hydrogen selenide); NIOSH IDLH documentation (selenium compounds).
- Wikipedia, "Black oxide" (secondary).
