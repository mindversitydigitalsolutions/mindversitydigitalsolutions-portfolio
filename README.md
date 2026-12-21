# MindVersity Digital Solutions — Portfolio (source snapshot)

Personal multilingual portfolio of Mag Luckens Jean Louis (Web Developer • Digital Experience Designer • AI-Assisted Digital Solutions Specialist), founder of MindVersity Digital Solutions.

**Purpose of this snapshot:** preservation and technical audit before extending it into "MindVersity Experience Hub". Nothing here has been refactored.

## What this project actually is
- A **single self-contained static HTML file** (`index.html`): HTML + CSS + vanilla JavaScript, no framework, no build step, no npm dependencies.
- It was produced as a hosted Claude artifact; it is **not** a Vite/React/Next project and has no `package.json`, lockfile, `vite.config`, `tsconfig.json` or `netlify.toml`. The earlier Emergent codebase mentioned in the original brief was not available when this was prepared.
- `index.html` embeds all 90 screenshots as base64 WebP (about 2.9 MB). They are also extracted for convenience (see below).

## Structure
```
index.html            the complete working portfolio (source of truth, unmodified)
data/projects.json    19 projects: number, name, status, categories, description key, tags, live URL, image files
data/i18n.json        EN / ES / FR / CRE dictionary (UI, project descriptions, form validation)
data/contact.json     centralized contact/social links
assets/images/*.webp  every project image, named <project-number>-<slug>-<n>.webp
.gitignore
README.md
```
`data/*` and `assets/images/*` are **extracted copies** of what is embedded in `index.html`, provided so the data is easy to read and reuse. `index.html` does not load them.

## Stack
- HTML5, CSS3 (custom properties, grid/flex, `color-mix`, keyframe animations), vanilla ES2020 JS
- Canvas 2D starfield (twinkling stars, faint constellation lines, no parallax, no cursor interaction)
- Light / dark theme (default dark, persisted in `localStorage`), language persistence (`localStorage`)
- `<dialog>` case-study view, `prefers-reduced-motion` respected
- Fonts from Google Fonts: Playfair Display, Familjen Grotesk, JetBrains Mono

## Build / run
- No build. Output = `index.html`. Open it in a browser or serve the folder with any static host (`npx serve .`).

## Environment variables
- None. No API keys, tokens or secrets are used or present (scanned before packaging). Public contact details (email, WhatsApp, Telegram, social links) are intentional.

## Limitations to know before extending
- All content, i18n and project data live inside one file; there is no router, component system or CMS.
- Contact form has **no backend**: it opens a `mailto:` link and states that nothing was sent. A real handler is needed (Netlify Forms, serverless function, etc.).
- Case studies are a modal with description, status and all screenshots, not the 15-section case-study pages in the original brief.
- Not yet built: Capabilities, Tech Stack, "What I Bring" and GitHub/LinkedIn sections, 404 page, sitemap, robots.txt, canonical/Open Graph image.
- Projects 02–13 (LUMÉA AI, Dominican Research, HelloLash, Raceli, Fresh Up, etc.) are screenshots only, with no live site. Projects 14–19 link to live Claude artifacts (below), which depend on that hosting.
- Many "concept" projects were labelled concept/demonstration by default; confirm each status.
- Project descriptions for the later-added projects were written from screenshots only.

## Live artifacts referenced
- Café Caña & Crema — https://claude.ai/artifact/7Fmq1iyNdgBHH36dwuS6TZ
- The Radio & Family Archive — https://claude.ai/artifact/1RRT7bZ8SPHya9aSTA62P6
- Taylor's Bakery — https://claude.ai/artifact/MheSn8VcDxq7rxvCFLv4S9
- Website Template Showcase — https://claude.ai/artifact/YGw9wwHoQt8dDgrQvfyU8r
- Nexus Sports Academy — https://claude.ai/artifact/YZDHPMxE3VgBykHAFNjzyN
- Mindversity Templates — https://claude.ai/artifact/Fc8V5kBkBBy5BYjv8CMLQE
- MindVersity Digital Solutions (live business) — https://mindversitydigitalsolutions.com

## Pushing to GitHub (does not touch `main`)
```bash
git clone https://github.com/mindversitydigitalsolutions/mindversitydigitalsolutions-portfolio.git
cd mindversitydigitalsolutions-portfolio
git checkout -b portfolio-source-audit        # new branch, main stays untouched
# copy the contents of this ZIP into the repo folder, then:
git add -A && git commit -m "Add portfolio source snapshot for audit"
git push -u origin portfolio-source-audit
```
If the repo already has files, copy this snapshot into a subfolder (e.g. `portfolio-snapshot/`) to avoid overwriting anything on the branch.
