# Phase 7 — Figures and Illustrations: Production Plan

**Date:** 2026-12-05 (updated v0.3 after external reviews). **Scope:** the 28 figures already placed in Chapters 1–14, plus 14 proposed additions. **Goal:** technically correct, consistent, licence-clean figures that a reviewer can approve.

## 1. Principles

1. **Accuracy before beauty.** Every figure in this handbook carries technical content: temperatures, phases, flows, sequences. AI image models still mis-render text. One benchmark that required exact strings found that only 11 of 26 models rendered every required string exactly [img.ly GenAI benchmark, "AI text rendering: close is not shippable"]. Therefore:
   - **Charts, diagrams and flowcharts are drawn with code** (exact numbers, editable, vector).
   - **AI image models are used only for illustrative artwork**, and **all labels are added afterwards in a vector editor**, never left to the model.
2. **Inspection references must be real photographs.** The oxalic-acid reference panel and the defect atlas are used to accept or reject parts. AI-generated "photos" of coatings would be fabricated evidence. **No AI prompt exists for these figures in the chapters** (removed in v0.3); until real photos exist, the chapters show a grey placeholder marked "PLACEHOLDER — NOT FOR INSPECTION".
5. **No figure before its claim is closed.** A scientific diagram (e.g., FIG-02-05 Lehrer diagram) is produced only after the claim it shows has been verified and approved; quantitative diagrams are drawn from published data with permission, never freehand or by an image model.
6. **Explanatory vs evidence figures** are kept apart: every sidecar records which one a figure is.
3. **One house style** for all figures (§5).
4. **Every figure is reviewed** against the text by a technical reviewer before it is accepted (§6).

## 2. Figure Inventory and Production Route

Routes:
- **C = Code.** Python/matplotlib, Graphviz/Mermaid or hand-written SVG. Produced by Claude in this workspace and delivered as SVG + PNG.
- **AI+V = AI base art + vector labelling.** An image model produces unlabelled artwork; labels and callouts are added in Inkscape/Figma/Illustrator.
- **P = Real photograph or micrograph.** Taken at the line or lab.
- **V = Vector drawing by hand** (CAD-like plan views, if code is not convenient).

| Figure | Content | Route | Notes |
|---|---|---|---|
| FIG-01-01 | Conversion vs deposited coating cross-section | AI+V | Simple schematic; could also be C (SVG) |
| FIG-01-02 | Timeline of technology and standards | **C** | Dates must be exact |
| FIG-01-03 | Process family on temperature axis | **C** | Exact ranges from TAB-01-01 |
| FIG-01-04 | Process selection decision tree | **C** (Graphviz/Mermaid) | Text-heavy |
| FIG-02-01 | Three iron oxides swatches | C or AI+V | v0.3: wüstite shown as Fe(II) + some Fe(III), no fixed % bar |
| FIG-02-02 | Fe–O stability diagram (570 °C) | **C** | Schematic but quantitatively oriented; mark "schematic" |
| FIG-02-03 | Hot-bath mechanism at the surface | AI+V | Equations added as vector text |
| FIG-02-04 | Thin-film interference + temper colours | **C** (ray diagram + colour strip) | Colours from NBS LC630 sequence |
| FIG-02-05 | Lehrer diagram (Fe–N, pure iron) | **C from published data** | HOLD until metallurgist approval (E45); permission for redrawn data |
| FIG-02-06 | Nitrocarburized + post-oxidized cross-section | AI+V (explanatory) + **P** (evidence) | v0.3: no phase order inside compound layer; micrograph shown beside it when available |
| FIG-02-07 | HE vs caustic embrittlement | AI+V | Two-panel concept art |
| FIG-04-01 | Line plan view with HE branch | **C** (SVG) or V | Drawn from master TAB-04-01 |
| FIG-04-02 | Class 1 process flow with HE branch | **C** | Drawn from master TAB-04-01 |
| FIG-04-03 | Hot black tank cross-section | AI+V | Many callouts → vector labels |
| FIG-04-04 | Double counter-flow rinse | **C** | — |
| FIG-05-01 | Water-break pass/fail | AI+V now; **P later** | Easy to photograph at commissioning |
| FIG-06-01 | Make-up — principles common to all sources | AI+V | v0.3: 3 panels, not a procedure |
| FIG-06-02 | Boiling-point control (schematic) | **C** | No numeric axes; "analysis still required" |
| FIG-06-03 | **Defect atlas** | **P only** | Grey placeholder; no AI stand-in |
| FIG-07-01 | Hot vs mid-temperature line | **C** | — |
| FIG-09-01 | Post-treatment timeline (Branch A / B) | **C** | Drawn from master TAB-04-01; sealer position for Branch B open (E41) |
| FIG-10-01 | Batch steam furnace schematic | AI+V or C | — |
| FIG-10-02 | Steam cycle chart | **C** | Values from ASTM B935-20 |
| FIG-11-01 | Gas FNC line P&ID-style | **C** (SVG) | — |
| FIG-11-02 | Class 5 cycle chart + atmosphere bands | **C** | "per recipe" labels, no invented numbers |
| FIG-11B-01 | QPQ line flow | **C** | — |
| FIG-13-01 | Hot black vs cold black cross-section | AI+V or C | — |
| FIG-14-01 | **Oxalic acid reference panel** | **P only** | Judged against the invoked spec's own Figures 1–3; grey placeholder; no AI stand-in |

