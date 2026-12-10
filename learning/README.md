# Learning Notebook: Pi monorepo

Scope: the `pi` monorepo (this repo). Purpose, runtime parts, and reading order for newcomers.
Project docs stay authoritative: [README](../README.md), [AGENTS.md](../AGENTS.md),
[coding-agent docs](../packages/coding-agent/docs/).

## Orientation

Pi is a minimal, extensible coding-agent harness (TypeScript npm workspaces).

| Package | Role |
|---|---|
| [tui](../packages/tui) | Terminal UI library, differential rendering |
| [ai](../packages/ai) | Unified LLM API, provider/model discovery |
| [agent](../packages/agent) | Agent core: loop, state, stream function |
| [coding-agent](../packages/coding-agent) | The `pi` CLI: tools, sessions, extensions, skills, settings |
| [mcp](../packages/mcp), [codemode](../packages/codemode), [schema](../packages/schema), [telemetry](../packages/telemetry) | MCP client, sandboxed JS tool-calling, JSON Schema validator, telemetry contracts |
| [durable](../packages/durable), [env](../packages/env) | Durable conversation/task runtime; remote execution daemon over SSH |
| [chord](../packages/chord) | Object runtime: contracts, store, plugins, HTTP, workers |
| [evals](../packages/evals) | Evals |

Apps in [apps/](../apps): `p2`, `p4` (one Pi per person) and their mac/windows shells.

## Verified entrypoint (source inspection)

`packages/coding-agent/src/cli.ts` -> `setupCli()` -> `main()` in `src/main.ts` ->
`createAgentSessionServices` / `createAgentSessionRuntime` -> one of `runRpcMode`,
`InteractiveMode`, `runPrintMode` (`src/modes/`). Session core: `src/core/agent-session.ts`,
which drives `packages/agent/src/agent-loop.ts`, which calls models via `packages/ai`.

## Reading order

1. Root README, then `packages/coding-agent/docs/`.
2. `packages/coding-agent/src/main.ts`.
3. `src/core/agent-session.ts`, then `packages/agent/src/agent-loop.ts`.
4. `src/core/`: `resource-loader.ts`, `session-manager.ts`, `settings-manager.ts`, `model-registry.ts`.
5. `packages/ai/src` providers; `packages/tui`.
6. Chord / Durable / p4 only when working there (`packages/chord/docs/design.md`, `apps/p4/docs/README.md`).

## Study plan

Checkboxes are learner-owned: tick them yourself. File lists for stages 3-8 are unverified until read.
Planned start: Stage 2, then Stage 1.

- [ ] **Stage 1, startup path.** Read `packages/coding-agent/src/cli.ts`, `main.ts`. Exercise: draw the call chain from `main()` to the three modes.
- [ ] **Stage 2, agent loop.** Read `packages/agent/src/agent-loop.ts`, `agent.ts`, `types.ts`, then `coding-agent/src/core/agent-session.ts`. Exercise: trace one prompt that triggers a `read` tool call.
- [ ] **Stage 3, model access.** Read `packages/ai/src`, `core/model-registry.ts`, `model-resolver.ts`, `auth-storage.ts`. Exercise: follow one provider adapter from request to streamed events.
- [ ] **Stage 4, tools, sessions, context.** Read tool implementations, `session-manager.ts`, `core/compaction/`, `system-prompt.ts`. Exercise: find where a session file is written and what an entry looks like.
- [ ] **Stage 5, extensibility.** Read `core/extensions/`, `resource-loader.ts`, `skills.ts`, `prompt-templates.ts`, `package-manager.ts`, `mcp-servers.ts`, `docs/`, `examples/`. Exercise: trace one example extension's registration.
- [ ] **Stage 6, terminal UI.** Read `packages/tui`, `coding-agent/src/modes/interactive`. Question: how does differential rendering work?
- [ ] **Stage 7, build, test, release.** Read root scripts, `scripts/`, `nix/`, `.npmrc`, `AGENTS.md` dependency rules. Exercise: run `npm run check` once and read each step.
- [ ] **Stage 8, platform (optional).** Read `packages/chord/docs/design.md`, `durable`, `env`, `apps/p4/docs/README.md`. Question: how do these relate to the `pi` CLI?

## Index

- [notes.md](notes.md): questions, findings, open questions, next exercise.

## Notebook maintenance

- Update during relevant future conversations when an explanation adds lasting understanding or corrects a claim; skip duplicates.
- Label evidence: source inspection, runtime observation (dated), or unverified/inferred.
- Preserve personal notes and learner-owned checkboxes; never mark understanding as achieved on the learner's behalf.
- Do not change application code, start services, commit, or publish as part of notebook upkeep.
- Add a separate topic file only for a substantive, reusable explanation; link it in the Index.
