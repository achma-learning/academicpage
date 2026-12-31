# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). This personal site repository does not follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html); changes are tracked by commit date and upstream template syncs.

**How to read this:**
- Newest first. Dates are commit dates. The whole history is here; search it (`Ctrl+F`) for an error message, a file name or a feature.
- `(92de7f4)` is a short SHA — `git show 92de7f4` to see the diff.
- Entries explain symptom + cause, not just "fixed."
- Last known-good commit: search for `✅`. The first hit from the top is the newest version or change that was checked and worked.

---

## [Unreleased]
_Changes since `v0.9-stable`._

### Added
- Arabic (`RTL`) translation for homepage (`_pages/about-ar.md` → `/ar/`) and CV (`_pages/cv-ar.md` → `/ar/cv/`) with `.rtl-content` styles (`_sass/layout/_archive.scss`) and one-click `العربية` / `Français` links (`_data/navigation.yml`, `_pages/cv.md`). `(5abeaa4)`

### Changed
- Focused site and CV in French (`locale: "fr-FR"`, `_data/navigation.yml`, `_pages/about.md`, `_pages/cv.md`) on **Médecin Chef de Centre de Santé au Maroc** (ESSP, soins de santé primaires, santé publique, et recherche) with direct PDF CV download links (`files/cv.pdf`). `(4662316)`
- Tailored `_pages/about.md`, `_pages/cv.md`, and `_data/navigation.yml` (`Publications`, `Talks`, `Teaching`, `CV`) for a Medical CV + PhD Candidate profile with direct `Download CV (PDF)` buttons linking to `files/cv.pdf` and clean button/archive typography. `(783ad40)`
- Simplified site into a minimalist layout: trimmed top nav to 4 core links (`_data/navigation.yml`), replaced template tutorial in `_pages/about.md` with a concise bio layout, unpinned and simplified the footer (`_includes/footer.html`, `_sass/layout/_footer.scss`), hid sidebar scrollbar chrome (`_sass/layout/_sidebar.scss`), disabled default share/comments/related blocks (`_config.yml`), and removed staggered intro animations (`_sass/layout/_masthead.scss`, `_sass/layout/_page.scss`). `(3f04911)`

---

## [v0.9-stable] — 2026-12-31 — tag v0.9-stable (9563cfd) ✅ known good

### Added
- Project documentation suite (`CONTEXT.md`, `AGENTS.md`, `CHANGELOG.md`, `TRAJECTORY.md`, `README.md`, `TROUBLESHOOTING.md`) replacing lowercase `context.md`; GitHub Actions Pages build & deploy passed. `(dd9ed45)` ✅ verified (dd9ed45)

### Changed
- Reverted `site_theme` to `"default"`, synced remaining sample permalink fixes and `talkmap/` files verbatim from upstream `c433dbd`, and excluded root doc `.md` files from `_site/` in `_config.yml`. `(f791cac)`
- Configured `_config.yml` with `site_theme: "air"`, `url: "https://achma-learning.github.io"`, `baseurl: "/academicpage"`, and `repository: "achma-learning/academicpage"`. `(48540df)`

---

## 2026-12-31 — Upstream Academic Pages v0.9 sync

### Added
- Contrast dark theme (`_sass/theme/_contrast_dark.scss`), theme preview screenshots (`images/themes/`), and citation component (`_includes/components/citations.html`). `(92de7f4)`
- Default Open Graph and Twitter Card social preview metadata (`_includes/seo.html`, `images/og-image.png`, `scripts/make-og-image.py`) and dynamic `images/manifest.json`. `(92de7f4)`
- Kramdown heading anchor links (`header_links: true`) and HTML comment stripping in `_config.yml`. `(92de7f4)`
- CSV input support in `markdown_generator/publications.py` and `talks.py` using Python stdlib only (dropped `pandas` requirement). `(92de7f4)`

