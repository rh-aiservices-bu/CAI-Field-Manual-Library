# Backlog

Working list of pending work for this repo. New items go at the bottom of their priority table.

## Now

| # | Item | Status | Notes |
|---|------|--------|-------|
| 1 | Dead landing data in data/home.yaml: `timeline:`, `cards:`, `faq:` defined but not in `sections:` — `sections:` renders hero/bookshelf/cta only. Docs now state this. Delete blocks or restore to sections | pending | delete-vs-restore decision open |
| 2 | AGENTS.md oink re-diff baseline cites `v1.4.0`; go.mod resolves `v1.5.1` via MVS (Shell 7170d4f requires v1.4.0). Pinned layouts re-diffed against both — v1.5.1 differs only by upstream cached-walk comment. Decide baseline, then update AGENTS.md | pending | v1.5.1 baseline recommended |

## Next

| # | Item | Status | Notes |
|---|------|--------|-------|
| 1 | Pin the sass-embedded host version in both workflows (`npm install -g sass-embedded@<version>`) — currently floats on npm latest; nothing in-repo constrains the dartsass host | pending | low urgency: unpinned but working |
| 2 | Add `/content/` to `.gitignore`: root `content/maas/` residue is untracked but unignored, and the contract-check transiently recreates `content/`; delete the empty dir with it (pairs with Next 5) | pending | one-line .gitignore change |
| 3 | Add `actions/cache` for `HUGO_CACHEDIR` (github-pages.yaml:28) or delete the dead env var — no step saves/restores it now | pending | minor CI speed |
| 4 | Pin GitHub Actions to commit SHAs instead of major tags (`checkout@v7`, `setup-go@v7`, `configure-pages@v6`, `peaceiris/actions-hugo@v3`, `upload-pages-artifact@v5`, `deploy-pages@v5`); peaceiris fetches Hugo at run time | pending | supply-chain hardening, optional |
| 6 | In the MaaS submodule's own repo (read-only here): move Docs/backlog.md Now #1 to Done (end state already executed on pinned HEAD — repo renamed, baseURL/docs_section/content/maas done) and fix pre-rename `content/guide/` path references in Docs/upstream-sync-questions.md | pending | submodule-owned; edit there, then bump pin here |

## Later

| # | Item | Status | Notes |
|---|------|--------|-------|
| | | | |

## Done

| # | Item | Completed | Notes |
|---|------|-----------|-------|
| 1 | Repo review via three scout sub-agents (layouts provenance vs oink@v1.4.0 + Shell@1f1471c74947; submodule pins/variant axes; CI workflows vs README/AGENTS claims) + direct reads; findings logged as Now 1-11, Next 1-6 | 2026-11-19 | layout pins verified clean (no extra divergence); pins, mounts, token contracts, gitignore coverage verified accurate |
| 2 | refresh-submodules.yaml pushes pin bumps that never redeploy + never gate: bot push with GITHUB_TOKEN does not trigger github-pages.yaml (GitHub anti-recursion; no PAT in workflow) despite header comment claiming it does (refresh-submodules.yaml:3-6); and no publication gate runs before bumping, so a broken manual commit on origin/main lands as a pin unverified | 2026-11-20 | fixed by hourly-publish.yaml (hourly-publish-pipeline branch; live on merge) — gate runs before any pin lands; anti-recursion moot because the hourly run deploys its own build; refresh-submodules.yaml deleted |
| 3 | CI gate Shell checkout: workflows clone Shell at `main` (fetch-depth 0), then `git checkout --detach` the `version:` parsed from hugo.yaml (042e7b3/5b041c1); Dec 2 hourly run gated + deployed. Not `actions/checkout ref:` — abbreviated Hugo pins never reach checkout | 2026-12-02 verified | was Now 4; mis-diagnosed in Nov 19 review |
| 4 | Bookshelf MaaS item carries `subtitle: Models-as-a-Service` | 2026-12-02 verified | was Now 9; already fixed |
| 5 | `mode` axis populated by pinned content (`rtfm/how-we-prepared/index.md` uses `variant mode …` at 84cf6ef) | 2026-12-02 verified | was Now 10 |
| 6 | external/manual-3-migration at origin/main (`rev-list HEAD..origin/main` = 0) | 2026-12-02 verified | was Now 11 |
| 7 | Stale `guide/` references fixed (README maas links; AGENTS.md mount list) | 2026-12-02 | was Now 1 |
| 8 | README Dart Sass prerequisite now matches CI (`sass-embedded`, not `npm i -g sass`) | 2026-12-02 | was Now 2 |
| 9 | AGENTS.md header: no longer claims "no Node.js"; documents sass-embedded toolchain | 2026-12-02 | was Now 3 |
| 10 | README landing composition + llms-full wording matches build (hero/bookshelf/cta); stale width-banding claim corrected | 2026-12-02 | was Now 7; wording updated after Inference restored |
| 11 | Bookshelf heading rendered when a `title:` is set; `aria-labelledby` tied to `title:` exactly; no dangling ref | 2026-12-02 | superseded: build renders no bookshelf heading by request |
| 12 | Dead `Inference` bookshelf item removed | 2026-12-02 | REVERTED same day: placeholder kept per user; README documents it as a 404 |
| 13 | `/content/` gitignored; empty untracked `content/maas/` deleted | 2026-12-02 | was Next 2 + Next 5 |
| 14 | Bookshelf `title:` removed per request; `aria-labelledby` conditional on `title:`; Inference placeholder restored | 2026-12-02 | section renders unlabelled, no h2 |
| | | | |
