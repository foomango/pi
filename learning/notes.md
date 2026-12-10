# Notes

## Q: What is this project and where do I start?

- Findings: see [README](README.md) orientation. `pi` CLI entry is `packages/coding-agent/src/cli.ts` -> `main.ts`; three modes: interactive TUI, print/JSON, RPC.
- Evidence: source inspection of root and package `package.json`, `src/cli.ts`, `src/main.ts` (symbols and line refs only; nothing run).
- Open questions:
  - How does `AgentSession` hand a prompt to `agent-loop.ts`, and how are tool calls dispatched?
  - How do extensions, skills and prompt templates load (`resource-loader.ts`)?
  - How do `chord`, `durable` and `p4` relate to the `pi` CLI?
- Next exercise: trace one user prompt from `main.ts` through `AgentSession` and `agent-loop` to a provider call in `packages/ai`.

## Stage 2: agent loop (`packages/agent/src/agent-loop.ts`)

- `agentLoop()` returns an `EventStream` at once and runs `runLoop` (line 172) in the background. `agentLoopContinue` resumes without a new message.
- Inner loop: model reply -> tool calls -> tool results -> model again, while tool calls or steering messages exist. Outer loop: restarts on follow-up messages.
- Model boundary: `streamAssistantResponse` applies `transformContext`, then `convertToLlm`, then calls the injected `streamFn` (the only link to `packages/ai`).
- Tools run in parallel unless `toolExecution` or a tool's `executionMode` is `sequential`. Aborted, unknown, invalid or blocked calls become error results. `stopReason === "length"` fails all calls in that message.
- Behaviour is injected through hooks: `prepareNextTurn`, `prepareRequest`, `finishTurn`, `getSteeringMessages`, `getFollowUpMessages`, `beforeToolCall`, `afterToolCall`.
- Evidence: source inspection of `agent-loop.ts` lines 40-80, 172-470, 518-540, 708-760. Not read: `agent.ts`, parallel execution body, `afterToolCall` path.
- Next exercise: read `agent.ts` and note what state it adds around `agentLoop`.

### `Agent` wrapper (`packages/agent/src/agent.ts`)

- `Agent` owns `_state` (messages, tools, model, `isStreaming`, `streamingMessage`, `pendingToolCalls`, `errorMessage`), steering and follow-up queues, and one `activeRun`. `createLoopConfig()` rebuilds the loop config each run; `createContextSnapshot()` copies `messages` and `tools`.
- `_state.messages` is rebuilt from events in `processEvents`; it is not shared with the loop's `context.messages`.
- Idle ordering: `agent_end` listeners are awaited inside the run (`emit` -> `processEvents`), and `finishRun()` (clears `isStreaming`, `activeRun`) runs in `finally` afterwards. So a persistence listener finishes before the UI sees idle or `prompt()` can start run 2. `waitForIdle()` follows the same ordering.
- `pendingToolCalls` is copy-on-write (new `Set` per change, new empty `Set` in `finishRun`), so reference comparison works as a change signal. `messages` is mutated in place by `push` on `message_end`.
- Open: how do `agent-session.ts` and the TUI detect `messages` changes (events or references)? Unverified.
- Evidence: source inspection of `agent.ts` lines 140-293, 393-623, and `runAgentLoop` in `agent-loop.ts`.

### `AgentSession` (`packages/coding-agent/src/core/agent-session.ts`, 4617 lines)

