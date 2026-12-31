# Academic Pages (`achma-learning/academicpage`) — AI Context File
_Last synced: 2026-12-31 @ 4662316_

## 1. What This Is (Plain English)
- **In one sentence:** A personal academic portfolio and blog website built from the Academic Pages Jekyll template and hosted on GitHub Pages.
- **Why it exists:** Gives me a clean, customizable site for my bio, CV, publications, talks, teaching, portfolio, and posts without fighting a CMS or building a static site from scratch.
- **Who uses it:** Just me (editing) and visitors reading the public site once published.
- **Vibe:** Clean personal template repo, freshly synced to upstream `v0.9` architecture and waiting for personal content customization.

## 2. How To Run It
- **Setup once:**
  ```bash
  sudo apt install ruby-dev ruby-bundler nodejs build-essential gcc make
  bundle config set --local path 'vendor/bundle'
  bundle install
  npm install
  ```
- **Run dev:**
  ```bash
  npm run build:js
  bundle exec jekyll serve -l -H localhost
  ```
  Opens at `http://localhost:4000`. Markdown/HTML edits auto-reload; `_config.yml` edits require restarting Jekyll.
- **Build / deploy:** Push to `master`. GitHub Actions (`.github/workflows/jekyll.yml`) runs `uglifyjs` to build `assets/js/main.min.js`, builds `_site` with `JEKYLL_ENV=production bundle exec jekyll build`, and deploys to GitHub Pages.
- **Required env vars:** None for local dev (`.env.example` does not exist). CI uses `JEKYLL_ENV=production` (`.github/workflows/jekyll.yml:51`) and Docker uses `JEKYLL_ENV=docker` (`docker-compose.yaml:8`).

## 3. Tech Stack
- **Language + runtime:** Ruby `3.1` in CI (`.github/workflows/jekyll.yml:36`) / `3.2` in Docker (`Dockerfile:2`); Node.js `24` in CI (`.github/workflows/jekyll.yml:32`); Python `3.12` for talk-map automation (`.github/workflows/scrape_talks.yml:22`) and helper scripts (`markdown_generator/`, `scripts/`).
- **Framework / key libraries:** Jekyll `~> 4.4.1`, `kramdown >= 2.5`, `kramdown-parser-gfm`, `jekyll-feed`, `jekyll-sitemap`, `jekyll-redirect-from`, `jekyll-gist`, `jekyll-paginate`, `jemoji` (`Gemfile:3-14`). JS build: `uglify-js ^3.19.3`, `onchange ^7.1.0`, `jquery ^3.7.1` (`package.json:26-34`).
- **What kind of project:** Static site (Jekyll) deployed via GitHub Pages Actions, plus Python utility scripts for generating Markdown and Open Graph images.
- **External services:** GitHub Pages + GitHub Actions; jsDelivr CDN for jQuery `3.7.1`, Academicons, MathJax `4.0.0`, Plotly `3.6.0` (lazy-loaded), and Mermaid `11` (lazy-loaded) (`_includes/head/custom.html`, `_includes/footer/custom.html`, `assets/js/_main.js:9-10`); OpenStreetMap/Nominatim via `geopy` + `getorg` in `talkmap.ipynb` / `talkmap.py`.

## 4. Code Map (The Important Files Only)
- `_config.yml` — Site title, author sidebar profile, theme (`site_theme`), URLs, collections, kramdown (`header_links: true`), and HTML compression. Restart Jekyll after editing.
- `_data/navigation.yml` & `_data/ui-text.yml` — Top navbar links and localized UI strings.
- `_pages/about.md` — Homepage content (entry point to customize first).
- `_publications/`, `_talks/`, `_teaching/`, `_portfolio/`, `_posts/` — Markdown collections rendered into site sections.
- `_layouts/default.html`, `_layouts/single.html`, `_layouts/talk.html` — Core HTML page shells.
- `_includes/head/custom.html`, `_includes/scripts.html`, `_includes/seo.html` — CDN script/font loading, `main.min.js` hook, and Open Graph / Twitter Card metadata.
- `assets/js/_main.js` & `assets/js/theme.js` — Dark/light theme toggle, lazy-loaded Plotly/Mermaid renderers, and Plotly theme presets. Watch out: concatenated together by `uglifyjs` into `assets/js/main.min.js`.
- `assets/css/main.scss`, `assets/css/fontawesome.scss`, `_sass/_themes.scss` — Main stylesheet, deferred Font Awesome 6.7.2 stylesheet, and 6 light/dark theme palettes.
- `.github/workflows/jekyll.yml` — CI build & GitHub Pages deploy pipeline.
- `.github/workflows/scrape_talks.yml` & `talkmap.ipynb` — Auto-geocodes `_talks/` locations and commits updated `talkmap/` files on push.
- `markdown_generator/publications.py` & `talks.py` — Pure-stdlib Python scripts converting CSV/TSV into Markdown collection items.