**Totals:**

| Route | Figures |
|---|---|
| Code (C) | 17 (some optional C/AI+V) |
| AI+V | 9 |
| Photographs (P) — inspection-critical | 2 |
| Photographs (P) — to replace AI later | 2 |

## 3. Proposed Additional Figures (14)

| New ID | Chapter | Content | Route |
|---|---|---|---|
| FIG-03-01 | 3 | Map of standards: MIL-DTL-13924F classes ↔ AMS2485M ↔ ISO/DIN ↔ AMS2759/x, AMS2753, B935 | C |
| FIG-03-02 | 3 | Anatomy of a spec (sections 1–6, binding vs not) | C |
| FIG-08-01 | 8 | Stainless class-selection flowchart (tempering temp, series, salt-spray) | C |
| FIG-08-02 | 8 | Chromic-dip station layout (pH, temp, no rinse after) | AI+V |
| FIG-11B-02 | 11B | Salt pot cross-section (pot furnace, aeration, crust, splash zone) | AI+V |
| FIG-11B-03 | 11B | TF1/AB1 control chart (cyanate/CN⁻/Fe windows) | C |
| FIG-12-01 | 12 | Rust-bluing cycle (rust → boil → card → repeat) | AI+V |
| FIG-14-02 | 14 | Lot / traveller flow with time stamps | C |
| FIG-14-03 | 14 | Salt-spray cabinet schematic (15–30° specimens, collectors) | AI+V |
| FIG-15-01 | 15 | Emergency layout: hot black tank, eyewash/shower ≤ 10 s, portable decontamination station (per approved procedure), segregated acid area | C (plan) |
| FIG-15-02 | 15 | PPE matrix pictograms | AI+V (icon set) |
| FIG-16-01 | 16 | SAT set-up on a bath controller (reference probe next to control TC) | AI+V |
| FIG-05-02 | 5 | Racking tilt: parts hung at an angle so that air and solution drain from blind holes and cavities (from the GPT/Gemini brief) | AI+V |
| FIG-02-08 | 2 | Conversion layer and preservative: oxide grown partly into the original surface, pores filled by oil (explanatory; no thickness values) | C (SVG) |

## 4. Which Model for Which Job

The image-model field changes every few months, so the choice below is a routing decision, not a permanent ranking. Several 2026 reviews make the same point [Dreamina 2026 comparison]. The state of the market as of November–December 2026:

| Model | Strength relevant to this book | Notes | Source |
|---|---|---|---|
| **GPT Image 2.x (OpenAI)** | Top of the Artificial Analysis text-to-image leaderboard in Nov 2026 (GPT Image 2.6 Sunburst); strong at precise generation and targeted edits | GPT Image 2 ≈ $0.19/image, ≈ 60 s; text rated excellent | [tech-insider.org, 13 Nov 2026]; [meowapps living benchmark] |
| **Nano Banana 2 / Pro (Google Gemini Image)** | Legible text, correct diagrams, "knowledgeable, structured visuals"; native 4K | Nano Banana 2 ≈ $0.04/image, ≈ 12 s | [meowapps]; [Dreamina]; [tech-insider.org] |
| **Ideogram 4.x** | Text and layout inside images | Use for pictograms with short text, if labels must be generated | [Picsart 2026]; [Dreamina] |
| **Recraft V3/V4** | Vector-style output (SVG) and accurate text | Useful for the icon set (FIG-15-02, FIG-06-01) | [fal.ai 2026] |
| **FLUX.2 / FLUX 3** | Layout control, high resolution | Alternative if fine composition control is needed | [Picsart 2026]; [fal.ai] |
| **Midjourney V8.x** | Aesthetics | **Not recommended** here: weakest on exact technical content | [Picsart 2026] |

**Recommendation:**
1. **Code figures (17 + ~7 new):** Claude produces them in this workspace as SVG (matplotlib / Graphviz / hand-written SVG), exported to PNG at 300 dpi. Numbers come straight from the chapter text. This is the most accurate and cheapest route.
2. **AI illustrations (9 + ~5 new): one primary model for style consistency.**
   - **Primary: Nano Banana Pro (Gemini 3 Pro Image)** — structured and technical visuals, legible text, low cost for iterations.
   - **Secondary: GPT Image 2.x** — for targeted edits ("move the burner", "remove the text") and as a second opinion when Nano Banana fails a figure.
   - **Icons/pictograms: Recraft** (vector output), so the icon set stays editable.
   - Generate **without labels** ("no text" in the prompt). Add all labels in the vector editor.
