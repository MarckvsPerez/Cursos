# 02 · Atajos del *prompt* y comandos iniciales (`/config`, `/permissions`, `/statusline`, `/doctor`)

> Hoja de atajos de Claude Code, símbolos especiales del *prompt* (`!`, `@`, `&`, `#`, `/`) y primeros *slash commands* de configuración. Idea transversal: **todo lo que pase por Claude consume contexto y *tokens*; haz fuera lo que puedas**.

## Hoja de atajos
- El material adjunto enlaza a un repositorio de GitHub con varias hojas de atajos, entre ellas la de Claude Code.
- Cambia con frecuencia: hay comandos nuevos, renombrados y eliminados.
- Existe versión en **colores blancos** para imprimir sin gastar tinta.
- Con el uso se vuelve segunda naturaleza y deja de hacer falta.

## Símbolos del *prompt* (no son *slash commands*)

| Símbolo | Función |
|---------|---------|
| `!` | Modo *shell*. Lo escrito pasa a formar parte del **contexto**. Se puede concatenar para mandar la tarea al *background*. |
| `/` | *Slash commands*. Incluye *skills* instaladas (p. ej. `caveman`); muestra las usadas recientemente. |
| `@` | Enfatizar un archivo o directorio (también ocultos como `.git`). Da **foco** a Claude. |
| `&` | Enviar la tarea a segundo plano; se revisa después. |
| `#` | Comentario rápido que afecta a la memoria, **global** o de **proyecto**. También se puede pedir a Claude dónde guardarlo. |

## Ejecutar comandos fuera de Claude
- El profesor abre un panel/terminal nuevo (`Ctrl/Cmd + B`, `Ctrl/Cmd + T`) y levanta ahí el servidor (`npx serve .`).
- **Motivo:** ese proceso no corre a través de Claude, así que **no consume *tokens***.
- Si ejecutas la app dentro de Claude y recargas muchas veces, toda esa salida entra al contexto.
- Si necesitas darle un error: **copia solo los mensajes de error**, no toda la salida.

## Comandos iniciales

| Comando | Para qué |
|---------|----------|
| `/init` | Inicializar Claude Code en el proyecto (ya visto). |
| `/login` | Entrar a la cuenta. Al dejar de usar un equipo, **cierra sesión** para que nadie consuma tus *tokens*. |
| `/config` | Configuración (ver abajo). |
| `/doctor` | Diagnosticar y reparar configuración. |
| `/permissions` | Ver y gestionar permisos. |
| `/model` | Cambiar de modelo (ya visto). |
| `/theme` | Cambiar el tema; admite *custom themes* (también hay en internet). El profesor usa *dark mode*. |
| `/terminal-setup` | Ya **no hace falta**: se configura automáticamente. |
| `/statusline` | Personalizar la línea de estado. |

- No hace falta escribir el comando entero: al escribir las primeras letras sale el primero coincidente; `Enter` lo ejecuta.

## `/config`
- Se navega con flechas, `Espacio` selecciona (p. ej. *auto compact*) y `Escape` sale.
- Tiene **búsqueda**: escribir «show tips» filtra la opción.
- Las pestañas funcionan como submenú: subir hasta que `config` cambie de color y usar `←`/`→` para pasar a `usage` y estadísticas.
- `Shift + Enter` para salto de línea funciona en Warp; en VS Code también hace salto de línea.

## `/permissions`
- Muestra permisos **permitidos**, **a preguntar**, **denegados** y los del *workspace*.
- Con el trabajo se acumulan accesos de lectura, `grep`, otros directorios y **MCPs**.
- Útil para **revocar** un permiso dado por error. También se puede pedir a Claude, pero gasta *tokens*.

## `/statusline`
- Muestra modelo, nivel de contexto y más información relevante.
- Al configurarlo consume *tokens* (crea una habilidad `statusline-setup`). Se puede guardar a nivel de **usuario** en `settings.json`.
- **Mantén el contexto por debajo del 60 %** (mejor aún más bajo) para que Claude no se pierda.
- Para editarlo o quitarlo, abre el `settings.json` global a mano en vez de pedírselo a Claude (borrar unas líneas puede costar ~1000 *tokens*).
  - Pedir a Claude la ruta del archivo global es barato. En Windows está en el perfil de usuario.

## `/doctor`
- Si rompes el `settings.json` (p. ej. falta una coma), Claude detecta el problema y recomienda `/doctor`.
- `/doctor` diagnostica y, con la tecla `F`, **arregla con Claude** (consume *tokens*).
- Si es algo trivial como una coma, mejor corregirlo a mano y pulsar `Escape`.

## Pendiente de ver más adelante
- **MCPs**, ***hooks*** e integración con **Chrome**.
- Vertex, Bedrock y Slack: no se usan en el curso.
- **GitHub**: se verá en esta sección.

## Resumen
1. Usa la hoja de atajos de Claude Code (versión blanca para imprimir).
2. `!` shell, `/` comandos, `@` foco en archivos, `&` segundo plano, `#` memoria.
3. Servidor, recargas y logs **fuera de Claude** para no gastar contexto; pega solo los errores.
4. `/config`, `/permissions`, `/theme` y `/doctor` cubren la configuración básica; `/terminal-setup` ya no hace falta.
5. `/statusline` ayuda a vigilar el contexto: **máximo ~60 %**.
6. Edita `settings.json` a mano cuando sea trivial; Claude cuesta *tokens*.
