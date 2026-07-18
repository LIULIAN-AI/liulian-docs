---
autopilot_doc: coverage
version: 0.6.17
created: 2026-06-27
updated: 2026-07-18
---
# python → web capability coverage matrix (track C)

> The artifact behind guarantee #1: **every `liulian-python` capability is reachable from the
> web.** One row per engine capability → the `liulian-api` endpoint that exposes it → the web
> surface that consumes it → status → the concrete path to green.
>
> `liulian-python` is **read-only**. A row that needs an engine change is marked `⛔ needs-py`
> and logged in the INTERVENTION table — **never executed on python**.
>
> **Bootstrapped 2026-06-27 (run #2)** from a real, read-only 3-repo sweep (`liulian-python`
> capabilities · `liulian-api` endpoints · `liulian-web` consumption). Statuses below are
> evidence-based, not seeds.

## Status legend

- `✅ covered` — endpoint real **and** a web surface consumes it (both verified).
- `◐ partial` — the surface is reachable, but one side is a stub / mock / demo (not engine-backed).
- `✗ gap` — neither api nor web exposes it yet (api/web work in scope → schedule it).
- `⛔ needs-py` — blocked on a `liulian-python` change → `INTERVENTION NEEDED`, handed to the user.

## Headline finding (what the matrix proves)

1. **The pipe is already wired end-to-end.** `liulian-web` server-side-fetches real `liulian-api`
   routes for forecasts / datasets / experiments / reports, plus the `liulian-agent` SSE chat —
   so the *surfaces* exist and are reachable.
