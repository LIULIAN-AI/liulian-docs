---
autopilot_doc: plan
version: 0.3.2
created: 2026-06-27
updated: 2026-06-27
---
# LIULIAN federation — master roadmap (autopilot _source)

> Single source of truth for the autopilot scope: **all 10 repos except `liulian-python`**.
> The web sub-roadmap (`liulian-web/docs/roadmap/`) is authoritative for web; this doc covers
> the federation and points into it. Updated by the daily run's reflect step.

## Per-repo state (2026-06-24 — seed; verify each in an early run)

| Repo | Stack | Current state (best-known) | First need |
|---|---|---|---|
| **liulian-web** ★ | Next.js 14 · TS | Static demo (12 pages) live on Pages; real `/forecast` partly built; **`pnpm dev` broken on NTFS**. Has its own roadmap loop. | **W0-01** fix dev path |
| **liulian-docs** ★ | mkdocs-material | Federation hub: strategy, 11 ADRs, 6 user-stories, this plan root. | publish check |
| **liulian-api** | Python · FastAPI | REST over the ML core (read-model; `liulian-python` is the engine, read-only). | assess + OpenAPI surface |
| **liulian-agent** | Python · FastAPI · SSE | LLM gateway + BI agent · tool registry · SSE events. | assess SSE contract |
| **liulian-mobile** | Swift · Kotlin · ArkTS | Tri-native; tokens→codegen; iOS snapshots in place; Android/HarmonyOS WIP. | assess CI |
| **liulian-design-system** | TS/JS | Tokens · reference designs · UI audit checklist. | token single-source (W0-04) |
| **liulian-dev-env** | shell · docker · slurm | Local 3-tier stack · UBELIX setup. | assess; aid W0-01 (devcontainer) |
| **liulian-ops** | Python · click · helm | Deploy CLI · runbooks · cost ledger. | assess deploy path |
| **liulian-ingest** | Python · FastAPI | Scheduled crawlers · manifests. | assess |
| **liulian-ai-org-profile** | md | GitHub org landing (hero + screenshots + federation table). | keep in sync |

★ = the two anchors for early work (web is the flagship surface; docs is the hub).

## Per-repo activity (git log, 2026-06-24)

- **Alive:** `liulian-web` (last 2026-06-24, roadmap + demo) and `liulian-docs` (15 commits/30d,
  the hub). These carry the real work today.
- **Early scaffold (dormant):** `api · agent · mobile · design-system · dev-env · ops · ingest`
  each show ~1 commit/30d (only the "link federation task ledger" commit on 2026-06-12) —
  structure exists, little implementation since the federation bootstrap. `ai-org-profile` last
  touched 2026-05-21. → F0 must **assess what's actually in each** before planning real work;
  treat them as foundation-stage, not polish-stage.
- Branches: `mobile` + `design-system` share `feat/native-mobile-foundation-2026-05-14`.

## F0 health sweep — inventory pass (2026-06-27, run #1)

> Increment 1 of the F0 per-repo health sweep: a read-only **inventory** of the 8 dormant
> repos (stack, build manifest, CI, size, last activity). The deeper **build/serve smoke-test**
> per repo is increment 2. All 8 were last touched on **2026-06-12** by the single
> "link federation task ledger" commit (`ai-org-profile`: 2026-05-21) — confirming the
> foundation-stage assessment.

| Repo | Stack (confirmed manifest) | Tracked files | CI workflows | Entry / build surface | Next assess step |
|---|---|---|---|---|---|
| **liulian-agent** | Python · `pyproject.toml` | 130 | **4** | FastAPI + SSE gateway | most-built dormant repo; smoke-test `uvicorn` + the SSE contract F2 needs |
| **liulian-ingest** | Python · `pyproject.toml` | 102 | 0 | crawlers + manifests (425-line README) | smoke-test a crawler dry-run; add CI |
| **liulian-mobile** | tri-native · `android/**/build.gradle.kts` + `ios/LiulianUI/Package.swift` (+ ArkTS) | 95 | 2 | gradle / SwiftPM | check the 2 CI workflows pass; tokens→codegen path |
| **liulian-ops** | Python · `pyproject.toml` | 39 | 0 | deploy CLI (click) + helm | smoke-test the CLI `--help`; map to F4 |
| **liulian-design-system** | TS/JS · `package.json` | 32 | 0 | tokens + reference designs | the W0-04 token single-source anchor |
| **liulian-api** | Python · `pyproject.toml` + `docker-compose.dev.yml` | 19 | 0 | FastAPI read-model | smoke-test `docker compose up`; OpenAPI surface for F3 |
| **liulian-dev-env** | shell · `Dockerfile` + `docker-compose.dev.yml` | 15 | 0 | local 3-tier stack | reuse for the F4 container deploy (off the NTFS mount) |
| **liulian-ai-org-profile** | md only (no build manifest) | 6 | 0 | GitHub org landing | keep in sync; no build needed |

