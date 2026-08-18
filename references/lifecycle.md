# Lifecycle, services, plugin forms

Sources: Plugins and lifecycle, Services, Your first plugin.

## Fiber states

PENDING (an inject service is not ready) to LOADING (`apply` running) to ACTIVE. `apply` throw goes FAILED. Unload is UNLOADING then DISPOSED.

If a required service disappears, dependents go ACTIVE to DISPOSED and reload when it returns.

On `dsh web`, PENDING has no timeout: the browser stays on **Loading plugins…**. See `references/web-boot.md`.

A leftover **preset** row that stays PENDING is a different failure: session remount rejects, the GUI shows **Model operation failed**, and the user cannot send or pick a model. See `references/uninstall.md`.

A tool plugin that injects `tools` also needs the `systemPrompt` provider in the composition. `@deepseek-ai/dsh-tools` injects it. Without it the tools plugin stays PENDING.

## Three forms

- Function: `export function apply(ctx)`
- Object: `export default { name, inject, apply }`
- Class: `export default class MyService extends Service` with `static inject` and `super(ctx, 'myService')`

Use class form when the plugin provides a service. Type it with declaration merging on `interface Context`.

Required dep: `export const inject = ['tools']`.
Optional dep: `ctx.get('metrics')` and handle undefined.

## What unloads automatically

- `ctx.on(event, handler)`
- `ctx.tools.register(tool)`
- `ctx.llm.registerAdapter(names, adapter)`
- `ctx.effect(() => disposer)`

Custom resources (sockets, intervals) go in `ctx.effect`. Multiple async disposers start in reverse order but run concurrently. Serialize order-dependent cleanup inside one disposer.

`ctx.plugin(child)` creates a child Fiber. `await fiber.dispose()` unloads registrations and children.

## HMR

With `@deepseek-ai/cordis-plugin-hmr` in `cordis.yml`, a source edit unloads, disposes, then runs the new `apply`.

## Isolation

`cordis.yml` can wrap groups with `@deepseek-ai/cordis-plugin-group` and `isolate` so two plugins see separate instances of the same service.

## Built-in services

Harness documents `ctx.tools`, `ctx.llm`, and `ctx.agents` as the ones plugin authors meet first. Do not keep a second static list of methods. Read the generated subsystem pages (or the TypeScript interface) when you need a method that is not in this skill.
