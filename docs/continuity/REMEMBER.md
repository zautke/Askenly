# Remember

## 2026-11-29 — Mobile MCP planning

- Canonical KB destination: `master-kb/projects/askenly/research/2026-11-28-mobile-mcp`. Five notes were published; readback matched all eight source documents from `docs/research/2026-11-02-mcp/` and the refreshed plan package.
- Reconciliation is in commit `311e49c`. Local publication hashes/status are tracked by `docs/research/2026-11-02-mcp/publication-manifest.json`.
- Adagio's native DocMunch index is `local/askenly-mobile-mcp-2026-11-28` (five files, 47 embeddings), sourced from `~/.doc-index/sources/askenly-mobile-mcp-2026-11-28`.
- Index creation/readback does not establish that the current launcher is healthy or that retrieval succeeds. Record live evidence separately.
- 2026-11-29 follow-up: `/Users/derp/.doc-index/query-tools/askenly-mobile-mcp/askenly_semantic_query.py --proof` exited 0; 47/47 embedded and zero stale. `Answered decision UI` ranked first in both unfiltered top-five and scoped results using canonical KB and core tools. The connector requires provider environment; a bare connector exit of 0 does not establish retrieval or launcher health.
- Two prerequisite package/build/cancellation/persistence PRs must be reviewed and integrated before implementation branches from `development`.
- Current release protocol was consulted before this documentation commit; no version, merge, tag, or publication operation is part of this continuity refresh.