**Read of the inventory:** `agent` and `ingest` carry the most real implementation; `agent`
already has CI (4 workflows) and is the F2 dependency. CI coverage is thin overall (only
`agent` + `mobile` have any) — a federation CI pass is worth a dedicated card. `dev-env` +
`api` both ship `docker-compose.dev.yml`, the natural seed for the F4 reproducible container
deploy that also gets the web app off the NTFS mount. No `liulian-python` inspection was done
(read-only; out of scope for this pass).

## F0 health sweep — build-readiness pass (2026-06-27, run #2)

> Increment 2 of the F0 sweep: a **bounded** source-level build-readiness check (no dep installs,
> no server starts — those are increment 3). Confirms the dormant repos are *healthy-dormant*, not
> broken. Verified with `python -m compileall` (source syntax) + `docker compose config -q`.

| Repo | Source compile | venv | Container / manifest | Read |
|---|---|---|---|---|
| **liulian-api** | ✅ 14 files, 0 syntax errors | dir present but **DEAD** (`.venv/bin/python` → NTFS reparse junction) | `docker-compose.dev.yml` **validates** | source-healthy; venv must be rebuilt off-mount before it serves |
| **liulian-agent** | ✅ 85 files, 0 syntax errors | dir present but **DEAD** (same NTFS reparse junction) | — | source-healthy; venv must be rebuilt off-mount |
| **liulian-ingest** | ✅ 91 files, 0 syntax errors | no | — | source-healthy; needs `uv sync` before a runtime smoke |
| **liulian-ops** | ✅ 26 files, 0 syntax errors | no | helm + CLI | source-healthy; needs deps to smoke the CLI |
| **liulian-dev-env** | n/a (shell/docker) | n/a | `docker-compose.dev.yml` **validates** | the F4 container-deploy seed is structurally valid |
| **liulian-design-system** | n/a (TS/JS) | n/a | `package.json` (build+dev), **no committed lockfile** | reproducibility gap — pin a lockfile before W0-04 |

**Read:** all four python repos **compile cleanly at the source level** (0 syntax errors) — genuinely
*dormant-but-healthy*, not rotted. Both `docker-compose.dev.yml` files (`api`, `dev-env`) **validate**,
confirming the F4 reproducible-deploy seed is sound. Two gaps: `ingest`/`ops` have no local venv (need
`uv sync` before a runtime smoke), and `design-system` ships build/dev scripts but **no committed
lockfile** (close before W0-04 token single-source). **Increment 3 — runtime serve, partial (api):** attempted to boot `liulian-api` (`uvicorn`) and hit
the blocker — **both `liulian-api` and `liulian-agent` venvs are NTFS-dead**: `.venv/bin/python` is
`unsupported reparse tag 0xa000000c`, the **same Windows-reparse-junction class** that broke
`liulian-web`'s `node_modules` in W0-01. So "venv present" ≠ runnable. **New card → `F0-venv-rehydrate`:**
recreate the dormant-repo venvs off the NTFS mount (W0-01 pattern — `uv venv` on an ext4 store), noting
`api`'s heavy `liulian @ git+…` dep (prefer the local editable `liulian-python` over a GitHub clone of
torch). Until then the runtime smoke (`uvicorn` / `docker compose up`) is blocked **on the venv, not the
code** (source compiles clean; compose validates). Verified: `readlink .venv/bin/python` on `api` +
`agent` both return the dead reparse tag.

**Then proved the fix for `api` (`F0-venv-rehydrate`):** `uv venv` on an off-mount ext4 store
(`~/.cache/liulian-api/venv`) + the deps **minus** the heavy `liulian @ git+…` (which the api never
imports) → **`liulian-api` boots**. `/api/openapi.json` lists **19 paths**, and every web-consumed
route returns **HTTP 200**: `/healthz`, `/datasets`, `/datasets/swiss-river-1990/stations` (real
CSV — 28 stations), `/forecasts`, `/models`, `/experiments`. So the **api side of the python→web pipe
is live** (serving stub data, as the matrix records). The reproducible helper
**`liulian-api/scripts/dev-api.sh`** (W0-01 pattern, idempotent) is **committed** (`0b38739`, local,
on `feat/api-dev-venv-rehydrate-2026-06-27`) — verified to boot the api. `agent` venv still pending
the same off-mount rehydrate.