2. **The api started ~95% stub and is being wired, endpoint by endpoint, WITHOUT importing the engine.**
   As of the 2026-06-27 audit only ~3 endpoints were real (health + the swiss-river CSV loaders). Since
   then a torch-free read pattern (source AST-parse / CSV read / numpy-free `.npz` header / YAML config,
   via a sibling-checkout probe — see [[project_api_engine_torchfree_wiring]]) has made a growing set
   real from the engine: `GET /models` (+`/{id}`, run #4), `GET /datasets` (+`/{id}`, registry + real
   `n_features` / date span / PEMS `n_stations`, runs #5–#7), `GET /datasets/{id}/preview` (real CSV
   schema + rows + stats, run #8), `GET /identifier-modes` (+`/{id}`, the entity-identifier catalog,
   run #8), and `GET /task-options` (the real loss/metric catalog, run #9). The still-stub endpoints are
   the ones that need a real *training run* (experiments, forecasts) plus the product features (alerts,
   reports). So the remaining ◐ rows are visible on the web but served by demo data until the api runs
   the engine.
3. **Closing most ◐ rows needs NO python change.** The engine exposes a stable programmatic entry
   point (`liulian.pipeline.run_experiment(cfg)`, the `Experiment` class, the `liulian` CLI). The
   work is **api-side**: make `liulian-api` actually call it. That is in-scope, not an INTERVENTION.
4. **Exactly two rows are ⛔ needs-py (INTERVENTION).** Prediction intervals (Q05–Q95) and conformal
   calibration are **not implemented in `liulian-python`** (probabilistic output raises
   `NotImplementedError`; no conformal code) — yet the `/forecast` fan chart already renders
   interval bands from *synthetic* data. The product's headline (probabilistic forecasting) is a
   visual placeholder until the engine produces real intervals. See the INTERVENTION log.

## Matrix (verified 2026-06-27, run #2)

| # | python capability (read-only engine) | liulian-api endpoint | web surface | status | path to green |
|---|---|---|---|---|---|
| 1 | Forecast inference (17 torch models: LSTM · PatchTST · DLinear · AutoFormer · iTransformer · …; via `run_experiment` / `Experiment.run`) | `GET /forecasts`, `/forecasts/{id}` (stub: synthetic fan / CSV) | `/forecast` fan chart + multi-model overlay; `/studio/inference` | ◐ partial | api: call `liulian.pipeline` instead of `_synth_fan()`. **Complement ✅ (torch-free): SR-3** — `GET /datasets/{id}/baseline` + web `/studio/inference` do a real train→predict→evaluate with a pure-Python Ridge-AR (NOT the engine's models), run #18 (`b9cdbb1`+`4857e6b`); **SR-4** extends it to a fair *multi-model* leaderboard — `GET /datasets/{id}/leaderboard` + web `/studio/models` rank persistence/mean/Ridge-AR on one shared test span, run #19 (`ad72b44`+`8f854ab`); still a real lightweight run while the engine's torch models need the engine in the api venv |
| 2 | Model catalog / registry (21 real adapters) | `GET /models`, `/models/{id}` — real, auto-derived from the engine source (run #4, `b12fbb6`) | **`/studio/models` renders it live** (run #6, `92822ee`) | ✅ **covered** | end-to-end real: engine → api → web (0 console errors) |
| 3 | **Prediction intervals (Q05–Q95 quantiles)** | embedded in `/forecasts/{id}` (synthetic) | `/forecast` fan chart bands (rendered) | ⛔ needs-py | **implement probabilistic/quantile output in `liulian-python`** (see INTERVENTION). **Complement ✅ SHIPPED (torch-free): SR-1** — `GET /datasets/{id}/outlook` + web `/studio/outlook` render a real day-of-year **climatology p10–p90 band** (empirical, explicitly labelled *not a model forecast*), run #16 (`ceffdca` + `e89c30d`). The ⛔ **model** intervals stay needs-py; this is a complementary real interval, from the Swiss-River mining ([`planning/swiss-river-app-mining-2026-07-10.md`](../planning/swiss-river-app-mining-2026-07-10.md)) |
| 4 | **Conformal calibration** (coverage-controlled intervals) | `GET /datasets/{id}/coverage` — SR-5 out-of-sample coverage **diagnostic** (run #20, `d47ad8c`); measures reliability, does NOT calibrate | `/studio/outlook` reliability panel (SR-5, run #20, `38e3e00`) — shows the coverage gap, not a fix | ⛔ needs-py | **implement a conformal calibrator in `liulian-python`** (see INTERVENTION). **SR-5 (torch-free) empirically MOTIVATES this:** the out-of-sample coverage diagnostic shows a static climatology band under-covers on non-stationary data (national_illness **0.03 vs nominal 0.80** across 8 held-out years) — precisely what conformal fixes. Row stays ⛔: SR-5 is the *evidence*, the calibrator itself still needs the engine change |
| 5 | Datasets — catalog (18 real registry datasets) | `GET /datasets` — real registry (run #5, `81ee0ed`) | **`/studio/data` renders all 18 live** (run #6, `8c4511b`; null metadata shown as "—") | ✅ **covered** | end-to-end real; **n_features, date span, and PEMS n_stations now real** (run #7, `cd1e834`+`e4d1587`+`e684a53`; CSV headers + first/last date cell + `.npz` (T,N,F) header). Remaining metadata nulls are honest (wide-format sets have no station concept; a few sets' data not on disk) |
| 6 | Datasets — stations + history + preview + series (real CSV) | `GET /{id}/stations`, `/{id}/timeseries` (**real**, swiss-river); `GET /{id}/preview` (real, run #8 `0319235`); `GET /{id}/series` (**real single-column charting history for every CSV set**, run #9 `1725d64`) | `/forecast` stations table + 60-day data table | ✅ covered | preview + downsampled charting series now real for every CSV dataset; only the station-based `/timeseries` shape is still swiss-river-specific |
| 7 | Entity-identifier modes (onehot · embedding · sinusoidal · coordinates · random · none + integration modes) | `GET /identifier-modes` — **real catalog + tunable param ranges** from `search_spaces.yaml` (run #8, `68029a0`) | **`/studio/train` renders the 6 modes + their tunable ranges live** (run #11, `083a1a9`; 0 console errors) | ✅ **covered** | end-to-end real: engine → api → web. Next: an interactive picker that POSTs a config (create already validates it, run #10) |
| 8 | Tasks — loss / metrics (mse·mae·rmse / rmse·mae·nse) | `GET /task-options` — **real catalog** (losses, metrics, their defaults) from `tasks/base.py` `PredictionTask` (run #9, `d7f040d`) | **`/studio/train` renders the losses/metrics + defaults live** (run #11, `083a1a9`) | ✅ **covered** | end-to-end real: engine → api → web. Next: interactive pickers wired to experiment-create |
| 9 | HPO (Ray Tune ASHA + grid fallback; `search_spaces`) | `POST /experiments/{id}/run` (status flip only) | `/studio/train` list (no tuning UI) | ✗ gap | api: real job + HPO; web: tuning panel (plan: M3+) |
| 10 | Experiment lifecycle + training (state machine INIT→TRAIN→EVAL→INFER→COMPLETED; `Experiment.run`) | `GET/POST /experiments` — **create validates model/dataset (run #5) + `config_yaml` loss/metrics/identifier-mode against the live catalogs (run #10, `9f90594`)**; `/run` (stub in-memory) | `/studio/train` list | ◐ partial | api: wire `/run` to a real worker calling `Experiment.run` (arq already configured, unused) |
| 11 | Metrics / eval results (summary dict: rmse·mae·nse + predictions) | (only inside stub forecasts/experiments) | `/forecast` KPI strip (from stub) | ◐ partial | api: expose experiment metrics from the engine summary; web: render real |
| 12 | Visualization (engine PNG / npz / `results.json` via `liulian/viz`) | (web charts client-side from forecast data) | `/forecast` client-side charts | ◐ partial | web charts itself; engine PNG export not api-exposed (low priority) |
| 13 | Alerts *(product/api feature — not a python capability)* | `/alerts/rules` CRUD, `/alerts/events` (stub); **`POST /alerts/evaluate` — real threshold eval against a real dataset series** (run #10, `9358208`) | **`/studio/alerts` renders the real exceedance timeline** (run #17, `d318e3d`; series + threshold + firing points, 0 console errors); `/forecast` band still mock | ✅ covered *(threshold evaluation)* | the real threshold-rule evaluation is end-to-end (api → web). Remaining (separate, not python): rules/events CRUD **persistence** (a DB), and the q05/q95 fields need the ⛔ intervals |
| 14 | Reports / BI canvas save-load *(product/api feature — not python)* | `/reports` CRUD (stub in-memory) | `/studio/insight` list | ◐ partial | api: DB persistence — **no python needed** |
| 15 | BI agent fused-mode *(`liulian-agent` — not python)* | `liulian-agent` `POST /agent/chat` (SSE) | `/forecast` sidebar (demo mode) | ◐ partial | agent: wire a live LLM key — **no python needed** |

**Tally (15 capability rows):** ✅ 6 · ◐ partial 6 · ✗ gap 1 · ⛔ needs-py 2. (Run #17 took row 13
(alerts threshold evaluation) to ✅ via the `/studio/alerts` timeline; rules/events CRUD persistence is
a separate DB item.) (Rows 2 and 5 went
fully green end-to-end in run #6 — model catalog and dataset catalog. Run #11 took **rows 7 and 8
(entity-identifier modes, task loss/metrics) to ✅** by rendering both real catalogs live in
`/studio/train` — the api caught up to the web in runs #8–#9, and run #11 built the web half. Only row
9, HPO tuning, remains a pure ✗ gap; the rest need a real training run, hence the torch-in-api piece.)
**Reachable-on-web today:** 10/15 surfaces render (rows 1,2,3,5,6,10,11,12,13,14,15). **Engine-real
api data:** row 6 (fully), plus the api side of **row 2** (`/models`, run #4) and **row 5** (`/datasets` registry, run #5).
**No-python-change path to green:** rows 1,2,5,7,8,9,10,11,13,14,15 (api/web/agent work). **Python-change
path:** rows 3,4 only.

## INTERVENTION log (engine-blocked rows — handed to the user, never executed)

| Date | Capability | Why web/api can't reach it without a py change | Exact requested change (NOT executed) |
|---|---|---|---|
| 2026-06-27 | **Prediction intervals (Q05–Q95)** | `liulian/tasks/base.py` raises `NotImplementedError` for `output_type='probabilistic'`; models emit a point forecast only. The `/forecast` fan chart's Q05–Q95 bands are currently synthetic (`_synth_fan` in api). No real intervals can flow python→api→web. | Add probabilistic/quantile output to `liulian-python`: a quantile loss (e.g. pinball) + multi-quantile head (or MC-dropout / deep-ensemble interval) in `liulian/tasks` + the torch models, and surface quantiles in the `Experiment.run` summary. Then api maps them to `/forecasts/{id}`. |
| 2026-06-27 | **Conformal calibration** | No conformal code exists in `liulian-python` (no `conformal` references in active code). A calibrated-coverage outlook (the eco-threshold reliability view, plan F3) has no engine support. | Add a split-conformal calibrator in `liulian-python` (calibration split → conformal quantiles → coverage-controlled intervals), exposed in the run summary. Then api/web build the outlook on top. |

> These two are the **only** rows where guarantee #1 cannot be met without touching the read-only
> engine. Everything else is reachable with api/web/agent work alone. This is precisely the
> guarantee the autopilot keeps: full coverage of what's reachable without a python change, plus a
> current, explicit list of what isn't.

## Method & caveats

- **Evidence:** three read-only `Explore` passes on 2026-06-27 (run #2) — `liulian-api` endpoints
  (24 found, ~3 real, no python import), `liulian-python` public capabilities (17 models + the
  entry points above; quantiles/conformal absent), `liulian-web` consumption (server-side `fetch`
  of the real api routes + agent SSE; landing counters / map SVG / alert rules are mock).
- **Caveat (research-critic):** statuses reflect the 2026-06-27 read of all three repos. Re-audit
  when `liulian-api` wires the engine or `liulian-web` adds surfaces — a `◐ partial` flips to `✅`
  the run the api endpoint starts calling `liulian-python` and the web renders the real result.
- **Not claimed:** that any ◐ row is "done". Reachable ≠ engine-backed. Only row 6 is engine-real.
- **Runtime-verified 2026-06-27 (run #2):** `liulian-api` was rehydrated off-mount and **booted** —
  all web-consumed endpoints return **HTTP 200** (`/healthz`, `/datasets`, `.../stations`, `/forecasts`,
  `/models`, `/experiments`; 19 paths). Confirms the ◐ rows' api side *serves* live (stub data); it
  does not upgrade any status — the engine-backing is still missing.
