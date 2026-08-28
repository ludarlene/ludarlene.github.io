# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

`ludarlene.github.io` — Darlene Lu's portfolio, served as a **static GitHub Pages site directly from `main`**. There is no site build step, bundler, or package.json at the root: every `.html` file is hand-written and deployed as-is. Pushing to `main` publishes.

It also contains one embedded, independent npm project — `ionexos-storybook/` — which is **source only, not part of the published site**.

> ⚠️ The parent `~/CLAUDE.md` (home-directory workspace) describes `ionexos-storybook` as HTML with CSS custom properties, BEM `ionex-` classes, and a `tokens/globals.css`. That is **stale/incorrect**. The real implementation is React + TypeScript + styled-components with a JS theme object (see below). Prefer this file for anything inside this repo.

## Commands

```bash
# Preview the static site (no build step exists)
python3 -m http.server 8000       # then open http://localhost:8000/

# Design system Storybook (separate npm project)
cd ionexos-storybook
npm install
npm run storybook                 # dev server on port 6006
npm run build-storybook           # static export to storybook-static/
npm run build                     # tsc -b && vite build — use this as the typecheck/lint gate
```

There is no test suite in this repo. `npm run build` (which runs `tsc -b`) is the only automated correctness check; run it after touching anything under `ionexos-storybook/src/`.

```bash
# Regenerate the YouTube watch-list data (normally run by CI, see below)
YT_API_KEY=... python3 scripts/fetch_videos.py
```

## Architecture

### 1. The static site — two tiers of pages

**Tier A — pages on the shared design system** (`index.html`, `project1`–`project5.html`, `logo-concepts.html`). These link `assets/css/darlene.css` + `assets/js/darlene.js` and hold only *page-specific* overrides in an inline `<style>` block. Anything reusable belongs in `darlene.css`.

**Tier B — standalone one-off pages**, each fully self-contained with its own inline CSS and unrelated to the design system: `finsage.html` (a recreation of a client reference design, kept as style reference), `Seaya.html`, `vpc2.html`, `ionexos-landing-v2_1.html`, `YTplaylist.html`, and the `moto-dashboard-3btn/` & `moto-dashboard-4btn/` HMI prototypes. Treat these as frozen artifacts — do not refactor them onto `darlene.css`.

`styles.css`, `assets/css/custom.css`, and `assets/js/main.js` are **legacy** — unused by Tier A. Don't add to them.

### 2. The `darlene.css` design system ("Mesh & Ink")

All tokens live in one `:root` block in `assets/css/darlene.css`. Use the variables, never literal values:

- Ink/paper: `--paper`, `--paper-deep`, `--card`, `--ink`, `--ink-soft`, `--ink-faint`, `--line`, `--line-strong`
- Accent: `--accent` (`#3457f0`), `--accent-soft`
- Mesh palette (pastel hero gradients): `--m-pink`, `--m-sky`, `--m-lav`, `--m-peach`, `--m-mint`
- Type: `--font-display` (Instrument Serif) · `--font-text` (Schibsted Grotesk) · `--font-mono` (Fragment Mono)
- Layout: `--w-page` (1160px), `--w-prose` (66ch), `--pad-x`, `--r-lg` (20px), `--r-md`, `--ease-out`

`assets/js/darlene.js` is the site's only shared script: an IntersectionObserver that adds `.is-in` to every `.reveal` element on scroll, with a `prefers-reduced-motion` short-circuit that reveals everything immediately. **Any new major block should carry `class="reveal"`** or it will render unanimated but styled for animation.

### 3. Case-study page template

`project4.html` is the canonical example — copy its structure for new case studies:

```
.site-header (.wordmark + .site-nav)
.case-hero   (.kicker → h1.display with one <i> italic word → lede → .case-meta dl → .case-cover figure)
.case-section × N, each opening with
    .section-marker  →  <span class="no">01 — Overview</span> + <span class="rule">
    h2
    .prose  /  .item-grid > .item-card (optionally .cols-3, .idx letters)
    .pull-quote  /  .stat-grid > .stat-cell
.next-project  (chain 1→2→3→4→5→1)
.site-footer   (.giant-mark oversized cropped "Darlene" wordmark)
```

For image-heavy sections use the figure primitives instead — `<figure class="case-figure">` wrapping a `<div class="frame">` (the bordered, rounded, clipped image well) plus a `<figcaption>` numbered `Fig. N — …`, or `.figure-grid` for a two-up pair. project1–project3 are the reference pages for those; project4 and project5 happen not to use them.

