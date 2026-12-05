# Proposal

## Why

The projects section was redesigned and approved in Stitch ("MIGRATED COPY of Personal Portfolio Website Replica", desktop screen "JuanPablo Dev - Source Code Faithful Replica"), but the live site still renders the older full-card background-image + left-to-right scrim card treatment. The section needs to be brought into alignment with the approved design while remaining compatible with this project's static HTML/CSS stack and verified-content rules.

## What Changes

- Replace the current project-card visual treatment (full-card background image with gradient scrim and left-aligned overlay content) with the approved card layout: text/content column plus a browser-frame screenshot mockup column, faint decorative watermark, status chip treatment, single-column highlight rows, and the updated tags/footer presentation.
- Rework `styles/projects.css` (and the small responsive overrides in `styles/responsive.css`) to implement the approved layout/hover/responsive behavior using existing design tokens/fonts (`--md-sys-color-*`, `--font-*`, `--radius-*`, `--transition-*`) and no new JS, framework, or remote asset dependency.
- Update the project card markup in all four entry points that share the component: `index.html`, `es/index.html`, `cv/index.html`, `es/cv/index.html`, preserving each page's audience-specific copy/framing and verified project facts.
- Keep the section as static, served markup (progressive-enhancement/no-JS visible) and keep card count/content driven by real verified entries (currently Ocean Pool and Fresnal Comala), not by the single-card Stitch sample.
- Keep project imagery local. The browser-mockup screenshot uses an existing local project image per card; no remote/Stitch-hosted image is introduced.

## Capabilities

### New Capabilities

- (none)

### Modified Capabilities

- `projects-section`: the case-study card presentation requirement changes (from full-card placeholder background + left-to-right scrim + left-aligned overlay) to the approved two-column content-plus-browser-mockup card treatment, including its responsive collapse, decorative watermark/status treatment, and local screenshot image usage. Content-fidelity, no-JS, no-remote-asset, static-replacement, and audience-placement/framing requirements remain in force.

## Impact

- Specs: `openspec/specs/projects-section/spec.md` (delta required; `site-audience-variants` is unaffected because audience placement/framing/copy rules do not change).
- Markup: `index.html`, `es/index.html`, `cv/index.html`, `es/cv/index.html` (project card structure/class hooks updated consistently; copy remains audience-appropriate and verified).
- Styles: `styles/projects.css`, `styles/responsive.css` (and only touched if needed for section-level consistency: `styles/sections.css` has no project-specific rules today).
- Assets: reuse existing local images under `images/projects/` (e.g. `oceanpool.png`, `fresnal.png`); no new runtime dependencies. (Note: CV pages currently reference `fresnal.png` for the Ocean Pool card—confirm/correct the per-card image mapping during implementation while keeping assets local and verified.)
- No JavaScript, no build step, no new external dependencies.
