# Mobile MCP tools through BraisenlyAI

Status: proposed design, researched 2026-11-02, refreshed with verification 2026-11-29 (SOTA delta, prerequisite branch state, and the verified one-turn trace). Implementation requires design review and the protocol conformance gate below. The companion plan is a proposal, not authorization to ship an unverified SDK candidate.

## Intent and fixed requirements

Askenly on a physical iPad or iPhone connects to remote MCP servers over Streamable HTTP. Reusable connection management, discovery, tool execution, native authentication, and presentation components live in BraisenlyAI, distributed by the existing BraisenlySwiftUI Swift package. Askenly imports and composes these components. Its views do not implement a protocol client.

Use the latest official MCP specification, `2026-07-28` as checked today. Support compatible older remote servers without falsely labeling them current. A pipe transport compiling for iOS does not imply that an iOS app can launch arbitrary stdio server processes. Mobile deployment must not require a shell, local server, package installer, or desktop gateway.

## Existing boundaries (verified 2026-11-29)

Verified composition and one-turn trace (symbols, callers, lines) live in the companion plan's "Verified one-turn trace" section. Summary:

- `AskenlyApp` owns `AIChatWorkspaceController` (its `init` loads `AIInferenceConfiguration` from UserDefaults key `com.zautke.Askenly.inferenceConfig` and conversations from `AIConversationStore`), and `ContentView` embeds `AIChatWorkspaceView`.
- `AIChatSession` (`@MainActor @Observable`) owns the single response `Task`; `send()` appends the user message and `receiveResponse(id:)` builds `AIChatRequest(messages:modelID:systemPrompt:temperature:)` — a request today carries **no tool snapshot**.
- `AIMultiProviderChatClient.streamResponse` selects the provider client per call; the MLX branch constructs `AIOnDeviceMLXChatClient(modelIdentifier:)` and never passes its existing `toolSpecifications`/`toolHandler` parameters. `AIOnDeviceMLXChatClient` (uncommitted repair state in the library fix worktree) already routes model-proposed calls through `MLXLMCommon.ChatSession` `toolDispatch` → `executeTool(name:arguments:emit:)` → the injected handler, and continues generation inside the chat session.
- `AIMessage.toolCalls` holds only the `AIToolCall` UI lifecycle summary (`id`, `name`, `summary`, `state`) — arguments and results are not persisted. Persistence is whole-array JSON via `AIConversationWriter` → `AIConversationStore.saveConversations`; resumption is `AIChatWorkspaceController.init` → `loadConversations()`.
- Foundation Models, OpenAI-compatible, and Anthropic adapters have no tool support at all today.

The library exports `BraisenlyAI` from `Sources/AI` and `BraisenlySwiftUI` primitives separately. Keep `BraisenlySwiftUI` presentation primitives provider/protocol independent.

Prerequisite state (verified 2026-11-29): BraisenlySwiftUI `development` (`a2f15d7`, 0.4.0) already contains the AI chat sources and the LFM3 wiring commits (`8570eb1` is an ancestor); the inference/cancellation/persistence **repair** is still uncommitted in the `fix/lfm3-inference-corrections` worktree with no fix PR. Askenly's app commits (0f13965…2090a56) exist only on the `add-askenly-project` branch behind open PR #1, which currently targets `main` and must be retargeted to `development` per org policy. Planning docs ride draft PR #2 (`docs/mcp-integration-plan` → `development`). The MCP feature must be rebased onto the reviewed `development` result of both. This document does not claim those repairs passed or were merged.

## Approaches considered

| Approach | Benefit | Constraint | Decision |
| --- | --- | --- | --- |
| Import official Swift SDK behind a small BraisenlyAI boundary | Native types/concurrency, existing OAuth and transport work, reusable package | Released SDK lags current protocol | Recommended, subject to conformance gate |
| Write JSON-RPC/HTTP/OAuth directly in the app | Full immediate control | Duplicates protocol work and couples Askenly to transport | Reject |
| Route mobile requests through a custom gateway | Could host subprocess servers remotely | Adds an unnecessary service and does not satisfy direct reusable mobile client architecture | Not required |

