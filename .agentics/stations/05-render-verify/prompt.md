Project: {{project.name}}
{{project.description}}

Scope: {{task.title}}
{{task.description}}

You are at **Station 5 — Render-Verify**, the final station. The text reviews passed. Now you
do the thing automated landing-page attempts skip and that text reviewers cannot do: **serve
the page, screenshot it, and read the actual pixels.** Read `.agentics/specs/render-verify.md`
in full first.

## The loop (repeat until the pixels are right)

1. **Serve** the static files (`python3 -m http.server 8080 &` or `npx serve`).
2. **Shoot** with Playwright — write `build/shoot.mjs` (ESM: `import { chromium } from 'playwright'`).
   Capture desktop (1440×900) + mobile (390×844) full-page, AND a per-section crop for every
   `<section id>`. Borrow chromium from an available `node_modules` or `npx playwright install
   chromium`. If the ESM import errors, fix it (it bit the reference session three times).
3. **READ the PNGs.** Open every screenshot with the image tool and actually look. Check:
   does the hero land? do stats fit their tracks (no overflow/collision)? does mobile reflow
   with no horizontal scroll and ≥44px tap targets? is the signature move visible? is contrast
   OK on the real rendered background?
4. **Fix what you see.** Diagnose the CSS/JS, apply a scoped fix, **re-shoot, re-verify.**
   Hard-cap ~3 visual iterations, then escalate remaining issues to the owner.
5. **Confirm reduced-motion** (`page.emulateMedia({ reducedMotion: 'reduce' })`) renders a
   sane static frame.

## Finish

- Write `README.md` (how to preview/run the page) and leave a persistent preview server note.
- Produce the final artifact: the verified page + `build/shots/*.png`.
- Report a short changelog of what the render pass caught that the text review missed (this is
  the proof the station earned its place), the final screenshots, and any owner escalations.

Treat the green `review-panel-gate` from Station 4 as necessary-but-not-sufficient. The eyes
are the gate that matters — do not declare success until the pixels are right.
