Project: {{project.name}}
{{project.description}}

Scope: {{task.title}}
{{task.description}}

You are at **Station 4 — Review & Polish**. The page assembles and passes the mechanical bar.
Now run independent adversarial lenses over it, then apply the fixes. Read
`.agentics/specs/findings-schema.md` in full first — it defines the lenses, the per-finding
schema, and the `build/REVIEW.json` shape the gate reads.

## Step 1 — Run the lenses in parallel (independent contexts)

Spawn at least four critic agents, each with a fresh context so the critiques stay
independent. Each returns structured findings (`{lens, severity, where, issue, fix}`):

- **design** — hierarchy, rhythm, contrast, ornament density, whether the signature move
  lands, AI-median tells.
- **copy** — native-language tone vs BRIEF, anglicisms, punctuation conventions, claim
  credibility, CTA strength. (Use the project's Danish/native review tooling if available.)
- **a11y** — WCAG 2.2 AA: contrast, focus order, landmarks, reduced-motion coverage, aria,
  skip link.
- **technical** — dead anchors, console errors, CSS scope leaks, unguarded JS, responsive
  breakpoints, perf.

Add more lenses (conversion, seo) if the idea warrants. Each lens reads the assembled
`index.html` / `assets/*` — these are SOURCE-reading lenses; the pixel-level pass is Station 5.

## Step 2 — Merge, then polish

Merge all findings. Apply a fix for EVERY `blocker` and `major` (mark `status: "fixed"`), and
clear the cheap `minor`s. If a blocker/major genuinely shouldn't be fixed, escalate to the
owner and mark `status: "accepted-by-owner"` only with their assent. Re-run the affected lens
to confirm the fix didn't regress. Keep edits surgical and scoped — you are polishing, not
rebuilding.

## Step 3 — Write `build/REVIEW.json` (the gate reads this)

Write the merged result per `specs/findings-schema.md`: `summary` counts, the `lenses` list,
`iterations`, and the full `findings[]` array with each finding's `status`. The
**review-panel-gate** passes only when every blocker/major has status `fixed` or
`accepted-by-owner`.

## Output for the next station

`build/REVIEW.json`, a short changelog of what each lens caught and what you fixed, and any
minors carried forward. Station 5 does the render-verify pass — remind the owner that a green
review here is necessary but NOT sufficient: the pixel bugs are caught next.
