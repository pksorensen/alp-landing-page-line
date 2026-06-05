# Spec — Render-Verify loop (Station 5)

**Status:** Normative for Station 5. This is the station most automated attempts skip — and
the one that catches the bugs the text reviewers can't. **Rendering beats reading source.**

The whole point: an agent that only reads HTML/CSS will pass a page whose stat strip
overflows, whose hero is blank on mobile, or whose contrast collapses on the real
background. You only find those by serving the page, screenshotting it, and **reading the
actual PNG**.

## The loop

1. **Serve** the static files:
   ```bash
   python3 -m http.server 8080 >/dev/null 2>&1 &
   # or: npx serve -l 8080 .
   ```
2. **Shoot** desktop + mobile + per-section crops with Playwright. Borrow chromium from any
   available `node_modules` (e.g. the platform's www-site) or `npx playwright install chromium`.
   A minimal `build/shoot.mjs` (note: `import { chromium } from 'playwright'` — ESM):
   ```js
   import { chromium } from 'playwright';
   const browser = await chromium.launch();
   for (const [name, vp] of [['desktop',{width:1440,height:900}],['mobile',{width:390,height:844}]]) {
     const page = await browser.newPage({ viewport: vp, deviceScaleFactor: 2 });
     await page.goto('http://localhost:8080/index.html', { waitUntil: 'networkidle' });
     await page.screenshot({ path: `build/shots/${name}-full.png`, fullPage: true });
   }
   await browser.close();
   ```
   Also crop each `<section id>` individually (`element.screenshot()`) so you can inspect
   sections at full resolution.
3. **READ the PNGs.** Actually open each screenshot with the image-reading tool and look.
   Check: does the hero land? do stats fit their tracks? does mobile reflow (no horizontal
   scroll, tap targets ≥44px)? is the signature move visible? contrast OK on the real bg?
4. **Fix what you see.** Diagnose the CSS/JS, apply a scoped fix, **re-shoot, re-verify.**
   Loop until the pixels are right (hard-cap ~3 visual iterations, then escalate to owner).
5. **Confirm reduced-motion** renders a sane static frame
   (`page.emulateMedia({ reducedMotion: 'reduce' })`).
6. **Report** with the final screenshots attached and a short changelog of what the render
   pass caught that the text review missed.

## Artifacts this station produces

```
build/shoot.mjs            the capture script
build/shots/*.png          desktop + mobile + per-section crops (final, post-fix)
README.md                  how to run/preview the page
```

## Why it's a separate station, not a step

Making it its own gated station guarantees it happens. In the reference workflow it was the
render-verify pass — not any of the four text lenses — that caught the real layout bug.
Treat a green `review-panel-gate` as necessary-but-not-sufficient; the eyes are the gate
that matters.
