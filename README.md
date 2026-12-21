# plontsch.de

`plontsch.de` is the canonical About page in the Website family:

- `plontsch.de`
- `notes.plontsch.de`
- the published Project Websites listed in the family roster

The curated Project Website roster is currently empty. Steps and Louder remain available through
their GitHub repositories and Pages URLs, but are not linked or published as family members.

The root page and 404 use local copies of the Notes-owned family assets in `assets/`:

- `family-header.css` owns content width, responsive insets, transparent header geometry, and shared structural metrics
- `family-typography.css` owns the local Inconsolata / JetBrains Mono type system
- `family-theme.css` and `family-theme.js` own appearance and cross-domain selection
- `family-footer.css`, `family-footer.js`, and `family-actions.css` own shared controls and interaction
- `soft-fraunces.css` styles the optional Soft Fraunces font (enabled via `data-soft-fraunces`)
- `main.css` and `about-pen.js` mirror the Notes About page, including the key visual and pen strike

The About copy and key visual in `index.html` mirror `about.md` and `_includes/about-illustration.svg`
in `notes-plontsch`.

Update the canonical sources in `notes-plontsch` and the family contract first, then refresh this
site and every published Project Website together.
