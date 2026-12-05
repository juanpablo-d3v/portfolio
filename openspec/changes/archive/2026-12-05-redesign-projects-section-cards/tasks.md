# Tasks

## 1. Project card styles

- [x] 1.1 Update `styles/projects.css` to replace the full-card background/scrim treatment with the approved token-based card layout (2-column grid content + showcase, decorative watermark, browser-frame mockup, status chip, single-column highlights, tags/footer/link hover) and verify the file defines `.project-card` as a grid, plus `.project-card-watermark`/`.project-showcase`/`.project-browser-frame`/`.project-browser-viewport` selectors with no remote URL or Stitch asset reference.
- [x] 1.2 Align project-card responsive rules in `styles/responsive.css` (and remove/adjust conflicting old scrim/overlay assumptions) so the card collapses to one column at `<=1024px` and remains readable at small widths, and verify the responsive CSS contains the project-card single-column collapse and no `.project-card::before` scrim rule.

## 2. Markup rollout across entry points

- [x] 2.1 Update `index.html` project cards to the new markup (decorative watermark, content column, showcase/browser-frame with local screenshot image, preserved verified copy/tags/link) and verify each card contains `.project-showcase img` pointing to the correct local `images/projects/*.png` file (Ocean Pool -> `oceanpool.png`, Fresnal Comala -> `fresnal.png`).
- [x] 2.2 Update `es/index.html` project cards to the same structure with existing Spanish verified copy/labels preserved and verify localized text remains (`Ver sitio`) and image paths resolve to `../images/projects/` local assets.
- [x] 2.3 Update `cv/index.html` project cards to the same structure while preserving recruiter framing (`Side Projects & Learning Experiments` context, reference-only copy/labels) and verify the Ocean Pool card uses `../images/projects/oceanpool.png` (not `fresnal.png`) and the Fresnal card uses `../images/projects/fresnal.png`.
- [x] 2.4 Update `es/cv/index.html` project cards to the same structure with Spanish recruiter framing preserved and verify the Ocean Pool card uses `../../images/projects/oceanpool.png`, the Fresnal card uses `../../images/projects/fresnal.png`, and link labels remain `Ver referencia`.

## 3. Integration checks

- [x] 3.1 Run a static consistency check across all four pages (`rg -n "project-card-bg|project-showcase|project-browser-frame|stitch|lh3.googleusercontent|images/projects/" index.html es/index.html cv/index.html es/cv/index.html`) and verify there are no old `project-card-bg`/remote image references and each page contains the new showcase markup with local project images only.
- [x] 3.2 Manually verify in a browser at desktop width and 375px width (with JS disabled and keyboard tab-through) on `/`, `/es/`, `/cv/`, and `/es/cv/` that cards show content+mockup, collapse cleanly with no horizontal overflow, links are keyboard reachable, and decorative watermark/dots/icons are not announced as content.
