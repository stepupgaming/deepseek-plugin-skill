# Tool DSL (defineTool)

Use this when the plugin registers a model-callable tool. Sources: the official tool authoring reference and Build a tool tutorial. Production-grade in-repo examples: `packages/shell/tool-bash` and `packages/todo/tool-todo` (`todo_write`).

## Minimal register

`ctx.tools.register(defineTool({ ... }))` returns a disposer. Always wrap with `defineTool` so args are validated and narrowed.

`defineTool` infers `args` from `parameters`, validates model arguments before `execute`, and types the body return from `output.schema`.

- Optional parameters unless `required: true`.
- Nested objects use `type: 'object'` plus `properties`. Explicit object nodes set `additionalProperties: true | false`. The implicit parameter root stays open.
- Parameter types: `string | number | integer | boolean | null | array | object | json | oneOf`.
- Still hand-check constraints the DSL does not express (non-empty strings, positive numbers, cross-field rules).
- Parameter mismatch: `ToolArgsError` (`INVALID_ARGS`). Invalid body: `ToolOutputError` (`INVALID_TOOL_OUTPUT`).
- Do not register the reserved name `run_code`. Duplicate names in one layer fail.

Required fields: `name`, `description`, `parameters`, `output` (`schema` + `render`), `execute`.
Optional: `finalizeContent`, `timeoutMs`, `isConcurrencySafe`, `presentCall`, `presentResult`, `output.presentationMeta`.

`ctx.tools` methods: `register`, `presentAs`, `restrict`, `get`, `schemas`, `guard`, `execute`, `executionMode`.

## execute() contract

- Return one canonical JSON value (object / array / scalar / null). The registry snapshots it, validates, freezes, then calls `output.render(args, value)`.
- Do not return content blocks from the body. Do not make callers parse prose for ids.
- `exec` carries immutable identity plus token. `signal` is the operational field. Treat `args` as readonly.
- Honor `exec.signal`. Cancel in-flight work when it fires. `timeoutMs` is cooperative; the registry cannot hard-kill same-process code.
- Throw for infrastructure failure. Represent a successful domain outcome in the value even when the renderer explains a non-ideal state (for example a non-zero exit).
- Optional `output.presentationMeta(args, value)` derives replayable JSON for UI cards. Skipped for nested Code dispatches.
- `exec.agent.inject({ content, source: { kind: 'plugin', plugin: '<name>' } })` appends durable context the next model request sees. It is not a wake-up. Guard disposed agents. First-party `todo_write` uses `exec.agent.session.append`.

## Long-running work

Gate `run_in_background` with producer config, then `ctx.jobs.start({ kind, label, owner: exec.agent, run })`. A successful background branch returns a typed handle such as `{ kind: 'background', jobId }`. Code Mode must never parse renderer prose to recover the id.

Once `ctx.jobs.start()` publishes the id, use a task-owned cancellation signal, not `exec.signal`. Later outer-call cancellation stops waiting; it does not kill published work. See `dsh-tool-bash`.

## Policy hooks (prefer these over baking policy into the tool)

- `tools/pre-execute` — allow / deny / ask
- `ctx.tools.guard()` — final monotonic deny
- `tools/execute` — deadline, retry, metrics
- `tools/post-execute` — replace presentation or value, block, attach context
- `tools/result` — observe the immutable outcome

## Code Mode

Every visible registered tool is `await tools.<name>(args)` with no extra work. Success resolves to the canonical value after policy, not Native render. Failure rejects with `ToolCallError` (`name`, `toolName`, `message` only).

## UI cards (optional, pure)

`presentCall(args)` and `presentResult(args, { content, isError, meta? })` return a `card`-tagged intent. They run on live streaming and session replay, so they must be pure: no I/O, no session state, no clock or random.

Card kinds in first-party tools: `generic`, `terminal` (bash), `diff` (fs write/edit), `search` (grep/glob, result only), `web` (search/fetch, result only).

A tool with no presenters gets a generic card. Malformed logged args must fall back, not throw. Tools import nothing from a UI package. Vocabulary lives in `dsh-tools`.

Docs: https://deepseek-harness.github.io/deepseek-harness/en/reference/cookbook/adding-a-tool