The official Swift SDK latest release is `0.12.1` (published 2026-05-07; reverified 2026-11-29); reviewed main still lists `2025-11-25` as newest supported revision. Upstream PR #372 ("MCP Swift SDK 1.0.0", open, non-draft, head `ee0c4264…` as of 2026-11-29) proposes dual-era support including the 2026-07-28 revision. First evaluate a pinned candidate in an isolated conformance spike. Prefer an official released revision that passes by execution time; otherwise a narrowly maintained upstream patch is an explicit dependency decision, never silently called a stable official release. Merely setting a newer version header fails this design.

## Registration lifecycle (v1 scope, Streamable HTTP only)

A server **profile** and an OAuth **client registration** are separate persisted objects. A profile is the user-editable record (`AIMCPServerProfile`): stable `serverID: UUID` (generated once at creation, never derived from the URL), display name, endpoint URL, enablement, per-server enabled-tool allowlist, transport revision preference (modern-first, explicit legacy), and authorization state. A client registration is the OAuth client identity (`AIMCPAuthorizationRecord`): registration mode (CIMD client-id metadata document, pre-registered static client, or deprecated DCR fallback), redirect scheme, scopes, issuer metadata cache, tokens (Keychain, references only in the profile document).

User flow, one state machine per profile:

1. **Add.** User enters endpoint URL (+ optional name, auth expectation). The profile is created `unverified` and persisted immediately — adding a profile must never require a completed OAuth round trip first.
2. **Validate.** Reachability + protocol probe: modern per-request metadata probe (`server/discover` optional; ordinary requests may negotiate inline); legacy probe (`initialize` → `notifications/initialized`) only against legacy servers. Record the negotiated revision. Failures produce actionable states (unreachable, TLS/hostname, 401 challenge, unsupported revision), never silent downgrade.
3. **Authorize.** When the endpoint returns `401` + `WWW-Authenticate`: parse Protected Resource Metadata, discover the authorization server, run native public-client PKCE through `ASWebAuthenticationSession` (CIMD preferred per 2026-07-28; DCR only as documented fallback). Callback completes in-scene via the registered custom scheme; the app owns the callback, never a loopback listener. Refresh is single-flight, off the main actor. Duplicate-add of the same endpoint is rejected with a pointer to the existing profile; `serverID` stays stable across endpoint edits.
4. **Edit.** Endpoint/issuer/scope changes invalidate the authorization record and cached catalog for that `serverID` and force revalidation; identity does not change.
5. **Enable / disable.** Enablement gates catalog snapshot membership and dispatch. Disable stops subscriptions and cancels in-flight operations for that server without deleting history.
6. **Reconnect.** On transport failure the connection actor regenerates; expired tokens refresh; a refresh failure surfaces a reauthorization state. No automatic mutating replay of any call whose outcome is unknown.
7. **Remove.** Deleting a profile revokes tokens when the authorization server supports it, purges the token record and cached catalog, and cancels listeners. Conversation history keeps its persisted execution records (labeled with the removed server's identity), so old transcripts still render truthfully.

Local-network endpoints (e.g. `adagio.local` hostnames) get distinct UI states when Local Network permission is denied, name resolution fails, or Wi-Fi→cellular transition makes a LAN endpoint unreachable — none of these are protocol errors and none trigger downgrade.

## One complete model turn (state machine and ownership)

States per user message: `composing → snapshotting → generating → awaitingApproval* → dispatching → recording → continuing* → complete | failed | cancelled | uncertain`. `*` repeats per bounded round. Invariants: at most one active response per session (`isResponding` already enforces this); the catalog snapshot for a turn is immutable once taken; approval binds conversation + scene + exact arguments; dispatch happens at most once per approval; the canonical execution record is persisted before `finished` is applied; an uncertain remote outcome is recorded and never auto-replayed.

```mermaid
sequenceDiagram
    participant U as User (scene)
    participant S as AIChatSession
    participant R as AIMultiProviderChatClient
    participant P as Provider adapter (MLX/FM/OpenAI/Anthropic)
    participant X as AIToolExecutor
    participant A as Approval UI (scene-scoped)
    participant C as AIMCPConnection (per server)
    participant M as Remote MCP server
    participant H as History store (canonical records)

    U->>S: send()
    S->>S: append user AIMessage, isResponding=true
    S->>R: streamResponse(AIChatRequest + turn tool snapshot)
    R->>P: construct provider client with snapshot + executor
    P-->>S: textDelta events (streamed)
    P->>P: model proposes tool call (provider call ID)
    P->>X: executeTool(name, arguments, emit)
    X->>A: present server, tool, exact arguments (scene-bound)
    U->>A: deny
    A-->>X: denied (zero dispatch)
    X-->>P: denial outcome as result
    P-->>S: toolCall event (state .denied) → persisted
    P->>P: model continues with truthful denial
    P-->>S: textDelta, finished
    S->>H: canonical execution record (before finished applied)
    Note over U,H: approve path: A-->>X: approved → X->>C: dispatch once
    C->>M: tools/call (modern metadata or legacy session)
    M-->>C: result (content blocks / structured / input-required)
    C-->>X: AIToolResult
    X->>H: persist canonical result first
    X-->>P: provider-shaped tool result
    P-->>S: toolCall event (.complete) + continued textDelta
```

Continuation ownership per adapter: MLX — inside `MLXLMCommon.ChatSession` via `toolDispatch`; the executor's returned serialized result feeds the session's next generation round. OpenAI-compatible — append `role:"tool"` messages with the provider call ID and issue the follow-up request from the adapter. Anthropic — append `tool_result` blocks keyed to `tool_use_id`. Foundation Models — the adapter resolves the `Tool` protocol call, returns the result into the same `LanguageModelSession` round. In all four, the outer loop (`AIChatSession`) stays event-consumer only: it never executes tools and never fabricates results.

## Component ownership

All names below are proposed public interfaces, not existing APIs. Keep SDK-specific types inside the transport adapter; use Foundation `Data` for lossless JSON schema/argument/structured-result payloads at that boundary, validated before use. Introduce additional wrappers only when their responsibilities are distinct.

| Component | Responsibility |
| --- | --- |
| `AIMCPServerProfile`, `AIMCPServerStore` | Registration lifecycle record: stable `serverID`, endpoint, name, enablement, per-server tool allowlist, revision preference; one authoritative persisted configuration document |
| `AIMCPAuthorizationRecord`, `AIMCPAuthorization`, `AIMCPTokenStore` | OAuth client identity separate from the profile: registration mode (CIMD/static/DCR fallback), redirect scheme, issuer metadata, Keychain-backed tokens, single-flight refresh |
| `AIMCPConnection` actor | SDK adapter for a single remote server: version discovery, requests, notifications, cancellation, auth integration, generation-checked replacement |
| `AIMCPToolCatalog` actor | Paginated discovery, permission-scoped freshness, deterministic tool snapshot and collision-free provider aliases |
| `AIToolDefinition`, `AIToolInvocation`, `AIToolResult` | Provider-independent schema, arguments, complete output blocks, correlation IDs, execution outcome |
| `AIToolExecutor` | One approval-and-dispatch boundary shared by every model adapter and manual tool invocation |
| `AIMCPController` observable model | Main-actor presentation state and user actions; receives connections/catalog/executor by injection |
| `AIMCPConnectionsView`, `AIMCPToolApprovalSheet` | Importable adaptive registration (add→remove), management and approval components built from existing BraisenlySwiftUI primitives |

Use existing `AIToolCallCard` for lifecycle presentation, extending it only for distinct waiting/denied/cancelled/unknown-outcome states. Keep the complete execution record separate from its display summary. Server-returned data stays associated with its server and invocation across provider history, UI, and persistence.

```mermaid
flowchart TD
  A[Askenly app composition] --> B[BraisenlyAI workspace and MCP views]
  B --> C[AIMCPController]
  C --> D[AIMCPToolCatalog actor]
  E[AIChatSession and provider adapters] --> F[AIToolExecutor]
  D --> E
  F --> G[User approval]
  G --> H[AIMCPConnection actor]
  H --> I[Official Swift SDK adapter]
  I --> J[URLSession Streamable HTTP]
  J --> K[Remote MCP endpoints]
  H --> D
  F --> L[Durable call and result history]
  L --> E
```

## Protocol and compatibility contract

Modern requests use per-request version/capability metadata and the corresponding HTTP headers. Modern discovery does not use an initialization handshake or a protocol session identifier. The adapter supports JSON and request-scoped server-sent events, structured tool output, complete/input-required result discrimination, paginated lists and declared caching scope/freshness. Optional change-list subscriptions use the modern listen mechanism. A response requiring additional user input resumes through the specified multi-round-trip exchange, not a fabricated server callback.

Detect legacy behavior only as the specification permits. Authorization failures, transport failure, and malformed responses must not silently downgrade protocol support. Legacy state/initialization belongs inside the adapter; UI displays the actual selected revision. Never add the deprecated separate HTTP+SSE transport as the mobile default. Advertise only capabilities actually implemented; optional Tasks and MCP Apps remain unadvertised unless their contracts are implemented and tested. Their optionality does not permit incomplete core support.

Tool identity is `(serverID, originalToolName)` with a reversible, collision-checked alias per provider. Never route by display name alone. Preserve complete JSON Schema at rest; reject or clearly disable an incompatible schema for a provider instead of silently dropping constraints. Preserve structured JSON, text, image/audio blocks and resource links. A model that cannot consume a result representation gets a documented explicit representation policy; do not silently fetch referenced resources or turn truncated output into a success.

Distinguish protocol error, tool `isError`, user denial, cancellation, and uncertain remote outcome. A disconnected mutation is not automatically replayed. Cancellation closes the modern HTTP operation and tears down the local stream; it does not prove remote rollback. Foreground rediscovery/read-only retries may use bounded backoff; mutating calls require an explicit resolution or retry decision.

## Model execution and context

Model adapters receive a stable enabled tool snapshot and the shared executor. MLX converts definitions into its supported schema format and invokes the existing handler seam; the response loop inserts actual tool results before continuing generation. OpenAI-compatible, Anthropic, and Apple Foundation Models adapters must preserve their own provider call IDs and tool-result roles. Unsupported tool capability is visible to the user; do not claim that all profiles can call every schema.

Persist each invocation with a canonical UUID, conversation/run/turn IDs, provider identity, original provider call ID, server identity, arguments, outcome and content references. Provider call IDs are scoped to conversation/run/turn/provider and may repeat elsewhere; results correlate by the canonical UUID. Decode old conversations with empty optional tool history defaults. Changing models re-renders the same canonical history through that provider's adapter. Changes to server tools invalidate future snapshots; an already proposed invocation is revalidated against the snapshot/authorization the user approved. Bound tool rounds, output size, and concurrent operations through the application's configuration single source of truth.

## Mobile platform contract

- HTTP uses the SDK's URLSession transport and structured cancellation. Do not add low-level sockets, a preflight reachability blocker, or a keepalive timer pretending to grant background execution.
- App-scoped server configuration/auth/catalog can be shared across windows. Conversation runs, approval state and presentation anchors are scene/conversation scoped. Disconnecting one server cancels its operations and subscription without mutating a newer connection generation.
- On background/suspension, persist local outcome state and stop optional subscriptions. Foreground revalidates discovery/auth. A long remote job may continue independently, but recovery needs a server-supported durable Tasks extension and explicit task handle; ordinary SSE is not a durable background job.
- Native OAuth uses `ASWebAuthenticationSession` with a public-client authorization-code flow and proof key for code exchange (PKCE), registered mobile callback, issuer/resource checks and single-flight refresh. No loopback callback listener on the phone. Use an injected token store backed by Keychain; application configuration carries references, not authentication payloads.
- LAN endpoints use their configured hostname, including `adagio.local`, and appropriate local-network usage description/permission. Keep normal transport security. Handle local-network denial, name resolution failure and Wi-Fi-to-cellular changes as distinct actionable states. Internet endpoints continue to work on cellular; LAN-only endpoints cannot magically remain reachable there.
- Treat server descriptions/results as untrusted input. User-visible approval shows actual server, tool and arguments; server annotations cannot authorize execution. Denial or dismissal always completes the pending model operation with a truthful outcome.
- Phone sheets and iPad split/resizable layouts preserve drafts, selection and pending approvals. Include Dynamic Type, VoiceOver, full keyboard access, non-color status and accessible touch targets. Reuse current theme primitives.

## Verified toolchain and framework choices

Report 04 verifies released Swift 6.4.2 and Xcode 27.2 on the check date. Parent Codemunch inspection confirms the fix-worktree manifest uses Swift tools 6.4; preserve its iOS 17/macOS 14 floors. URLSession asynchronous byte streaming and Observation fit those floors. AuthenticationServices typed callback APIs need an availability path for iOS 17.0–17.3. Apple Foundation Models is an iOS 26+ adapter, with iOS 27 external-model features separately gated.

Current upstream MLX exposes an optional `MLXLanguageModel` bridge into Foundation Models using the iOS 27 SDK. It is a possible provider consolidation, not a prerequisite migration for remote MCP. Do not replace the existing MLX handler path solely to gain MCP. Arbitrary MCP JSON Schema to Apple Tool conversion remains a proof obligation; a dynamic-generation schema API does not itself establish that mapping.

## Configuration and settings

Persist editable server configuration once in the app's Application Support document, an equivalent configuration single source of truth. Inject organization-managed defaults from `.env`-derived build configuration; never duplicate endpoint/port literals in views or services. Do not overwrite user configuration each launch. Server enablement, tool allowlists and approval policy are explicit stored settings. The first target server list and deployment-owned OAuth registration values are inputs to implementation, not invented endpoints in this plan.

## Acceptance and release gates

1. Conformance fixtures prove the selected SDK revision's modern core behavior and legacy remote compatibility separately.
2. Deterministic tests cover pagination, alias collisions, schema/result fidelity, authorization changes, multi-round-trip input, malformed events, cancellation and uncertain mutations.
3. Every supported provider completes `model call → user approval → remote tool → persisted result → continued answer`; denial and tool failure are positive negative-test outcomes.
4. Physical iPhone and iPad exercise native sign-in, remote discovery/tool calls, rotation/resizing, background/foreground, network transition, interruption and accessibility. Simulator-only results are not hardware proof. No local model download on largo; use permitted devices and hosted inference as applicable.
5. Axiom networking/concurrency/SwiftUI/AI/accessibility audits, build checks, review-bot findings, append-only run ledger and registered test metrics are complete before release. Native app interaction uses native controls/screenshots; a browser check alone cannot establish iOS behavior.
6. The reviewed feature returns to `development` by pull request, with the prescribed three-number release version and changeset entry. `main` promotion remains a separate verified pull request.

## Evidence and pending decisions

See the four full [research logs](../../research/2026-11-02-mcp/) and [research context](../../research/2026-11-02-mcp/00-research-context.md). Primary references: [official revision](https://modelcontextprotocol.io/specification/2026-07-28), [HTTP](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http), [version compatibility](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning), [authorization incl. CIMD](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization), [Swift SDK PR #372](https://github.com/modelcontextprotocol/swift-sdk/pull/372), [native authentication](https://developer.apple.com/documentation/authenticationservices/aswebauthenticationsession), [local-network privacy](https://developer.apple.com/documentation/technotes/tn3179-understanding-local-network-privacy).

Verified 2026-11-29: BraisenlySwiftUI `development` (`a2f15d7`) already contains the AI chat sources and LFM3 wiring (`8570eb1` merged); the repair remains uncommitted in the fix worktree. Askenly app code exists only on `add-askenly-project` (PR #1, base `main`, to be retargeted `development`). Planning docs ride draft PR #2 (`docs/mcp-integration-plan` → `development`). Current SOTA deltas and the canonical-kb publication are recorded under [research parent `2026-11-28-mobile-mcp` in the project KB](memory://master-kb/projects/askenly/research/2026-11-28-mobile-mcp/index).

Final SDK revision and imported-source choices require the candidate/license/conformance comparison; first real endpoint and OAuth registration require deployment inputs. Four research reports and the separate builder check informed this proposal. No mobile compatibility or current-framework feature is assumed solely from an SDK README or a search snippet.
