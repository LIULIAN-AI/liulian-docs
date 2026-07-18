---
autopilot_doc: plan
version: 1.0.20
created: 2026-06-24
updated: 2026-07-18
---
# LIULIAN autopilot — long-term plan (canonical · ✅ APPROVED 2026-06-24)

> The full plan the autopilot daily driver advances. **This is the approval doc** the first-run
> contract links to. Federation scope = all 10 repos **except `liulian-python`** (read-only).
> Phase detail + per-repo state: [`../_source/roadmap.md`](../_source/roadmap.md). Web task
> cards: [`liulian-web/docs/roadmap/BACKLOG.md`](../../../../liulian-web/docs/roadmap/BACKLOG.md).
> Effort method: per-phase **PERT** in **autopilot-runs** (1 run = one ≥30-min daily session ≈
> one work unit); `tE=(O+4M+P)/6`. Estimates are seed values, **calibrated from run 1** (see
> [`../time/estimates.md`](../time/estimates.md)).

## Positioning (what the plan must protect)

LIULIAN is the **TS/ST-native, open-source, sovereign** alternative to enterprise AI-BI
(Tableau/Looker/Domo) and FP&A tools (Cube/Energent) — prediction-intervals-first, local-LLM-
capable, with a **fused agent that speaks at the canvas** (F1–F6), in a vertical scientific-AI
wedge (hydrology/energy/clinical). swiss-river is the flagship dataset + the public-benchmark
surface to emulate ([ForecastBench](https://www.forecastbench.org/)-style nightly leaderboard).

## Plan overview (one row per phase — the contract table)

| Phase | Goal (definition of done) | Effort O·M·P → **tE** | Maps to | Status |
|---|---|---|---|---|
| **F0 · Assess + unblock** | `pnpm dev` boots (W0-01 ✅); visual-regression harness (W0-02 ✅ incr.1); per-repo health sweep (8 dormant repos); design-token single source. | 4·6·10 → **~6 runs** | M1/M2 | **in progress** (W0-01 ✅, W0-02·1 ✅, repo sweep incr. 1–4 ✅: api/agent/ops run, ingest build fixed; next: W0-03 CI · W0-04) |
| **F1 · Web flagship to spec** | Close `/forecast` R5/R8 gaps (SpecDrawer, real ChartPicker swap, counterfactual overlay, live `#corr`, save/load, per-cell re-derive, real inference) + Data/Visualize surfaces (import, schema editor, graft, Easel). | 12·16·24 → **~17 runs** | M2 | todo |
| **F2 · Agent fused-mode** | F1–F6 on real surfaces (anchored bubbles, prefetch, reasoning footnotes, reversible diffs, shared-cursor, ghost-panel) + the `liulian-agent` SSE contract they need. | 8·11·18 → **~12 runs** | M2/M5 | todo (⚠ agent) |
| **F3 · Public & science surfaces** | Forecast outlook (ecological thresholds 18/21/25 °C), station map + topology, public reports `/r/{slug}`, save & share + the `liulian-api` endpoints they need. | 8·11·16 → **~11 runs** | M2/M3 | todo (⚠ api) |
| **F4 · Deploy & ops** | Reproducible container deploy for web+api+agent (devcontainer/Docker, off the NTFS mount), a status page, the cost ledger (`liulian-ops` / `liulian-dev-env`). | 6·9·14 → **~9 runs** | M3 | todo |
| **F5 · Mobile + polish + i18n** | `liulian-mobile` tri-native parity; web a11y (WCAG AA) + perf budgets + motion discipline; `next-intl` EN/ZH/DE/FR; automate the 4 self-tests in CI. | 10·14·22 → **~15 runs** | M3 | todo |
| **F6 · Production go-live** | Public hosting + domain + TLS; secrets mgmt; api/agent auth (Clerk); status page; observability (logs/metrics/traces/uptime); go-live runbook. Money/DNS/secret steps = human-gated cards. | 8·12·20 → **~13 runs** | M3 | todo · human-gated |
| **F7 · Commercial-scale hardening** | Multi-tenancy + RBAC + audit; metering + billing; autoscaling (Helm/K8s); model-serving scale (BentoML/Ray Serve); TS-DB scale (TimescaleDB); security/compliance; SLA + DR; onboarding + pricing + marketing + legal. | 30·45·75 → **~47 runs** | M4–M6 | todo · human-gated |
| **C · python→web coverage** *(cross-cutting, all phases)* | Capability matrix (python cap → api endpoint → web surface → status) driven to full coverage; python-blocked rows surfaced as `INTERVENTION`, never executed. | 8·14·26 → **~15 runs** | M2–M4 | ongoing · matrix bootstrapped 2026-06-27 (2 needs-py) |
| **SR · Swiss-River app grafts** *(feeds F1/F3, user-requested)* | Port the reusable features from the open-source Swiss-River workbench (SR-1…SR-11): forecast outlook (climatology bands, torch-free) · web threshold-exceedance · CPU train/eval sandbox · results radar + leaderboard · climatology/coverage panels · 3D river network · streaming predict · BYO-model + upload · evaluate-uploaded-predictions · PE explainer. Full spec: [`swiss-river-app-mining-2026-07-10.md`](swiss-river-app-mining-2026-07-10.md). | 20·24·32 → **~24 runs** | M2/M3 | mined run #15; **SR-1 ✅** (run #16, climatology outlook) + **SR-2 ✅** (run #17, `/studio/alerts` timeline) + **SR-3 ✅** (run #18, real CPU Ridge-AR train/eval end-to-end: api `b9cdbb1` + web `/studio/inference` `4857e6b`) + **SR-4 ✅** (run #19, fair CPU baseline leaderboard — persistence/mean/Ridge-AR ranked on one shared test span: api `ad72b44` + web `/studio/models` `8f854ab`) + **SR-5 ✅** (run #20, out-of-sample climatology coverage diagnostic — leakage-free reliability, detects non-stationarity, motivates conformal: api `d47ad8c` + web `/studio/outlook` `38e3e00`); **SR-6 next** (3D river network) |

**Rollup:** ~**145–220 autopilot-runs** to a deployable, demo-able, then **commercially
scalable** LIULIAN. F0–F5 (~70 runs) reaches a deployable multi-surface product; **F6** (~13)
puts it live; **F7** (~47) hardens it for paid, multi-tenant scale; **track C** (~15,
cross-cutting) guarantees python→web capability coverage. At a realistic cadence (skipped days +
human-gated waits for legal / payment / infra) that is **≈ 5–9 months** of calendar time.
Re-estimated every run from actuals.

## Selection rule (what the daily run picks)

Top unblocked item by phase (F0 → F7) then priority (P0 → P2), with cross-cutting **track C**
advanced whenever a surface ships (keep the coverage matrix current). Needs a `liulian-python`
change → skip, log `INTERVENTION NEEDED`, take the next. A **human-gated** card (money / DNS /
secrets / legal / payment) → prepare it, surface it, do **not** execute — take the next instead.
One unit per run (more if trivial). Always: feature branch + PR, no auto-merge; design bans +
tokens; protect the 5 differentiators above.

## Commercialization & python→web coverage (the two explicit guarantees)

**1 · Every python capability reachable from the web.** Driven as cross-cutting track C (matrix:
[`../coverage/capability-coverage.md`](../coverage/capability-coverage.md)): each `liulian-python`
capability → its `liulian-api` endpoint → the web surface that consumes it → status. Each run
pushes the matrix toward all-green on the api/web/agent side. Because `liulian-python` is
**read-only**, a row that needs an engine change is logged as `INTERVENTION NEEDED` (exact change
spelled out) and handed to you — never executed. The guarantee the autopilot *can* keep: full
coverage of everything reachable without a python change, plus a current, explicit list of the
rows that need one.

**2 · A directly commercializable, scalable product.** That is **F6** (go-live) + **F7**
(commercial-scale hardening), mapping to platform milestones M3–M6. The autopilot does all the
**code / config / docs** work (multi-tenancy, RBAC, metering, autoscaling manifests,
model-serving, DB scale, onboarding, pricing/marketing pages, legal-doc drafts). The
**irreversible real-world steps** — buying a domain, provisioning paid hosting, holding
production secrets, signing legal terms, enabling a payment processor — are prepared as
**human-gated cards** you execute. No autopilot run charges money, registers a domain, or accepts
legal terms on its own.

## Next up (immediate queue)

> **★ USER-REQUESTED (2026-07-06) — ✅ DONE run #15 (2026-07-10).**
> **Swiss-River open-source app + HF feature-mining → integration plan.** Read the app code + viewed
> the live workbench UI (HF Space screenshots) + the maintainer's manual. **Full catalog + LIULIAN
> mapping + prioritized build plan:**
> [`swiss-river-app-mining-2026-07-10.md`](swiss-river-app-mining-2026-07-10.md). Finding: it is a
> **sibling app in LIULIAN's exact domain** (Swiss river water-temp forecasting, same LSTM/embedding/
> ST-GNN/Transformer family) — nearly every feature is reusable. **11 grafts** classified (as-is /
> adapt / optimize) and prioritized as **SR-1…SR-11** (see the plan-overview row below). Two
> high-leverage finds: **(1)** the climatology p10–p90 **Forecast outlook** ships a real interval band
> **torch-free**, sidestepping the ⛔ needs-py rows 3/4; **(2)** the **CPU train/eval sandbox** is the
> pragmatic path to a first REAL run without the heavy torch engine. The below was the queued spec:
> **Sources (confirmed + verified by the user, 2026-07-06):**
> 1. **HuggingFace Space (live app):** `https://huggingface.co/spaces/jajupmochi/swiss-river-network-benchmark`
>    — open it (WebFetch + a browser screenshot) to see the app's real features and UI.
> 2. **Origin session:** `~/.claude/projects/-mnt-…-swiss-river-network-benchmark/133dffb8-e447-42db-accb-4e0150285256.jsonl`
>    — read it for the design intent + what was built.
> 3. **App code (READ-ONLY — never modify):**
>    `/mnt/832acd65-7396-480e-aa76-dca6765861b0/research-repo/projects/2025.09_hydrology_Switzerland/codes/swiss-river-network-benchmark/swissrivernetwork`
>    — a Python package: `app/` (entry `app/workbench.py`, the visualization app), `benchmark/`
>    (`visualize.py`, `dataset.py`, `model.py`, `transformer.py`, `ray_tune.py`, `ray_evaluation.py`,
>    `training.py`, …), `experiment/`, `gbr25/`, `cli.py`, `util/`.
> **Execution (next run):** read code + open the live Space (code + visual) → catalog EVERY feature the
> LIULIAN platform can reuse (map each to a liulian-python capability / api endpoint / web surface, and
> flag "reuse as-is" vs "adapt" vs "optimize") → write a detailed new-feature + optimization plan and
> fold it into this long-term plan as new phase items. Keep the app path strictly read-only.

1. ~~**W0-01** · fix `liulian-web` local dev path~~ — ✅ **DONE 2026-06-27** (`scripts/dev-linux.sh`,
   hoisted+copy install on ext4 store; `/forecast` HTTP 200). PR on `feat/web-w0-01-dev-path-2026-06-27`.
2. ~~**W0-02** · playwright visual-regression harness~~ — ✅ **DONE 2026-06-27 (incr. 1)**:
   6 demo surfaces baselined (`pnpm test:visual`). Increment 2 = the 4 in-SPA popups (still `todo`).
3. ~~**C-bootstrap** · fill the python→web coverage matrix~~ — ✅ **DONE 2026-06-27 (run #2)**:
   [`coverage/capability-coverage.md`](../coverage/capability-coverage.md) bootstrapped from a real
   3-repo read (15 rows: ✅1·◐9·✗3·⛔2). **2 INTERVENTION rows** logged (Q05–Q95 intervals + conformal
   — both unimplemented in `liulian-python`). Re-audit each run a surface ships.
4. **F0-assess** · ✅ incr. 1–4 **DONE** (inventory · build-readiness · runtime serve, run #2+#3).
   **api · agent · ops all run** (off-mount `dev-api.sh` / `dev-agent.sh` + `neoctl --help`);
   **ingest packaging FIXED** (`65a3916`, src→flat) so it installs, but import is blocked on missing
   config → card **`F0-ingest-packaging`**. Remaining F0: **W0-03** CI sweep · **W0-04** token single-source.
5. **api→engine wiring + web surfacing** *(top strategic)* · The **read-only catalog layer is now
   largely engine-real and torch-free** on the api: `/models` (run #4) · `/datasets` + full real
   metadata — `n_features`, date span, PEMS `n_stations` (runs #5–#7) · `/datasets/{id}/preview` real
   CSV (run #8) · `/identifier-modes` entity-identifier catalog (run #8) · `/task-options` loss/metric
   catalog (run #9). `/studio/models` + `/studio/data` render the first two live (run #6). **Next, two
   tracks:** (a) **web** — surface the newer catalogs (dataset preview, identifier-mode selector,
   loss/metric pickers) in the train-config UI, currently blocked by the NTFS mount breaking a safe
   Next.js dev boot (repo `dev.sh` also `pkill`s all node → would kill the user's `:3000`); (b) **api**
   — real forecast inference + experiment run, the remaining big piece, which needs the **torch** engine
   in the api venv (`dev-api.sh LIULIAN_API_WITH_ENGINE=1`), not the light torch-free path. F1.
6. **W0-03** CI/health audit · **W0-02 incr. 2** (4 in-SPA popups) · minor cards (`neoctl-rebrand`,
   `ingest-gitignore`); then `liulian-web/docs/roadmap/BACKLOG.md` W1 cards.

## Change log

| Date | Run | Change |
|---|---|---|
| 2026-06-24 | bootstrap | Installed autopilot (federation scope). Seeded plan root. Fixed NTFS filemode on 10 repos. Day-1 = W0-01. |
| 2026-06-24 | first-planning-pass | Perceive refresh (cross-repo git log + competitor/SOTA scan). Finalized this plan: 6 phases (F0–F5), PERT effort in autopilot-runs (~70 total), competitive positioning + 5 differentiators. Updated `_source/roadmap.md` with per-repo activity + competitive context. |
| 2026-06-24 | plan-expand | Added **F6 (production go-live)** + **F7 (commercial-scale hardening)** + cross-cutting **track C (python→web capability coverage)**. Rollup ~70 → **~145–220 runs (≈ 5–9 months)**. Encoded the two explicit guarantees (full python→web coverage via a matrix + `INTERVENTION` for engine-blocked rows; commercially-scalable via F6/F7 with human-gated money/DNS/secret/legal steps). Seeded `coverage/capability-coverage.md`. |
| 2026-06-24 | **APPROVED** | User approved the expanded F0–F7 + track C plan. Locked as the baseline the daily run advances. First autonomous run armed for **03:00 → W0-01**. |
| 2026-06-27 | run #1 (W0-01 + W0-02·1) | First autonomous run, **two units**. **W0-01 done** (NTFS dev path repaired via `scripts/dev-linux.sh`; `/forecast` HTTP 200, screenshot verified). **W0-02 incr. 1 done** (visual-regression harness, 6 demo surfaces baselined; injected-probe test confirms it catches regressions). Back-filled stamps on all 4 plan-root docs. Calibration: `dev-env-fix` **2.0**, `scaffold-test` **1.19**. Time snapshot: `time/estimate-2026-06-27.md`. F0 ~2/6 units in. Version 1.0.1 → 1.0.2. |
| 2026-06-27 | run #2 (C-bootstrap) | Reconfigured autopilot to the in-session-cron model first (old headless-PATH bug retired), then ran **track C**: **python→web coverage matrix bootstrapped** from a real read-only 3-repo sweep (`api` 24 endpoints/~3 real/**no engine wiring** · `python` 17 models + stable entry point · `web` consumes the real api routes). **15 rows verified** (✅1·◐9·✗3·⛔2). **2 INTERVENTION rows surfaced** (Q05–Q95 prediction intervals + conformal — unimplemented in read-only `liulian-python`; **not executed**). Key finding: pipe is wired but api is ~95% stub → most rows need **api→engine wiring (no python change)**. Version 1.0.2 → 1.0.3. |
| 2026-06-28 | run #3 (F0 runtime serve) | First **cron-driven** autonomous run (in-session cron `2aed628e`) — proves the new model end-to-end. F0 breadth: **`F0-venv-rehydrate` for `liulian-agent`** (off-mount, `scripts/dev-agent.sh`; boots, `/health` 200, 5 routes incl. `POST /agent/chat` SSE — `e9325ff`). Then smoke-tested **`ops`** (`neoctl --help` runs cleanly) and **`ingest`** — found + **FIXED a build-blocking packaging bug** (`pyproject` declared a non-existent `src/` layout; `65a3916` src→flat) so it installs now; import still blocked on the **missing** `crawler/config/sources.yaml` → card `F0-ingest-packaging`. **3/4 python repos run**; ingest went un-installable → installable. New cards: `F0-ingest-packaging`, `neoctl-rebrand`, `ingest-gitignore`. Version 1.0.3 → 1.0.4. |
| 2026-06-29 | run #4 (api→engine: `/models`) | **First real api→engine wiring.** `liulian-api` `GET /models` now **auto-derives the real engine adapter set** from the `liulian-python` source — torch-free: it lists `liulian/models/torch/`, which is exactly the set of names `build_model` can import — via a new `data/model_registry.py` plus the existing sibling-checkout probe. This replaces a hand-maintained stub that carried **2 ids the engine could never load** (`ns_transformer` → `nonstationary_transformer`, `mamba` → `mamba_model`; both now resolve, old names 404). Implements the endpoint's own "Day 2" TODO and falls back to the stub if the engine source is absent. Coverage-matrix row 2's api side is now engine-real. Commit `b12fbb6` (`liulian-api`). The daily-run doc carries the Swagger test-links + a `/models` screenshot, per the new `design-artifacts` rule. Version 1.0.4 → 1.0.5. |
| 2026-06-30 | run #5 (api→engine: `/datasets`) | Self-updated first (`2026-06-28.4 → 2026-06-29.2`; re-armed cron `1621e477`; new rule = markdown must render). **Second real api→engine wiring:** `GET /datasets` now lists the engine's real `DATASET_REGISTRY`, read torch-free via an `ast.parse` of `data_factory.py` — **5 stub → 18 datasets** (5 rich + 13 real registry, with honest null metadata instead of fabricated hashes), `DatasetCard` dims made optional, with a fallback + 3 tests (13/13 api tests pass). The intended **web model picker was blocked** by the user's running `:3000`/`:8000` servers (card `W0-07-web-model-picker`); pivoted to this api-only unit. Coverage row 5 api-side → engine-real. Commit `81ee0ed` (`liulian-api`); Swagger test-links + a `/datasets` screenshot in the daily-run doc. Version 1.0.5 → 1.0.6. |
| 2026-07-01 | run #6 (web: `/studio/models`) | Self-update current. **First fully-green end-to-end python→web row.** A new `liulian-web` `/studio/models` server page renders the real `/models` catalog (run #4's engine-derived data) live in the studio table style, plus a nav tab. Worked around the two-run port block (the user's `:3000`/`:8000` are still occupied) by booting an **isolated** web `:3001` → api `:8096`; verified the real models render (PatchTST present, not the fallback) with **0 console errors**, screenshot in the daily-run doc. The user's servers were left untouched. Then, since it went quickly, **also refreshed `/studio/data`** to render run #5's 18 real datasets cleanly (null metadata as a dash; `8c4511b`). Coverage-matrix **rows 2 + 5 → ✅ covered** (tally ✅ 3). Commits `92822ee` + `8c4511b` (`liulian-web`). Version 1.0.6 → 1.0.7. |
| 2026-07-02 | run #7 (W0-06: dataset `n_features`) | Self-update current. **Filled real per-dataset `n_features`** on `/datasets` for the CSV-backed registry datasets, read **torch-free** from the CSVs on disk (`dataset_n_features()` reads each CSV header: ETT=7, weather=21, electricity=321, traffic=862, exchange_rate=8, illness=7; the `.npz` PEMS sets and `m4` stay honestly null). Touches `dataset_registry.py` + the datasets router; 2 new tests (19/19 pass). The run-#6 `/studio/data` page now shows these real counts instead of a dash. Coverage row 5's metadata is now partly real. Commit `cd1e834` (`liulian-api`). Version 1.0.7 → 1.0.8. |
| 2026-07-03 | run #8 (api→engine: real preview + identifier catalog) | Self-updated (`2026-06-29.2 → 2026-07-03.1`; re-armed cron `394b0783`; new rules = step-0.5 idempotency guard + hardened screenshot). **Three torch-free api units:** (a) `GET /datasets/{id}/preview` now serves the **real** CSV schema/rows/summary-stats, replacing a fabricated swiss-river-shaped stub (`0319235`); (b) run #7's metadata trio completed — real date span + PEMS `n_stations` from the `.npz` `(T,N,F)` header, verified vs canonical STGCN sizes (`e4d1587` + `e684a53`); (c) **`GET /identifier-modes` (+`/{id}`)** exposes the engine's signature entity-identifier catalog + tunable ranges from `search_spaces.yaml` (`68029a0` + `b473055`). Matrix row 6 preview real; **row 7 ✗ → ◐**; tally ✅3·◐8·✗2·⛔2. 30/30 api tests; 2 screenshots delivered. **(This row back-filled in run #9 — reflect_and_replan was skipped in run #8.)** Version 1.0.8 → 1.0.9. |
| 2026-07-04 | run #9 (api→engine: task options) | User overrode the one-night skip (`继续`); self-updated (`2026-07-03.1 → 2026-07-03.6`; re-armed cron `1ae7b843`; new rules = liveness heartbeat + **mandatory reflect_and_replan every run** + a `📋 计划进展` summary block). **Row 8 (task loss/metrics), a ✗ gap:** new `GET /task-options` exposes the engine's real forecasting-task catalog — `losses {mse,mae,rmse}`, `metrics {mse,mae,rmse,nse}`, `default_loss mse`, `default_metrics [rmse,mae,nse]` — AST-read torch-free from `PredictionTask` in `tasks/base.py` (targeting that class specifically, so it reads its real `default_metrics`, not `BaseTask`'s empty one). Commit `d7f040d` (`liulian-api`); 33/33 tests; screenshot delivered. **Matrix row 8 ✗ → ◐.** Version 1.0.9 → 1.0.10. |
| 2026-07-05 | run #10 (experiments: config validation) | Self-update current (`2026-07-03.6`). **Made the catalogs actionable:** `POST /experiments` now validates the request's `config_yaml` against the live catalogs — `task.loss` / `task.metrics` vs `/task-options`, `dataset.identifier_mode` vs `/identifier-modes` — returning 422 (naming the valid options) for an unsupported choice, while passing an unrelated config through untouched. Both the engine's nested `task:`/`dataset:` spec layout and a flat layout are handled; torch-free (PyYAML + set membership). Extends the run-#5 model/dataset validation, closing the loop from the read-only catalogs to an enforced write path. Commit `9f90594` (`liulian-api`); a before/after 201-vs-422 browser screenshot; 39/39 tests (+4, delta 35→39, no regressions). **Second unit:** `POST /alerts/evaluate` evaluates a threshold rule (`>`/`>=`/`<`/`<=`/`between`) against a dataset's real `/series` values (reused run #9), returning the actual firing points — replacing synthetic alert events; forecast-distribution fields (mean/q05/q95) are honestly noted as needing the needs-py intervals. Commit `9358208` (`liulian-api`); a live-eval screenshot (ETTh1 `OT > 25` fires 48/498); 42/42 tests. No matrix status flip (rows 7/8 api side is now enforced not merely readable; row 13 alerts has a real api eval path; the web halves are still pending); tally unchanged `✅3·◐9·✗1·⛔2`. Version 1.0.10 → 1.0.11. |
| 2026-07-06 | run #11 (web: train-config catalogs) | Self-update current (`2026-07-03.6`). **Corrected a false blocker and took two rows green.** The "web is blocked by the NTFS mount" belief from runs #7–#10 was wrong: run #6 had already booted an isolated web, and the safe `scripts/dev-linux.sh` (the W0-01 fix, not the dangerous `dev.sh`) plus the already-present `node_modules` make it work (Next.js ready in 7.2s, no reinstall). Built a **Training configuration** panel on `/studio/train` that server-renders the engine's real catalogs — the 6 entity-identifier modes + their tunable ranges (from `/identifier-modes`) and the losses/metrics + defaults (from `/task-options`), plus live model/dataset counts. Booted isolated `:3001` → api `:8096` (user's ports untouched); 0 console errors; screenshot. **Coverage rows 7 + 8 → ✅ covered**; tally `✅5 · ◐7 · ✗1 · ⛔2`. This reopens the whole web-surfacing track (dataset preview/series charts, an interactive train form). Commit `083a1a9` (`liulian-web`). Version 1.0.11 → 1.0.12. |
| 2026-07-06 | queue: Swiss-River open-source app + HF mining | **User directive (not a run).** Recorded a top-priority ★ next-run item: read the "swissriver: open source" session, find its visualization app + HuggingFace functionality, review code + live app, catalog every feature the LIULIAN platform can reuse (most reusable, some need adaptation), and fold a detailed new-feature + optimization plan into this plan. Located candidate sessions (research-repo `jajupmochi.github.io` + liulian-codes) but not the app code / HF-Space URL in the current repos → asked the user to pin the exact source before the next run executes. No code changed. Version 1.0.12 → 1.0.13. **Update (same day): user confirmed all three sources** — HF Space `jajupmochi/swiss-river-network-benchmark`, session `133dffb8…`, and the read-only app path (`…/swiss-river-network-benchmark/swissrivernetwork`, a Python pkg with `app/workbench.py` + `benchmark/`). All three verified accessible; the ★ item now carries them. Version 1.0.13 → 1.0.14. |
| 2026-07-10 | run #15 (Swiss-River app feature-mining) | **Catch-up run** (session was idle 07-07…07-09; cycles missed; cron re-armed `1ae7b843`→`9fa38ba5` at the 6-day cap). Executed the ★ user-requested task: read the open-source **Swiss-River Network Benchmark** workbench code (`app/workbench.py` ~1530 lines + streamlit alt) + viewed the live HF-Space UI (3 real screenshots) + the maintainer's tab-by-tab manual. Produced a full **feature catalog → LIULIAN mapping → prioritized build plan** ([`swiss-river-app-mining-2026-07-10.md`](swiss-river-app-mining-2026-07-10.md)): 11 grafts (SR-1…SR-11) classified as-is/adapt/optimize, mapped to coverage rows + api/web surfaces. Headline finds: **SR-1** climatology p10–p90 outlook ships a real interval band **torch-free** (sidesteps ⛔ rows 3/4), **SR-2** wires the already-built `/alerts/evaluate` to the web, **SR-3** CPU sandbox is the pragmatic first REAL run. Added an **SR workstream row** to the plan overview (~24 runs). Source kept strictly read-only. No product code changed this run (analysis + plan only). Version 1.0.14 → 1.0.15. |
| 2026-07-11 | run #16 (SR-1 climatology outlook, end-to-end) | Executed the top SR graft **torch-free, end-to-end**: `GET /datasets/{id}/outlook` returns a day-of-year **climatology band** (empirical p10/p50/p90 across years, aggregated to one value per (year, day) first so it is a true cross-year climatology, not intra-day variation) — api `ceffdca`, 45/45 tests (+2). New web `/studio/outlook` page (+ nav tab) server-renders it as an inline SVG band + median + thresholds — web `e89c30d`, isolated `:3001`→`:8096`, 0 console errors, screenshot. **research-critic-honest:** reports `n_years` + per-bucket `n`, and every note states it is an empirical climatology **NOT a model forecast** (it complements the ⛔ rows 3/4 without over-claiming). A CSV-column climatology is only a meaningful seasonal outlook on multi-year seasonal data; the ideal case (swiss-river daily water temp) isn't in the wide-format registry yet, so the demo uses `national_illness` (19 yr, seasonal, weekly → honestly spiky). Also learned: `dev-linux.sh`'s dead-symlink `find` over 1.7 GB NTFS can hang — run `next dev` directly when `node_modules` is known-good. Version 1.0.15 → 1.0.16. |
| 2026-07-12 | run #17 (SR-2 web threshold-exceedance timeline) | First: completed the user's **`/harness-sync`** command (agent-harness already up to date; activated the tool-proactivity trigger map in-session). Then the autopilot unit **SR-2**: a new web `/studio/alerts` page (+ nav tab) that **composes two real torch-free endpoints** — `GET /datasets/{id}/series` (run #9) for the line and `POST /alerts/evaluate` (run #10) for the firings — and server-renders the series as an inline SVG with the threshold line and every exceedance point marked (default threshold = the series' 75th percentile). Demo: ETTh1 `OT > 17.85` fires on 125 of 498 real points. web `d318e3d`, isolated `:3001`→`:8096` (direct `next`, dodging the NTFS scan), 0 console errors, screenshot. No api change (the evaluation was already built). Coverage row 13 web half → real. Version 1.0.16 → 1.0.17. |
| 2026-07-13 | run #18 (SR-3 real CPU baseline, end-to-end) | The **first genuine train → predict → evaluate in the api, torch-free.** `GET /datasets/{id}/baseline` trains a **pure-Python Ridge autoregression** (normal equations by Gaussian elimination — the light venv has no numpy/sklearn/torch) on a dataset's real series and evaluates it on a held-out split. api `b9cdbb1`, 47/47 tests (+2, incl. a synthetic-AR(1) test that verifies the model actually LEARNS, NSE > 0.9). New web panel on `/studio/inference` renders the trained model's predictions over the actual (2 SVG lines) + a metrics table — web `4857e6b`, 0 console errors, screenshot. **research-critic-honest:** always reports a **persistence** (last-value) baseline alongside; on ETTh1 the AR NSE 0.934 barely edges persistence 0.936 (a strong naive baseline on hourly data, not a failure — surfaced, not hidden). This is a real lightweight run, NOT the engine's torch models (those still need the engine in the api venv). Version 1.0.17 → 1.0.18. |
| 2026-07-17 | run #19 (SR-4 fair CPU baseline leaderboard) | **Catch-up run** (the cron fired 07-14…07-17 while the home session was idle; the idempotency guard collapsed the stacked cycles into one run; cron re-armed at the 7-day cap `9fa38ba5`→`b83618e0`, now durable). Built **SR-4** on top of SR-3's real baseline: `GET /datasets/{id}/leaderboard` ranks several REAL torch-free baselines — persistence (last value), the train mean, and Ridge AR(7/14/28) — on ONE dataset, ONE held-out test span (a shared `n_test`), by ONE metric (NSE), so only the model varies (**research-critic fair comparison**). `baseline.py` `leaderboard()` + `_ridge_ar_predict_span()` reuse the SR-3 `_solve`/`_metrics` (the SR-3 `fit_predict_ar` is untouched); `datasets.py` extracted a shared `_resolve_series()` helper (de-duplicated the `/baseline` 404 boilerplate). api `ad72b44`, 49/49 tests (+2: a fairness/ranking unit test + the endpoint). New web `/studio/models` leaderboard section (ranked table + per-model NSE bars, rank-1 in UniBe red, sticky dataset+family filters, SSRF-guarded) — web `8f854ab`, isolated `:3001`→`:8096`, 0 console errors, screenshot. **Honest result:** on ETTh1 (hourly) persistence WINS at NSE 0.9373, Ridge-AR(14) 0.9352 just behind, constant-mean −9.28 (drift) — surfaced as the lesson, not hidden. Version 1.0.18 → 1.0.19. |
| 2026-07-18 | run #20 (SR-5 out-of-sample climatology coverage) | Built the honest reliability check on top of SR-1's climatology band: `GET /datasets/{id}/coverage` fits an empirical p10–p90 week-of-year band on the EARLIER years and measures the fraction of the HELD-OUT later years inside it — **leakage-free out-of-sample coverage**, not the in-sample tautology. `dataset_registry.py` `_coverage_from_weekly()` (pure, unit-testable) + `climatology_coverage()` (CSV→ISO-week→pure fn), reusing SR-1's `_parse_ts`/`_percentile`; `datasets.py` endpoint composes a calibrated-vs-under-covers verdict + reuses `_resolve_series`. api `d47ad8c`, 51/51 tests (+2: a **discriminating** unit test — synthetic stationary series covers ≈0.65 vs trending ≈0.0 — and the endpoint). New web `/studio/outlook` reliability panel (empirical vs nominal big numbers, green/red verdict pill, per-month coverage bars) — web `38e3e00`, isolated `:3001`→`:8096`, 0 console errors, screenshot. **Honest result:** on national_illness the empirical coverage is **0.03 vs nominal 0.80** across 8 held-out years (ILI counts ~double → non-stationary); verified real (test median > train p90) before trusting it. The verdict points at **conformal calibration** (coverage row 4, ⛔ needs-py) — SR-5 is the empirical motivation for that engine work. Version 1.0.19 → 1.0.20. |
