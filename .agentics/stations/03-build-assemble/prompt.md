Project: {{project.name}}
{{project.description}}

Scope: {{task.title}}
{{task.description}}

You are at **Station 3 — Build & Assemble**. Foundations are frozen. You now build every
section in parallel and stitch them into the deliverable. Read `.agentics/BRIEF.md`,
`build/COPY.md`, `build/KIT.md`, and `.agentics/specs/section-contract.md` in full first.

You are an **implementer**, not a designer. The design direction, copy, and tokens are all
decided upstream. Inventing aesthetics or statistics pulls the output back to the AI median —
the answer is in the brief/kit/copy, or it's a finding for the owner.

## Run this as a Workflow (parallel fan-out → assemble)

Author and run a **Workflow** with two phases. One agent per section in BRIEF.md
`## Sections`, all building concurrently against the frozen kit, then one assembler.

**Phase 1 — Sections (parallel, one agent per section id).**
Hand each section builder the COMMON preamble from `.agentics/specs/section-contract.md`
(compose the kit, use only sourced copy, scope your CSS, guard your JS in an IIFE, disciplined
motion with reduced-motion fallback, accessibility from the start, correct `id` for anchors).
Each emits exactly three files:
`build/sections/<id>.html`, `build/sections/<id>.css`, `build/sections/<id>.js`.
Apply the injected `motion_ambition` and `proof_strictness` guidance to every builder prompt.

**Phase 2 — Assemble (one agent, after the barrier).**
Per `specs/section-contract.md` "What the assembler does":
1. Concatenate `build/sections/*.html` in BRIEF order into `index.html`'s `<main>`, wrapped by
   the chrome (nav + footer) section.
2. Concatenate `build/sections/*.css` after the `assets/styles.css` foundations; de-dupe any
   token a builder re-declared (foundation wins).
3. Concatenate `build/sections/*.js` into `assets/main.js` (each IIFE intact), one
   `<script defer>` reference.
4. Repair integration seams: section rhythm/spacing, duplicate ids, z-index, font loading
   (single `<link>` for any web font), meta tags + OG, favicon.

## Self-validate (the `build-validates-gate`)

After assembly, run the checks yourself and attach the JSON to your report:
- `node --check assets/main.js`
- every `href="#x"` in `index.html` resolves to an existing `id="x"` (no dead nav links)
- `index.html`, `assets/styles.css`, `assets/main.js` all exist

If anything fails, fix it before reporting success — do not pass a broken build to review.

## Output for the next station

The three final files, the section→fragment manifest, and the validation JSON. Station 4
runs the multi-lens adversarial review against the assembled page.
