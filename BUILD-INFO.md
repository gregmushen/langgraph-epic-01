# Release: epic-01 "Make research reports survive production"

- Built: 2026-12-03 from `langgraph-interview-kit/real-repo/epic-01-production-hardening/` with `build.sh`.
- Upstream LangGraph.js commit: `f6a6d26b7e69003c4fa052f3cd3319f3e72f0f8f` (fresh one-commit snapshot, pending changesets removed).
- `candidate.zip`: give this, and only this, to the candidate.
- `manager.zip`: private. Contains `MANAGER.md` (start here), `check.mjs` (14 private checks), `grade.sh`, the ticket and the original service.
- Checksums: `SHA256SUMS`.
- Calibration: see `checkpoints/2026-12-03-02-outage-door/README.md`.

Grade a submission:

```sh
unzip manager.zip && cd manager
bash grade.sh /path/to/langgraphjs.patch /path/to/research-service.patch
```
