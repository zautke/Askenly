# Plans

## Mobile MCP integration

**Status:** Research and design are current through 2026-11-28. Documentation is published; SDK conformance, app implementation, and physical-device verification remain pending. The implementation plan is [here](../superpowers/plans/2026-11-02-mobile-mcp-integration.md), with architecture in the [design](../superpowers/specs/2026-11-02-mobile-mcp-design.md).

### Completed planning evidence

- Five notes were published to `master-kb/projects/askenly/research/2026-11-28-mobile-mcp`; readback matched all eight November 2 source documents. See the [publication manifest](../research/2026-11-02-mcp/publication-manifest.json), [research hub](memory://master-kb/projects/askenly/research/2026-11-28-mobile-mcp/index), and [session transcript](memory://master-kb/projects/askenly/research/2026-11-28-mobile-mcp/session-transcript).
- Reconciled research package is recorded at commit `311e49c` (`docs(mcp): reconcile canonical research publication`).
- Native DocMunch index on adagio: `local/askenly-mobile-mcp-2026-11-28`, five files and 47 embeddings; source directory `~/.doc-index/sources/askenly-mobile-mcp-2026-11-28`.
- Live retrieval proof passed on 2026-11-29: `/Users/derp/.doc-index/query-tools/askenly-mobile-mcp/askenly_semantic_query.py --proof` exited 0, with 47/47 embedded and zero stale. `Answered decision UI` ranked first in both the unfiltered top five and the scoped result, using canonical KB and core tools.
- Launcher evidence is narrower: provider environment is required; the bare connector exited 0. Do not treat that bare exit as an additional retrieval proof. No app build or device tests ran.

### Remaining plan

1. Complete and review the two prerequisite package/build/cancellation/persistence PRs; integrate their reviewed result into `development` before feature branching.
2. Pin an official Swift SDK revision only after modern and legacy protocol conformance, mobile package resolution, license review, and focused adapter tests pass.
3. Implement reusable MCP types, connection/catalog, authorization and approval, provider round trips, and importable views in BraisenlyAI; keep Askenly as thin composition.
4. Verify on physical iPhone and iPad, complete provider loops and accessibility checks, and record the required test metrics and KB run ledger.

### Fixed constraints

- iPhone/iPad clients use remote Streamable HTTP. No mobile stdio launcher, helper daemon, local shell, or loopback OAuth server.
- Preserve the reusable package's iOS 17/macOS 14 floors; gate newer APIs by availability.
- The `2026-07-28` MCP protocol target and real legacy compatibility are conformance-gated. Do not infer support from a version header or an unmerged SDK pull request.
- Keep local MLX inference available alongside remote tools. Preserve invocation/result identity, user approval, cancellation, and uncertain mutation outcomes.
