# Spec — Section fragment contract (the fan-out unit)

**Status:** Normative for Station 3 (Build & Assemble).

A section is the unit of parallel work. Each fan-out agent owns exactly one section and
emits exactly three files. Strict scoping is what makes parallel building *safe* and the
assembler's job *mechanical*.

## The three files

For a section with id `<id>` (from BRIEF.md `## Sections`):

```
build/sections/<id>.html   the <section id="<id>"> … </section> markup ONLY
build/sections/<id>.css    styles for this section ONLY
build/sections/<id>.js     behaviour for this section ONLY (may be empty)
```

## The COMMON preamble — every section builder is handed these rules

> You are building ONE self-contained section: `<id>`. Read `BRIEF.md`, `build/COPY.md`
> and `build/KIT.md` in full first. Then:
>
> 1. **Compose the kit, don't reinvent it.** Use the frozen component classes and design
>    tokens documented in `build/KIT.md` (`.glass-card`, `.reveal`, `.stat`, `.term`, the
>    `:root` custom properties, the type scale). Do NOT introduce new colors, fonts, or
>    spacing values — if you need one, it's missing from the kit and that's a finding for
>    the owner, not a thing you invent.
> 2. **Use only sourced copy.** Every word comes from `build/COPY.md`. Do not write new
>    marketing copy or invent statistics. If a number isn't in COPY.md, it doesn't appear.
> 3. **Scope your CSS.** Every selector is prefixed/scoped to this section
>    (`#<id> .thing`, or a `.<id>-*` class namespace). No bare element selectors that leak
>    (`section`, `h2`, `.card`). The assembler concatenates all section CSS — collisions
>    are your bug.
> 4. **Guard your JS.** Wrap behaviour in an IIFE. Scope DOM queries to
>    `document.getElementById('<id>')` and bail early if it's absent
>    (`const root = …; if (!root) return;`). No globals. The assembler concatenates all
>    section JS into one deferred file.
> 5. **Motion is disciplined.** Any animation: target 60fps, cap `devicePixelRatio`,
>    pause on `document.hidden`, and render a STATIC frame under
>    `@media (prefers-reduced-motion: reduce)`. Honour the `motion_ambition` injection.
> 6. **Accessibility from the start.** Semantic landmarks, one logical heading step,
>    AA contrast against the kit tokens, visible focus, `alt`/`aria` where needed.
> 7. **Anchors:** if your section is a nav target, its `<section>` carries `id="<id>"`
>    exactly as listed in BRIEF.md so nav links resolve.

## What the assembler (Station 3) does

1. Concatenate `build/sections/*.html` in BRIEF order into `index.html`'s `<main>`, wrapped
   by the chrome (nav + footer) section.
2. Concatenate `build/sections/*.css` after the `assets/styles.css` foundations
   (foundations = tokens + kit classes from Station 2). De-dupe any token that a builder
   re-declared; the foundation declaration wins.
3. Concatenate `build/sections/*.js` into `assets/main.js`, each IIFE intact, single
   `<script defer>` reference.
4. Fix integration **seams** (spacing rhythm between sections, duplicate ids, z-index).
5. Self-validate: `node --check assets/main.js`, and grep that every `href="#x"` resolves
   to an existing `id="x"`. (This is the `build-validates-gate`.)
