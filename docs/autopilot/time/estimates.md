---
autopilot_doc: time
version: 0.2.1
created: 2026-06-24
updated: 2026-06-27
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

### Calibration coefficients (actual/estimate, by category)

| Category | Coefficient | n | Apply |
|---|---|---|---|
| `dev-env-fix` | **2.0** | 1 | ×2 seed estimates for tooling/dev-env repair cards until n≥3 narrows it |
| `scaffold-test` | **1.19** | 1 | ~×1.2 for test/harness scaffolding cards until n≥3 narrows it |
