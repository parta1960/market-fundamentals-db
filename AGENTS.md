# Market fundamentals pipeline — project memory
- Read this file, [DECISIONS.md](DECISIONS.md) and [STATE.md](STATE.md) at session start and after compaction. Review decisions before major changes.
- Keep one set at the repo root. CLAUDE.md contains only `@AGENTS.md`. No tool suffixes, active Drive copies, keys or personal data.
- In the same commit as a decision or rejection, add one dated, numbered bullet with the reason. Mark replaced decisions “superseded” and link the successor. Never delete entries.
- Follow approved decisions until the owner explicitly overrides them. Separate proposals from approvals. Check the latest branch before writing.
- Update STATE.md on each release, blocker or failure. Use at most 10 lines for live version, last confirmed working version, blockers and the next two or three steps.
- Live target — Scheduled GitHub Actions job. No app URL.
- Check — `python -m py_compile etl/daily_update.py etl/full_backfill.py` and review the latest Daily update run.
- Verify live state before major changes or completion claims. Record any verification gaps. Do not release as part of a documentation update.
