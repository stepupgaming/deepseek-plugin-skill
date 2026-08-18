# Do not hang `dsh web`

`dsh web` (same as `dsh --profile web` or `bunx @deepseek-ai/dsh web`) boots **one Node process**. That process both runs every host plugin in the `web` profile **and** serves the browser the `/plugins/…/client.js` files the GUI needs. If that process is stuck or its plugin tree never settles, the browser stays on **Loading plugins…** forever. There is no timeout.

A **profile** is a named folder under `$DSH_HOME/profiles/<name>/` that lists which bundles to load. `dsh web` only loads `profiles/web`. Plugins installed with `dsh plugin --profile other add …` do not run in the GUI.

## Host plugins (no `dsh.client`)

These rules are why a tools-only bundle can still freeze the GUI.

- `apply` / a Service constructor must return quickly. Do not `await` an unbounded `fetch`, `stat` of a missing network drive, or a child process that might never exit.
- Bound every outbound HTTP call (catalog, auth, health) with `AbortSignal` (about 2s is enough for discovery). Treat abort as empty/skip, not a throw from `apply`.
- `export const inject = ['foo']` (or `static inject`) means this plugin **never starts** until `foo` exists. If `foo` failed to mount, this fiber stays PENDING with no timeout and `dsh web` never leaves the spinner. Optional deps: `ctx.get('foo')` and handle `undefined`.
- `ctx.llm.registerAdapter(['openai'], …)` throws `DUPLICATE_ADAPTER` if that route is taken. Catch it and skip; do not fail the whole plugin. A dead provider plugin plus a sibling that `inject`s it is a permanent PENDING pair.
- Keep `apply` side-effect free of first-use work: open SQLite, probe GPUs, walk trees, and discover models on first tool call, not at mount.

## Client plugins (`dsh.client`)

- Do not set `immediately: true` unless the module must exist before any other client plugin. `immediately` plus a long-lived HTTP connection to the same origin (EventSource, extra fetches) competes with the other `/plugins/…/client.js` downloads. A refresh then queues those scripts behind the old tab’s sockets; the loader waits on `pendingArrival` forever.
- Prefer listing `inject` edges and omitting `immediately`.
- A client bundle that never calls `window.__ModuleLoader__.load` after its script `load` event leaves that id in `pendingArrival`. The shell never settles.

## Debug a stuck spinner

1. Confirm which profile is running: `dsh web` → `web`. `dsh --profile web --dump-config` lists every host row (`# == <bundle>`).
2. One `dsh`/`bunx` process, one tab on http://127.0.0.1:3080. Extra tabs keep EventSource/sockets on port 3080.
3. Restart after any profile edit. A running server does not reread `cordis.patch.yml`.
4. In the browser console, `window.__DSH_MODULES__`: `pendingArrival` keys are client scripts that have not registered a factory; empty + spinner means a fiber is PENDING/LOADING (host or client inject).
5. If only your bundle is new and the GUI hangs, take it off `web` (`dsh plugin --profile web remove <package>`) and add it to a non-web profile until `apply` cannot block.

## Verify a bundle is safe on `web`

- `dsh plugin --profile web add <path>` then **restart** `dsh web`.
- First paint leaves **Loading plugins…** in under a few seconds. Refresh must do the same, not spin forever.
- `dsh --profile web --dump-config` shows `# == <package>` and no row of yours stuck needing a service you do not provide.
