## Purpose

This repository is a minimal static site (single HTML file). These instructions tell an AI coding agent how to be immediately productive making small, safe changes to the site and where to look for project conventions.

## Big picture (what this repo is)
- Single-page static HTML site: the root file is `Index.html` (note the capital I). Example content: the page title is `Mon identite` and headings include `My portfolio` and `Mon parcours`.
- No framework, no package manager, and no detected CI/workflows in the workspace root — treat this as a plain HTML edit task unless the human asks to convert it into a build system.

## Key files to edit and examples
- `Index.html` — the only page. Example snippets to reference:
  - Title: `<title>Mon identite</title>`
  - Headings: `<h1>My portfolio</h1>` and `<h2>Mon parcours</h2>`
  - Image placeholder: `<img src="." alt="image" sizes="400" srcset="500">` — this `src="."` is a placeholder and should be replaced with a real relative asset path (for example `assets/images/portrait.jpg`).

## How to modify the project (practical rules)
- Preserve the filename `Index.html` when editing. Although Windows is case-insensitive, keep the filename exact to avoid surprises on case-sensitive hosts.
- Keep changes minimal and self-contained: edit `Index.html` and add assets in an `assets/` directory (create `assets/images/` for images, `assets/css/` for styles). Use relative paths.
- Do not add npm/Yarn/PNPM files or heavy build tooling unless the maintainer asks for a migration; if converting to a project, propose one small migration at a time and include a README describing the change.

## Conventions & patterns observed
- Structural pattern: semantic HTML with header/nav/main sections. Follow that existing structure when adding new sections.
- Minimal responsive intent: viewport meta already present (`<meta name="viewport" content="width=device-width, initial-scale=1.0">`). Prefer lightweight CSS — inline or `assets/css/style.css`.

## Integration points & external dependencies
- No external JS/CSS package dependencies were found. Assume none exist unless the maintainer provides additional files or a package manifest.

## Developer workflows (what an agent can run)
- There are no build or test commands discoverable in the repo. Typical workflow for edits:
  1. Edit `Index.html` and add assets under `assets/`.
  2. Run a local preview (developer should confirm their preferred tool, e.g., VS Code Live Server); document the command in the PR description.

## Safety rules and PR checklist for AI edits
- Only change `Index.html` and add files under `assets/` unless explicitly asked to change project structure.
- When adding images, update `srcset` and `sizes` for responsive behaviour; prefer explicit widths (example: `src="assets/images/portrait-800.jpg" srcset="assets/images/portrait-400.jpg 400w, assets/images/portrait-800.jpg 800w" sizes="(max-width: 600px) 100vw, 600px"`).
- Leave a short PR description summarizing the change and list any manual verification steps (open page, check image renders, nav shows items).

## When to ask the maintainer
- If a requested change implies a build system, automated tests, or backend integration — ask for permission and specifics (preferred tooling, hosting, and branch policies).
- If you detect missing assets (e.g., `src="."`) or ambiguous content, propose a concrete replacement and ask which imagery/text to use.

## Example commit message
Add image assets and replace placeholder image in Index.html

---
If any of this is outdated or you want the repository migrated to a build system (npm, bundler, CI), tell me which toolchain you prefer and I will propose a minimal migration plan.