The home page's work grid uses a separate set of classes defined inline in `index.html`: `.work-grid` > `.work-card` with a color modifier (`.wc-blue`/`.wc-ink`/`.wc-pink`/`.wc-cyan`/`.wc-gray`), a span modifier (`.span-3`/`.span-2`), and internal `.wc-no` / `.wc-desc` / `.wc-tags` / `.wc-visual` / `.token-strip` parts. Cards are ordered NO. 01–05 and must stay in sync with the `next-project` chain in the case-study pages.

### 4. YouTube watch-list pipeline

`YTplaylist.html` is fully data-driven: it `fetch('videos.json')` at runtime and renders cards filtered by category.

`videos.json` is **generated, never hand-edited**. `.github/workflows/fetch-videos.yml` runs weekly (Mon 03:00 UTC) or on manual dispatch, executes `scripts/fetch_videos.py` with the `YT_API_KEY` repo secret, and commits any diff as `chore: refresh videos.json [skip ci]`. The script queries the YouTube Data API v3 across hardcoded `SEARCHES` keyword/category pairs (`ai`, `design`, `finance`), dedupes by video id, sorts newest-first, and caps at `MAX_TOTAL`. Output shape is deliberately terse — `{updated, videos:[{id, t, c, d}]}` — and `YTplaylist.html` depends on those exact short keys.

To change what appears in the watch list, edit the `SEARCHES` / `MAX_*` constants in `scripts/fetch_videos.py`.

### 5. `ionexos-storybook/` — IonexOS WebKit Design System v1.8

React 18 + TypeScript + styled-components 6 + Storybook 8 (Vite builder). ~31 components, tokens derived from Figma Variables of the IonexOS WebKit v1.8 file (key `pjsluBv5MvSilN9pg8vpvU`).

**Token layering — this is the important part.** `src/tokens/` builds up in order: `colors.ts` (raw primitives) → `semantic-colors.ts` (`semanticColorsDark` / `semanticColorsLight`, grouped as `background`/`button`/`text`/`primary`/…) → `theme.ts` composes primitives + semantics + `typography`, `shadows`, `layout` (breakpoints/spacing/radius) into `darkTheme` and `lightTheme` (light = dark spread with semantics swapped). Components read them through styled-components interpolation:

```ts
color: ${({ theme }) => theme.semantic.text.high};
padding: 0 ${({ theme }) => theme.spacing[4]};
```

Rules that follow from this:
- **Never hardcode a hex or px value** in a component — and consume the **semantic** layer, not `theme.colors` primitives.
- Both themes must work. `.storybook/preview.ts` wraps every story in `ThemeProvider` + `GlobalStyle` and exposes a `theme` toolbar global; **`dark` is the default**. Storybook's native `backgrounds` addon is disabled on purpose — the theme decorator owns the background.
- `src/styles/styled.d.ts` extends the styled-components `DefaultTheme`; if you add a token category to `theme.ts`, that declaration must follow.

**Component conventions:**
- One folder per component: `Component.tsx`, `Component.stories.tsx`, `index.ts`. Compound components get sibling files in the same folder (e.g. `Radio/RadioGroup.tsx`, `Toast/ToastProvider.tsx` + `ToastItem.tsx`, `Navigation/{SideNav,TopBar,Breadcrumbs}.tsx`).
- Export a `ComponentNameProps` interface, normally extending the matching intrinsic element's HTML attributes. Variant/size props use string literal unions named `ComponentVariant` / `ComponentSize`, with plain `sizeStyles` / `variantStyles` objects of `css` blocks keyed by that union, indexed inside the styled component — see `Button/Button.tsx` for the reference shape.
- Doc-comment each variant/size with the Figma variant it maps to (existing components do this).
- Stories: `tags: ['autodocs']` on the meta (autodocs is tag-driven in `main.ts`), then a `Playground` export with controls, semantic variant exports, and an `AllVariants` overview.
- `src/components/_shared/` holds cross-component internals (`FormField`, `Portal`, `useClickOutside`, `icons`); `src/components/_foundations/` holds token-visualization stories only.
- **`src/index.ts` is the public barrel and must be updated when adding a component** — it's grouped by the "Batch" phases tracked in `ROADMAP.md`; keep both in sync.

`ROADMAP.md` records what each batch delivered (states, variants, deliberate omissions like Datetime wheels or branded letter-loading animations) — read it before assuming a component is missing versus intentionally deferred.

## Notes

- `img/` is a flat, shared asset pool referenced by many pages — verify a filename exists before referencing it, and don't rename existing files.
- The repo has no `_config.yml`, `.nojekyll`, or `CNAME`. Adding directories or files whose names begin with `_` at the site root would be dropped by GitHub Pages' default Jekyll processing.
- Commit messages in history are short and lowercase (`update vcp`, `add background`); the automated ones use `chore: refresh videos.json [skip ci]`.
