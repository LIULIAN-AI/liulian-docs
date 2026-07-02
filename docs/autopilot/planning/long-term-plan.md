---
autopilot_doc: plan
version: 1.0.8
created: 2026-06-24
updated: 2026-06-27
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
5. **api→engine wiring + web surfacing** *(top strategic)* · **`/models` (run #4) + `/datasets` (run #5)
   real on the api**, and **`/studio/models` renders `/models` live (run #6, `92822ee`)** — the first
   fully-green end-to-end python→web capability (`W0-07` done, via an isolated `:3001`→`:8096` env to
   dodge the user's occupied ports). **Next:** a `/studio/data` refresh to render the 18 real datasets
   (reuse run #6's pattern); real per-dataset metadata (`W0-06`); real forecast inference still needs the
   torch engine venv (`dev-api.sh LIULIAN_API_WITH_ENGINE=1`). F1.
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
