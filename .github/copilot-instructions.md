## Project snapshot

- Small static website: single-page `index.html` + `style.css` and an images folder named `assests/` (note: folder name is misspelled in this repo and used by the HTML). No build tools, package manifests, or tests are present.

## Quick start (how humans run it)

- Open `index.html` in a browser (double-click or serve the folder with a static server). There is no build step.
- External deps loaded at runtime via CDN: Google Fonts and Font Awesome (see `<head>` in `index.html`).

## What an AI agent should know to be productive

1. Keep changes minimal and explicit for this static site. Most edits are to `index.html` and `style.css` and images under `assests/`.
2. Do NOT rename the `assests/` directory automatically. The HTML references `assests/logo.png` etc. If you suggest renaming, update all HTML/CSS references and call out the change in the PR description.
3. This project uses rem-based sizing and sets `html { font-size: 62.5%; }` in `style.css`. Use rems for spacing/font sizes when adding styles to stay consistent.
4. Colors and tokens: `:root` defines `--main-color` and `--black-color` — prefer these variables rather than hard-coded hex when adding styles.
5. The author added inline comments in `style.css` (some comments contain Turkish). Preserve intent of those comments; if you need clarification about a comment, ask instead of guessing.
6. Navigation and header patterns: header uses `.header`, `.logo img` (logo height 10rem), `.navbar a` links and `.buttons` containing icon buttons. Use these existing classes when modifying header structure to avoid breaking layout.
7. External assets: images live in `assests/` and are referenced with plain relative paths (e.g., `assests/home.jpg`). When adding or optimizing images, keep the same relative paths or update references consistently across files.

## Typical change patterns with examples

- Add new section: create semantic block in `index.html` (e.g., `<section class="menu">...</section>`) and add styles in `style.css` using rem units and root variables. Example selectors in repo: `.header .navbar a` and `.logo img`.
- Add icons: continue using Font Awesome classes already referenced in `index.html` (CDN v7 included).
- If adding responsive behavior, follow existing approach: media queries are not present yet — introduce mobile-first rules and keep selector specificity low to match existing style patterns.

## Files to inspect for context

- `index.html` — single-page markup, header, nav, Font Awesome and Google Fonts links.
- `style.css` — site styles, CSS variables, rem usage, and author comments.
- `assests/` — images used by the markup (logo, menu images, avatars, etc.).

## Safety checks before committing

- Open `index.html` locally to confirm layout after HTML/CSS changes.
- Search for `assests/` if renaming assets; update all references.
- Avoid removing CDN links unless replacing them with correct alternatives.

## Suggested PR description template for changes

"Small static-site change: updated `<file(s)>` — summary of intent, screenshot of result (if visual), list of files changed, and note about any `assests/` path updates." 

If anything above is unclear or you want me to include additional project rules (naming conventions, accessibility targets, or image optimization rules), tell me which area to expand.
