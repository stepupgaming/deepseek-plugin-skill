# deepseek-plugin-skill

An [Agent Skill](https://agentskills.io) for writing [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) plugins.

Point an agent at this repo (or drop `SKILL.md` into its skills directory) when you want it to create, debug, package, or publish a DSH plugin.

## What it teaches

- Plugin forms: function, object, class/Service
- Local load via `pnpm dsh web --patch` (absolute paths)
- `inject` + `ctx.tools.register(defineTool(...))`
- Schemastery `Config` (not a plain object)
- Effects / HMR / why a plugin stays PENDING
- Bundles vs profiles, `dsh plugin add`, git-install `prepare` + `allowBuilds`
- Marketplace topic `dsh-plugin`

## Layout

```
SKILL.md
references/tool-dsl.md
references/bundle-and-profile.md
references/lifecycle.md
examples/hello-tool/
```

## Official docs this was distilled from

- https://deepseek-harness.github.io/deepseek-harness/en/develop/basic/
- https://deepseek-harness.github.io/deepseek-harness/en/develop/basic/tool
- https://deepseek-harness.github.io/deepseek-harness/en/develop/basic/config
- https://deepseek-harness.github.io/deepseek-harness/en/develop/basic/publish
- https://deepseek-harness.github.io/deepseek-harness/en/reference/cookbook/adding-a-tool
- https://github.com/deepseek-ai/deepseek-harness

Examples match the official tutorials. Service method lists are intentionally not duplicated — use the generated subsystem pages.
