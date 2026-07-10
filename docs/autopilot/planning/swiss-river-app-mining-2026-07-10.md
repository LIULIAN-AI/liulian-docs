---
autopilot_doc: comparison
version: 0.1.0
created: 2026-07-10
updated: 2026-07-10
---
# Swiss-River open-source app — feature mining → LIULIAN integration plan

> **User-requested (2026-07-06), executed run #15 (2026-07-10).** Source: the open-source
> **Swiss River Network Benchmark** (ICPR 2026 companion) — live HF Space
> `https://huggingface.co/spaces/jajupmochi/swiss-river-network-benchmark`, read-only code at
> `…/swiss-river-network-benchmark/swissrivernetwork`, origin session `133dffb8`. This catalogs **every
> feature the LIULIAN platform can reuse**, classifies each **reuse as-is / adapt / optimize**, maps it
> to a LIULIAN capability / api endpoint / web surface, and lays out a prioritized build plan folded
> into the long-term plan.

## Why this is a goldmine (not just a reference)

The Swiss-River app is a **sibling in LIULIAN's exact domain and model family**: Swiss river
water-temperature forecasting, with LSTM / station-embedding / ST-GNN / Transformer (learnable ·
sinusoidal · RoPE PE) / graph-aware Transformer variants — the same entity-identifier research LIULIAN
is built around. It is a single **Gradio workbench** (byte-for-byte the HF Space) plus an alternative
**Streamlit** UI, both computing every view from real released CSVs (no mocked data). So its surfaces
are not inspiration, they are a **working, hydrologist-validated reference implementation** of most of
what LIULIAN's `/forecast` and `/studio` want to be. The user's read is right: **nearly every feature
is reusable**; the work is adaptation to LIULIAN's api-first, multi-tenant architecture, not invention.

## The workbench at a glance (verified from the live UI + the maintainer's manual)

Top tabs: **Data · Models & results · Train / Eval (CPU sandbox) · Upload your data · Inference &
prediction · Analysis · About & resources**. Compute is auto-detected (CPU cores / RAM / GPU) and shown
in the Inference tab. Every chart is computed from real data.

## Feature catalog — reuse classification + LIULIAN mapping

Reuse key: **AS-IS** = port the idea/UX directly · **ADAPT** = same feature, rewire to LIULIAN's
api/engine · **OPTIMIZE** = LIULIAN can do it better (multi-dataset, multi-tenant, real intervals).
Coverage-matrix rows referenced are from `../coverage/capability-coverage.md`.

### A · Data — understanding the rivers

