# Spec Delta

## MODIFIED Requirements

### Requirement: Featured case studies

The section SHALL present at least one case-study entry using verified real project data and SHALL support adding more entries as they are verified. Each entry SHALL expose a category label, a client or organization with status or period, a title, a narrative, three highlight items, a set of technology labels, and a local screenshot image shown inside a browser-frame mockup. On desktop viewports the card SHALL use a two-column layout with the content on the left and the browser-frame mockup on the right; on narrow viewports the layout SHALL collapse to a single column with the content followed by the mockup. Each card MAY include decorative, non-informational visual treatment that does not obscure content.

#### Scenario: Case studies are visible

- **WHEN** the projects section is viewed on a desktop viewport
- **THEN** every case-study entry is visible with its category, client, status or period, title, narrative, three highlights, technology labels, and a browser-frame mockup showing a local screenshot image, with content in the left column and the mockup in the right column

#### Scenario: Entry links to its project site

- **WHEN** a visitor activates the "View site" link on the Fresnal Comala entry
- **THEN** the browser opens the verified Fresnal Comala project site

### Requirement: Content fidelity

Case-study narratives and labels SHALL describe only verified real project data supplied for the section. The section SHALL NOT introduce new quantified claims, tool versions, client descriptors, or runtime characteristics that are unsupported by the supplied data. Project imagery and decorative treatment SHALL NOT introduce client logos, claims, or metrics that are unsupported by the supplied data.

#### Scenario: Claims match supplied project content

- **WHEN** each case-study narrative is compared with the supplied project details
- **THEN** every stated technology, client, status or timeframe, and outcome is supported by the supplied details

#### Scenario: Imagery adds no claims

- **WHEN** a case-study screenshot image or decorative card treatment is inspected
- **THEN** it conveys no project-specific claim, client logo, metric, or tool version beyond the verified project content already presented

### Requirement: Native styling, no remote assets, and local placeholder imagery

The section SHALL render using the page's existing stylesheet collection and design tokens. It SHALL NOT require a CSS framework, a CDN stylesheet, a remote image, a Stitch asset, or any new JavaScript. Card visual treatment (including browser-frame mockup, watermark, status, and hover styling) SHALL be implemented with existing design tokens and CSS; decorative effects SHALL NOT introduce new external assets.

#### Scenario: No external styling or imagery dependency

- **WHEN** the page is loaded with network access limited to the page's own origin and its configured font and icon sources
- **THEN** the projects section remains fully styled and legible with no remote background image request, no Stitch asset request, and no remote project-image request

#### Scenario: Local project media present

- **WHEN** the projects section is viewed
- **THEN** each card shows a local project screenshot image inside its browser-frame mockup and no card fetches a remote or Stitch-hosted image

#### Scenario: Existing image rules unchanged

- **WHEN** a cold-cache browser loads the page
- **THEN** the image request set is unchanged except for local project image assets loaded below the fold, and the hero, technical-stack, and TCS logo requests and priorities are unchanged

### Requirement: Static future replacement

When real project data and images are provided, each case study SHALL be replaceable by editing served HTML and local files only, without adding a JavaScript module, framework, build step, or external dependency.

#### Scenario: Swap content or image

- **WHEN** a real project image and its verified copy replace a case-study entry
- **THEN** the card keeps its section structure, design tokens, accessibility behavior, and no-JavaScript visibility

### Requirement: Responsive and accessible presentation

The case-study entries and their highlight items SHALL remain readable and non-overlapping from mobile through desktop widths. Headings SHALL follow the page's hierarchy, decorative icons and decorative card treatment (including watermarks and browser chrome decoration) SHALL NOT be announced as content, and interactive elements SHALL be keyboard reachable.

#### Scenario: Narrow viewport

- **WHEN** the page is viewed at a 375px-wide viewport
- **THEN** each case study collapses to a single column and its metadata, title, narrative, highlights, technology labels, and screenshot mockup are fully visible without horizontal overflow

#### Scenario: Assistive technology

- **WHEN** a screen reader encounters a case study
- **THEN** it announces the heading, category, client, narrative, highlights, and technology labels, and does not announce decorative icons or decorative card treatment as separate content
