# LIULIAN — autopilot plan root

> The federation-level plan that the **autopilot daily driver** reads and advances once a day
> (≥30 min/run, fresh `claude -p` autorun). Scope = **全面设计+部署 liulian，除 `liulian-python` 外的所有功能**
> (web · api · agent · mobile · docs · design-system · dev-env · ops · ingest · ai-org-profile).
> Installed 2026-06-24 via the `autopilot` skill (claude-config).

## What the daily run reads (in order)

1. `_source/roadmap.md` — the federation master roadmap: per-repo state + phase plan.
2. `planning/long-term-plan.md` — the living plan + change log + **today's selected work item**.
3. `daily-runs/<latest>.md` — what the last run(s) did (read the last 3).
4. `time/estimates.md` — formal time estimates (PERT + agent-rounds + Monte-Carlo).
5. `playbook/playbook.md` — known problems → proven fixes (for self-healing).
6. The web sub-plan: `liulian-web/docs/roadmap/` (README · PROTOCOL · BACKLOG · LEDGER).

## The loop (per run)

`perceive (read above + git log) → reason (pick smallest valuable unit on the critical path) →
act (build/fix/refactor/design/docs; feature branch; small commits; review-gate) → reflect
(update planning/ + append daily-runs/<date>.md + update time/estimates.md) → finish (floor met,
committed, PR opened, summary emitted)`.

## Hard guardrails

- `liulian-python` is **READ-ONLY**. If a unit needs a Python change, log `INTERVENTION NEEDED`
  in the day's `daily-runs/` entry and proceed with parallel work — do not edit Python.
- Work on `feature` branches; open PRs; **do not auto-merge to `main`** (review-gated).
- Honor the design bans + tokens (see `liulian-web/docs/roadmap/README.md` §5 and the ADRs).
- This mount is NTFS — `git config core.fileMode false` is set on all repos; the real Next.js
  app needs the W0-01 dev-path fix before `app/**` deploy work.

## Manage the driver

- Status: `systemctl --user list-timers 'autopilot-*-liulian.timer'`
- Pause: `systemctl --user disable --now autopilot-daily-liulian.timer`
- Run once now (test): `bash ~/.claude/autopilot/bin/run.sh liulian`
- Config: `~/.claude/autopilot/liulian/config.yaml`
