# Black Oxide Handbook

A standards-based engineering handbook for black oxide / nitrate blackening of ferrous metals: hot alkaline, mid-temperature, stainless, cold, gas/thermal oxidation and traditional bluing. It covers process chemistry, line set-up, process control, QA and testing per MIL-DTL-13924F, AMS2485M, ISO 11408 and DIN 50938, plus safety and maintenance.

> ⚠ **Status: draft v0.3 — a study and engineering-planning draft, not an approved work instruction.** It has not been validated on a line, and its safety, first-aid and waste content has not been approved by a safety officer, occupational physician or environmental authority. Site work instructions must be written per product from the supplier's current TDS/SDS and approved on site.

**Goal:** take a reader with no prior experience to an engineering understanding sufficient to plan a line, brief suppliers and specialists, write site work instructions from supplier data, and know every test the governing specifications require. Operational readiness is reached only through the site documents and approvals listed in Chapter 0 §0.1.1.

## Project phases
1. Repository ✅
2. Preliminary research ✅ — `research/`
3. Table of contents and structure ✅ — `STRUCTURE.md` (v0.2, approved 2026-12-04)
4. Chapter writing 🟡 Parts I–V drafted (Ch 0–16, incl. 11A/11B); Appendix A forms drafted; other appendices pending — `chapters/`; review guide in `REVIEW_NOTES_Part_I-IV.md`
5. Technical review 🟡 internal v0.1, v0.2; external reviews (GPT/Gemini brief, independent Hebrew review) dispositioned in `REVIEW_DISPOSITION_LOG.md`
6. Proofreading
7. Illustrations and images

## Repository layout
| Path | Content |
|---|---|
| `STRUCTURE.md` | TOC, scope, writing conventions |
| `OPEN_QUESTIONS.md` | Questions for practitioners / primary sources |
| `SOURCES.md` | Source and standards register (identifiers, revision, access level, verification status) |
| `REVIEW_DISPOSITION_LOG.md` | Disposition of every external review comment (accepted / modified / rejected, with reasons) |
| `appendices/` | Appendix A forms (templates) |
| `research/` | Research reports and verified standard findings |
| `sources/standards/` | Public-release standards (e.g., MIL-DTL-13924F) |
| `sources/legacy/` | Earlier Hebrew course material and handoff notes (reference only, not verified) |
| `chapters/` | Handbook chapters (Phase 4) |
| `figures/` | Figure prompts and images (Phase 7) |

## Ground rules
- Every requirement or number carries a source tag; nothing is invented.
- Unknowns go to `OPEN_QUESTIONS.md`, not into the text.
- Paid standards (AMS, ISO, DIN) are summarized, not reproduced.
