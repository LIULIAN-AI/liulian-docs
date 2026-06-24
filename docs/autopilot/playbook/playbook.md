# LIULIAN autopilot — problem playbook

> Known problems → proven fixes, reused by the daily run + the watchdog (`watch.py`). Append a
> row whenever a new blocker is solved. The watchdog also writes machine entries to
> `~/.claude/autopilot/liulian/playbook.jsonl`.

| Signature | Context | Fix that worked |
|---|---|---|
| `pnpm dev` → `Cannot find module .../next/dist/bin/next` | NTFS mount; `node_modules/next` is a dead Windows junction | Card W0-01: run in devcontainer / relocate node_modules to ext4 / clean Linux reinstall. Not yet solved — first real W0-01 run. |
| git shows all tracked files modified (`100644→100755`) | NTFS reports every file executable | `git config core.fileMode false` (local, reversible). Applied to all 10 repos 2026-06-24. |
| `--resume` of a giant session times out | huge transcript replay > 240 s | autopilot uses a FRESH `claude -p` seeded from these plan docs, never `--resume`. |