## F0 health sweep — runtime serve pass (2026-06-28, run #3)

> Increment 4: the actual runtime serve for the remaining keystone + dormant python repos, via the
> proven off-mount `F0-venv-rehydrate` pattern. Result: **agent + ops + api all run; ingest had a
> real build bug (now fixed) + a config gap (carded).**

| Repo | Runtime result | Evidence |
|---|---|---|
| **liulian-api** | ✅ boots (run #2) | 19 routes, all web-consumed endpoints HTTP 200; `scripts/dev-api.sh` |
| **liulian-agent** | ✅ boots | `/health` + `/` HTTP 200; 5 routes incl. `POST /agent/chat` SSE; `scripts/dev-agent.sh` (`e9325ff`) |
| **liulian-ops** | ✅ CLI runs | `neoctl --help` → `deploy` / `doctor` (console-script name un-rebranded → card) |
| **liulian-ingest** | ◐ builds now, import blocked | packaging bug FIXED (`65a3916`: src→flat layout) → `uv pip install -e` works; `app=create_app()` at import eagerly loads the **missing** `crawler/config/sources.yaml` → card `F0-ingest-packaging` |

**Read:** of the 4 buildable python repos, **3 run** (api, agent, ops) and the 4th (ingest) went from
*un-installable* to *installable* this run — its remaining blocker is missing config **data**, not
code. All three serving keystones (api, agent, + the web from W0-01) now have a reproducible off-mount
dev launcher. F0's "confirm each repo builds/serves" is substantially complete. New cards:
`F0-ingest-packaging`, `neoctl-rebrand`, `ingest-gitignore`. Engine (`liulian-python`) untouched.

## F0 — CI / health audit (W0-03, 2026-06-28, run #3)

> Read-only audit of federation CI via `gh`. **CI exists on only 3/10 repos**; those 3 are green on
> `main`; **7 repos have none** — including `api` + `ingest` (which now build/run after run #2/#3).

| Repo | Workflows | Latest `main` status | Note |
|---|---|---|---|
| **liulian-web** | 5 | ✅ success (Code Scanning, 2026-06-22) | active; recent runs are mostly scheduled CodeQL |
| **liulian-agent** | 4 | ✅ success (Agent CI + CodeQL, 2026-06-12) | active |
| **liulian-mobile** | 2 | ✅ success on `main` (2026-05-15) | dormant; had iOS-snapshot failures on the dev branch |
| api · docs · design-system · dev-env · ops · ingest · ai-org-profile | **0** | — | **no CI** |

**Read:** CI coverage is the federation's biggest gap (7/10 repos uncovered). No red to fix — the 3
existing pipelines are green on `main`; the work is **absent coverage**. Now that `api`/`agent`
build+run and `ingest` installs, a minimal CI card **`W0-03-add-ci`** (lint `ruff` + import/build
smoke + the off-mount dev launchers) is high-leverage, prioritising `api` · `agent` · `ingest`.

## F1-prep — api→engine wiring assessment (2026-06-28, run #3)

> Grounded read of `liulian-api` + `liulian-python` to scope the matrix's #1 lever (flip the ◐ rows).
> **Correction to the run-#2 plan:** a "torch-free `/datasets` from manifests" first step is
> **low-value** — `liulian-python/manifests/` has only **one** YAML (`swissriver_v1.yaml`); the full
> dataset catalog lives in the `data_factory` **registry (code)**, which needs importing `liulian`
> (→ torch). So most api→engine wiring (datasets catalog, forecast inference, models) is **gated on
> the engine venv** (torch), not free.

**Already there (reusable):** `liulian_api/data/swiss_river.py:_resolve_data_dir()` already probes the
**sibling** `../liulian-python/dataset/swiss_river/` (+ `LIULIAN_SWISS_RIVER_DIR` env) and serves real
CSV — the proven pattern for the api reaching engine data without importing the package.
`dev-api.sh LIULIAN_API_WITH_ENGINE=1` installs the engine (editable `liulian-python`, pulls torch).

**Recommended first wiring target (revised):** not `/datasets`, but **`/models`** (enumerate the real
adapter registry) **or** a **predict-from-checkpoint** `/forecasts` path — both need the engine venv,
so pick one with a checkpoint already on disk to avoid a training run. Sequenced as F1 (`W0-05-api-engine`).

## Competitive context (web scan, 2026-06-24) — positioning, not features

Enterprise AI-BI (Tableau Next/Agent, Looker BI/Dashboard Agents, Domo, Power BI) and FP&A tools
(Cube, Energent.ai) are converging on "agentic analytics" — but they are general/finance, cloud-
SaaS, and put the agent in a **sidebar chat**. Open benchmarks ([ForecastBench](https://www.forecastbench.org/),
WeatherBench) prove the **public leaderboard + nightly-refresh** web pattern.

**LIULIAN's defensible differentiators** (the plan must protect these):
1. **TS/ST-native** — forecasting overlays + Q05–Q95 prediction intervals are first-class, not
   bolted on (vs general BI).
2. **Open-source + sovereign** — single-tenant, local-LLM-capable (vs cloud-SaaS lock-in).
3. **Fused agent (F1–F6)** — the agent speaks **at the canvas cell/panel**, with visible
   reasoning + reversible diffs, not a corner chat (the one thing the incumbents don't do).
4. **Vertical scientific-AI** — hydrology/energy/clinical for regulated sectors; swiss-river is
   the flagship dataset + the proven public-benchmark surface to emulate.
5. **Editorial-Swiss identity** — visually unmistakable (vs generic dashboard look).

## Phases (federation-scoped)

- **F0 · Assess + unblock** — fix the web dev path (W0-01); a per-repo CI/health sweep; confirm
  each repo builds/serves; token single-source. *(start here)*
- **F1 · Web flagship to spec** — drive `liulian-web/docs/roadmap` BACKLOG W1–W2 (forecast
  canvas to spec; data/visualize surfaces).
- **F2 · Agent fused-mode** — web W3 + the `liulian-agent` SSE contract it depends on.
- **F3 · Public & science surfaces** — web W4 (forecast outlook, station map, reports) +
  `liulian-api` endpoints they need.
- **F4 · Deploy & ops** — `liulian-ops`/`liulian-dev-env`: a reproducible deploy (container)
  for web + api + agent; status page; cost ledger.
- **F5 · Mobile + polish + i18n** — `liulian-mobile` parity; web W5; 4-lang docs.
- **F6 · Production go-live** — take the F4 container deploy to a real public environment:
  hosting + domain + TLS, secrets management, `liulian-api`/`liulian-agent` auth (Clerk or
  equiv.), a public status page, observability (logs/metrics/traces/uptime), a written
  go-live runbook. Steps touching real money / DNS / secrets are **human-gated cards** —
  the autopilot prepares the card, the user executes it.
- **F7 · Commercial-scale hardening** — what turns a deployed demo into a sellable, scalable
  product: multi-tenancy + RBAC + audit log; usage metering + billing; autoscaling (Helm/K8s);
  model-serving at scale (BentoML / Ray Serve over the read-only `liulian-python` engine);
  time-series DB scale (TimescaleDB); a security/compliance pass; SLA + backups/DR; onboarding
  + pricing + marketing site + legal (ToS / privacy / DPA). Maps to platform M3–M6; most cards
  here are **human-gated** (legal, payment, infra spend).

## Cross-cutting track · C — python→web capability coverage

> The guarantee behind "every `liulian-python` capability is reachable from the web."

`liulian-python` is **read-only** here, so full parity can't be *executed* on the engine — it is
**driven as a coverage matrix** and audited every run:
[`../coverage/capability-coverage.md`](../coverage/capability-coverage.md). One row per python
capability → the `liulian-api` endpoint that exposes it → the web surface that consumes it →
**status** (covered / partial / gap). Each run advances the matrix toward full coverage on the
web + api + agent side. A gap that needs a **python change** is logged as `INTERVENTION NEEDED`
with the exact requested change and **never executed on python** — it waits for the user. "Full
coverage" = every row whose api/web work is in-scope is green, with python-blocked rows
explicitly surfaced. This runs **across all phases**, not as a single phase.

## Day-1 selected work item

**W0-01 · Repair the local dev path so `pnpm dev` boots** (in `liulian-web`). It is the top of
the web backlog, gates all real-app deploy work, and is the highest-leverage first move.
Detail: `liulian-web/docs/roadmap/BACKLOG.md#phase-w0`. The NTFS filemode churn is already
fixed (core.fileMode=false on all repos, 2026-06-24).
