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
| — | (first real run will populate this) | | | | | |
