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