3. **Photographs (4):** shoot during commissioning and qualification:
   - the oxalic test on real panels, all three outcomes;
   - the defect atlas, from deliberately produced defects on scrap coupons;
   - a water-break pass/fail;
   - an etched micrograph of a Class 5 coupon.

**Budget estimate (AI part):** about 14 illustrations × 5–8 iterations ≈ 70–110 images. At $0.04–0.19 per image, the total is roughly **$5–20** [prices: meowapps]. Time is the main cost, mostly review and labelling.

## 5. House Style Guide (applies to every route)

| Item | Rule |
|---|---|
| Palette | Steel grey `#6B7280`, charcoal `#1F2937`, magnetite black `#111111`, hematite red-brown `#9A3412`, accent steel-blue `#1D4ED8`, warning amber `#D97706`, safety red `#DC2626`; white background |
| Font | One sans-serif family (e.g. Inter or Source Sans 3) — labels 8–9 pt at print size; Hebrew labels (15.9 only) in Assistant or Heebo |
| Line weights | 0.5 pt (detail), 1 pt (outlines), 1.5 pt (emphasis) |
| Sizes | Full width 170 mm; half width 80 mm (A4 layout) |
| Formats | Master: SVG (vector) or layered source; delivery: SVG + PNG 300 dpi; photos: JPEG/TIFF ≥ 300 dpi at print size |
| Units | °C first; °F only where a spec states it (as in text) |
| Labels | Exactly as in the text (same names, same numbers); "schematic — not to scale" where applicable |
| Placeholders | FIG-06-03 / FIG-14-01: grey box "PLACEHOLDER — NOT FOR INSPECTION"; no AI stand-in |

**AI prompt template** (prepend to each figure's prompt in the chapters):
> "Clean technical illustration for an engineering handbook, flat vector style, white background, muted industrial palette (steel grey, charcoal, steel blue accents), no text, no labels, no numbers, no logos, no people's faces, consistent line weight, isometric/cross-section as described: …"

## 6. Workflow and Quality Gate

1. **Brief.** Use the FIG entry in the chapter (content description + prompt). Add the house-style prefix.
2. **Produce.** By route C, AI+V or P.
3. **Label.** Add labels in vector from the chapter text. Never retype numbers from memory.
4. **Technical review.** Use the checklist (FORM to be added to the appendices):
   - Chemistry and physics correct (phases, colours, flow directions)?
   - Every number and label matches the text and its source tag?
   - Nothing invented (no extra equipment, no extra steps, no fake brand names)?
   - Safety depiction correct (PPE worn, water feed at back wall, etc.)?
   - Style guide followed?
5. **Record.** For each figure, a sidecar file `figures/FIG-CC-NN.yml` with: type (explanatory / evidence), claims it supports and their verification status, route, model and version (if AI), prompt, seed, date, editor, reviewer, approval date, source and licence/terms note.
6. **Integrate.** Replace the placeholder in the chapter with the image reference and caption. Keep the prompt in the sidecar, not in the printed book.

**Repository layout:**
```
figures/
  src/        # .py / .dot / .svg sources, layered AI art
  out/        # final SVG + PNG
  photos/     # originals (raw) + processed
  FIG-CC-NN.yml
```

## 7. Licensing and Confidentiality

- Check the commercial-use terms of the chosen AI model and platform at the time of generation, and record them in the sidecar.
- AI-generated images may have limited copyright protection in some jurisdictions. The vector labelling and composition add the human authorship [general note — legal advice not given].
- Photos taken at a customer or defense site may need permission. Do not photograph controlled parts or drawings.
- Do not upload customer drawings or controlled documents to any AI image service.

## 8. Proposed Sequence

| Step | Work | Who |
|---|---|---|
| 7a | Produce all **code** figures (≈ 24) as SVG/PNG and commit | Claude (this workspace) |
| 7b | Set up the house style; generate the **AI** illustrations (≈ 14) unlabelled; add labels | Harel / designer, using the primary model; Claude can draft the label layers as SVG |
| 7c | Technical review of 7a + 7b | Harel + practitioner |
| 7d | **Photographs** at commissioning/qualification (4) | Line / lab |
| 7e | Integrate into chapters; final layout | Claude + Harel |

## Sources

- img.ly GenAI Benchmarks, "AI text rendering: close is not shippable".
- Dreamina (CapCut), "Best AI Image Generation Models 2026: What Changed Overnight", Sep 2026.
- tech-insider.org, "Is GPT Image the best AI image model today?" (Artificial Analysis leaderboard, 13 Nov 2026).
- meowapps, "AI image model comparison" (living benchmark).
- Picsart, "Best AI image generators" / "Best AI image models" (2026).
- fal.ai, "10 Best AI Image Generators in 2026".
