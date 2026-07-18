---
autopilot_doc: time
version: 0.2.22
created: 2026-06-24
updated: 2026-07-18
---
# LIULIAN autopilot — time / effort estimates

> Formal, calibrated, no guessing. Method (per the autopilot estimator, `estimate.py`):
> per-task **PERT** `tE=(O+4M+P)/6`, `σ=(P−O)/6`; an **agent-rounds** model (think→write→run→
> verify→fix = 1 round) × per-category coefficient; **Monte-Carlo** rollup over velocity;
> **calibrate from data** (estimated-vs-actual, AI-time vs human-time) each run. Updated by the
> daily reflect step.

## Seed estimates (to be calibrated from run 1 onward)

| Item | O | M | P | tE (agent-rounds) | Notes |
|---|---|---|---|---|---|
| W0-01 fix dev path | 1 | 3 | 8 | ~3.5 | unknown until a devcontainer/ext4 path is tried |
| W0-02 visual-regression harness | 2 | 4 | 7 | ~4.2 | docs-only; bounded |
| F0 per-repo health sweep | 3 | 6 | 12 | ~6.5 | 8 repos × quick build/serve check |

Units = **agent-rounds** (tool-call cycles), converted to wall-clock only after calibration.
No human-time anchoring. The human:agent time ratio is tracked as a health metric once real
runs produce data.

## Calibration log (estimated vs actual)

