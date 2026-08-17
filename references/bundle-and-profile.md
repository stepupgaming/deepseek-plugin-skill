# Bundles, profiles, and install

Source: https://deepseek-harness.github.io/deepseek-harness/en/develop/basic/publish

## Two manifests

Both live under the `dsh` key of a `package.json`.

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

Profile (what the user boots). Never write this by hand — `dsh plugin` maintains it. Profiles live under `$DSH_HOME/profiles/<name>`.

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

## Marketplace

Community index watches the GitHub topic `dsh-plugin`. Also declare the DSH contract in `package.json` (`dsh.bundle` / `dsh.client`, or depend on `@deepseek-ai/cordis` / `@deepseek-ai/dsh-*`). Topic without a contract is flagged as not a DSH plugin.