- Product layer over `Agent`: persistence (`SessionManager`), extensions, compaction, retry, slash commands, skills and templates. Modes use it, not `Agent`. Constructor subscribes `_handleAgentEvent` and installs the loop hooks (bodies not read).
- `prompt()`: defer if settling -> extension command -> refuse during compaction -> `_preparePrompt` (input hooks, skill/template expansion) -> queue if streaming (needs `streamingBehavior`) -> `_validateModelAndAuth` -> re-check `isStreaming` (race, #12186) -> `_startRun`.
- `_startRun`: `_prepareRun` (compact, `before_agent_start`, build messages) -> `agent.prompt()` -> loop of `agent.continue()` while `_handlePostAgentRun` (retry, compaction, queued messages) or `_runBeforeSettleBoundary` asks for more -> `_emitAgentSettled`. One user prompt can be several `Agent` runs; "settled" is the outer boundary, separate from `Agent.isStreaming`.
- `_handleAgentEvent` order: bookkeeping, dequeue UI queue entries on user `message_start`, extensions first then listeners, persist on `message_end` (`appendMessage` / `appendCustomMessageEntry`), flush pending custom messages on `turn_end`.
- Evidence: source inspection of lines 431-586, 1190-1290, 1981-2125, 2201-2330. Not read: compaction, retry bodies, tool loadout, hook installers, model cycling, tree navigation, export.
- Next exercise: trace a retryable first-response error through `_handlePostAgentRun`, `_prepareRetry`, and the `while` loop in `_startRun`.

#### Turn retry (learner-traced, verified against source)

- Retryable error: `message_end` persists the failed assistant message and sets `_lastAssistantMessage` (lines 1256, 1263). After `agent.prompt()` returns, `_startRun` calls `_handlePostAgentRun` -> `_isRetryableError` (overflow excluded, then `isRetryableAssistantError` in `packages/ai/src/utils/retry.ts`) -> `_prepareRetry`.
- `_prepareRetry`: retry enabled? -> `_retryAttempt++` (over `maxRetries`: decrement, return false) -> `retryDelayMs` -> `auto_retry_start` -> `_omitRecoveryAttempt` -> abortable sleep.
- `_omitRecoveryAttempt` does not delete: it appends context edits (`appendContextEdit(id, null)`) for the failed message and its tool results, so raw history keeps them but the projection hides them. `_refreshFinalizedContext()` then sets `agent.state.messages`, which makes `agent.continue()` legal (it rejects an assistant tail).
- `_failedResponse` is read and cleared by `prepareRequest`, which passes it to the model router as `failed` (`reason: "retry"`). The request is built from `sessionManager.buildSessionProjection()`.
- Count: N failures then success = N + 1 `Agent` runs, one `agent_settled`; N capped by `maxRetries`. Abort during sleep still leaves the failure hidden.
- Open: which callers use the lower-level retry helper in `packages/ai/src/utils/retry.ts` (only its tail was read).

## Stage 3: model access (`streamFn` to a provider)

- Contract: `StreamFn` (`packages/agent/src/types.ts:33`) must not throw for request/model/runtime failures; failures arrive as a stream ending in a message with `stopReason` `"error"`/`"aborted"` and `errorMessage` (this is what turn retry inspects).
- Chain: loop `streamAssistantResponse` -> `sdk.ts` `streamFn` (cache warmer, request options) -> `ModelRuntime.streamSimple` (`model-runtime.ts:749`; virtual models routed via `resolveModel` then recursed) -> `prepareRequest` (provider lookup, `getAuth`, header merge; throws `ModelsError`) -> `lazyStream` (`ai/src/api/lazy.ts:65`; setup errors become an error event) -> `Provider.streamSimple` -> API adapter (`ai/src/api/anthropic-messages.ts`: `streamSimple` at 1091 maps reasoning level, `stream` at 694 builds params, sends via Anthropic SDK in `retryProviderRequest`, re-emits normalised events with a growing `partial`).
- `Provider` = `createProvider({ id, baseUrl, auth, models, api })`; `api` is a lazy wrapper so the adapter module loads on first use. Anthropic API-key resolution order: stored credential, `ANTHROPIC_AUTH_TOKEN`, `ANTHROPIC_OAUTH_TOKEN`/`ANTHROPIC_API_KEY`, workload identity federation.
- `setDefaultStreamFn(streamSimple)` in `sdk.ts` is only a fallback for `Agent`s built without `streamFn`.
- Two retry layers: HTTP-level `retryProviderRequest` (`ai/src/utils/provider-retry.ts`, not read) inside the adapter, and turn-level retry in `AgentSession` using `ai/src/utils/retry.ts`. Interaction between them: unverified.
- Evidence: source inspection of `stream-fn.ts`, `sdk.ts` (36-50, 395-450), `model-runtime.ts` (174-215, 660-800), `lazy.ts`, `providers/anthropic.ts` (1-140), `anthropic-messages.ts` (694-900, 1091-1130). Not read: `getAuth`/OAuth refresh, `model-registry.ts`, `model-resolver.ts`, other adapters, `provider-retry.ts`, `Models`/`createModels`.
- Next exercise: compare `ai/src/api/openai-completions.ts` with the Anthropic adapter, especially `toolcall_*` events (OpenAI streams tool arguments as string fragments).

## Personal notes

(Learner-owned; keep.)
