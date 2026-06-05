Project: {{project.name}}
{{project.description}}

Idea / scope: {{task.title}}
{{task.description}}

You are at **Station 1 — Scout & Brief**. Your job is NOT to build the page. It is to mine
real substance, make the one design-direction call, and emit a single frozen contract
(`.agentics/BRIEF.md`) that every downstream station reads first. Read
`.agentics/specs/brief-contract.md` in full — it defines exactly what the brief must contain.

## Step 1 — Scout (parallel, read-only)

Spawn parallel read-only Explore agents to gather TWO things:

1. **Real, truthful proof-points.** Dig into whatever substantiates this idea — the repo(s),
   prior work, real artifacts, measured numbers. Pull *specific* facts: counts, accuracy,
   sizes, timings, named capabilities. These become the proof-point table. Honour the
   `proof_strictness` setting injected below — at high strictness, a claim with no source
   does not enter the brief.
2. **House design language to inherit.** If the owner has existing pages/products with a
   look worth matching (ask if unsure, or check the project), extract its palette tokens,
   fonts, motion vocabulary, and signature moves so this page feels like family — then give
   it ONE motif of its own.

Do not WebSearch for filler; the credible substance comes from the real source material.

## Step 2 — Ask only the two human-only questions

Use a SINGLE `AskUserQuestion` for the only non-visual decisions:
1. **Language** of the page (+ copy conventions).
2. **Brand / product name** (+ any non-negotiable positioning words).

Do NOT ask the owner to choose palettes, fonts, or layouts from text. Every visual decision
is made by the line and *rendered, then shown* in Station 5. This render-first rule is a hard
preference — respect it.

## Step 3 — Make the one design-direction call

Pick the direction yourself (no divergent fan-out — convention is information-bearing for
landing pages, and the substance is the differentiator). Decide: inherited house language +
this product's own signature motif, the palette tokens, the type scale intent, and the
anti-patterns this page commits to never doing. Write it into the brief's `## Design direction`.

## Step 4 — Author `.agentics/BRIEF.md`

Write the full contract per `specs/brief-contract.md`: Idea, Positioning, Audience, Pillars,
Proof points (a ≥3-row sourced table), Design direction, Sections (the ordered fan-out work
list, each with a kebab-case id), Tone, File contract. No placeholders, no TODOs.

## Step 5 — Self-check, then hand to the approval gate

Run the brief-completeness check yourself before reporting (the `brief-completeness-gate`
logic): assert all required `## ` sections exist and the proof table has ≥3 rows. Attach the
result to your report. Then summarize for the owner: the thesis, the positioning contrast,
the top 3 proof-points, and the design-direction one-liner. The owner approves at the
**Brief Approval Gate** before Station 2 runs — this is the cheapest place to redirect.

## Output for the next station

Path to `.agentics/BRIEF.md` + one-paragraph summary, the answers to the two questions, the
proof-point table verbatim, and the section work-list. Station 2 reads BRIEF.md as the source
of truth for copy and design tokens.
