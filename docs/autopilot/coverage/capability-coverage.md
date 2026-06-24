# python → web capability coverage matrix (track C)

> The artifact behind guarantee #1: **every `liulian-python` capability is reachable from the
> web.** One row per engine capability → the `liulian-api` endpoint that exposes it → the web
> surface that consumes it → status. The daily autopilot run keeps this current; it is the
> definition-of-done for "full coverage".
>
> `liulian-python` is **read-only**. A row that needs an engine change is marked `⛔ needs-py`
> and logged as `INTERVENTION NEEDED` with the exact change — **never executed on python**.

## Status legend

- `✅ covered` — endpoint exists **and** a web surface consumes it (both verified this/last run).
- `◐ partial` — one side exists (api or web), not both, **or** stubbed / mocked.
- `✗ gap` — neither side built yet (api/web work in scope → schedule it).
- `⛔ needs-py` — blocked on a `liulian-python` change → `INTERVENTION NEEDED`, hand to user.
- `? to-verify` — seed row, not yet checked against the live code (first-run audit).

> Seed rows below are `? to-verify` **on purpose** — they are a *hypothesis* of the engine
> surface, not a verified claim. The **C-bootstrap** run replaces every `?` with a checked status
> by reading the real `liulian-python` capabilities + `liulian-api` routes. Do not cite a seed row
> as "covered" until it has been audited.

## Matrix (seed — audit at C-bootstrap)

| # | python capability (read-only engine) | liulian-api endpoint | web surface | status |
|---|---|---|---|---|
| 1 | Forecast inference (LSTM / PatchTST / DLinear adapters) | `POST /forecast` (to verify) | `/forecast` canvas | ? to-verify |
| 2 | Prediction intervals (Q05–Q95 quantiles) | part of `/forecast` payload | interval bands on chart | ? to-verify |
| 3 | Entity-identifier modes (onehot / embedding / per-entity / multi-channel) | model-config param | model / config panel | ? to-verify |
| 4 | Conformal calibration (coverage-controlled intervals) | `?` | outlook / reliability view | ? to-verify |
| 5 | Datasets via manifests (e.g. swiss-river-1990) | `GET /datasets`, `GET /datasets/{id}` | Data import / schema editor | ? to-verify |
| 6 | Task definitions (metrics / loss / batch-prep) | `?` | task picker | ? to-verify |
| 7 | HPO (Ray Tune + grid fallback, `search_spaces.yaml`) | `?` | tuning panel (likely M3+) | ? to-verify |
| 8 | Experiment state machine (INIT→TRAIN→EVAL→INFER→COMPLETED) | `GET /experiments/{id}` | run status / history | ? to-verify |
| 9 | Metrics / eval results | `GET /metrics` | results table | ? to-verify |
| 10 | Visualization specs (`LiulianChartSpec`) | served as spec JSON | ChartPicker / Easel | ? to-verify |

> This is a seed of representative capabilities, **not** an exhaustive list. C-bootstrap derives
> the full row set from the actual `liulian-python` public surface; missing capabilities get added
> as new rows, not silently dropped.

## INTERVENTION log (engine-blocked rows)

> Rows that turned out to need a `liulian-python` change. Each is a request to the user, never an
> autopilot edit to the engine. Empty until the first audit finds one.

| Date | Capability | Why web/api can't reach it without a py change | Exact requested change |
|---|---|---|---|
| — | (first audit will populate) | | |
