# 05 · `/clear`, `/init` y el archivo `CLAUDE.md`

> Limpiar el contexto tras cada *feature*, generar la memoria del proyecto con `/init` y entender dónde vive `CLAUDE.md` (proyecto, reglas, global).

## `/clear`: limpiar el contexto
- Hacerlo **cada vez que termines de implementar un *feature*** (además del *commit* y otras buenas prácticas que vendrán).
- Motivo: no cargar a Claude con información que ya no necesita (menos tokens, menos ruido). Ver [contexto y tokens](../01-instalacion-y-consumo/04-contexto-y-tokens.md).

## `/init`: crear `CLAUDE.md`
El proyecto `02-asteroids` no tiene `CLAUDE.md`. No todos los proyectos lo tienen, pero **si vas a usar Claude Code conviene crearlo**.

| Situación | Qué hacer |
|-----------|-----------|
| Código base existente | `/init` |
| Proyecto vacío (solo el directorio) | Esperar un poco antes de `/init`, o crearlo y darle tú las reglas |

### Qué hace `/init`
1. Analiza **todas las carpetas y archivos** del proyecto.
2. Intenta entender el objetivo y cómo funciona.
3. Crea `CLAUDE.md` con una documentación inicial, que pasa a ser **memoria persistente**.

- Pide confirmación para crear el archivo → aceptar y permitir ediciones durante la sesión, o `Shift + Tab` (modo *auto edit on*).
- `Ctrl + O` expande la salida completa de la consola; otra vez `Ctrl + O` la compacta.
- Revisarlo en el editor: con **Git** se ve el antes y el después.

### Qué contiene (ejemplo Asteroids)
- Cómo ejecutarlo (`index.html`; no hay *build* ni dependencias).
- Arquitectura: todo vive en un único archivo.
- Clases, estados globales, *game loop*, *wrapping*.
- Tamaños de asteroides, velocidad, *input*.

> El profesor esperaba también el **objetivo** de la app (un juego de asteroides); `/init` no siempre lo incluye. Se puede editar a mano.

## `CLAUDE.md` es contexto en cada mensaje
- Provee **información y guía** para que Claude sepa cómo trabajar con el repositorio.
- **Todo el archivo viaja a la nube en cada mensaje.** Por eso debe ser **lo más compacto y optimizado posible**.
- Se puede editar y corregir sin problema.

### Archivo grande → dividirlo
Un `CLAUDE.md` enorme **no es óptimo**. En su lugar:
- Separarlo en partes pequeñas (testing, patrón de arquitectura, etc.).
- En `CLAUDE.md` dejar solo **referencias** que indiquen dónde buscar cada cosa cuando haga falta. Ejemplo: «para *testing* con `vitest`, usa el *skill* / consulta `<archivo>`».
- Claude decide qué parte leer según la tarea.
- Se verá más adelante.

## Dónde vive `CLAUDE.md`
| Ubicación | Ámbito | Nota |
|-----------|--------|------|
| `./CLAUDE.md` | **Proyecto** | Reglas de ese repositorio |
| `./.claude/rules/` | **Reglas** | Reglas específicas por tema (se verán más adelante) |
| `~/.claude/CLAUDE.md` | **Global** (máquina) | Aplica a **todos** los proyectos |

- `~/.claude/` guarda toda la información persistente de Claude en tu equipo.
- Ejemplo de regla global del profesor: ser conciso y sacrificar gramática a favor de la brevedad.
- Para verlo: pedirle «dame la información global de mi `CLAUDE.md`» (pide permiso de lectura) o abrirlo en el explorador de archivos.
- También puedes pedirle que **cree o grabe una regla** en el `CLAUDE.md` global (en español o inglés).

### Cuidado con el global
- Debe ser **aún más conciso** que el del proyecto: viaja en todas tus conversaciones.
- **Global**: reglas válidas para todos los proyectos.
- **Proyecto / reglas locales**: lo que solo aplica a un proyecto.

## Resumen
1. `/clear` al terminar cada *feature*.
2. `/init` genera `CLAUDE.md` a partir del código base.
3. `CLAUDE.md` se envía en **cada** mensaje: mantenerlo corto, con referencias a otros archivos si crece.
4. Tres sitios: proyecto, `.claude/rules/`, global (`~/.claude/CLAUDE.md`).
5. Global = mínimo y universal; específico = en el proyecto.
