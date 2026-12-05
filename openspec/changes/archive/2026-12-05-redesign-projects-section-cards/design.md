# Design

## Context

See `proposal.md` (Why/What). The live projects section (`index.html`, `es/index.html`, `cv/index.html`, `es/cv/index.html`) uses a full-card background image with a left-to-right token scrim (`styles/projects.css`). The approved Stitch reference ("MIGRATED COPY of Personal Portfolio Website Replica", desktop screen) shows a different card treatment: a two-column card (content left, browser-frame screenshot mockup right), a faint decorative watermark, a status chip, single-column highlight rows, and a tags+CTA footer. The site is static HTML/CSS (no JS framework/build, no Tailwind runtime), uses Material-3-style tokens in `styles/base.css`, and shares one stylesheet/component set across four audience/locale entry points with audience-specific copy (`site-audience-variants` spec).

## Goals / Non-Goals

**Goals:**
- Match the approved Stitch card layout/visual treatment while keeping the section fully static and compatible with the existing token/stylesheet structure.
- Apply one consistent card markup/CSS pattern across all four entry points, preserving each page's verified, audience-specific copy and framing.
- Keep imagery local and per verified project entry; keep no-JS visibility and existing navigation/anchor behavior.

**Non-Goals:**
- No new projects/content claims, no CMS/data model, no JS behavior, no carousel/filtering.
- No change to audience placement/framing rules, section headings/anchors, or other site sections.
- No pixel-perfect reproduction of Stitch hard-coded values where they conflict with existing tokens; token fidelity wins over Stitch literal colors.

## Decisions

- **Card structure (HTML):** Replace the `<img class="project-card-bg">` + overlay-content pattern with a card grid containing `.project-card-content` (meta/category/client/status, h3, description, highlights, footer/tags/link) and a `.project-showcase` containing a browser-frame mockup (`.project-browser-frame` > bar/dots/url + viewport > `<img>`). Add a decorative watermark element (e.g. `.project-card-bg-watermark`) as a card-level decorative node. Alternative considered: keep the full-bleed image and only tweak the scrim; rejected because it does not match the approved design and keeps the image as background rather than an explicit screenshot.
- **Styling:** Implement in `styles/projects.css` using existing tokens (`--md-sys-color-*`, `--font-*`, `--radius-*`, `--transition-*`). Card becomes `display:grid; grid-template-columns:minmax(0,1.2fr) minmax(0,0.95fr); gap:2.5rem; align-items:center;` with surface/border/radius matching the design language. Decorative mockup chrome uses neutral dark surfaces/borders derived from existing tokens/rgba (not remote assets). The status chip keeps a green "live/reference" accent but is expressed as CSS (small dot + tinted background/border) with accessible text unchanged. Alternative considered: importing Tailwind or copying Stitch's full stylesheet; rejected (stack mismatch, bloat, conflicts).
- **Images:** Use existing local project screenshots (`images/projects/oceanpool.png`, `images/projects/fresnal.png`) as the mockup `<img>` per card, with explicit `width`/`height`, `loading="lazy"`, `decoding="async"`, and meaningful/empty alt per context (decorative treatment is not announced; the screenshot itself carries the card's visual reference—use `alt=""` only if the surrounding text fully conveys the project and the image is purely decorative; otherwise a short project-name alt). Keep files local. Observed issue to confirm during apply: `cv/index.html` and `es/cv/index.html` currently use `fresnal.png` for the Ocean Pool card while portfolio pages use `oceanpool.png`; map each card to its correct local screenshot.
- **Responsive behavior:** Collapse card to one column at `<=1024px` (mockup stacks below content), reduce padding at small widths, keep highlights single-column (matches Stitch) and footer wrapping. Reconcile with existing `styles/responsive.css` project rules (currently forces 1-col highlights and adjusts footer/padding) so there is one coherent breakpoint story.
- **Cross-page consistency:** Same structural markup/classes on all four pages; only localized/ audience-specific text, link label (`View site`/`Ver sitio`/`View reference`/`Ver referencia`), and relative image paths differ. This limits drift and keeps future replacement static-file-only.
- **Accessibility/no-JS:** Content remains in served markup. Decorative watermark and browser-chrome dots are `aria-hidden`/CSS-only; icons remain `aria-hidden="true"`. No new JS. Hover/focus styles keep keyboard-visible affordance for the project link.

## Risks / Trade-offs

- [Stitch hard-coded colors diverge from tokens] → Map to existing tokens/alpha values; keep contrast on dark surfaces and avoid introducing a new palette.
- [Per-card image mapping wrong on CV pages] → Verify each card's image against the project name during apply (Ocean Pool -> `oceanpool.png`, Fresnal Comala -> `fresnal.png`) and fix mismatches.
- [Markup drift across 4 pages] → Use identical structure/class hooks; only swap copy/paths/labels.
- [Browser-frame adds DOM/CSS complexity] → Keep it shallow (a few divs + one img) and purely presentational; no JS.

## Migration Plan

1. Update `styles/projects.css` (and align `styles/responsive.css` project rules) for the new card structure.
2. Update project-card markup in `index.html`, `es/index.html`, `cv/index.html`, `es/cv/index.html` with correct per-card images/copy.
3. Visual check desktop + 375px and no-JS/keyboard sanity on all four entry points. Rollback is a plain git revert of the touched static files.

## Open Questions

- None blocking: Ocean Pool/Fresnal screenshot mapping is verifiable from existing local assets; if a different per-card screenshot is desired, it is a content swap handled by the static-replacement path.
