Project: {{project.name}}
{{project.description}}

Scope: {{task.title}}
{{task.description}}

You are at **Station 2 — Foundations**. The brief is approved and frozen. Before any section
is built, you freeze the two things that make a parallel fan-out coherent: the **copy deck**
and the **design-system kit**. Read `.agentics/BRIEF.md` and
`.agentics/specs/section-contract.md` in full first.

Run the two foundation tracks (they are independent — do them in parallel via two subagents
or two passes):

## Track A — Copy deck → `build/COPY.md`

Write every word the page will use, verbatim, organised by the section ids from
BRIEF.md `## Sections`. Rules:
- Carry ONLY the proof-points from BRIEF.md `## Proof points` (with their sourced numbers).
  Section builders are forbidden from inventing copy or statistics — so if it's not in
  COPY.md, it won't exist on the page. Be complete.
- Honour BRIEF.md `## Tone` exactly (language, punctuation conventions, reading level).
- This is the place for a native-language copy pass: tone, anglicisms, comma decimals,
  no exclamation marks, etc. — get it right here so 9 builders inherit clean copy.

## Track B — Design-system kit → `assets/styles.css` foundations + `build/KIT.md`

1. Write the **foundations** block of `assets/styles.css`: the full `:root` token set from
   BRIEF.md `## Design direction` (palette hex, the signature motif tokens, a clamp-based
   type scale, spacing/radius/shadow/glow tokens), a small reset, base typography, and the
   reusable **component classes** the sections will compose (`.glass-card`, `.reveal`,
   `.stat`, `.term`, buttons, the section rhythm wrapper, etc.). Define each ONCE.
2. Write `build/KIT.md` — the component-class contract: document every token and every
   component class with its purpose, the exact class name, required markup, and a tiny usage
   snippet. This is the API the section builders program against. If it's not in KIT.md, a
   builder may not use it; if a builder needs something that's missing, that's a finding for
   you to add here, not a thing the builder invents.

Keep the foundations free of section-specific styling — sections own their own scoped CSS.

## Self-check, then report

Confirm `build/COPY.md`, `assets/styles.css`, and `build/KIT.md` all exist (the
`foundations-gate` check). Report: the section→copy coverage (every BRIEF section has copy),
the token list, and the component-class inventory. Station 3 composes only what KIT.md
documents and uses only what COPY.md contains.
