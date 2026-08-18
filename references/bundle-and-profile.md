# Bundles, profiles, and install

Source: https://deepseek-harness.github.io/deepseek-harness/en/develop/basic/publish

## Two manifests

Both live under the `dsh` key of a `package.json`. Nothing is both a bundle and a profile. Never write `dsh.profile` by hand.

Bundle (what you ship):

```json
{
  "name": "dsh-hello-plugin",
  "version": "0.1.0",
  "type": "module",
  "main": "index.js",
  "files": ["index.js", "cordis.patch.yml"],
  "dsh": { "bundle": { "patch": "./cordis.patch.yml" } }
}
```

Keep `package.json` `name`, `export const name`, and `cordis.patch.yml` `id` / `name` in sync.

Profile (what the user boots). `dsh plugin` maintains it. Profiles live under `$DSH_HOME/profiles/<name>`.

`dsh web` and `bunx @deepseek-ai/dsh web` are `--profile web`. Only that folder’s bundles run in the GUI. `dsh plugin --profile demo add ./pkg` does not affect `dsh web`. See `references/web-boot.md` before adding a bundle to `web`.

Official in-repo bundles (`@deepseek-ai/dsh-base`, `@deepseek-ai/dsh-web-app`) use the same `dsh.bundle.patch` shape.

TypeScript starter with `prepare` already wired: https://github.com/bugmaker2/dsh-plugin-template (`engines.node`: `^22.19 || >=24`, `engines.dsh`: `>=0.1.0-rc.6`).

## Patch rows

Dev overlay (`--patch`) can point at an absolute TypeScript path.

Bundle patch rows point at the package name so Node resolution finds the installed code:

```yaml
- insert:
    - id: hello
      name: dsh-hello-plugin
```

A package with no `dsh.bundle` is a library. `dsh plugin` installs it, warns, and activates no layer.

## Commands

```sh
dsh plugin --profile demo add ./hello-plugin
dsh plugin --profile demo add github:you/hello-plugin
dsh plugin --profile demo add github:you/hello-plugin#<sha>
dsh plugin --profile demo add your-npm-package
dsh plugin --profile demo add ./hello-plugin-0.1.0.tgz
dsh plugin --profile demo remove dsh-hello-plugin
dsh --profile demo --dump-config
dsh --profile demo
```

`remove` drops the bundle from the profile. It does not delete `$DSH_HOME/.agent-presets` or rewrite old sessions. After remove, those sessions must still resume and the model picker must still work. See `references/uninstall.md`.

First `add` initializes the profile with `@deepseek-ai/dsh-base` as bundle 0.

## Layer order

1. Each name in `dsh.profile.bundles`, list order (`@deepseek-ai/dsh-base` first)
2. Profile `cordis.patch.yml`
3. `$DSH_HOME/cordis.patch.yml`
4. Each `--patch` overlay, argv order

Later layers win per row. A patch replaces a row's entire `config` — it does not deep-merge. Override by `id` only if you restate every key the row needs.

In-box bundle names resolve from the dsh install. pnpm only manages out-of-tree packages.

## Git-install catch

`dsh plugin add github:you/pkg` fetches source. `build` does not run.

Author: a self-contained `prepare` that emits the published entry points (see turtle-ui). No monorepo project references.

User: pnpm >= 10 refuses `prepare` until allowlisted in the profile `pnpm-workspace.yaml`:

```yaml
allowBuilds:
  dsh-hello-plugin: true
```

That is unsandboxed install-time code execution. Pin a commit. Prefer npm or `pnpm pack` if you do not want users to allow a build.

## Web UI half (`dsh.client`)

A client module needs **both** the `dsh.client` field and `exports["./client"]` pointing at the built bundle. Missing or malformed client JS fails the web boot fiber.

```json
{
  "dsh": {
    "client": {
      "platform": "web",
      "inject": ["@deepseek-ai/dsh-client-runtime", "@deepseek-ai/dsh-client-locale"],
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

Real examples: `packages/client/ui-tool` (inject edges, no `immediately`) and `packages/client/hmr` (`immediately: true`). Exporting `./client` types without `dsh.client` is type projection only, not a web bundle.

## Marketplace

Community index watches the GitHub topic `dsh-plugin`. Also declare the DSH contract in `package.json` (`dsh.bundle` / `dsh.client`, or depend on `@deepseek-ai/cordis` / `@deepseek-ai/dsh-*`). Topic without a contract is flagged as not a DSH plugin.
