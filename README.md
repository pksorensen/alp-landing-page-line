# Landing Page Line

An assembly line that produces an **epic, grounded landing page** (plain HTML/CSS/JS, no
build step) the way the best hand-built sessions do it — not the way generic automation does.

[![Import to Agentics Live](https://img.shields.io/badge/Import%20to-Agentics%20Live-FF6B00?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0xMiAyTDIgN2wxMCA1IDEwLTV6TTIgMTdsOCA0IDgtNE0yIDEybDggNCA4LTQiLz48L3N2Zz4=)](https://agentics.dk/import?repo=https%3A%2F%2Fgithub.com%2Fpksorensen%2Falp-landing-page-line)

## Why this line exists

A sibling line (`alp-business-scarfold-line`) leans on a divergent **aesthetic fan-out** to
maximise distinctiveness. Its own `examples/landing-pages/ANALYSIS.md` documents the result:
landing pages drifted into editorial oddities (a legal "Standing Order", a German-archive
dossier) because fan-out over-rotates on memorability — and a landing page is a
strongly-conventional medium where the scan path (hero → what → proof → CTA) is *itself*
information.

This line is the opposite bet, reverse-engineered from a hand-built session that turned out
genuinely great. Its distinctiveness comes from **truthful substance + one decided design
direction + actually looking at the rendered result**, not from refusing convention:

1. **Mine real, sourced proof-points** from the actual product — numbers are the persuasion.
2. **Freeze one brief + one design-system kit** before building, so a parallel fan-out stays
   coherent.
3. **Make the design call once** (no divergent fan-out).
4. **Review through independent adversarial lenses** with a structured findings schema.
5. **Render-verify by reading the actual pixels** — the step that catches the bugs every
   text reviewer misses.

## Stations

1. **Scout & Brief** — mine truthful proof-points + house design language; ask only the two
   human-only questions (language, brand); make the one design-direction call; emit the frozen
   `.agentics/BRIEF.md` contract. → *owner approves the brief.*
2. **Foundations (Copy + Design Kit)** — freeze the copy deck (`build/COPY.md`) and the
   design-system kit (`assets/styles.css` foundations + `build/KIT.md`).
3. **Build & Assemble** — fan-out one agent per section (scoped 3-file fragments), then stitch
   into `index.html` + `assets/styles.css` + `assets/main.js` and validate.
4. **Review & Polish** — four independent lenses (design / copy / a11y / technical) → ranked
   structured findings in `build/REVIEW.json` → mechanical polish pass.
5. **Render-Verify** — serve, screenshot desktop + mobile + per-section, *read the pixels*,
   fix what only rendering reveals, ship the artifact.

## Tunables

- **Proof discipline** (`proof_strictness`, default 0.85) — how hard every claim must be a
  real, sourced number vs an aspirational adjective.
- **Motion ambition** (`motion_ambition`, default 0.6) — how much signature interactive
  canvas work (the engineering discipline — DPR cap, visibility pause, reduced-motion
  fallback — is mandatory at every setting).

## Effort & orchestration (per-station)

The reference session ran at `/effort ultracode` and leaned on the Workflow tool. We dug into
*how much that mattered* and *whether a station can even set it*. Two findings shaped the
design here:

1. **The orchestration mattered; the raw effort barely did.** Breaking the result down: ~55%
   came from structure (frozen brief, sourced proof, render-verify), ~35% from the **Workflow
   primitive** (parallel fan-out staying coherent + the multi-lens schema), and only ~10% is
   attributable to the high thinking budget — and that 10% is a *ceiling* estimate, because the
   transcript's thinking blocks are encrypted and unreadable. The sharpest evidence: the
   high-effort review *missed* the most visible bug; the plain render-verify loop caught it.
   So the value is in **orchestration + structure**, not in turning up effort.

2. **Stations can't set model/effort today.** The job path
   (`server → pks-cli runner → vibecast → claude --dangerously-skip-permissions <prompt>`) has
   no `--model`, no `MAX_THINKING_TOKENS`, and no effort/Workflow-mode flag. The only per-station
   operator knobs that exist are `enable1mContext`, `autoApproveImageUploads`,
   `disableBackgroundTasks`. `/effort` is interactive-only and never reaches a job operator.

So this line splits the idea in two:

**Orchestration (ships today, no platform change).** "Use the Workflow tool to fan out / run
parallel lenses" is just prompt instruction — it lives in the station prompts (Station 3 builds
sections in parallel; Station 4 runs lenses in parallel) and in the advisory `_orchestration`
block on those stations. This is the lever that actually moved quality.

**Effort / model tier (advisory stub, pending platform support).** Each station carries an
advisory `operatorConfig._effort` + `_modelTier` (underscore-prefixed = annotation, ignored by
the runtime — same convention as the `enabled:false` gates). They encode where capability is
worth paying for vs. where a cheaper/faster tier is fine:

| Station | `_effort` | `_modelTier` | Why |
|---|---|---|---|
| 1 Scout & Brief | high | opus | load-bearing judgment (positioning, the design call, proof credibility) |
| 2 Foundations | medium | sonnet | craft, but bounded by the approved brief |
| 3 Build & Assemble | high | opus | orchestrator authors the Workflow + repairs seams (sections can run a tier lower) |
| 4 Review & Polish | medium | sonnet | bounded critique against a schema; breadth from parallelism, not depth |
| 5 Render-Verify | high | opus | diagnosing "looks broken" into a scoped fix is real visual judgment — not a cheap last step |

To make `_effort`/`_modelTier` *real* (a future platform change, justified mostly by
cost/speed tiering rather than quality), the plumbing is: extend `OperatorConfig`
(`src/apps/www-site/src/lib/store.ts`) → emit in `buildAgentDefinition`
(`src/apps/www-site/src/lib/agent-definition.ts`) → add to the `AgentDefinition` wire type
(`agentics-store.ts`) → export as env in the runner
(`external/pks-cli/.../AgenticsRunnerStartCommand.cs`, e.g. `ANTHROPIC_MODEL` /
`MAX_THINKING_TOKENS`) → optionally a `--model` flag in `vibecast` (`internal/stream/stream.go`
`buildClaudeCommand`). Confirm first that the job-mode `claude` binary actually exposes the
Workflow tool (depends on its version + the rendered `managed-settings.json`).

## Output contract

```
index.html              the deliverable
assets/styles.css        foundations + concatenated section styles
assets/main.js           concatenated, IIFE-guarded section behaviour
.agentics/BRIEF.md       the frozen source-of-truth contract
build/COPY.md            the frozen copy deck
build/KIT.md             the component-class contract
build/sections/<id>.*    per-section fragments (fan-out unit)
build/REVIEW.json        merged multi-lens findings
build/shots/*.png        render-verify screenshots
```

See `.agentics/specs/` for the brief contract, the section fragment contract, the findings
schema, and the render-verify loop.

## How to import

Click the button above, or navigate to:
```
https://agentics.dk/import?repo=https%3A%2F%2Fgithub.com%2Fpksorensen%2Falp-landing-page-line
```

---
*Designed for [Agentics Live](https://agentics.dk) — the agentic assembly line platform.*
