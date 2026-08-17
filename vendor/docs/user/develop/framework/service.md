# Services and dependencies

A service is a capability one plugin exposes to other plugins. `inject` declares the services a plugin requires.

## What is a service?

In Harness, `tools`, `llm`, and `agents` are services. Each is a named capability mounted on `ctx`:

```ts
ctx.tools    // ToolRuntime service
ctx.llm      // LLM service
ctx.agents   // Agent service
```

Any plugin can provide a service for other plugins to consume.

## Consume a service

```ts
export const inject = ['tools']

export function apply(ctx: Context) {
  ctx.tools.register(/* ... */)
}
```

When `apply` runs, every service declared by `inject` is ready. If a service is not ready, the plugin waits instead of running.

## Provide a service

```ts
import { Service, type Context } from '@deepseek-ai/cordis'

export default class MetricsService extends Service {
  static inject = ['llm']

  constructor(ctx: Context) {
    super(ctx, 'metrics')
  }

  record(event: string, value: number) {
    // ...
  }
}
```

Consumers access it as `ctx.metrics`. Type it with declaration merging:

```ts
declare module '@deepseek-ai/cordis' {
  interface Context {
    metrics: MetricsService
  }
}
```

## Required and optional dependencies

```ts
// Required: the plugin does not load while the service is absent.
export const inject = ['tools']

// Optional: omit inject and query with ctx.get() at the use site.
export function apply(ctx: Context) {
  const metrics = ctx.get('metrics')
  metrics?.record('plugin_loaded', 1)
}
```

If a required service disappears, dependents dispose automatically and load again when the service returns.

## Service isolation

`cordis.yml` can isolate services so separate plugin groups see separate instances of the same service, using `@deepseek-ai/cordis-plugin-group` with `isolate: { shell: true }`.

## Other services plugins actually inject

These names appear in first-party plugins. Method lists can drift; prefer the TypeScript interface in a local harness checkout if you have one.

| inject / ctx.* | Role |
|---|---|
| `tools` | ToolRuntime: `register`, `presentAs`, `restrict`, `get`, `schemas`, `guard`, `execute`, `executionMode` |
| `llm` | LlmRuntime: `registerAdapter`, `listProviders`, `stream`, `prepareCall`, `listModels` |
| `agents` | Agent registry; tools also see `exec.agent` (`session.append`, `inject`) |
| `skills` | SkillRegistry: `registerProvider`, `register`, `list`, `snapshot`, `get` |
| `sessionProjections` | `register({ key, schema, init, apply, view, stateVersion })` |
| `jobs` | `start({ kind, label, owner, run })` |
| `cmdlineArgs` | CLI snapshot for surface-bundle startup plugins |
| `clientModules` | Web client module graph |
