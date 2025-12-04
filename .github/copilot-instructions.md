<!-- Copilot / AI agent guidance for contributors working on this repo -->
# Copilot instructions — JezaCourse landing site

Purpose: Short, actionable guidance so an AI coding assistant (or developer) can be immediately productive in this repository.

- **Big picture**: This is a tiny static landing site consisting of a small set of HTML files in the repository root. The primary page is `Index.html`. `About.html` exists but is currently empty.

- **Architecture / data flow**:
  - No build system, no server-side code, and no tests. Pages are served as static HTML/CSS.
  - Styling is inlined inside the `<head>` of `Index.html` (single-file CSS). Fonts are pulled from Google Fonts via a `<link>` tag.
  - No JavaScript files or dynamic data sources found — updates are purely content/CSS edits.

- **Where to make changes (examples)**:
  - Update the site title/hero: edit the `<h1>` text inside `Index.html` (search for the exact string `Automotive Audio Testing & Diagnostics`).
  - Update hero subtitle: edit the `<p class="hero-subtitle">` paragraph in `Index.html`.
  - Modify visual styles: edit the `<style>` block in the `<head>` of `Index.html` (the file contains responsive breakpoints at `960px` and `640px`).
  - Add/replace images: place image files in the repo root (or a new `assets/` folder) and reference them with a relative `<img src="path/to/image.png" />` in `Index.html` or `About.html`.
  - Use `About.html` for an additional page — it is currently empty and safe to populate.

- **Developer workflow (what actually works here)**:
  - No build step: preview changes by opening `Index.html` in a browser or using VS Code Live Server.
    - PowerShell: `Start-Process Index.html` (runs the default browser) or open the file in VS Code and use the Live Server extension.
  - Edit files directly in the repository, then commit and push.

- **Debugging / testing hints specific to this repo**:
  - Use browser DevTools for layout/CSS debugging. Key responsive breakpoints are at `960px` and `640px` (see the media queries in `Index.html`).
  - Because styles are inline, search the top of `Index.html` for the `<style>` block to locate rules for `.top-banner`, `.content`, `.cta-card`, etc.

- **Project-specific conventions / patterns**:
  - Semantic HTML is used (header, main, section, article). Prefer editing markup in those semantic blocks rather than adding non-semantic wrappers.
  - Visuals are implemented with custom utility-style classes (e.g., `.pill`, `.skill-card`, `.info-card`). Keep new CSS scoped to classes rather than editing browser defaults globally unless necessary.

- **External dependencies / integration points**:
  - Google Fonts: the file links to Inter via `https://fonts.googleapis.com/...` — offline builds are not required but be aware of this external request.
  - No other external APIs, build tools, or package managers detected.

- **When merging or updating this file**:
  - If a pre-existing `.github/copilot-instructions.md` is present, preserve any repo-specific rules and merge them into this shorter, action-oriented version.

- **Example quick tasks for an AI assistant**:
  - "Change the hero heading to 'Automotive Electrical Training' — update the `<h1>` in `Index.html` and return the diff." 
  - "Add an image `hero.png` to the repo and replace the `.hero-illustration-placeholder` with an `<img>` tag referencing `hero.png`. Keep layout and border-radius consistent with the placeholder card." 

If anything here is unclear or you'd like conventions added (branch names, commit message format, or CI steps), tell me which convention to capture and I'll update this file.
