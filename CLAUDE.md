# UX and Academic Portfolio — Rose Newton

Personal portfolio site for Rose Newton: product design management case studies, analog design work, academic/teaching work, plus about & contact.

## Stack & conventions
- **Plain multi-page HTML**, one file per page. No build step, no framework bundler.
- Each page is a React 18 + Babel-standalone inline app (pinned versions with integrity hashes — keep them exactly as-is when copying script tags between pages).
- **Shared chrome** lives in `nav-footer.jsx` — exports `Nav`, `Footer`, `StickyDots` onto `window`. Every page loads it with `<script type="text/babel" src="nav-footer.jsx">`. Edit nav/footer once here; it applies site-wide.
- **Design tokens** in `tokens.css` (colors, type, spacing, radii, shadows) — Notion-inspired. **Layout/component styles** in `portfolio.css`. Page-specific styles go in a `<style>` block in that page's head (or `about.css` for the about page).
- Colors: always use CSS variables from `tokens.css` (`--primary`, `--ink`, `--canvas`, `--card-tint-*`, etc). Don't hardcode hex outside tokens.

## Dark mode
- Toggle lives in `Nav` (sun/moon button, grouped with the hamburger in `.nav-right`). State persisted to `localStorage` as `rn-theme`.
- Every page has an inline `<head>` script that applies `data-theme` before React mounts (prevents flash). If you add a new page, copy that script block.
- Dark overrides are `[data-theme="dark"]` rules in `tokens.css` (tokens) and `portfolio.css` (component tweaks). Test any new colored UI in both themes — several eyebrow/tag colors needed explicit dark overrides with `!important` because pages set colors inline.

## Responsive / mobile
- Breakpoints in `portfolio.css`: `@media (max-width: 1024px)` (tablet) and `640px` (phone). `mobile-preview.html` renders every page inside device frames for spot-checking.
- Case-study pages use inline-styled grids (`gridTemplateColumns`); they're collapsed to one column on phones via attribute-selector overrides in `portfolio.css` (`.cs-body div[style*="grid-template-columns"]`). Keep that block if you add inline grids.

## Page map
- `index.html` — home: hero + product case-study grid (data in `CASE_STUDIES` array) + stats band + Tweaks panel.
- `P1`–`P6-*.html` — product case studies. Shared structure: navy hero, sticky section nav, `cs-block` sections, dark "Lessons Learned" reflections band. **Written in Senior Design Manager voice** ("I directed / led the team", not "I designed") — preserve that when editing.
- `analog.html` — index of analog practice → `letterpress.html`, `dimension.html`.
- `academia.html` — index of academic work → `teaching.html`, `research.html`, (speaking card is a placeholder).
- `letterpress.html` / `dimension.html` / `teaching.html` — gallery pages using the `lp-grid` / `lp-piece` card pattern with click-to-expand detail + thumbnail gallery (click a thumb to swap the hero). `teaching.html` also has the accordion "Courses taught" list.
- `research.html` — publications list (`PUBS` array), reverse-chronological.
- `about.html` (+`about.css`), `contact.html`.

## Assets
- Real imagery in `media/<section>/`. Case-study hero images and gifs are in the project root. `uploads/` is raw user drops — copy into `media/` with a clean name, don't reference `uploads/` directly.

## Content rules
- Case studies: leadership/manager voice, no IC "I designed the button" phrasing.
- Don't invent metrics or credentials — use only what the user provides; flag inferred citations.