### Changed
- **Breaking:** `docker-compose.yaml` now runs `command: sleep infinity` for VS Code DevContainer compatibility — run `jekyll serve` via DevContainer or override the command instead of plain `docker compose up`. `(92de7f4)`
- Architectural: Upgraded `Gemfile` to Jekyll `~> 4.4.1` and added GitHub Actions Pages deploy workflow (`.github/workflows/jekyll.yml`) that compiles `assets/js/main.min.js` with `uglifyjs` on push. `(92de7f4)`
- Architectural: Lazy-loaded Plotly `3.6.0` and Mermaid `11` on demand (`assets/js/_main.js`), deferred Font Awesome `6.7.2` (`assets/css/fontawesome.scss`), and moved Academicons and MathJax `4.0.0` to jsDelivr CDN. `(92de7f4)`
- Plotly charts now redraw automatically with matching light/dark palettes when toggling the site theme (`assets/js/_main.js`). `(92de7f4)`

### Removed
- **Breaking:** Removed committed `assets/js/main.min.js` and gitignored it (`.gitignore`) — local dev now requires `npm run build:js` before `bundle exec jekyll serve`. `(92de7f4)`
- **Breaking:** Removed the experimental JSON CV feature (`_data/cv.json`, `_pages/cv-json.md`, `_includes/cv-template.html`, `_layouts/cv-layout.html`, `_sass/layout/_json_cv.scss`, `scripts/cv_markdown_to_json.py`, `scripts/update_cv_json.sh`) matching upstream rollback. `(92de7f4)`
- Removed orphaned `assets/css/collapse.css` and `assets/js/collapse.js`. `(92de7f4)`

### Fixed
- Archive and sitemap pages listed CSS `.map` source maps as pages — caused by iterating unfiltered `site.pages`; filtered via `_includes/archive-pages.html`. `(92de7f4)`
- Disqus comment scripts loaded twice and Discourse comments failed to mount — caused by duplicate script loading and missing container markup in `_includes/comments.html` and `_includes/scripts.html`. `(92de7f4)`
- Fixed sidebar clipped off-screen and footer overlapped mobile content — caused by unbounded sidebar height in `_sass/layout/_sidebar.scss` and pinned mobile footer in `_sass/layout/_footer.scss`. `(92de7f4)`
- Theme toggle could not be activated by keyboard and share links broke on special characters — caused by missing keyboard handler in `_includes/masthead.html` and unencoded URLs in `_includes/social-share.html`. `(92de7f4)`

---

## 2026-12-19 — Upstream sync policy

### Added
- Added `context.md` defining the rule to sync only architecture/design updates from `academicpages/academicpages.github.io` after user confirmation while preserving personal data. `(aed2c40)`

---

## 2026-01-31 — Initial setup

### Added
- Project started: created personal academic portfolio repository from the `academicpages/academicpages.github.io` Jekyll template (publications, talks, teaching, portfolio, blog, CV, and talk map). `(68123e6)`
- Generated initial geocoded talk map outputs (`talkmap/map.html`, `talkmap/org-locations.js`, `talkmap_out.ipynb`) via GitHub Actions `scrape_talks.yml`. `(bab2da6)`

---

[Unreleased]: https://github.com/achma-learning/academicpage/compare/v0.9-stable...HEAD
[v0.9-stable]: https://github.com/achma-learning/academicpage/releases/tag/v0.9-stable

---

## Update Protocol (Verbatim)
> **For the AI Assistant:** When asked to "Update CHANGELOG.md":
> 1. Quick mode (default): find the most recent SHA cited in the existing file. Full rebuild (only if I ask, or there's no file): start from the first commit.
> 2. Run `git log` and `git diff --stat` for everything since that SHA.
> 3. Apply the WIP Decoder — derive intent from diffs when commit messages are vague.
> 4. Group consecutive same-intent commits into single entries; split when intent changes.
> 5. Skip noise (lockfiles, formatter passes, typos, no-op commits).
> 6. Detect version bumps in manifests — if found, move the `[Unreleased]` entries into a `## [vX.Y.Z] — YYYY-MM-DD` section and add its link reference at the bottom.
> 7. Append new entries above existing ones. **Never rewrite past entries** except to fix factual errors or repair the Keep a Changelog shape (and note the correction inline).
> 8. Keep every past section, however old. Never trim, archive or delete history.
> 9. Keep every entry under 2 lines. The file itself has no length limit.
> 10. Add ✅ markers only for tagged versions and for changes I confirmed or a check passed. For "rescue", follow Rescue Mode.
> 11. Follow [Keep a Changelog](https://keepachangelog.com/en/): bucket order, ISO dates, link references, `[YANKED]`, deprecations and breaking changes always listed.
