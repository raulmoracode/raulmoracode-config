# raulmoracode-config

Configuración personal de [OpenCode](https://opencode.ai), versionada para poder
restaurarla en cualquier máquina.

## Mapa de archivos

| Archivo | Dónde va | Qué configura |
| --- | --- | --- |
| `opencode.json` | `~/.config/opencode/opencode.json` | Global: catálogo de skills |
| `cli.json` | `~/.config/opencode/cli.json` | Cliente terminal: tema y footer |
| `.opencode/opencode.json` | `<proyecto>/.opencode/opencode.json` | Proyecto: mismo catálogo |

`opencode.json` configura el servidor y el proyecto. `cli.json` configura solo el
terminal y **no** se puede poner dentro de `opencode.json`: OpenCode ignora esas
claves ahí.

## Instalación global

```sh
mv ~/.config/opencode ~/.config/opencode.bak 2>/dev/null
git clone https://github.com/raulmoracode/raulmoracode-config.git ~/.config/opencode
```

Si prefieres no clonar dentro del directorio de configuración, copia solo los dos
archivos:

```sh
cp opencode.json cli.json ~/.config/opencode/
```

## Instalación por proyecto

```sh
mkdir -p .opencode
cp ~/.config/opencode/.opencode/opencode.json .opencode/opencode.json
```

El archivo de `.opencode/` tiene prioridad sobre el `opencode.json` del proyecto.
Cuando trabajas dentro de este repo, OpenCode carga ambos.

## Terminal

`cli.json` fija el tema `gruvbox` y desactiva el footer del prompt, el que muestra
`98.8K (10%) · ctrl+p commands`:

```json
"plugins": ["-opencode.prompt.footer"]
```

El `~/...:main` que queda a la izquierda lo pinta el propio prompt y no tiene ajuste.
Si la directiva no surte efecto en tu versión, usa la forma documentada:

```json
"plugins": ["*", "-opencode.prompt.footer"]
```

## Plugins

Los seis plugins de [`raulmoracode-plugins`](https://github.com/raulmoracode/raulmoracode-plugins)
todavía **no están publicados en npm** (el registro devuelve 404 para los seis), así
que no van en el `opencode.json` vivo: una config pública con referencias rotas falla
al cargar. Cuando se publiquen, añade esto:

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

Plugins de sidebar publicados y ya usables:

```json
"plugins": [
  "@streetturtle/opencode-context-progress",
  "@streetturtle/opencode-session-tokens"
]
```

`@streetturtle/opencode-open-in` se sustituirá por el plugin `opencode-vscode` de
`raulmoracode-plugins` cuando esté terminado.

## Secretos

No versionar `service.json`, credenciales ni `node_modules`: están en `.gitignore`.
Para claves usa `{env:VARIABLE}` dentro de `opencode.json`, nunca el valor inline.