## 5. Rules For Editing This Code
- **Upstream sync policy (from original `context.md`):** Upstream template is `https://github.com/academicpages/academicpages.github.io`. Sync **only** architecture, design, build, and bug-fix updates — never overwrite user data or personal content, and **always ask for user approval and confirmation before applying upstream changes**.
- **Skip upstream-only governance files on sync:** Do not copy `.github/workflows/bad-pr.yml`, `close-llm-run.yml`, `lock-closed-cron.yml`, issue/PR templates, or upstream `CONTRIBUTING.md`.
- **Never commit `assets/js/main.min.js`:** It is gitignored (`.gitignore:26`) and built in CI (`.github/workflows/jekyll.yml:42`). Edit `assets/js/_main.js`, `assets/js/theme.js`, or `assets/js/plugins/jquery.greedy-navigation.js` instead.
- **Keep jQuery loaded before `main.min.js`:** `_main.js` and `jquery.greedy-navigation.js` rely on global `$` loaded in `_includes/head/custom.html:6`.

## 6. Fragile Bits & Landmines
- **Works but I'm not sure why:** `assets/js/_main.js:75` references `plotlyDarkLayout` and `plotlyLightLayout` as implicit globals defined in `assets/js/theme.js` — they only work because `npm run build:js` concatenates both files into `assets/js/main.min.js`. Changing script order or loading them as separate ES modules will break Plotly theming.
- **Hard-won fixes:**
  - `docker-compose.yaml:9` sets `command: sleep infinity` for VS Code DevContainer compatibility (`.devcontainer/devcontainer.json:15` runs `jekyll serve`). Running plain `docker compose up` starts an idle container instead of serving the site.
  - `assets/js/main.min.js` is not in git; running `bundle exec jekyll serve` locally without running `npm run build:js` first causes a 404 on `main.min.js` (breaking the theme toggle and mobile nav).
  - `_includes/archive-pages.html` filters out `.map` source maps so archive/sitemap pages don't list CSS source maps as pages.
  - `_config_docker.yml` overrides `url: ""` so local Docker previews don't point links to production `url`.
- **Skip on cleanup passes:** `_includes/base_path` (used across layouts/includes for URL prefixing), `_sass/vendor/breakpoint/` & `_sass/vendor/susy/` (grid system still imported by `assets/css/main.scss`), `talkmap/leaflet_dist/` (vendored map clustering assets).

## 7. Current State
- **Last shipped:** Focused the minimalist site in French (`locale: "fr-FR"`) on **Médecin Chef de Centre de Santé au Maroc** (`4662316`) — 3-tab nav (`CV`, `Publications`, `Communications`), clean homepage & ESSP/public-health CV layout with PDF download buttons (`files/cv.pdf`), and future-proof research sections; stable upstream snapshot archived at [`v0.9-stable`](https://github.com/achma-learning/academicpage/releases/tag/v0.9-stable).
- **Working on now:** Ready to upload `files/cv.pdf` and fill in personal name, bio, center details, and publications.
- **Next up:** See `TRAJECTORY.md`.

## 8. Update Protocol (Verbatim)
> **For the AI Assistant:** When asked to "Update CONTEXT.md":
> 1. Re-run Phase 0 — check for new or changed `CLAUDE.md` / `AGENTS.md` / `GEMINI.md` / `.github/` files, merge what's new, and re-run Phase 3 so each of them still points to `CONTEXT.md`.
> 2. Re-scan the tree, manifests, and `.github/workflows/` for drift.
> 3. Read our recent conversation for new decisions, fragile bits discovered, or shifted goals.
> 4. Refresh the `_Last synced_` line with today's date and current commit SHA.
> 5. Rewrite — do not append. One clean source of truth. Preserve still-true content, revise the rest.
> 6. Keep §1 and §2 in plain English. Keep the file under ~200 lines.
