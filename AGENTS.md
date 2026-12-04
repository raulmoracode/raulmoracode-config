# AGENTS.md

## What this repository is

Personal [OpenCode](https://opencode.ai) configuration, published so it can be restored
on any machine. It is not a plugin package: there is no build, no test suite and no
dependency install.

## Layout

| Path | Purpose |
| --- | --- |
| `opencode.json` | Global server config: skills catalog |
| `cli.json` | Terminal client config: theme, sidebar, disabled built-ins |
| `.opencode/opencode.json` | Project config template |

`opencode.json` and `.opencode/opencode.json` are intentionally the same: the first is
the global config, the second is copied into a project. `.opencode/` takes precedence
over `opencode.json` when both are present.

## Rules

- Server and project settings go in `opencode.json` or `.opencode/opencode.json`.
  Terminal settings (theme, keybinds, sidebar, tabs, footer) belong in `cli.json`.
  Never move one into the other: OpenCode ignores terminal keys in `opencode.json`.
- Keep every JSON file valid. `opencode.json` and `.opencode/opencode.json` use
  `https://opencode.ai/config.json`; `cli.json` uses `https://opencode.ai/v2/cli.json`.
- Do not commit `service.json`, credentials, tokens, `node_modules` or machine-specific
  absolute paths. Use `{env:VARIABLE}` for keys.
- Do not add plugin references that are not published on npm. A public config with a
  broken plugin reference fails to load. The six `@raulmoracode/opencode-*` plugins are
  not on npm yet; keep them out of the live config until they are.
- Keep the README in sync when a configuration value changes.
- The sidebar title is part of the sidebar frame, not a plugin. It cannot be removed
  while the sidebar stays visible; only `session.sidebar: "hide"` removes it.

## Checks

There is no test suite. Before committing:

```sh
jq empty opencode.json cli.json .opencode/opencode.json
git diff --check
```

## Git

- Conventional Commits, one logical change per branch.
- Every change goes through issue -> branch -> pull request, following the raulmoracode
  `git-workflow` flow. Never commit directly to `main`.
- Use `Closes #N` in the pull request body.
