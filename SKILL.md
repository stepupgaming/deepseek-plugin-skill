---
name: deepseek-plugin
description: Use when creating, debugging, packaging, or publishing a DeepSeek Harness plugin. Also when the user mentions apply(ctx), defineTool, cordis.yml, dsh plugin add, or a DSH bundle.
---

# DeepSeek Harness Plugin

Write a Harness plugin that actually loads. A plugin is a TypeScript (or JS) module that exports `apply(ctx)`. Cordis calls `apply` and the plugin registers tools, services, listeners, or other capabilities on `ctx`.

This skill covers the official path: local `--patch` load, then tool, then Config, then an installable bundle. Do not invent APIs. If a service method is not in this skill, read the generated region on that service subsystem page or the TypeScript interface in deepseek-ai/deepseek-harness.

## When to Use

- Make a DeepSeek Harness / DSH plugin
- Register a model-callable tool, accept cordis.yml config, or ship a bundle
- Debug a plugin that stays PENDING, fails to load, or does not appear after dsh plugin add
- Do not use for editing Harness core, or a script that will never be loaded by Cordis

## Prerequisites

- A Harness checkout that finished the run-from-source path, or an installed `dsh` CLI
- Node + pnpm
- Types from `@deepseek-ai/cordis`, `@deepseek-ai/dsh-tools`, `@deepseek-ai/schemastery`

## How to Run

Default to function form plus a local `--patch` overlay. Package as a bundle only after the plugin loads in the Web UI.

Read `references/tool-dsl.md` when registering a tool.
Read `references/bundle-and-profile.md` when packaging or installing.
Read `references/lifecycle.md` when the plugin never becomes ACTIVE, or when writing a service.
Copy `examples/hello-tool/` for a shippable bundle skeleton.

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

Cordis waits until every injected service exists. A tool plugin also needs the `systemPrompt` provider in the composition (`@deepseek-ai/dsh-tools` injects it). Without it the tools plugin stays PENDING.

Optional services: skip `inject` and use `ctx.get('metrics')`.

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

Ask the Web UI: Use the greet tool to greet Ada. Expect `Hello, Ada!`.

### 5. Accept configuration

Export a Config interface and a same-named Schemastery schema. A plain object is not a Standard Schema.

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

A bundle is an npm package with `dsh.bundle` (what this package contributes). A profile is `$DSH_HOME/profiles/<name>` with `dsh.profile` (which bundles, in what order). You author bundles. Users boot profiles.

```
hello-plugin/
├── package.json
├── cordis.patch.yml
└── index.js
```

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

## Pitfalls

- Relative plugin paths in a `--patch` overlay. Dev load needs an absolute path.
- Missing `inject: ['tools']`, or injecting a service that never mounts.
- `export const Config = { ... }` instead of a Schemastery schema.
- Returning content blocks from `execute`.
- Forgetting `dsh.bundle` so `dsh plugin add` installs a dead library.
- Assuming git install runs `build`.
- Hardcoding values two deploys would set differently.
- Hand-maintaining a list of built-in service methods.

## Verification

- Local: Web UI starts, console shows the load line, and a tool can be called by name.
- Bundle: `dsh --profile <name> --dump-config` shows `# == <package>`.
- Config: a bad value fails the load; a good value hot-replaces cleanly.
- Unload/HMR: tools and listeners disappear with the plugin.

## Official docs

- https://deepseek-harness.github.io/deepseek-harness/en/develop/basic/
- https://deepseek-harness.github.io/deepseek-harness/en/develop/basic/tool
- https://deepseek-harness.github.io/deepseek-harness/en/develop/basic/config
- https://deepseek-harness.github.io/deepseek-harness/en/develop/basic/publish
- https://deepseek-harness.github.io/deepseek-harness/en/reference/cookbook/adding-a-tool
- https://deepseek-harness.github.io/deepseek-harness/en/develop/framework/
- https://github.com/deepseek-ai/deepseek-harness
