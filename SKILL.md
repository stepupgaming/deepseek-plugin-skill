---
name: deepseek-plugin
description: Use when creating, debugging, packaging, or publishing a DeepSeek Harness plugin. Also when the user mentions apply(ctx), defineTool, cordis.yml, dsh plugin add, or a DSH bundle.
---

# DeepSeek Harness Plugin

Write a Harness plugin that actually loads. A plugin is a TypeScript (or JS) module that exports `apply(ctx)`. Cordis calls `apply` and the plugin registers tools, services, listeners, or other capabilities on `ctx`.

This skill is self-contained. Follow this file plus `references/`, `examples/`, and `vendor/`. Do not fetch a live docs site or an upstream repo to complete the procedure. If a service method is not listed here, use a local harness checkout's TypeScript interface when you have one; otherwise stay inside `vendor/docs/user/develop/framework/service.md`.

## When to Use

- Make a DeepSeek Harness / DSH plugin
- Register a model-callable tool, accept cordis.yml config, or ship a bundle
- Debug a plugin that stays PENDING, fails to load, does not appear after dsh plugin add, leaves `dsh web` on **Loading plugins…**, or leaves **Model operation failed** after `dsh plugin remove`
- Do not use for editing Harness core, or a script that will never be loaded by Cordis

## Prerequisites

- A Harness checkout that finished the run-from-source path, or an installed `dsh` CLI
- Node + pnpm (typical engines: Node `^22.19 || >=24`, `dsh >= 0.1.0-rc.6`)
- Types from `@deepseek-ai/cordis`, `@deepseek-ai/dsh-tools`, `@deepseek-ai/schemastery`

## How to Run

Default to function form plus a local `--patch` overlay. Package as a bundle only after the plugin loads in the Web UI. `dsh web` is `--profile web`: only bundles on that profile run in the GUI process. See `references/web-boot.md` before `dsh plugin --profile web add`.

Read files in this skill only:

- `vendor/docs/user/develop/basic/index.md` — first plugin
- `vendor/docs/user/develop/basic/tool.md` — greet tool
- `vendor/docs/user/develop/basic/config.md` — Config / Schemastery
- `vendor/docs/user/develop/basic/publish.md` — bundle + dsh plugin add
- `vendor/docs/user/develop/framework/index.md` — lifecycle
- `vendor/docs/user/develop/framework/service.md` — inject / provide
- `references/tool-dsl.md` — defineTool contract
- `references/bundle-and-profile.md` — packaging, profiles, what `dsh web` boots
- `references/lifecycle.md` — PENDING / HMR
- `references/web-boot.md` — do not hang the Web GUI (PENDING, unbounded `fetch`, refresh)
- `references/uninstall.md` — remove must not block resume or model pick
- `examples/hello-tool/` — shippable JS bundle skeleton

## Procedure

### 1. Decide the shape

- Register tools / listeners / effects: function module (`export function apply`)
- Same, plus name/inject on one object: object form (`export default { name, inject, apply }`)
- Expose a named service on `ctx` for other plugins: class form (`export default class X extends Service`)

Function form is enough in most cases.

### 2. Scaffold a local plugin

From the Harness repo root:

```sh
mkdir -p scratch-plugin/src
pwd
```

`scratch-plugin/src/my-plugin.ts`:

```ts
import type { Context } from '@deepseek-ai/cordis'

export const name = 'hello-plugin'

export function apply(ctx: Context) {
  console.log('[hello-plugin] plugin loaded!')
}
```

`scratch-plugin/cordis.yml`. The plugin path must be absolute. A patch does not change the profile directory the loader resolves from:

```yaml
- insert:
    - id: hello
      name: '/absolute/path/to/deepseek-harness/scratch-plugin/src/my-plugin.ts'
```

Load it:

```sh
pnpm dsh web --patch ./scratch-plugin/cordis.yml
```

Open http://127.0.0.1:3080. Startup must print `[hello-plugin] plugin loaded!`.

