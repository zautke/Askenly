# Askenly mobile MCP planning package

Research date: **2026-11-02**. Documentation only; implementation and physical-device verification have not run.

## Read first

- [Implementation plan](../../superpowers/plans/2026-11-02-mobile-mcp-integration.md)
- [Architecture and design](../../superpowers/specs/2026-11-02-mobile-mcp-design.md)
- [Repository and primary-source context](00-research-context.md)

## Four Luna/high research transcripts

| Report | Focus | Main result |
| --- | --- | --- |
| [01: Existing iOS AI implementations](01-ios-ai-implementations.md) | Actual app code, source revisions, licenses, reuse candidates | ETOS is the strongest lifecycle reference; CopilotChat is readable but protocol-stale; desktop/backend implementations are not direct mobile clients |
| [02: MCP implementation patterns](02-ios-mcp-patterns.md) | Official SDK/protocol alignment, candidate PR, schema/tool loops | Official protocol `2026-07-28` is newer than the released Swift SDK's support; conformance must precede adoption |
| [03: iOS internal architecture](03-ios-internal-architecture.md) | Sandbox, networking, scenes, background, native OAuth, LAN and memory | Direct remote HTTP, native authentication and explicit lifecycle ownership; local MLX and MCP must coexist on device |
| [04: Swift and Apple frameworks](04-swift64-apple-frameworks.md) | Released Swift/Xcode, availability and framework boundaries | Swift 6.4.2/Xcode 27.2 verified; package tools 6.4 confirmed; newer model APIs are individually availability-gated |

The tool limit allowed three researchers concurrently alongside the parent; the fourth ran as soon as a slot freed. Logs record real queries, sources, source/code qualifications, failed lookups, conclusions and limits. They are research audit trails, not claims of runtime verification. Corrections preserve original query history.

[Separate builder check](05-builder-check.md) found one material invocation-identity gap. The design/plan now preserve provider call IDs within their scope and correlate durable results with canonical UUIDs.

## Knowledge-base publication

The initial November 2 publication attempt failed with connector errors and HTTP 503. On November 28, all eight entries were created in canonical `master-kb` and read back. Every stored note body matches its current local Markdown source exactly, including the refreshed implementation plan. The previously recorded deferred-file paths are retained as provenance; those staged files were absent during reconciliation, and no alternate knowledge base was used.

The [publication manifest](publication-manifest.json) records each local source, canonical destination, current SHA-256 and verified publication status. The research hub and session record are in the [November 28 KB hub](memory://master-kb/projects/askenly/research/2026-11-28-mobile-mcp/index) and [session transcript](memory://master-kb/projects/askenly/research/2026-11-28-mobile-mcp/session-transcript). The refreshed plan body SHA-256 is `ec7f888250a5091306ba5f2b74a7b0752f4d584f458bc3a3d37c46a9ef62bfb5`.

## Validation and limits

Document link/path checks, manifest hashes, staged-body parity, scoped diff and whitespace checks ran before commit. Builds, protocol conformance, model inference and device tests were not run for this planning change. Those gates are defined in the plan. Previous pre-merge fixes remain separate worktrees and are not reported as completed by this research.

No process, server, browser tab or simulator was started for this planning task. Research agents completed; no agent is left running.