| Date | Item | Est (rounds) | Actual (rounds) | AI-time | Human-time | Δ / note |
|---|---|---|---|---|---|---|
| 2026-06-27 | W0-01 fix dev path | 3.5 | 7 | ~25 min | 0 | **2.0×** — NTFS symlink false-start (~1.5 rds) + slow fuseblk install/boot. Snapshot: [`estimate-2026-06-27.md`](estimate-2026-06-27.md) |
| 2026-06-27 | W0-02 visual-regression (incr. 1) | 4.2 | 5 | ~10 min | 0 | **1.19×** — smooth; +1 round for `playwright install chromium`. 6 demo surfaces; popups deferred. |
| 2026-06-27 | C-bootstrap (coverage matrix) | 4 | 5 | ~15 min | 0 | **1.25×** — 3 parallel `Explore` passes (api/python/web) + synthesis + 15-row matrix + INTERVENTION log. Cost is breadth (3 repos), not depth. |
| 2026-06-28 | agent rehydrate + `dev-agent.sh` | 5 | 3 | ~6 min | 0 | **0.6×** — the proven api pattern made it fast (off-mount venv + light deps + boot). `dev-env-fix`. |
| 2026-06-28 | ops CLI smoke | 1 | 1 | ~2 min | 0 | 1.0× — `neoctl --help` trivial after the editable install. |
| 2026-06-28 | ingest packaging fix | 4 | 6 | ~12 min | 0 | **1.5×** — real debugging (src-layout mismatch → traced to missing config); fix verified by reinstall + import. `build-fix`. |
| 2026-06-29 | api→engine `/models` wiring | 5 | 7 | ~14 min | 0 | **1.4×** — the wiring itself is small, but tracing the engine's authoritative model-name contract (`build_model`'s dynamic import) + the before/after + the mandatory API screenshot added rounds. `api-wiring`. |
| 2026-06-30 | api→engine `/datasets` wiring | 4 | 6 | ~13 min | 0 | **1.5×** — the wiring was fast (reused the `/models` template), but a ~2-round detour discovering the web model picker was port-blocked, plus the screenshot, added cost. `api-wiring`. |
| 2026-07-01 | web `/studio/models` picker | 5 | 6 | ~13 min | 0 | **1.2×** — the page mirrors `/studio/data` so the code was quick; the isolated `:3001`→`:8096` boot (to dodge the user's occupied ports), the `next` compile, and the screenshot were the overhead. `web-ui`. |
| 2026-07-02 | dataset `n_features` (CSV headers) | 4 | 5 | ~11 min | 0 | **1.25×** — reading the CSV headers was quick; a ~1-round detour on a slow isolated web boot (skipped the UI shot, used the api JSON instead). `api-wiring`. |
| 2026-07-02 | dataset date span (first/last CSV date) | 4 | 5 | ~11 min | 0 | **1.25×** — reused the `n_features` CSV-index pattern (fast); +1 round discovering the non-ISO slash format (ETTh1 / exchange_rate) via a format survey and broadening the parser, plus a screenshot-path detour (playwright wrote to the repo root; NTFS `find` timed out). `api-wiring`. |
| 2026-07-02 | PEMS `n_stations` (numpy-free .npz header) | 4 | 4 | ~9 min | 0 | **1.0×** — reading the engine's `pems_dataset.py` first for the `(T, N, F)` axis ground truth avoided a guess and made the stdlib `.npy`-header parse land first try; verified against canonical PEMS sizes. `api-wiring`. |
| 2026-07-03 | real CSV `/preview` (replaces fabricated stub) | 5 | 5 | ~12 min | 0 | **1.0×** — the stdlib `csv` read + stats landed cleanly; the run's overhead was the self-update re-sync (install + cron re-arm for version `2026-07-03.1`) and the Playwright-to-disk screenshot, not the code. Removed a fake-data endpoint rather than adding a knob. `api-wiring`. |
| 2026-07-03 | `/identifier-modes` catalog (new router) | 5 | 5 | ~10 min | 0 | **1.0×** — reading `search_spaces.yaml`'s `identifier_spaces` with PyYAML was trivial; the extra step vs a pure helper was a new router + `main.py` registration + a second screenshot. Advanced matrix row 7 (✗→◐). `api-wiring`. |
| 2026-07-04 | `/task-options` catalog (new router) | 5 | 5 | ~11 min | 0 | **1.0×** — same new-router pattern; the one real subtlety was targeting the `PredictionTask` class so `default_metrics` read its real list, not `BaseTask`'s empty one (a prototype caught it). Overhead this run was the self-update re-sync + the now-mandatory plan re-evaluation (back-filling run #8). Advanced matrix row 8 (✗→◐). `api-wiring`. |
| 2026-07-04 | dataset `/series` (single-column charting) | 5 | 6 | ~12 min | 0 | **1.2×** — the stdlib CSV downsample landed quickly; +1 round on a formatter footgun (ruff stripped the test's `import pytest` while it was momentarily unused, so the first commit's new test failed — caught via the exit code, re-added the import with its use present, amended after a clean 35/35 before it left local). Enriches matrix row 6. `api-wiring`. |
| 2026-07-05 | experiment `config_yaml` validation | 5 | 5 | ~11 min | 0 | **1.0×** — reused the run-#5 validation pattern + the run-#8/#9 catalog helpers; the real work was reading the engine's nested config schema (`task.loss`, `dataset.identifier_mode`) from an example `spec.yaml` and handling both nested and flat layouts. The POST-endpoint screenshot needed a browser `fetch` render (no GET to show a validation). Makes rows 7/8 enforced. `api-wiring`. |
| 2026-07-05 | alert threshold `/evaluate` (real, on `/series`) | 5 | 5 | ~11 min | 0 | **1.0×** — composed cleanly on run #9's `dataset_series`; the work was the honest handling of forecast-only fields (mean/q05/q95 → note, tied to the needs-py rows) and the browser-`fetch` screenshot. Replaced synthetic alert events with a real computation; advances row 13. `api-wiring`. |
| 2026-07-06 | web `/studio/train` config panel | 5 | 5 | ~11 min | 0 | **1.0×** — mirrored the run-#6 studio-page pattern; the real unlock was correcting the false "web is blocked" belief (the safe `dev-linux.sh` + already-present `node_modules` boot in 7.2s, no reinstall). Server-fetches 4 catalogs, 0 console errors, screenshot. Took rows 7+8 to ✅. `web-ui`. |
| 2026-07-10 | Swiss-River app feature-mining + integration plan | 6 | 6 | ~22 min | 0 | **1.0×** — a read-only subagent inventoried `workbench.py` (~1530 lines) in parallel while I read the README + tab-by-tab manual + 3 live HF-Space screenshots; the value was the synthesis (11 grafts classified as-is/adapt/optimize, mapped to coverage rows, prioritized). Catch-up run (missed 07-07/08/09 cycles). `audit-matrix`. |
| 2026-07-11 | SR-1 climatology outlook (api + web, end-to-end) | 6 | 7 | ~20 min | 0 | **1.17×** — the api band helper + endpoint landed clean; **+1 research-critic round** (pre-aggregate to one value per (year, doy) so sub-daily data doesn't pollute the cross-year band); **+1 detour** when `dev-linux.sh` hung on the 1.7 GB NTFS dead-symlink `find` (fixed by running `next dev` directly → 1.3 s). Shipped SR-1 end-to-end: 45/45 api tests + a 0-console-error web SVG band. `web-ui`. |
| 2026-07-12 | SR-2 web threshold-exceedance timeline | 5 | 5 | ~13 min | 0 | **1.0×** — **composed two already-real endpoints** (`/series` run #9 + `/alerts/evaluate` run #10) into a server-side SVG (series line + threshold + firing dots, p75 default threshold); web-only, no api change. Ran the user's `/harness-sync` first (already up to date). Direct-`next` boot (8.6s, dodging the NTFS scan), 0 console errors. Row 13 → ✅. `web-ui`. |
| 2026-07-13 | SR-3 real CPU baseline (Ridge-AR, api + web) | 7 | 7 | ~24 min | 0 | **1.0×** — implemented OLS/Ridge in **pure Python** (the light venv has no numpy/sklearn/scipy); prototyped the math on real ETTh1 first (NSE 0.934) so the endpoint wasn't guesswork, added a synthetic-AR(1) learning test + the **honest persistence baseline** (research-critic: last-value ties the AR on hourly data — surfaced, not hidden), then the web chart. End-to-end: 47/47 api tests + a 0-console-error web render. The first genuine train/eval. `api-wiring`. |
| 2026-07-17 | SR-4 fair CPU baseline leaderboard (api + web) | 5 | 5 | ~20 min | 0 | **1.0×** — the modular SR-3 pieces paid off: `leaderboard()` + `_ridge_ar_predict_span()` composed on the existing `_solve`/`_metrics` and landed first try, and a shared `_resolve_series()` de-duplicated the 404 path. Prototyped the ranking on real ETTh1 first (persistence 0.9373 tops, constant-mean −9.28 — the honest result, not staged), added a synthetic-AR fairness/ranking test, then the web NSE-bar table. End-to-end: 49/49 api tests + a 0-console-error web render. A **catch-up run** (4 stacked cron fires collapsed by the idempotency guard) + a cron re-arm at the 7-day cap were the only non-code overhead. `web-ui`. |
| 2026-07-18 | SR-5 out-of-sample climatology coverage (api + web) | 6 | 7 | ~24 min | 0 | **1.17×** — the metric + endpoint reused SR-1's date / percentile infra and landed clean, but **+1 research-critic round** was decisive: the first real number was coverage **0.03** (vs nominal 0.80), which *looked* like a bug — diagnosed it by printing the train-vs-test value ranges (test median sits above the train p90 → genuine non-stationarity, NOT a bug) BEFORE trusting it, then reframed the whole unit as an honest non-stationarity diagnostic that motivates conformal. Split the metric into a pure `_coverage_from_weekly()` so the discrimination (stationary ≈0.65 vs trending ≈0.0) is unit-testable without a CSV. 51/51 api tests + a 0-console-error web panel. `api-wiring`. |

### Calibration coefficients (actual/estimate, by category)

| Category | Coefficient | n | Apply |
|---|---|---|---|
| `dev-env-fix` | **~1.3** | 2 | spans 0.6× (off-mount rehydrate, smooth) to 2.0× (NTFS install-loop); use ~1.3 until n≥3 |
| `scaffold-test` | **1.19** | 1 | ~×1.2 for test/harness scaffolding cards until n≥3 narrows it |
| `audit-matrix` | **~1.15** | 2 | read-only cross-repo audit / coverage / feature-mining cards; C-bootstrap 1.25× (3-repo sweep) and the Swiss-River mining 1.0× (a subagent inventory in parallel with my doc reads kept it on estimate). Use ~1.15 until n≥3 |
| `build-fix` | **1.5** | 1 | ~×1.5 for packaging / build-config debugging cards until n≥3 narrows it |
| `api-wiring` | **~1.15** | 11 | api→engine endpoint wiring (1.0–1.5× across `/models`, `/datasets`, `n_features`, date span, PEMS stations, real preview, identifier catalog, task options, charting series, config validation, alert eval); the reused catalog-endpoint pattern lands at ~1.0–1.2× consistently, first-of-a-kind contract tracing at ~1.5×. Reading the engine source/config first for ground truth (axis semantics, name contract, the `identifier_spaces` block, `PredictionTask` vs `BaseTask`) is what keeps the reused ones cheap; the mandatory screenshot + occasional detours (a self-update re-sync, a formatter footgun) are the rest of the overhead |
| `web-ui` | **~1.1** | 4 | a web page mirroring an existing one; the isolated dev-server boot + `next` compile + screenshot is the overhead, not the code. Cheap once `node_modules` is warm — BUT `dev-linux.sh`'s `find -xtype l` dead-symlink scan over the 1.7 GB NTFS `node_modules` can hang under disk contention (run #16); run `next dev` **directly** to skip it (booted in 1.3 s). Server-side SVG charts (run #16 outlook band) + table+bar leaderboards (run #19) are as cheap as text pages; the four samples all land at ~1.0× |