### 3. Declare dependencies before you touch a service

```ts
export const inject = ['tools']

export function apply(ctx: Context) {
  ctx.tools.register(/* defineTool(...) */)
}
```

Cordis waits until every injected service exists. A tool plugin also needs the `systemPrompt` provider in the composition (`@deepseek-ai/dsh-tools` injects it). Without it the tools plugin stays PENDING. A PENDING fiber on `dsh web` never times out — the browser stays on **Loading plugins…**. Optional services: `ctx.get('name')`, not `inject`.

Services plugin authors actually inject: `tools`, `llm`, `agents`, `skills`, `sessionProjections`, `jobs`, `cmdlineArgs`, `clientModules`. Optional: skip `inject` and use `ctx.get('metrics')`.

### 4. Register a tool

```ts
import type { Context } from '@deepseek-ai/cordis'
import { defineTool } from '@deepseek-ai/dsh-tools'

export const name = 'greet-tool'
export const inject = ['tools']

export function apply(ctx: Context) {
  ctx.tools.register(defineTool({
    name: 'greet',
    description: 'Greet someone by name.',
    parameters: {
      name: { type: 'string', required: true, description: 'The name to greet' },
    },
    output: {
      schema: { type: 'string' },
      render: (_args, value) => [{ type: 'text', text: value }],
    },
    async execute(args) {
      return `Hello, ${args.name}!`
    },
  }))
}
```

Rules that bite:

- `execute` returns the canonical JSON value declared by `output.schema`. Do not return content blocks from the body.
- `output.render` turns that value into model-facing content.
- Honor `exec.signal`. Treat `args` as readonly.
- Throw for infrastructure failure. A successful-but-ugly domain result still belongs in the canonical value.
- Registration is an effect: unload unregisters the tool. Do not mutate the definition after register.
- Code Mode gets `await tools.<name>(args)` for free. Design `output.schema` as a programmatic API.
- Do not register the reserved name `run_code`. Duplicate names in one layer fail.

Ask the Web UI: Use the greet tool to greet Ada. Expect `Hello, Ada!`.

### 5. Accept configuration

Export a Config interface and a same-named Schemastery schema. A plain object is not a Standard Schema. First-party plugins often import Schemastery as `z`.

```ts
import Schema from '@deepseek-ai/schemastery'

export interface Config {
  greeting: string
  maxRetries: number
}

export const Config: Schema<Config> = Schema.object({
  greeting: Schema.string().default('Hello'),
  maxRetries: Schema.number().default(3),
})

export function apply(ctx: Context, config: Config) {}
```

Anything two deployments may set differently is a config field. Invalid config must fail the load.

```yaml
- insert:
    - id: hello
      name: './src/my-plugin.ts'
      config:
        greeting: 'Hi there'
        maxRetries: 5
```

A config edit hot-replaces the plugin. Effects keep the old tools from leaking.

### 6. Clean up

`ctx.on`, `ctx.tools.register`, and `ctx.llm.registerAdapter` unwind on unload. For a socket or timer, return a disposer from `ctx.effect()`. Order-dependent async cleanup belongs in one disposer, awaited serially.

### 7. Package as a bundle

A bundle is an npm package with `dsh.bundle` (what this package contributes). A profile is `$DSH_HOME/profiles/<name>` with `dsh.profile` (which bundles, in what order). You author bundles. Users boot profiles. Never write `dsh.profile` by hand.

Keep these three strings in sync: `package.json` `name`, `export const name`, and `cordis.patch.yml` `id` / `name`.

```
hello-plugin/
├── package.json
├── cordis.patch.yml
└── index.js
```

TypeScript packages add `src/index.ts`, a `prepare` build into `lib/`, and `files: ["lib", "cordis.patch.yml"]`.

See `examples/hello-tool/` and `references/bundle-and-profile.md`.

```sh
dsh plugin --profile demo add ./hello-plugin
dsh --profile demo --dump-config
dsh --profile demo
```

