# Mobile MCP Integration Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Connect Askenly on physical iPhone and iPad to remote Model Context Protocol (MCP) tool servers through reusable components imported from BraisenlyAI.

**Architecture:** Import the official Swift MCP SDK behind a BraisenlyAI adapter. Share a server/tool catalog and approval/execution boundary across provider-specific model adapters, preserving complete invocation/result history. Askenly supplies application configuration, native authentication presentation, and scene ownership.

**Tech Stack:** Swift, Swift Package Manager, Foundation URLSession Streamable HTTP, AuthenticationServices, Keychain, Observation/SwiftUI, Swift Testing, and the existing MLX/provider clients. Exact SDK/toolchain pins are conformance-gated in Task 1; a search result or open pull request is not a release guarantee.

**Spec:** [Mobile MCP design](../specs/2026-11-02-mobile-mcp-design.md).

**Status:** Research refreshed November 28, 2026; design and plan re-verified against the exact checkouts and refreshed SOTA on November 29, 2026. The [research hub and session transcript](memory://master-kb/projects/askenly/research/2026-11-28-mobile-mcp/index) record sources, decisions and live acceptance criteria, plus the 2026-11-29 SOTA-delta note. Product implementation and device verification are pending. Planning docs ride draft [PR #2](https://github.com/zautke/Askenly/pull/2) (`docs/mcp-integration-plan` → `development`).

**Verified checkout state (2026-11-29):**
- BraisenlySwiftUI `development` @ `a2f15d7` (0.4.0) **already contains** the AI chat sources and the LFM3 wiring — `fix/lfm3-inference-corrections` tip `8570eb1` is an ancestor of `development`. The inference/cancellation/persistence *repair* is still **uncommitted** in the `/Volumes/MACDEV/BraisenlySwiftUI-fix-lfm3` worktree (9 modified files incl. `Package.swift`, `AIChatSession.swift`, `AIConversationStore.swift`, `AIOnDeviceMLXChatClient.swift`, tests) with **no fix PR**.
- Askenly `development` @ `cc35eb8` has no app code; the app lives on `add-askenly-project` @ `2090a56` behind open [PR #1](https://github.com/zautke/Askenly/pull/1) (base `main` — must be retargeted to `development`). The `/Volumes/MACDEV/Askenly-fix-build` worktree holds the same tip with staged bundle deletions to inspect individually.

**Verified toolchain:** Swift 6.4.2 on the working machine (upstream released [6.4.3](https://forums.swift.org/t/announcing-swift-6-4-3/90941) 2026-11-20 — recheck before pinning), Xcode 27.2. The library fix-worktree manifest declares Swift tools 6.4; reusable platform floors remain iOS 17/macOS 14, independently of Askenly's iOS 27 target. See [report 04](../../research/2026-11-02-mcp/04-swift64-apple-frameworks.md) for availability and evidence.

## Verified one-turn trace (2026-11-29, exact checkouts)

One actual user turn, with symbols, callers and lines (library checkout `/Volumes/MACDEV/BraisenlySwiftUI-fix-lfm3`, app checkout `/Volumes/MACDEV/Askenly-fix-build`):

1. **Composition.** `AskenlyApp` creates `@State workspaceController = AIChatWorkspaceController()` → `ContentView(controller:)` → `AIChatWorkspaceView(controller:)`. `AIChatWorkspaceController.init` (AIChatWorkspaceController.swift:34) loads `AIInferenceConfiguration` from UserDefaults (`com.zautke.Askenly.inferenceConfig`) and conversations from `AIConversationStore.loadConversations()`, then constructs `AIMultiProviderChatClient(configurationProvider:)` (a live-config closure) and `AIChatSession`, wiring `onConversationUpdated` → `schedulePersistence()`.
2. **Send.** `AIChatSession.send()` (AIChatSession.swift:76) trims the draft, appends the user `AIMessage`, sets `isResponding`, calls `startResponse()` (:117) which spawns `Task { receiveResponse(id:) }`.
3. **Request build.** `receiveResponse(id:)` (:129) appends a streaming assistant message and builds `AIChatRequest(messages:modelID:systemPrompt:temperature:)` — **no tool snapshot exists in the request**. The turn snapshot must enter here (or at construction, see Task 5).
4. **Provider selection.** `AIMultiProviderChatClient.streamResponse` (AIMultiProviderChatClient.swift:14) reads `configurationProvider()`, switches on the active profile, and constructs per call: MLX → `AIOnDeviceMLXChatClient(modelIdentifier:)` (:20 — its `toolSpecifications`/`toolHandler` parameters are **never passed**), Foundation Models → `AIFoundationModelsChatClient(fallbackClient:)`, OpenAI-compatible, Anthropic.
5. **Generation.** The provider client returns `AsyncThrowingStream<AIChatResponseEvent>`; `AIChatSession.apply(_:to:)` (:172) appends text deltas, upserts `AIToolCall` summaries into `AIMessage.toolCalls` by id, and `finished` sets `.complete`. Tool handling today exists **only** in `AIOnDeviceMLXChatClient.streamResponse` (:166): `MLXLMCommon.ChatSession(tools:toolDispatch:)` → `executeTool(name:arguments:emit:)` → injected `toolHandler: (String, Data) async throws -> String`, with the result round-tripping inside the chat session. Loader progress and token telemetry are surfaced as pseudo-`AIToolCall`s (`huggingface_mlx_loader`, `mlx_metal_telemetry`) — the plan must keep them out of the MCP approval path.
6. **Persistence + resumption.** `onConversationUpdated` → `AIChatWorkspaceController.schedulePersistence()` → `AIConversationWriter.save` actor → `AIConversationStore.saveConversations` (whole-array JSON). Relaunch re-enters at `AIChatWorkspaceController.init`. `AIMessage.toolCalls` persists only id/name/summary/state — **arguments and results are not persisted**; canonical execution records are created by Task 2.

Where tools enter: turn snapshot at step 3, executor injection at step 4 (construction site), approval + dispatch inside the injected handler at step 5, canonical records before `finished` at step 5, and `AIMessage` additive decoding at step 6. Existing text-only callers keep working: every new parameter defaults (empty snapshot, nil executor), and `AIChatRequest`/`AIMessage` gains only optional fields with legacy-safe decoding.

## Assignments and acceptance order

Named roster (Luna agents run at `xhigh`; Terra is the iOS/native specialist). The coordinator owns cross-repository integration, dependency decisions and release evidence; at most three workers active besides the coordinator.

| Worker | Assignment | Bounded deliverable | Depends on | Review owner |
| --- | --- | --- | --- | --- |
| Coordinator (me) | Integration, roster, dependency decisions, release evidence | Merged reviewed PRs, run ledger, this plan | — | User |
| Luna `prereq_current` | WP-0: land the uncommitted library repair as a fix PR; retarget Askenly PR #1 to `development` | Two reviewed prerequisite PRs merged into `development` | — | Coordinator |
| Luna `wire_current` | WP-1 + WP-3: protocol dependency proof, then connection/catalog/registration lifecycle | Conformance-run SDK pin + `AIMCPConnection`/`AIMCPToolCatalog`/`AIMCPServerStore` with tests | WP-0 | Coordinator |
| Luna `registry_current` | WP-2: canonical tool types + registration/authorization state research (CIMD, PKCE, native flows) | `AITool*` contracts with history tests; registration research note under the kb research parent | WP-0 | Coordinator |
| Luna `loop_current` | WP-4 + WP-5: executor/approval boundary, then per-provider tool loops | `AIToolExecutor` tests + four adapter round-trip suites | WP-2, WP-3 | Coordinator |
| Terra `terra_native` | WP-6 + WP-7: registration/approval views, thin app composition, then physical-device evidence | Importable views + device evidence pack (screenshots, logs, metrics) | WP-4, WP-5 | Coordinator |

Order: WP-0 first (both repos reviewed and merged). WP-1 and WP-2 run in parallel next. WP-3 → WP-4/WP-5 → WP-6 → WP-7. Each worker gets a scoped handoff, the five base tools, a deadline, and a checkable deliverable; the coordinator monitors liveness and recovers or finishes stalled work inline.

On the same physical iOS 27 device compare direct MLX with `MLXLanguageModel` using the same model, quantization, prompts and tool schemas. Measure call fidelity, latency, memory, cancellation and restoration. Check LFM3 repairs against [MLX Swift LM 3.33.0](https://github.com/ml-explore/mlx-swift-lm/releases/tag/3.33.0) (recheck for newer releases before pinning). Test the direct path in an iOS 17 library consumer.

Run the [sequential live protocol](memory://master-kb/projects/askenly/research/2026-11-28-mobile-mcp/live-mcp-test-protocol) in order: first contact, native sign-in, revision selection, paginated catalog, approved KB lookup, streaming and input continuation, interruption and restoration, then all supported provider loops. Modern HTTP uses per-request metadata. Legacy uses `initialize` and `notifications/initialized`. Both call `tools/call`. Run independent client conformance for each dated revision. Record expected negative outcomes, physical evidence and metrics.

## Global constraints

- iPad/iPhone first; remote Streamable HTTP endpoints are mandatory. No local stdio server launcher, helper daemon, mobile shell or loopback OAuth listener.
- Target official MCP `2026-07-28`, the latest revision verified 2026-11-29 (spec check date). Show actual legacy compatibility explicitly; never simulate modern support with a header override.
- Public reusable code and views live in the existing `BraisenlyAI` product (`Sources/AI` inside sibling BraisenlySwiftUI package). Keep `BraisenlySwiftUI` presentation primitives provider/protocol independent.
- Preserve local MLX/LFM3 inference alongside remote MCP tools; the MCP network connection does not require cloud model inference. Never download model weights to largo.
- Preserve package floors iOS 17/macOS 14 unless a reviewed requirement proves a change necessary. Askenly currently declares iOS 27; do not conflate its app floor with the reusable package floor. Compile newer APIs behind explicit availability checks.
- Every endpoint, policy limit, timeout and feature setting has one configuration source. Organization-managed URLs come from `.env`-derived build configuration; editable server profiles use one persisted app configuration document. No duplicated host defaults.
- Access adagio services as `adagio.local`; any test service hosted there binds `0.0.0.0` with its unique configured port. No hardcoded address literals or local substitute services.
- Complete prerequisite pre-merge repairs and integrate by reviewed PR before branching implementation from `development`. Existing fix-worktree edits are not assumed merged or verified.
- Use `gh` for GitHub operations and Codemunch for indexed code navigation. All source copying needs a pinned origin and preserved applicable notices. Do not copy GPL/AGPL app code into the package without an explicit compatible licensing decision.
- Main promotion is separate. Merges to `development` receive a MINOR bump and PATCH reset, exactly three release numbers, and a `CHANGELOG.md` entry; existing review/live/ledger gates still apply.

## Review focus

1. Modern/legacy detection must not downgrade on an OAuth failure, timeout or malformed event (Task 1).
2. A disconnected write may already have succeeded remotely; a retry must not execute it twice automatically (Tasks 3 and 5).
3. Two servers can expose the same tool name; call IDs and routing must remain correct across catalog changes and model switches (Tasks 2 and 5).
4. Backgrounding one iPad scene must not cancel another scene's run or misdirect an approval/auth callback (Tasks 4 and 6).
5. Unsupported schemas or multimodal results must retain data and surface capability limits, rather than silently changing tool semantics (Tasks 2 and 5).

## Source reuse decisions

Evaluate [upstream PR #372](https://github.com/modelcontextprotocol/swift-sdk/pull/372) first. Verified 2026-11-29: open, non-draft, "MCP Swift SDK 1.0.0", head `ee0c4264741c0870929318641a13a4c3ba377b86` (the branch moved after the 2026-11-28 pin `d3ddb6bc`; recheck the head at execution). Upstream reports passing both eras. Independently run the client harness, verify mobile package resolution, license and schema-validation coverage. Use released `0.12.1` (still the latest tag as of 2026-11-29, published 2026-05-07) as the legacy control and #314 (`aa545cb`, open) for regression isolation.

Use ETOS LLM Studio as a lifecycle/approval architecture reference; its GPL code is not selected for import. CopilotChat's MIT model-loop pattern is worth testing conceptually, but its custom `2025-03-26` client is not the transport base. Ayna's inspected MCP implementation is macOS-only; OpenClient's documented MCP execution is backend-mediated. See complete candidate/source/license qualifications in the research logs.

Official SDK licensing is transitioning: new code is Apache-2.0, prior unconsented contributions retain MIT, and non-spec documentation is CC-BY-4.0. Capture the exact chosen revision's LICENSE/NOTICE and retain applicable notices; GitHub's `Other` label is not the license text.

## Task 0: Land prerequisites before feature work

**Owner:** Luna `prereq_current`. **Files:** library fix worktree (`/Volumes/MACDEV/BraisenlySwiftUI-fix-lfm3`, branch `fix/lfm3-inference-corrections`, 9 dirty files); Askenly PR #1 (branch `add-askenly-project`, base `main`).

**Consumes:** Nothing. **Produces:** Both repositories on a reviewed, clean `development` that feature branches can start from.

- [ ] Run the library suite against the dirty repair state: `swift test` in `/Volumes/MACDEV/BraisenlySwiftUI-fix-lfm3`. Record pass/fail per file: `Package.swift`, `AIChatSession.swift`, `AIChatWorkspaceController.swift`, `AIConversationStore.swift`, `AILFM3MLXModel.swift`, `AIOnDeviceMLXChatClient.swift`, `AIChatWorkspaceView.swift`, `BraisenlyDocumentCanvas.swift`, `BraisenlyAITests.swift`.
- [ ] Commit the repair as one or more conventional commits (`fix(ai): …`) on `fix/lfm3-inference-corrections`, push, and open the fix PR into `development`. Review, address findings, merge with the prescribed MINOR version bump + `CHANGELOG.md` entry.
- [ ] Inspect Askenly fix-build staged bundle deletions (`mlx-swift_Cmlx.bundle`, `swift-transformers_Hub` configs) individually: either restore them in a commit explaining why, or commit their removal with build evidence that inference still resolves bundles correctly on device floor.
- [ ] Retarget Askenly PR #1 base `main` → `development` (`gh pr edit 1 --repo zautke/Askenly --base development`). Verify package resolution from a clean clone: `swift package resolve` / Xcode build of the app target.
- [ ] Merge PR #1 into `development` after review. Only then branch `feat/mcp-*` work in both repos from their reviewed `development` tips.

## Task 1: Select and prove the protocol dependency

**Files:** Modify sibling `Package.swift` and `Package.resolved`; create `Tests/BraisenlyAITests/MCPProtocolCompatibilityTests.swift`; create `docs/protocols/MCP_COMPATIBILITY.md` in the library.

**Consumes:** Official revision, SDK release metadata, source and license at execution time.
**Produces:** A fetchable, exact reviewed SDK revision and a passing mobile-client compatibility matrix. No production callers depend on guessed candidate APIs.

- [ ] Recheck official `specification/latest`, `gh api repos/modelcontextprotocol/swift-sdk/releases/latest`, current `Versioning.swift`, and PR #372 merge/review status. Record publication and access dates separately. Verified 2026-11-29: PR #372 has 1 APPROVED review; all conformance numbers remain author-reported until independently run. Note the merged PR #398 (Foundation Models bridge on `rel/1.0.0`) and merged PR #378 (platform floor → **iOS 18/macOS 15**) — see the floor bullet below.
- [ ] **Resolve the platform-floor conflict before pinning.** The 1.0.0 candidate (#378) declares iOS 18/macOS 15 while the reusable library floor is iOS 17/macOS 14. Choose and record exactly one: (a) keep 0.12.1 as the iOS 17-compatible dependency and gate modern-revision support behind `@available(iOS 18, *)`; (b) raise the library floor with a reviewed requirement; or (c) fork-shim. Verify the pinned head's actual `Package.swift` floors first — do not assume the PR description.
- [ ] Write failing wire fixtures for modern `server/discover`, required request metadata/headers, JSON versus incremental SSE, `resultType`, structured outputs, pagination/cache fields, `subscriptions/listen`, multi-round-trip user input, and unsupported-version selection. Include the post-tag spec correction (#3185, merged 2026-11-06, text live on the published page): invalid tool arguments surface as tool execution errors with `isError: true`, not JSON-RPC `-32602`.
- [ ] Add legacy remote fixtures, including authorization failures that must not trigger downgrade and modern errors that must not trigger legacy initialization.
- [ ] Inspect candidate code for every fixture. Prefer a released official revision; otherwise propose the exact reviewed patch/fork provenance before production adoption. Missing modern semantics must be implemented and tested in the dependency boundary; never rename an older revision to claim compliance.
- [ ] Run the official client conformance harness plus `swift test --filter MCPProtocolCompatibilityTests`. Record exact commands, SDK/server SHAs and exclusions. The `--requirements <rev>` mode exists only on the conformance **alpha** line (verified 2026-11-29: stable `latest` is 0.1.16 without it; alpha is 0.2.0-alpha.12 with `requirements/2025-11-25.yaml` + `2026-07-28.yaml`), so pin `@modelcontextprotocol/conformance@0.2.0-alpha.12` for requirements-based runs and record the pin. Expected: all declared supported contracts pass; no unsupported capabilities advertised.
- [ ] Compile the imported product for iOS and the package floor, including Swift concurrency checks. Resolve shared transitive dependencies with the existing MLX graph; do not force mismatched dependency versions.
- [ ] Commit and push the dependency/conformance slice. Stop production integration if the newest required protocol cannot pass; preserve the finding and patch plan rather than quietly releasing older semantics.

## Task 2: Define lossless tools and durable history

**Create:** `Sources/AI/Tools/AIToolDefinition.swift`, `AIToolInvocation.swift`, `AIToolResult.swift`, `AIContentBlock.swift`.
**Modify:** `Sources/AI/Models/AIMessage.swift`, `AIChatRequest.swift`, `AIToolCall.swift`, `AIChatResponseEvent.swift`, and the conversation decoding tests.
**Tests:** `Tests/BraisenlyAITests/AIToolHistoryTests.swift`.

**Produces proposed package contracts:**

- `AIToolID(serverID: UUID, name: String)` is the canonical identity.
- `AIToolDefinition` carries that identity, display metadata, original `inputSchema: Data`, optional `outputSchema: Data`, and annotations retained as untrusted metadata.
- `AIToolInvocation` carries canonical `id: UUID`, `conversationID: UUID`, `runID: UUID`, `turnID: UUID`, `providerID: String`, original `providerCallID: String`, tool identity and `arguments: Data` (validated JSON object). Provider IDs are scoped by conversation/run/turn/provider, never used alone as persistent identity. The provider adapter maps that full scope to the canonical ID before dispatch.
- `AIToolResult` carries canonical `invocationID: UUID`, `content: [AIContentBlock]`, optional `structuredContent: Data` (any valid JSON), and a typed outcome. `AIContentBlock` preserves text, image, audio, embedded resource and resource-link representations and necessary metadata; unsupported future blocks retain raw JSON for display/export.
- `AIToolCall` remains the UI lifecycle summary, correlated to the execution record. It is not a replacement for structured history.

- [ ] Write fixtures that round-trip nested/nullable/array schemas and structured JSON scalars, multimodal/resource output, repeated provider string IDs across conversations/turns and two same-named tools on different servers. Assert results map only to the matching canonical invocation UUID and never overwrite another run's history.
- [ ] Implement the contracts and extend message/request/event storage additively. Old conversation JSON without new fields decodes with empty optional history; malformed history is preserved under the existing recovery policy.
- [ ] Implement stable reversible provider aliases with explicit collision rejection and original-name mapping; tests reject ambiguous concatenation.
- [ ] Test changing model adapters preserves the canonical tool/result linkage. No display-summary parsing may reconstruct arguments or results.
- [ ] Run `swift test --filter AIToolHistoryTests`; commit and push after expected passes.

## Task 3: Implement registration lifecycle, remote connections and catalog

**Create:** `Sources/AI/MCP/AIMCPServerProfile.swift` (profile + add/validate/edit/enable/disable/reconnect/remove state machine), `AIMCPServerStore.swift`, `AIMCPConnection.swift`, `AIMCPToolCatalog.swift`.
**Tests:** `Tests/BraisenlyAITests/AIMCPServerStoreTests.swift`, `AIMCPConnectionTests.swift`, `AIMCPToolCatalogTests.swift`.

**Consumes:** SDK pin from Task 1 and canonical types from Task 2.
**Produces:** `AIMCPServerProfile` with stable `serverID: UUID` minted at creation (never derived from the URL); duplicate-endpoint add rejected pointing at the existing profile; endpoint/issuer edit invalidates authorization + catalog for that identity without changing it; removal revokes where supported, purges tokens/catalog, and keeps conversation history renderable. `AIMCPConnection` actor with `discover() async throws`, `listTools(cursor: String?) async throws`, `call(_ invocation: AIToolInvocation) async throws -> AIToolResult`, and `disconnect() async`. SDK result types stay internal. `AIMCPToolCatalog.snapshot() async -> [AIToolDefinition]` returns the enabled, stable snapshot.

- [ ] Registration-lifecycle tests first: add→persist `unverified` without a completed OAuth round trip; duplicate endpoint rejected; validate states (unreachable, TLS/hostname, 401 challenge, unsupported revision) each distinct and none silently downgrading; edit endpoint/issuer invalidates auth+catalog; enable/disable gates snapshot membership and cancels in-flight work; remove revokes, purges, preserves history records.
- [ ] Write failing tests for paginated lists, duplicate/looping cursors, auth-scoped cache invalidation, `ttlMs` expiry, scoped subscriptions, interrupted JSON/SSE frames, bounded response size and disconnect-during-discovery.
- [ ] Implement per-server actor ownership and generation checks so stale operations cannot publish into a replacement connection. Use SDK URLSession streaming; no custom HTTP stack or preflight reachability gate.
- [ ] Implement the single authoritative server profile store and injected configuration limits. Refresh subscriptions on foreground demand; share one listener per server only where the chosen protocol requires it.
- [ ] Distinguish transport, protocol and tool errors. Preserve original invocation identity for uncertain outcomes. Test no automatic mutating replay after a connection loss.
- [ ] Run `swift test --filter AIMCPServerStoreTests && swift test --filter AIMCPConnectionTests && swift test --filter AIMCPToolCatalogTests`; commit and push.

## Task 4: Native authorization and approval

**Create:** `Sources/AI/MCP/AIMCPAuthorization.swift`, `AIMCPTokenStore.swift`; `Sources/AI/Tools/AIToolExecutor.swift`.
**Tests:** `Tests/BraisenlyAITests/AIMCPAuthorizationTests.swift`, `AIToolExecutorTests.swift`.

**Consumes:** Server configuration/connection and invocation/result types.
**Produces:** SDK authorization delegate backed by scene-anchored `ASWebAuthenticationSession`, an injected persistent token-store adapter, and `AIToolExecutor.execute(_ invocation: AIToolInvocation, conversationID: UUID) async throws -> AIToolResult`.

- [ ] Authorization is a separate persisted object from the profile (`AIMCPAuthorizationRecord`): registration mode, redirect scheme, scopes, issuer metadata, Keychain token references. Adding a profile never requires a finished registration; authorization attaches later.
- [ ] Write authorization fixtures for resource/issuer discovery, proof key for code exchange (PKCE), callback/state validation, refresh single-flight, issuer change and user cancellation. Registration modes in order: Client ID Metadata Documents (CIMD, preferred by 2026-07-28), deployment-owned static client, Dynamic Client Registration only as documented legacy fallback. Deployment supplies actual redirect and registration values.
- [ ] Bridge the selected SDK's actual auth API to AuthenticationServices. Callback completes through the registered custom scheme owned by the scene that started it; never start a localhost callback server. Keep network refresh off the main actor and presentation on it.
- [ ] Local-network denial, name-resolution failure and Wi-Fi→cellular loss surface as distinct profile states (design "Registration lifecycle" §7), never as protocol downgrades.
- [ ] Write approval tests: pending invocation executes zero times; allow executes once; deny/dismiss/cancel resolves the waiter without network execution; changing arguments/server identity invalidates approval. Server annotations cannot grant approval.
- [ ] Implement executor cancellation/error mapping and per-conversation limits. Approval state identifies both conversation and scene; one window cannot accept another's pending request.
- [ ] Run the two focused suites; commit and push. Native callback behavior remains a physical-device gate in Task 7.

## Task 5: Complete model-to-tool-to-model loops

**Modify:** `Sources/AI/Models/AIMultiProviderChatClient.swift`, `AIOnDeviceMLXChatClient.swift`, `AIOpenAICompatibleChatClient.swift`, `AIAnthropicChatClient.swift`, `AIFoundationModelsChatClient.swift`, `AIChatSession.swift`, `AIChatWorkspaceController.swift`.
**Create:** focused provider schema/result adapters only where each wire format needs them, under `Sources/AI/Tools/`.
**Tests:** `Tests/BraisenlyAITests/AIToolRoundTripTests.swift` with one fixture family per provider.

**Consumes:** Immutable catalog snapshot plus shared executor.
**Produces:** Tool-aware provider construction preserving existing text-only initializers; every enabled tool-capable provider emits a correlated call, awaits actual result and continues the same turn.

- [ ] First write a deterministic local-tool round trip through the MLX handler seam without weights: call ID/arguments preserved, approval awaited, result inserted, continued answer returned, and failure/denial distinct from success.
- [ ] Inject catalog/executor through controller/router construction. Keep tool schemas off the static global configuration provider and resolve them for each turn. Never duplicate execution loops at both SDK/model framework and outer host levels.
- [ ] Add OpenAI-compatible and Anthropic request/stream fixtures covering fragmented/multiple calls and result roles. Execute their declared tool operations through the same executor and map complete output with explicit representation limits.
- [ ] Verify current Apple Foundation Models Tool/dynamic-schema APIs and availability using report 04 plus exact SDK headers/docs. Candidate on the 1.0.0 branch: merged SDK PR #398 (2026-11-29) adds `MCP.Tool(arguments:output:)` from `@Generable`, `GenerationSchema(jsonSchema:name:)` (an SDK extension — **not** an Apple API), and `Client.LanguageModelTool`/`client.languageModelTools(approval:)`; usable only if the Task 1 pin adopts the 1.0.0 candidate, and subject to the same floor conflict. Its JSON-Schema conversion is lossy by design (`pattern` and extreme bounds dropped; unconvertible or model-invisible tools silently skipped; OS 26 vs 27 encode enums differently), so the adapter must apply the library's visible-rejection policy instead of inheriting silent drops. Otherwise implement the supported dynamic adapter from Apple's `Tool`/`DynamicGenerationSchema` APIs or declare a visible per-model schema incompatibility; do not present an unsupported profile as fully tool-capable. Do not raise the package OS floor implicitly.
- [ ] Map continuation ownership per adapter (design "One complete model turn" §): MLX — result round-trips inside `MLXLMCommon.ChatSession` via `toolDispatch`; OpenAI-compatible — append `role:"tool"` messages keyed to the provider call ID and issue the follow-up request; Anthropic — append `tool_result` blocks keyed to `tool_use_id`; Foundation Models — resolve the `Tool` call into the same `LanguageModelSession` round. Multi-call turns: assemble every streamed call in a round, execute each through the executor, and only then continue; bounded rounds enforced by configuration.
- [ ] Add tests for model switch, catalog refresh mid-turn, server removal, cancellation during approval/execution, bounded recursive calls, and reconnect after a possibly completed mutation. An uncertain post-disconnect outcome records `uncertain` and is never auto-replayed; a fresh explicit user action is required to re-dispatch. Persist the canonical execution record before reporting completion.
- [ ] Run `swift test --filter AIToolRoundTripTests`, then the complete library suite; commit and push. Numerical model/real-server execution is separately required on target hardware.

## Task 6: Importable mobile views and thin Askenly composition

**Create in library:** `Sources/AI/UI/AIMCPConnectionsView.swift`, `AIMCPToolApprovalSheet.swift`, `Sources/AI/MCP/AIMCPController.swift`.
**Modify in library:** `Sources/AI/UI/AIChatWorkspaceView.swift`, `AIModelSettingsSheet.swift`, `AIToolCallCard.swift`.
**Modify in Askenly:** `Askenly/AskenlyApp.swift`, `ContentView.swift`, and required project Info.plist/build configuration entries.
**Tests:** library presentation-state tests and `AskenlyUITests/AskenlyUITests.swift` native interaction flows.

**Consumes:** Injected services from Tasks 3–5.
**Produces:** Askenly composes reusable server management, enabled-tool list and approval views. It owns only deployment configuration and scene-level presentation routing.

- [ ] Test and implement add/validate/authorize/edit/enable/disable/reconnect/remove with relaunch persistence, empty/loading/error/denied states, negotiated revision display, tool selection, and request/result details using existing design primitives. Keep pseudo-`AIToolCall`s (`huggingface_mlx_loader`, `mlx_metal_telemetry`) out of approval surfaces.
- [ ] Keep app-scoped server/auth/catalog ownership separate from scene-scoped chat and approval state. Write the two-window test: closing/backgrounding one scene does not cancel another's request or route its OAuth callback incorrectly.
- [ ] Handle scene background/foreground and local persistence explicitly. Stop optional listeners when no scene needs them; do not claim an ordinary SSE call survives suspension or force quit. Durable remote jobs use only a supported Tasks extension with persisted handles.
- [ ] Declare local-network purpose text when LAN endpoints are supported. Add only callback/associated-domain capabilities actually required by selected registration; validate hostname/TLS on device without broad transport-security bypasses.
- [ ] Verify Dynamic Type, VoiceOver order/status announcements, keyboard navigation, visible denial/cancel actions and reachable touch targets on both compact and resizable layouts. Implement relevant Axiom audit findings.
- [ ] Build both projects and run native UI fixtures; commit/push library and host slices, pinning Askenly to the reviewed library revision.

## Task 7: Physical-device interoperability and release evidence

**Files:** append-only project run ledger/test-metrics registry in kb; library `docs/protocols/MCP_COMPATIBILITY.md`; Askenly `docs/verification/` report and screenshots.

- [ ] Use the canonical KB at `https://kb.braisenly.com/mcp` as the first real server; select both physical device classes. Configure tests as public users encounter them; no prewarming or local weights on largo.
- [ ] On physical iPhone and iPad, exercise native sign-in/cancel, modern and legacy discovery, actual approved tool execution, tool error, user denial, unsupported schema, structured/multimodal result rendering and model continuation. Record exact app/library/SDK/server revisions.
- [ ] Capture screenshots before/after user actions; inspect native device logs and transport telemetry. Test Wi-Fi loss/restore, cellular transition, LAN permission denial, hostname/trust failure, lock/background/foreground, app termination/relaunch, two scenes and concurrent local MLX inference.
- [ ] Measure discovery latency, time to first tool result, cancellation-to-quiescence, duplicate execution count, peak/resident memory, suspension memory and transcript-restoration correctness. Register metrics once and append each later subsystem run; warning bands report findings rather than silently becoming gates.
- [ ] Run Axiom networking, concurrency, SwiftUI architecture/navigation, AI, accessibility and memory checks as applicable. Negative tests pass only when they produce exactly their declared failure.
- [ ] Address review bots against current project rules; re-run only checks affected by subsequent changes. No merge until required native verification and review are complete.
- [ ] Add the prescribed development changeset/version change and merge reviewed PRs to `development`. Main promotion uses its separate verification/version policy.

## Publication and evidence handoff

- [ ] Finalize four complete research logs and design with source-pinned provenance; label findings versus inference and tests not run.
- [ ] Copy this final plan body verbatim into the project kb and verify normalized note body against this file. If canonical kb is unavailable, stage the exact body using `~/.claude/deferred-kb-sync/README.md`; do not use an alternate kb.
- [ ] Record SHA-256 for local docs and normalized kb/deferred bodies in the research index. Commit/push the documentation branch and open a draft PR with all research, design and plan documents.

## Open deployment inputs

Settled by user decision (session transcript, 2026-11-28): the first deployment endpoint is the canonical KB (`https://kb.braisenly.com/mcp`); the release scope is core tools; durable Tasks remain unadvertised. Remaining external inputs, recorded here and owned elsewhere: deployment-owned OAuth registration values (client ID/redirect — needed by Task 4), physical iPhone/iPad identities and OS builds (Task 7), and policy limits (round bounds, output size, concurrency — Task 3/5 configuration). Task 1 selects the dependency from conformance evidence.
