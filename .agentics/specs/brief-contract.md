# Spec — `.agentics/BRIEF.md` (the single source-of-truth contract)

**Status:** Normative. Every downstream agent in this line reads BRIEF.md *in full, first*.

The brief is the one artifact that makes a parallel fan-out produce a *coherent* page instead of N mismatched sections. It is authored by Station 1 (Scout & Brief), approved by the owner at the `brief-approval-gate`, and frozen thereafter. Stations 2–5 may **read** it but must not silently change positioning, palette, or proof-points — material changes go back to the owner.

## Required sections (the `brief-completeness-gate` checks these `## ` headings)

```
## Idea
One paragraph: what is this, for whom, and why it exists. The thesis in plain language.

## Positioning
The sharp contrast. Who the incumbents/alternatives are and the ONE thing this does
differently (the "we own the whole stack" / "the opposite verb" move). Name names.

## Audience
Primary persona + the buying/landing context. What they arrive wanting to find.

## Pillars
The 2–4 verbs/promises the page hangs on (e.g. "We gather / We visualize / We build").
Each pillar gets one line. These become the spine of the section list.

## Proof points
A markdown TABLE (header + ≥3 data rows). This is the persuasion. Every quantified claim that will
appear on the page lives here with a SOURCE. Columns:
| Claim (verbatim, with units) | Where it shows on the page | Source (repo path / command / artifact) | Aspirational? |
A claim with no source is either dropped or (only at low proof_strictness) marked
Aspirational = yes.

## Design direction
The ONE design-direction call (made by Station 1, not fanned out). House language to
inherit + this product's own signature motif. Includes:
- Palette tokens (`:root` custom properties, exact hex)
- Type scale intent (families, clamp-based sizing intent)
- The signature visual move (what makes this page unmistakably THIS product)
- Anti-patterns this page will never do

## Sections
Ordered list of the page's sections, each with: id (kebab-case, becomes the `<section id>`
and nav anchor), one-line purpose, and which pillar/proof it carries. This list is the
fan-out work list for Station 3.

## Tone
Voice, language (e.g. Danish/English), reading level, punctuation conventions
(comma decimals, no exclamation marks, etc.). Drives Station 2's copy deck.

## File contract
The exact output files and the section-fragment layout. For this line, always:
- `index.html`, `assets/styles.css`, `assets/main.js`  (the deliverable, no build step)
- `build/sections/<id>.{html,css,js}`  (per-section fragments, assembled in Station 3)
- `build/COPY.md`, `build/KIT.md`  (Station 2 foundations)
- `build/REVIEW.json`  (Station 4 findings)
```

## Two decisions are genuinely the owner's — ask, don't guess

Use a SINGLE `AskUserQuestion` for the only choices that aren't visual:
1. **Language** of the page (and copy conventions).
2. **Brand / product name** (and any non-negotiable positioning words).

Everything *visual* is decided by the line and *rendered, then shown* — never asked as text.
This render-first discipline is a hard preference: do not ask the owner to pick a palette,
font, or layout from prose. Make the call, build it, screenshot it, show it.

## Truthful-proof discipline

The brief must not inflate. If the Scout could not substantiate a number, it does not
become a headline claim. At high `proof_strictness` an unsourced number is a blocker.
This is the difference between a page that reads as credible craft and one that reads as
generic filler.