Later layers win per row. A patch replaces the entire `config` object; it does not deep-merge. If you override a row by `id`, restate every key that row needs.

### 8. Ship from git or npm

```sh
dsh plugin --profile demo add github:you/hello-plugin
```

Git installs source, not `lib/`. Ship a self-contained `prepare` script if the package is TypeScript. The user must allowlist it in the profile `pnpm-workspace.yaml` under `allowBuilds` (pnpm >= 10). Pin a commit. Prefer npm or `pnpm pack` if you do not want users to allow a build.

Marketplace: GitHub topic `dsh-plugin` plus a `dsh` field (or a `@deepseek-ai/cordis` / `@deepseek-ai/dsh-*` dependency). Topic alone is not enough.

### 9. Web UI half (only if the plugin has client UI)

A web half needs **both** `dsh.client` and `exports["./client"]` pointing at the built client bundle. Missing either fails the web boot fiber.

```json
{
  "dsh": {
    "client": {
      "platform": "web",
      "inject": ["@deepseek-ai/dsh-client-runtime"],
      "immediately": true
    }
  },
  "exports": {
    "./client": {
      "types": "./lib/types/client/index.d.ts",
      "default": "./lib/client.js"
    }
  }
}
```

`immediately: true` loads the client module at boot (used by HMR). Most UI plugins omit it and list inject edges instead. Do not combine `immediately: true` with a long-lived same-origin HTTP connection (EventSource). Exporting `./client` types without `dsh.client` is not a web bundle.

### 10. Survive uninstall

`dsh plugin remove` has no uninstall hook. Files you wrote under `$DSH_HOME` and the preset id stored on old sessions stay. If a leftover preset row `inject`s a service only this plugin provides, remount fails, the GUI shows **Model operation failed**, and the user cannot send or pick a model.

Do not `agentPresets.copy()`, do not steal `agent-presets.default`, do not disable stock host rows on `web`. Full rules and the add/remove/resume check: `references/uninstall.md`.

## Pitfalls

- Relative plugin paths in a `--patch` overlay. Dev load needs an absolute path.
- Missing `inject: ['tools']`, or injecting a service that never mounts (PENDING forever on `dsh web`).
- `apply` / a Service constructor `await`ing an unbounded `fetch` or throwing `DUPLICATE_ADAPTER` so a sibling that injects you never starts.
- `dsh plugin --profile web add` for a bundle whose mount is not instant — that process also serves the GUI scripts.
- `immediately: true` plus EventSource/extra fetches on the same origin as `/plugins/…/client.js` (refresh then spins).
- Writing `$DSH_HOME/.agent-presets` or setting `agent-presets.default` to your id (survives `dsh plugin remove`; leftover `inject` of your service blocks resume and model pick).
- Disabling stock host rows (`subprocess`, `fs-sandbox`, shells, `approval`, `permission`) on `web`.
- `export const Config = { ... }` instead of a Schemastery schema.
- Returning content blocks from `execute`.
- Registering the reserved tool name `run_code`.
- Forgetting `dsh.bundle` so `dsh plugin add` installs a dead library.
- Writing `dsh.profile` by hand.
- Assuming git install runs `build`.
- `dsh.client` without `exports["./client"]` (or the reverse).
- Hardcoding values two deploys would set differently.
- Leaving this skill to fetch a live website. Use `vendor/` instead.

## Verification

- Local: Web UI starts, console shows the load line, and a tool can be called by name. Refresh must return to the UI, not sit on **Loading plugins…**.
- Bundle: `dsh --profile <name> --dump-config` shows `# == <package>`.
- Config: a bad value fails the load; a good value hot-replaces cleanly.
- Unload/HMR: tools and listeners disappear with the plugin.
- Uninstall: after `dsh plugin remove` and a restart, the same session resumes and the model picker works. See `references/uninstall.md`.

## In-repo sources

All teaching material lives in this skill. Upstream copy pinned in `vendor/SOURCE.md` (harness commit `99f6f02`, MIT).
