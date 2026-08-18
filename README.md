# deepseek-plugin-skill

An Agent Skill for writing DeepSeek Harness plugins. This repo is self-contained: procedure, examples, and vendored upstream tutorials all live here. Do not fetch a live docs site to follow the skill.

## Layout

```
SKILL.md                         procedure
references/                      distilled contracts
examples/hello-tool/             installable JS bundle skeleton
vendor/SOURCE.md                 where the copy came from
vendor/docs/user/develop/basic/  first plugin, tool, config, publish
vendor/docs/user/develop/framework/
vendor/docs/cookbook/            (tool authoring reference, next commit if missing)
```

## What it teaches

- Plugin forms: function, object, class/Service
- Local load via `pnpm dsh web --patch` (absolute paths)
- `inject` + `ctx.tools.register(defineTool(...))`
- Schemastery `Config` (not a plain object)
- Effects / HMR / why a plugin stays PENDING
- Bundles vs profiles, `dsh plugin add`, git-install `prepare` + `allowBuilds`
- `dsh.client` web half
- Not hanging `dsh web` (PENDING, unbounded `fetch`, refresh / `pendingArrival`)
- Uninstall leaving resume and the model picker working (no leftover preset that `inject`s a gone service)
