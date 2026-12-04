# raulmoracode-config

Personal [OpenCode](https://opencode.ai) configuration, versioned so it can be
restored on any machine.

## File map

| File | Destination | What it configures |
| --- | --- | --- |
| `opencode.json` | `~/.config/opencode/opencode.json` | Global: skills catalog |
| `cli.json` | `~/.config/opencode/cli.json` | Terminal client: theme and footer |
| `.opencode/opencode.json` | `<project>/.opencode/opencode.json` | Project: same catalog |

`opencode.json` configures the server and the project. `cli.json` configures the
terminal only and **cannot** be placed inside `opencode.json`: OpenCode ignores
those keys there.

## Global install

```sh
mv ~/.config/opencode ~/.config/opencode.bak 2>/dev/null
git clone https://github.com/raulmoracode/raulmoracode-config.git ~/.config/opencode
```

If you would rather not clone into the config directory, copy just the two files:

```sh
cp opencode.json cli.json ~/.config/opencode/
```

## Per-project install

```sh
mkdir -p .opencode
cp ~/.config/opencode/.opencode/opencode.json .opencode/opencode.json
```

The file under `.opencode/` takes precedence over the project's `opencode.json`.
When you work inside this repo, OpenCode loads both.

## Terminal

`cli.json` sets the `gruvbox` theme and disables the prompt footer that shows
`98.8K (10%) · ctrl+p commands`:

```json
"plugins": ["-opencode.prompt.footer"]
```

The `~/...:main` on the left is rendered by the prompt itself and has no setting.
If the directive does not take effect on your version, use the documented form:

```json
"plugins": ["*", "-opencode.prompt.footer"]
```

## Plugins

The six plugins from [`raulmoracode-plugins`](https://github.com/raulmoracode/raulmoracode-plugins)
are **not published to npm yet** (the registry returns 404 for all six), so they
are not part of the live `opencode.json`: a public config with broken references
fails to load. Once they are published, add this:

```json
"plugins": [
  "@raulmoracode/opencode-require",
  "@raulmoracode/opencode-policy",
  "@raulmoracode/opencode-path",
  "@raulmoracode/opencode-doctor",
  "@raulmoracode/opencode-usage",
  "@raulmoracode/opencode-git"
]
```

Published sidebar plugins that are ready to use:

```json
"plugins": [
  "@streetturtle/opencode-context-progress",
  "@streetturtle/opencode-session-tokens"
]
```

`@streetturtle/opencode-open-in` will be replaced by the `opencode-vscode` plugin
from `raulmoracode-plugins` once it is finished.

## Secrets

Do not version `service.json`, credentials, or `node_modules`: they are listed in
`.gitignore`. For keys, use `{env:VARIABLE}` inside `opencode.json`, never the
inline value.
