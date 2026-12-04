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

`cli.json` sets the `gruvbox` theme and disables two built-in blocks:

```json
"plugins": ["-opencode.prompt.footer", "-opencode.sidebar.context"]
```

- `-opencode.prompt.footer` removes the prompt footer (`98.8K (10%) · ctrl+p commands`).
  The `~/...:main` on the left is rendered by the prompt itself and has no setting.
- `-opencode.sidebar.context` removes the built-in `Context / tokens / % used` block,
  leaving the sidebar free for TUI plugins.

The sidebar stays visible. Its session title is part of the sidebar frame, not a
plugin, so it has no setting; the only way to remove it is to hide the whole sidebar
with `session.sidebar: "hide"`, which also removes the space for plugins.

If a plugin directive does not take effect on your version, use the documented form:
`"plugins": ["*", "-opencode.prompt.footer", "-opencode.sidebar.context"]`.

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

## Secrets

Do not version `service.json`, credentials, or `node_modules`: they are listed in
`.gitignore`. For keys, use `{env:VARIABLE}` inside `opencode.json`, never the
inline value.
