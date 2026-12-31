# Academic Page

> A personal academic portfolio and blog built on Jekyll and GitHub Pages, kept in sync with upstream Academic Pages without losing your own content.

**Quick start:** 1. `bundle install && npm install` · 2. `npm run build:js && bundle exec jekyll serve -l -H localhost` · 3. Open `http://localhost:4000` to preview your site.

![Academic Pages light theme preview](./images/themes/homepage-light.png)

## What it is

This is my personal academic website repo, based on the [Academic Pages](https://github.com/academicpages/academicpages.github.io) Jekyll template. It turns plain Markdown files into a static site with dedicated sections for publications, talks (with an interactive world map), teaching, portfolio items, blog posts, and a CV.

The one intentional quirk here: template architecture and design updates are synced selectively from upstream (after confirmation), while personal content stays untouched and upstream maintainer noise stays out.

## Install & run

Requires **Ruby 3.1+**, **Bundler**, and **Node.js 20+** (CI runs Ruby `3.1` and Node `24`).

```bash
# 1. Install Ruby and Node dependencies (Linux/WSL may need: sudo apt install ruby-dev ruby-bundler nodejs build-essential)
bundle config set --local path 'vendor/bundle'
bundle install
npm install

# 2. Compile the minified JS bundle (assets/js/main.min.js is built at compile time, not committed)
npm run build:js

# 3. Start the local Jekyll server with live reload
bundle exec jekyll serve -l -H localhost
```

Open `http://localhost:4000`. Markdown and HTML edits refresh automatically; edits to `_config.yml` require restarting Jekyll.

**VS Code DevContainer:** Open the repo in VS Code and run **Dev Containers: Reopen in Container** — it boots Docker and starts Jekyll on port `4000` automatically. (Note: running plain `docker compose up` sleeps by default for DevContainer compatibility; pass `jekyll serve -H 0.0.0.0 -w --config _config.yml,_config_docker.yml` if running Docker directly.)

**Deploy:** Push to `master`. `.github/workflows/jekyll.yml` builds `assets/js/main.min.js` and deploys `_site` to GitHub Pages (make sure **Settings → Pages → Source** is set to **GitHub Actions**).

## Usage

To make the site yours, edit `_config.yml` (site title, `url`, `site_theme`, and `author` sidebar links) and `_pages/about.md` (the homepage).

You can also bulk-generate publication pages from a CSV or TSV using the pure-Python generator:

```bash
cd markdown_generator
python3 publications.py
```

This reads `publications.tsv` (or `publications.csv`) and writes Markdown files into `_publications/`. Put PDFs or slides in `files/` and they will be served at `/files/<filename>`.

## What's new

- **2026-12-31** — synced upstream Academic Pages `v0.9` architecture: Jekyll `4.4.1` GitHub Actions deploy, Font Awesome `6.7.2`, lazy-loaded Plotly/Mermaid, contrast dark theme, default Open Graph previews, and stdlib CSV generators. [Full changelog →](./CHANGELOG.md)

## Why I built this

I wanted a fast, low-maintenance academic portfolio on GitHub Pages where everything is just Markdown in git—no database, no CMS, and no wrestling with theme boilerplate—while still being able to pull in upstream Academic Pages bug fixes and design upgrades cleanly.

## License

MIT — see [`LICENSE`](./LICENSE) (originally forked from Michael Rose's Minimal Mistakes theme via Academic Pages).

## See also

- [`CONTEXT.md`](./CONTEXT.md) — for AI assistants joining the project
- [`CHANGELOG.md`](./CHANGELOG.md) — what shipped when
- [`TRAJECTORY.md`](./TRAJECTORY.md) — the final goal and the to-do list
- [`TROUBLESHOOTING.md`](./TROUBLESHOOTING.md) — errors, gotchas, and fixes

---

## Update Protocol (Verbatim)
> **For the AI Assistant:** When asked to "Update README.md":
> 1. Re-read `README.md`, `CONTEXT.md`, manifest files, and `CHANGELOG.md`'s top section.
> 2. Refresh the "What's new" line from the latest dated `CHANGELOG.md` entry.
> 3. Verify install/run commands by reading the entry-point file and `package.json` `scripts`. If they drift from the README, **trust the code** and rewrite the README. Make the **Quick start** line match.
> 4. Preserve human-written voice (jokes, opinions, the one weird detail). Rewrite only the corporate-sounding sections.
> 5. Keep total length 60–180 lines. If a section is empty, omit it — don't leave headers with no content.
> 6. Never invent screenshots, demo URLs, or stats. `_TODO_` placeholders are honest; fabrications poison trust.