| # | Feature (swiss-river) | What it does | Reuse | LIULIAN mapping |
|---|---|---|---|---|
| A1 | **Map & overview** | Stations on a Swiss basemap with the river-network graph overlaid; markers coloured by water temp or a chosen per-station error metric (folium/leaflet). | **ADAPT** | `/forecast` already has a station map (mock). Feed it real coords + colour-by-metric from the api. Extends coverage row 6/12. |
| A2 | **Raw series & seasonality** | Per-station air/water-temp series + the day-of-year climatology cycle (mean ± std). | **ADAPT** | Already have real `/datasets/{id}/series` (run #9). Add the **climatology (day-of-year mean±std)** overlay. Row 6. |
| A3 | **Data coverage** | Station × time heatmap of where ground-truth exists (missing-data structure). | **AS-IS** | New `/studio/data` panel; compute from CSVs torch-free (a coverage matrix like `n_features`). Row 5. |
| A4 | **Forecast outlook** ⭐ | drought.ch-style probabilistic outlook: a **p10–p90 day-of-year climatology band** + median + **ecological-threshold lines**. | **AS-IS (unblocks a ⛔)** | **Biggest find.** This interval is **empirical/climatological, not model-based** — so LIULIAN can ship a real outlook **torch-free**, sidestepping rows 3/4 (⛔ needs-py). Maps to plan **F3 eco-thresholds (18/21/25 °C)** and the `/forecast` fan-chart bands (currently synthetic). |
| A5 | **3D river network** | Interactive **three.js** scene: stations by lon/lat, raised + coloured by a value, river edges on the base plane; drag/zoom. | **AS-IS** | New distinctive `/forecast` or `/studio/data` surface. LIULIAN's frontend resource bank already lists three.js. A memorable "wow" surface. |

### B · Models & results — comparing architectures

| # | Feature | What it does | Reuse | LIULIAN mapping |
|---|---|---|---|---|
| B1 | **Multi-aspect radar** ⭐ | Each model on 9 normalised axes (nowcast RMSE/MAE/NSE, forecast RMSE/MAE/NSE, Gaussian- + impulse-noise robustness, window efficiency); overlay your own metrics file. | **OPTIMIZE** | LIULIAN has the real model catalog (`/models`, run #4) + task metrics (`/task-options`, run #9). Add a results-radar to `/studio/models`. Rows 2/8/11. |
| B2 | **Results table** | Per-statistic (mean/median/std/min/max) for all 8 architectures. | **ADAPT** | A real benchmark leaderboard on `/studio/models` (the ForecastBench-style surface the plan's Positioning already targets). Row 11. |
| B3 | **Window-length / horizon / noise / per-station plots** | The paper result set, from CSVs. | **ADAPT** | Feed LIULIAN experiment/eval results once real runs exist (row 10/11); until then, render released CSVs. |

### C · Train / Eval — a lightweight CPU sandbox

| # | Feature | What it does | Reuse | LIULIAN mapping |
|---|---|---|---|---|
| C1 | **CPU train/eval sandbox** ⭐ | Train a **lightweight baseline on CPU** and evaluate it, feeding the Inference tab. | **ADAPT** | Directly addresses LIULIAN's biggest gap: rows 1/10 (real inference/experiment run) are ◐ because the api never runs the engine. A **CPU baseline sandbox** (a small sklearn/torch-free model) gives a REAL train→predict path in the api **without the heavy torch engine** — a pragmatic first "real run". |

### D · Inference & prediction — bring your own model

| # | Feature | What it does | Reuse | LIULIAN mapping |
|---|---|---|---|---|
| D1 | **Bring-your-own-model** | Upload a scikit-learn `.joblib/.pkl` (CPU) or TorchScript `.pt` (GPU); predict on a station. | **ADAPT** | New LIULIAN capability: user-uploaded model inference. Security note below. Extends row 1. |
| D2 | **Predict live (streaming)** ⭐ | Streams the prediction as it is produced (a "live" button). | **AS-IS** | LIULIAN already has SSE infra (`liulian-agent`); a streaming `/forecast` predict is a natural, high-impact UX. Row 1/15. |
| D3 | **Compute-resource detector** | Shows detected CPU cores / RAM / GPU and adapts (sklearn-CPU vs TorchScript-GPU). | **AS-IS** | A small, honest api endpoint (`/system` or on `/healthz`) + a web badge. Good ops UX. |
| D4 | **Input-window slider (3–60)** | Choose the history window fed to the model. | **AS-IS** | A real train/inference control; pairs with LIULIAN's `/task-options` + experiment config. |

### E · Analysis — where a model is right or wrong

| # | Feature | What it does | Reuse | LIULIAN mapping |
|---|---|---|---|---|
| E1 | **Residual analysis** | Residual plots (error over time / distribution). | **ADAPT** | New `/studio` analysis surface, computed from eval results. Row 11. |
| E2 | **Seasonal error** | Where in the year the model is weakest. | **ADAPT** | Pairs with A2 climatology; a real decision aid. |
| E3 | **Threshold-exceedance** ⭐ | When/where predictions cross an ecological threshold. | **OPTIMIZE** | LIULIAN **already built** real threshold evaluation on real series (`POST /alerts/evaluate`, run #10). This is the same idea — wire it to the web as a real analysis + alert timeline (row 13 web half). |
| E4 | **Model ranking** | The 8 architectures ranked by mean per-station error. | **ADAPT** | Feeds the leaderboard (B2). |

### F · Upload / data & infra

| # | Feature | What it does | Reuse | LIULIAN mapping |
|---|---|---|---|---|
| F1 | **Multi-format data upload** | Upload your own data in several formats. | **ADAPT** | LIULIAN's Data/import surface (F1); validate against the manifest schema. |
| F2 | **Five install paths + desktop installer + one-click launch** | uv/pip/Docker/PyInstaller desktop/LLM-agent paste; `scripts/launch-workbench.*`. | **OPTIMIZE** | Packaging/onboarding ideas for LIULIAN F6 (go-live) — especially the **one-click launcher** and the desktop bundle for non-coders. |
| F3 | **MkDocs Material docs in 4 languages (en/zh/de/fr)** | Full doc site + i18n. | **AS-IS** | Matches LIULIAN's F5 i18n (EN/ZH/DE/FR) — reuse the structure + the mkdocs+mike+i18n setup. |
| F4 | **Everything-from-CSV, no mocked data** | Every view is computed from released CSVs or user input. | **AS-IS (principle)** | This is exactly LIULIAN's guarantee-#1 discipline. Adopt the "no mocked data" rule for every new surface. |

## Key insights (the high-leverage finds)

1. **The climatology outlook (A4) unblocks a headline that was ⛔.** LIULIAN's rows 3/4 (prediction
   intervals, conformal) are blocked on a `liulian-python` change. But a **day-of-year p10–p90
   climatology band** is computed from the historical series alone — **no model, no torch**. LIULIAN
   can ship a real, decision-oriented **Forecast outlook** with real bands (empirical, clearly labelled
   as climatological not model-predictive) **now**, torch-free. This converts a blocked headline into a
   shippable one and is the single most valuable graft.
2. **The CPU sandbox (C1) is the pragmatic path to a first REAL run.** Rows 1/10 are ◐ because the api
   never runs the engine (which needs torch). A small **CPU baseline** (sklearn or a tiny torch-free
   predictor) gives a genuine train→predict→evaluate path in the api light venv — a real experiment
   without the 2 GB torch engine. It de-risks the big inference piece by delivering a smaller real one.
3. **LIULIAN already has two of these features better than the source.** Threshold-exceedance (E3) is
   LIULIAN's `POST /alerts/evaluate` (run #10); the model + task-option catalogs (B1) are already real
   on the api. So several grafts are "wire the web to what we already built", not new backend work.
4. **Streaming inference (D2) rides existing SSE infra** (`liulian-agent`), so it is low-cost and
   high-impact UX.
5. **The whole app is one Gradio file + a Streamlit alt.** LIULIAN is Next.js/api-first, so we **port
   the features/UX, not the code** — but the source is a precise, working spec for each surface.

## Prioritized integration plan (new phase items for the long-term plan)

Ordered by value ÷ effort. Effort in autopilot-runs (the plan's unit). All torch-free unless noted.

| Prio | Item | Reuse of | Effort | Coverage impact |
|---|---|---|---|---|
| **P0** | **SR-1 · Forecast outlook (climatology p10–p90 band + eco-thresholds)** — api computes the day-of-year climatology band from real series (torch-free); web renders it on `/forecast`. | A4 + F3 eco-thresholds | ~2 runs | Ships a real interval/outlook **without** the ⛔ rows; advances plan F3 |
| **P0** | **SR-2 · Web threshold-exceedance + alert timeline** — wire `POST /alerts/evaluate` (already real) into a `/forecast` outlook + a real alert timeline. | E3 (+ our run #10) | ~1–2 runs | Row 13 web half → toward ✅ |
| **P1** | **SR-3 · CPU baseline train/eval sandbox** — a small torch-free predictor with a real train→predict→evaluate path in the api; web `/studio/train` "Run baseline". | C1 | ~3 runs | First REAL run: rows 1/10/11 from ◐ toward ✅ |
| **P1** | **SR-4 · Results radar + leaderboard on `/studio/models`** — real per-model metrics radar + a benchmark table (ForecastBench-style). | B1 + B2 | ~2 runs | Rows 2/8/11; matches the plan's Positioning |
| **P1** | **SR-5 · Raw-series climatology overlay + data-coverage heatmap on `/studio/data`** | A2 + A3 | ~2 runs | Row 5/6 depth |
| **P2** | **SR-6 · 3D river network (three.js) surface** — a distinctive spatial view. | A5 | ~2 runs | New "wow" surface; row 12 |
| **P2** | **SR-7 · Streaming predict (SSE) + compute-resource badge** | D2 + D3 | ~2 runs | Row 1/15 UX |
| **P2** | **SR-8 · Bring-your-own-model inference + multi-format upload** (with the source's security caveat: model files execute on load → gated, never on a shared host) | D1 + F1 | ~3 runs | New capability; F1 |
| **P3** | **SR-9 · i18n docs (en/zh/de/fr) + one-click launcher / desktop bundle** | F2 + F3 | ~3 runs | F5/F6 onboarding |

**Sequencing:** do **SR-1** and **SR-2** first — both are torch-free, both convert a
blocked/partial headline into a shipped one, and both reuse work LIULIAN already has (real series, real
`/alerts/evaluate`). Then **SR-3** (the CPU sandbox) as the pragmatic wedge into real inference, then the
`/studio` visual grafts (SR-4/5/6). SR-8's upload-executes-code risk is a hard security gate (mirror the
source: enabled locally, disabled on any shared host).

## Guardrails

- The source app path stays **strictly read-only** (mirrors the `liulian-python` red line).
- Port features/UX; do **not** copy code wholesale (different stack + license hygiene — the source is
  MIT by Linlin Jia + Benjamin Fankhauser; keep attribution when a concrete algorithm like the
  climatology-band computation is reused).
- Every grafted surface obeys the "no mocked data" rule (F4) and LIULIAN's design bans.
- SR-1's bands must be **labelled climatological, not model-predictive** — do not present an empirical
  climatology band as a model's probabilistic forecast (that would be the exact over-claim the
  research-critic gate guards against). It complements, and is honest about not being, the ⛔ real
  model intervals.

## Code-level implementation reference (full read of `app/workbench.py`, ~1530 lines)

Every feature above, with the exact function to port from. Line numbers are from the 2026-07-10 read.
The whole workbench is ONE Gradio `Blocks` file (`ui()` at 1226-1533), shared byte-for-byte with the HF
Space; Streamlit is the alt UI (`streamlit_app.py`).

| Feature | Function : lines | Chart / output | Dependency |
|---|---|---|---|
| Map & river edges (A1/D1) | `build_map()` 200-244 | Folium circles + polylines, CartoDB Positron | folium, branca |
| Overview text (A7 — *extra*) | `overview_md()` 247-258 | Markdown station/edge/split summary | none |
| Raw series (A2) | `plot_series()` 262-279 | Plotly dual-axis line (water + air temp) | plotly.go |
| Seasonal cycle (A2) | `plot_seasonal()` 282-309 | Plotly scatter + `fill=toself` (mean ± std) | plotly.go |
| Data coverage (A3) | `plot_coverage()` 312-329 | Plotly `px.imshow` station×time heatmap | plotly.px |
| Forecast outlook ⭐ (A4) | `forecast_outlook()` 544-591 | Observed + p10–p90 band + median + threshold hline/vline | plotly.go |
| 3D network (A5) | `threejs_html()` 594-666 | three.js WebGL (OrbitControls, HSL height/colour) | three.js CDN |
| Radar ⭐ (B1) | `plot_radar()` + `_model_axes()` 412-480 | Plotly `Scatterpolar`, 9 normalised axes, user overlay | plotly.go |
| Window-length sweep (B3) | `plot_win_lens()` 333-350 | Plotly multi-line | CSV `data/win_lens/…` |
| Forecast horizons (B3) | `plot_forecast()` 367-384 | Plotly multi-line (steps ahead) | CSV `data/future_steps/…` |
| Noise robustness (B3) | `plot_noise()` 387-409 | Plotly line (gaussian_a / impulse_a) | CSV `data/noises/…` |
| Per-station bars (E4) | `plot_per_station()` 353-364 | Plotly `px.bar` sorted | CSV `data/stations/…` |
| Results table (B2) | `results_table()` 669-683 | pandas DF (arch × scenario × stat) | `data/results/all_results.json` |
| Model ranking (E4) | `model_ranking()` 1206-1222 | Plotly bar, on-demand | CSV |
| Positional-encoding viz (*extra*) | `plot_sinusoidal()` 506-520 | Plotly `imshow` RdBu (d_model × seq) | plotly.px |
| CPU train/eval sandbox ⭐ (C1) | `train_eval()` 697-742 + `benchmark_models.quick_train()` | Ridge / MLP (sklearn) · LSTM / TinyTransformer (torch, lazy) | sklearn, torch(opt) |
| Single-station inference (D1) | `run_inference()` 1080-1102 | Plotly truth-vs-pred + RMSE/MAE/NSE | joblib, torch(opt) |
| Streaming inference ⭐ (D2) | `stream_inference()` 1105-1133 | generator yields partial figures (delay 0.05s) | — |
| Evaluate uploaded predictions (*extra*) | `eval_predictions()` 745-776 | align a user prediction CSV to ground truth → metrics | pandas |
| Multi-format upload + auto-route (F1) | `handle_upload()` + `read_any()` 779-896 | detects timeseries / benchmark-curve / per-station by columns → routes to a viz; csv/tsv/xlsx/json/parquet ≤50 MB | pandas, openpyxl, pyarrow |
| BYO-model load (D1) | `load_user_model()` 970-1009 | `.joblib/.pkl/.pt/.ts`, checks `.predict` / `torch.jit.load`; **disabled when hosted** (`_HOSTED`, SPACE_ID) | joblib, torch(opt) |
| Residual analysis (E1) | `residual_analysis()` 1137-1162 | Plotly 2-col subplot (series + histogram) + bias/std/%>2°C | plotly.subplots |
| Seasonal error (E2) | `seasonal_error()` 1165-1181 | Plotly bar MAE-by-month + worst-month | plotly |
| Threshold-exceedance ⭐ (E3) | `threshold_exceedance()` 1184-1203 | Plotly bar days>threshold per year | plotly |
| Compute-resource detect (D3) | `detect_resources()` / `device_choices()` 923-966 | Markdown: py ver, CPU cores, RAM, GPU/VRAM/CUDA | torch(opt), psutil |
| Data path resolve (F2) | `_resolve_data()` 66-79 | env `SRN_WORKBENCH_DATA` → repo `data/` → HF tmp | — |
| Sandbox model state (F3) | `_STATE` dict 87 | last-trained model reused across Inference/Analysis tabs | — |
| Demo assets (*extra*) | `app/make_demo_assets.py` | ridge.joblib, mlp.pt (TorchScript), series/perstation/curve CSVs — for testing upload+inference | — |

**8 benchmark architectures** (exact ids): `lstm`, `lstm_embedding`, `graphlet`, `stgnn`, `transformer`,
`transformer_embedding`, `transformer_graphlet`, `transformer_stgnn` — LIULIAN's `/models` already lists
the same family, so B1/B2 map cleanly. **13 plot types** in use (folium map; plotly line/dual-axis/
scatter-fill/heatmap/histogram/bar/multi-line/scatterpolar/imshow/subplot/hline-vline/annotation;
three.js WebGL) — a ready chart-vocabulary for LIULIAN's viz layer. **Key patterns worth adopting:**
single-source-of-truth app file, lazy torch import (stays light without torch — exactly LIULIAN's
torch-free api discipline), hosted-vs-local branching, read-only-over-artefacts, and the upload
auto-router.

### Two extra plan items surfaced by the code read

| Prio | Item | Reuse of | Effort | Note |
|---|---|---|---|---|
| **P1** | **SR-10 · Evaluate uploaded predictions** — a user uploads a prediction CSV; the api aligns it to a dataset's real series and returns RMSE/MAE/NSE + a truth-vs-pred chart. | `eval_predictions()` | ~1–2 runs | Torch-free, reuses `/series` + LIULIAN's metric set; a real "score my forecast" surface |
| **P3** | **SR-11 · Positional-encoding explainer** — an interactive PE heatmap (sinusoidal / learnable / RoPE). | `plot_sinusoidal()` | ~1 run | Ties directly to LIULIAN's entity-identifier research; a teaching/explainer surface for the paper program |
