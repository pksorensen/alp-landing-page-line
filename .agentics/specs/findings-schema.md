# Spec — Review findings schema (`build/REVIEW.json`)

**Status:** Normative for Station 4 (Review & Polish). The `review-panel-gate` reads it.

The review runs N independent adversarial **lenses** in parallel. Each lens returns
structured findings against the schema below; Station 4 merges them, applies fixes for
every blocker/major (and clears the cheap minors), and writes the merged result to
`build/REVIEW.json`. Turning "make it good" into `{severity, where, issue, fix}` is what
makes the polish pass mechanical and auditable instead of vibes.

## The lenses (minimum four)

| Lens key      | Role                          | Looks for |
|---------------|-------------------------------|-----------|
| `design`      | Design critique               | hierarchy, rhythm, contrast, ornament density, whether the signature move lands, AI-median tells |
| `copy`        | Native-language copy          | tone vs BRIEF, anglicisms, punctuation conventions, claim credibility, CTA strength |
| `a11y`        | Accessibility (WCAG 2.2 AA)   | contrast, focus order, landmarks, reduced-motion coverage, aria, skip link |
| `technical`   | Technical correctness         | dead anchors, console errors, scoping leaks, unguarded JS, responsive breakpoints, perf |

Add more lenses if the idea warrants (e.g. `conversion`, `seo`). Each lens runs as its own
agent with a fresh context so the critiques stay independent.

## Per-finding schema (what each lens returns)

```jsonc
{
  "lens": "design",                 // one of the lens keys above
  "severity": "blocker",            // "blocker" | "major" | "minor"
  "where": "s02-stats",             // section id (or "global"); be specific
  "issue": "Stat values overflow their 180px grid track; '282/282' wraps and collides.",
  "fix": "Reduce --fs-stat in the 6-up grid, or widen the track to minmax(200px,1fr)."
}
```

Severity contract:
- **blocker** — broken, inaccessible, factually wrong, or visually broken. MUST be fixed.
- **major** — clearly hurts quality/credibility/usability. MUST be fixed.
- **minor** — polish; fix if cheap, else carry forward.

## Merged `build/REVIEW.json` (what Station 4 writes)

```jsonc
{
  "summary": { "blockers": 0, "majors": 0, "minors": 5, "errors": 0 },
  "lenses": ["design", "copy", "a11y", "technical"],
  "iterations": 1,
  "findings": [
    {
      "lens": "design",
      "severity": "major",
      "where": "s02-stats",
      "issue": "…",
      "fix": "…",
      "status": "fixed"            // "fixed" | "accepted-by-owner" | "open"
    }
  ]
}
```

The `review-panel-gate` passes only when every `blocker`/`major` finding has
`status` of `fixed` or `accepted-by-owner`. `minor` findings may remain `open` and carry
forward to the next run or to the owner's backlog.

## Important: the render-verify lens is NOT here

Text-based lenses read source. They miss things you can only *see* — a stat strip that
overflows, a hero that's invisible on mobile. That class of bug is caught in Station 5 by
actually rendering and reading the pixels. Station 4 is necessary but not sufficient; do
not skip Station 5 because the review "passed."
