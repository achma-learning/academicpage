# TRAJECTORY
_Last synced: 2026-12-31 @ 92de7f4 · built from: my requests (chat, original `context.md`) + git log (0 GitHub issues found)_

## 🎯 Destination (Final Desired Version)
A live personal academic portfolio website on GitHub Pages built on the Academic Pages Jekyll template. It stays up to date with upstream `academicpages/academicpages.github.io` architecture, design, and build fixes—applied only after my confirmation—while preserving all of my personal content and configuration, and stays easy for me or any AI assistant to pick up cold.

**Arrived when:**
- [x] Core template architecture, design, and CI build are synced to upstream `v0.9` (`c433dbd`) without upstream maintainer clutter.
- [x] All 5 project docs (`CONTEXT.md`, `CHANGELOG.md`, `TRAJECTORY.md`, `README.md`, `TROUBLESHOOTING.md`) and `AGENTS.md` are committed and pushed.
- [ ] `_config.yml`, `_pages/about.md`, and collections reflect my real profile and content instead of template placeholders.
- [ ] GitHub Pages deploys cleanly from `.github/workflows/jekyll.yml` on push to `master`.

## 🗺️ Route Overview — Milestones (Bird's-Eye View)
| Status | Milestone | Goal (reached when…) | Tasks |
|---|---|---|---|
| ✅ | **M1 — Template Foundation & Upstream Sync** | Repo initialized and synced to upstream `v0.9` architecture/design/build stack | `T001–T003` |
| ✅ | **M2 — Project Documentation Suite** | All 5 docs + `AGENTS.md` are written, committed, and pushed to GitHub | `T004–T009` |
| 📍 | **M3 — Personalization & GitHub Pages Launch** | Default placeholder profile/content replaced and GitHub Actions Pages deploy verified | `T010–T012` |
| ⏭️ | **M4 — Ongoing Upstream Maintenance** | Future upstream template fixes checked and synced only with my approval | `T013` |

## 🧭 Current To-Do List (Turn-by-Turn)

### Now _(next turns — max 3)_
- [ ] **T010** `[M3]` — Configure GitHub Pages source to "GitHub Actions" — required so `.github/workflows/jekyll.yml` deploys the Jekyll 4.4.1 site · `(92de7f4)`
- [ ] **T011** `[M3]` — Personalize `_config.yml` and `_pages/about.md` — replace default "Your Name" / `academicpages.github.io` placeholders with real info · `(CONTEXT §1)`
- [ ] **T012** `[M3]` — Replace sample content in `_publications/`, `_talks/`, `_teaching/`, `_portfolio/`, `_posts/`, and `_pages/cv.md` — populate real academic content · `(CONTEXT §4)`

### Next _(upcoming turns — max 7, in order)_
- _(None queued ahead of `M3` — see **Later** for ongoing maintenance.)_

### Later _(future legs — coarse until closer)_
- [ ] **T013** `[M4]` — Run periodic upstream checks against `academicpages/academicpages.github.io` — sync only architecture/design/build updates after explicit user confirmation · start when: new upstream releases or bug fixes land · `(aed2c40, chat)`

## 🚧 Questions & Roadblocks
- **GitHub Pages deployment setting:** Because `.github/workflows/jekyll.yml` uses `actions/deploy-pages@v5`, GitHub repo **Settings → Pages → Source** must be set to **GitHub Actions** (not legacy branch deploy) once ready to publish.

## ✔️ Passed — Done (latest 10)
- [x] **T009** `[M2]` — Commit and push documentation updates to `origin/master` · `(chat)`
- [x] **T008** `[M2]` — Create `TROUBLESHOOTING.md` with known build/runtime gotchas and verbatim errors · `(chat)`
- [x] **T007** `[M2]` — Rewrite `README.md` for human readers with verified quick-start commands · `(chat)`
- [x] **T006** `[M2]` — Create `TRAJECTORY.md` with destination, milestones, and turn-by-turn tasks · `(chat)`
- [x] **T005** `[M2]` — Create `CHANGELOG.md` with full forensic history from initial commit through `v0.9` sync · `(chat)`
- [x] **T004** `[M2]` — Replace lowercase `context.md` with `CONTEXT.md` and create `AGENTS.md` pointer · `(chat)`
- [x] **T003** `[M1]` — Sync architecture, design, and build updates from `academicpages/academicpages.github.io` (`v0.9` through `c433dbd`) · `(92de7f4, chat)`
- [x] **T002** `[M1]` — Document upstream sync policy (keep user data, ask confirmation first) in `context.md` · `(aed2c40)`
- [x] **T001** `[M1]` — Initialize repository from Academic Pages template and generate initial talk map · `(68123e6, bab2da6)`

## ❌ Off-Route — Won't Do
- **T014** — Copy upstream-only maintainer workflows (`bad-pr.yml`, `close-llm-run.yml`, `lock-closed-cron.yml`, issue/PR templates, `.github/CONTRIBUTING.md`) — why not: template-repo governance noise that does not belong in a personal portfolio repo · `(chat)`
- **T015** — Keep experimental JSON CV feature (`_data/cv.json`, `_pages/cv-json.md`) — why not: rolled back upstream in `academicpages` and removed during `v0.9` sync · `(92de7f4)`

---

## Update Protocol (Verbatim)
> **For the AI Assistant:** when asked to "Update TRAJECTORY.md":
> 1. Re-run Phase 0: the existing file, this conversation, all GitHub issues, CHANGELOG, git log since the last sync, TODO comments.
> 2. New requests or issues → new items with the next free ID (`T` + number), linked to a milestone (`[M#]`). IDs never change and are never reused.
> 3. Finished items → tick them and move them to **Passed — Done** with the commit or PR. Keep only the latest 10 there; older ones are already in `CHANGELOG.md`.
> 4. Advance the `📍` pin in **Route Overview** when a milestone's checkpoint is met (`📍` → `✅`, next leg → `📍`).
> 5. Rejected items or closed-as-not-planned issues → move to **Off-Route — Won't Do** with the reason.
> 6. Re-order **Next** by value to me ÷ effort, and say in one line what moved or rerouted and why.
> 7. Rewrite the **Destination** only if my requests changed where we're going. Then say what changed.
> 8. Refresh the `_Last synced_` line.
