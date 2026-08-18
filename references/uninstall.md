# Uninstall must leave the GUI usable

`dsh plugin remove` drops your bundle from the profile. It does **not** delete `$DSH_HOME` files you wrote, and it does **not** rewrite old sessions. If those leftovers fail to remount, the GUI shows **Model operation failed** and the user cannot send or pick a model. That is a broken harness. Treat it as a ship-blocker.

There is no uninstall hook. Anything you persist outside the profile outlives you.

## What goes away vs what stays

Goes away with the bundle:

- Your `cordis.patch.yml` rows (inserts, disabled stock rows, config overrides)
- Your package on the profile's bundle list
- Services you `provide()`

Stays after remove:

- `$DSH_HOME/.agent-presets/<id>/` (`ctx.agentPresets.copy()` or any write there)
- Session headers and `agent-preset/selected` events that name that id
- `$DSH_HOME/settings.yaml` keys you wrote (`agent-presets.default`, `permission.defaultPreset`, …)

A session remounts the preset it last ran. `mount()` rejects any row still waiting for a service. `export const inject = ['yourService']` in a leftover preset is a permanent resume failure, surfaced as **Model operation failed**.

## Do not persist a composition that needs you

- Do not call `agentPresets.copy()` (or mkdir under `.agent-presets`) from `apply`.
- Do not set `agent-presets` `default:` to your id in a host patch or in settings. New chats then remember your preset.
- If you ship an `agent.cordis.yml`, every row that names your package must still activate when your host service is gone: omit the row, mark it `disabled: true`, or use `ctx.get('yourService')` with no `inject`.
- Prefer a host-plane `insert` of your tool. It vanishes on remove. Sessions on `standard` keep working.

If a leftover preset already exists, disable every plugin-owned row in that file. Do not delete the directory while sessions still name it — they then fail with `preset not found`.

## Do not hijack the host plane on `web`

A community plugin on `dsh web` must not:

- Disable stock `subprocess`, `fs-sandbox`, `bash-sandbox`, or `pwsh-sandbox`
- Rewrite `sandbox-policy`, `approval`, or `permission` for the whole process
- Change `agent-presets` `default`

Those patches apply to every session in that process, not only people who picked your feature. Replace the host plane only on a dedicated profile.

## Verify

1. `dsh plugin --profile web add <this>`
2. Restart, create a chat, send one turn, pick a model
3. `dsh plugin --profile web remove <this>`
4. Restart
5. Open that same chat, send, and pick a different model. Both must work.

**Model operation failed**, `failed to mount`, or `preset not found` after remove is a fail.
