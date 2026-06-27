---
autopilot_doc: playbook
version: 0.3.1
created: 2026-06-24
updated: 2026-06-27
---
# LIULIAN autopilot — problem playbook

> Known problems → proven fixes, reused by the daily run + the watchdog (`watch.py`). Append a
> row whenever a new blocker is solved. The watchdog also writes machine entries to
> `~/.claude/autopilot/liulian/playbook.jsonl`.

| Signature | Context | Fix that worked |
|---|---|---|
| `pnpm dev` → `Cannot find module .../next/dist/bin/next` | NTFS/fuseblk mount; `node_modules/next` is a dead Windows reparse-tag junction (cross-OS install) | **SOLVED 2026-06-27 (W0-01).** `rm -rf node_modules`, then `pnpm install --frozen-lockfile --config.node-linker=hoisted --config.package-import-method=copy --store-dir ~/.cache/<repo>/pnpm-store`. Hoisted = flat node_modules, no symlinks → immune to dead junctions; copy = safe across the ext4-store→NTFS hop. Run `next dev` with `WATCHPACK_POLLING=true` (inotify unreliable on fuseblk). Codified in `liulian-web/scripts/dev-linux.sh` (idempotent). Verified `/forecast`+`/` → HTTP 200. NB: a pre-created `node_modules` **symlink** to ext4 fails — pnpm `mkdir node_modules` → `ENOTDIR`; install on the mount directly instead. |
| `stamp.py check` flags `long-term-plan.md` / `estimates.md` as `no-date-in-name` | stamp.py `_ROLLING` whitelist only knows `plan.md`/`playbook.md`/`changelog.md`/`README.md`/`index.md`, not our chosen filenames | Expected false-positive: both ARE rolling docs (stable name by design, heavily linked). Keep the frontmatter stamp; do **not** date their filenames. This run's point-in-time estimate is the separate dated `time/estimate-<date>.md`. (Future option: rename to `plan.md`, but inbound links make that costlier than the cosmetic flag.) |
| git shows all tracked files modified (`100644→100755`) | NTFS reports every file executable | `git config core.fileMode false` (local, reversible). Applied to all 10 repos 2026-06-24. |
| `--resume` of a giant session times out | huge transcript replay > 240 s | autopilot uses a FRESH `claude -p` seeded from these plan docs, never `--resume`. |
| New Playwright spec added to a shared `testDir` silently breaks `playwright test` | the default config has `testDir: './e2e'` with no `testMatch`, so ANY `e2e/*.spec.ts` is auto-discovered — a visual-regression spec with its own snapshot path then fails on "missing snapshots" under the main config | Give the special suite its own config AND add `testIgnore: ['**/<spec>.spec.ts']` to the main config. Verify with `playwright test --list`. (W0-02, found by second-pass review 2026-06-27.) |
| Playwright visual baselines fail on another machine | font anti-aliasing differs per OS; a flat `snapshotPathTemplate` compares cross-platform | platform-scope the template: `snapshotPathTemplate: 'verify/baseline/{platform}/{arg}{ext}'`, re-baseline per platform. Also note CDN-font pages over `file://` are network-dependent (self-host fonts to remove it). |
| `.venv/bin/python` → `unsupported reparse tag 0xa000000c`; `uvicorn`/`python` "No such file or directory" despite a present `.venv` | NTFS/fuseblk mount; a uv/virtualenv created on another OS leaves the interpreter symlink as a dead Windows reparse junction — **same class as the W0-01 `node_modules` issue**, but for Python venvs | **Found 2026-06-27 (run #2): `api` + `agent` both dead.** Never trust a present `.venv` on this mount — `readlink .venv/bin/python`; a reparse-tag target = dead. Rebuild off-mount: `uv venv --python 3.12 ~/.cache/<repo>/venv` then `UV_PROJECT_ENVIRONMENT=~/.cache/<repo>/venv uv sync` (or `uv pip install -e .`). For `liulian-api`, its `liulian @ git+…` dep pulls torch — point it at the local editable `liulian-python` to avoid a heavy GitHub clone. Card: `F0-venv-rehydrate`. **PROVEN 2026-06-27 (api):** `uv venv --python 3.12 ~/.cache/liulian-api/venv` + `uv pip install` the api deps **minus** `liulian@git` (api doesn't import it) → `liulian-api` boots, 19 paths, all web-consumed routes HTTP 200. `agent` still pending. |
