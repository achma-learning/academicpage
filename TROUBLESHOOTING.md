# Troubleshooting
_Last synced: 2026-12-31_

3 a.m. survival manual. Errors, gotchas, regressions, and the fixes that made them go away.

**How to read this:**
- Sorted by frequency-then-severity. Top entries are the ones you'll hit again.
- Error strings are **verbatim** so `Ctrl+F` and pasted-into-AI lookups hit on the first match.
- `(sha)` cites the commit where the fix landed. `git show <sha>` for the diff.

---

## Quick Index

- [404 on `/assets/js/main.min.js` during local `jekyll serve` (theme toggle & nav broken)](#404-on-assetsjsmainminjs-during-local-jekyll-serve-theme-toggle--nav-broken)
- [`docker compose up` starts an idle container and `localhost:4000` refuses connections](#docker-compose-up-starts-an-idle-container-and-localhost4000-refuses-connections)
- [`Gem::FilePermissionError` / `Bundler::PermissionError` during `bundle install`](#gemfilepermissionerror--bundlerpermissionerror-during-bundle-install)
- [`Unable to locate package ruby-bundler` or `Unable to locate package nodejs` on Linux/WSL](#unable-to-locate-package-ruby-bundler-or-unable-to-locate-package-nodejs-on-linuxwsl)
- [Edits to `_config.yml` do not show up while `jekyll serve` is running](#edits-to-_configyml-do-not-show-up-while-jekyll-serve-is-running)
- [Plotly charts fail to render or throw `ReferenceError` on `plotlyDarkLayout` / `plotlyLightLayout`](#plotly-charts-fail-to-render-or-throw-referenceerror-on-plotlydarklayout--plotlylightlayout)
- [Archive and sitemap pages list CSS `.map` source maps as pages](#archive-and-sitemap-pages-list-css-map-source-maps-as-pages)

---

## 404 on `/assets/js/main.min.js` during local `jekyll serve` (theme toggle & nav broken)

- **First seen:** 2026-12-31 | **Frequency:** ▲▲▲ (occasional) | `(92de7f4)`
- **Symptom:** The local site loads HTML/CSS, but clicking the dark/light theme toggle does nothing, mobile greedy navigation breaks, and browser DevTools shows a `404` for `/assets/js/main.min.js`.
- **Cause:** Since the `v0.9` sync (`92de7f4`), `assets/js/main.min.js` is gitignored (`.gitignore:26`) and compiled at build time in GitHub Actions (`.github/workflows/jekyll.yml:42`). A fresh clone has no `main.min.js` until you build it locally.
- **Fix:**
  ```bash
  npm install
  npm run build:js
  bundle exec jekyll serve -l -H localhost
  ```
  If actively editing JS files under `assets/js/`, run `npm run watch:js` in a second terminal.
- **Related:** `[CHANGELOG] 2026-12-31 — Removed`, `CONTEXT.md` §6.

---

## `docker compose up` starts an idle container and `localhost:4000` refuses connections

- **First seen:** 2026-12-31 | **Frequency:** ▲▲ (occasional) | `(92de7f4)`
- **Symptom:** Running `docker compose up` brings up the `jekyll-site` container with no errors, but nothing serves on `http://localhost:4000`.
- **Cause:** `docker-compose.yaml:9` overrides the Dockerfile `CMD` with `command: sleep infinity` so VS Code DevContainers (`.devcontainer/devcontainer.json:15`) can attach and run `jekyll serve` via `postCreateCommand`.
- **Fix:**
  ```bash
  docker compose run --rm --service-ports jekyll-site \
    jekyll serve -H 0.0.0.0 -w --config _config.yml,_config_docker.yml
  ```
  Or open the repository in VS Code and run **Dev Containers: Reopen in Container**.
- **Related:** `[CHANGELOG] 2026-12-31 — Changed`, `CONTEXT.md` §6.

---

## `Gem::FilePermissionError` / `Bundler::PermissionError` during `bundle install`

- **First seen:** 2026-01-31 | **Frequency:** ▲▲ (occasional) | `(68123e6)`
- **Symptom:** Running `bundle install` fails with `Fetching bundler-2.6.3.gem ERROR:  While executing gem (Gem::FilePermissionError) You don't have write permissions for the /var/lib/gems/3.2.0 directory.` or `Bundler::PermissionError: There was an error while trying to write to /usr/local/bin.`
- **Cause:** System Ruby defaults to installing gems into root-owned system directories (`/var/lib/gems` or `/usr/local/bin`).
- **Fix:**
  ```bash
  bundle config set --local path 'vendor/bundle'
  bundle install
  ```
  If `Gemfile.lock` causes version conflicts after a Ruby upgrade, delete `Gemfile.lock` (it is gitignored in `.gitignore:9`) and re-run `bundle install`.

---

## `Unable to locate package ruby-bundler` or `Unable to locate package nodejs` on Linux/WSL

- **First seen:** 2026-01-31 | **Frequency:** ▲ (rare) | `(68123e6)`
- **Symptom:** Installing local prerequisites with `sudo apt install ruby-dev ruby-bundler nodejs` fails with `Unable to locate package ruby-bundler` or `Unable to locate package nodejs`.
- **Cause:** Stale or empty local `apt` package index on a fresh Linux/WSL environment.
- **Fix:**
  ```bash
  sudo apt update && sudo apt upgrade -y
  sudo apt install ruby-dev ruby-bundler nodejs build-essential gcc make
  ```

---

## Edits to `_config.yml` do not show up while `jekyll serve` is running

- **First seen:** 2026-01-31 | **Frequency:** ▲▲ (occasional) | `(68123e6)`
- **Symptom:** Changing `title`, `site_theme`, `author`, or `url` in `_config.yml` has no effect in the browser even though Markdown edits live-reload fine.
- **Cause:** Jekyll only reads `_config.yml` once at server startup (`_config.yml:5-7`). Live reload watches content and template files, not `_config.yml`.
- **Fix:** Stop the running `jekyll serve` process (`Ctrl+C`) and start it again:
  ```bash
  bundle exec jekyll serve -l -H localhost
  ```

---

## Plotly charts fail to render or throw `ReferenceError` on `plotlyDarkLayout` / `plotlyLightLayout`

- **First seen:** 2026-12-31 | **Frequency:** ▲ (rare) | `(92de7f4)`
- **Symptom:** `language-plotly` code blocks stay unrendered or throw a `ReferenceError` for `plotlyDarkLayout` / `plotlyLightLayout` when switching themes or loading a page with plots.
- **Cause:** `assets/js/_main.js:75` expects `plotlyDarkLayout` and `plotlyLightLayout` to exist in the same bundled scope as `_main.js`. They are defined in `assets/js/theme.js` and only share scope when concatenated via `uglifyjs` (`package.json:36`). Loading `_main.js` and `theme.js` separately as ES modules breaks this.
- **Fix:** Keep the exact input order in `package.json:36` and `.github/workflows/jekyll.yml:42`, and rebuild with:
  ```bash
  npm run build:js
  ```
- **Related:** `CONTEXT.md` §6.

---

## Archive and sitemap pages list CSS `.map` source maps as pages

- **First seen:** 2026-12-31 | **Frequency:** ▲ (rare) | `(92de7f4)`
- **Symptom:** `/sitemap/`, `/page-archive/`, or `/archive-layout-with-content/` displays entries for `.css.map` source map files alongside normal pages.
- **Cause:** Looping directly over `site.pages` includes generated CSS source maps.
- **Fix:** Use `{% include archive-pages.html %}` instead of iterating `site.pages` directly (see `_includes/archive-pages.html`, `_pages/sitemap.md`, `_pages/page-archive.html`, `_pages/archive-layout-with-content.md`). Fixed in `(92de7f4)`.
- **Related:** `[CHANGELOG] 2026-12-31 — Fixed`.

---

## Update Protocol (Verbatim)
> **For the AI Assistant:** When asked to "Update TROUBLESHOOTING.md":
> 1. Re-run Phase 0 — read CHANGELOG `Fixed`, `git log --grep="fix"`, GitHub bug-labeled issues, and recent conversation for "the issue was…" moments.
> 2. For every candidate, apply the include/skip filter from Phase 1.
> 3. **Always preserve verbatim error strings.** Do not paraphrase them. Do not truncate stack traces — keep at least the first 3 frames.
> 4. **Re-sort the file** by frequency-then-severity on every update. New entries do not automatically go on top.
> 5. **Update frequency markers** when you encounter the same entry again — bump from ▲ to ▲▲ to ▲▲▲.
> 6. **Regenerate the Quick Index** if total entries ≥ 6.
> 7. **Never delete entries** — bugs that "can't happen anymore" still help future-AI recognize an old error in a fresh codebase. Mark them `Status: archived (no longer reproducible since v1.4.0)` instead.
> 8. **Cite SHAs** for every fix that landed in code. Cite issue numbers for every entry sourced from GitHub Issues.
> 9. Refresh the `_Last synced_` line at the top with today's date.
> 10. Keep the file under 800 lines. Roll archived entries (>12 months, no recurrence) into a `<details>` block at the bottom.
