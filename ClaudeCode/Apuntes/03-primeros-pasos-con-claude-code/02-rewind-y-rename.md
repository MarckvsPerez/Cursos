# 02 · `/rewind` y `/rename`: deshacer cambios y organizar sesiones

> `/rewind` (atajo: doble `Escape`) devuelve la conversación y/o el código a un punto anterior, sin importar cuántos archivos se hayan modificado. `/rename` pone nombre a la sesión.

## Preparación del ejercicio
1. `/clear` para limpiar el contexto.
2. Comprobar con `Shift + Tab` que **no** estás en `plan mode` (basta `accept edits on` o el modo por defecto). Aquí no se quiere planificar.
3. Hacer **varios cambios consecutivos** en la misma sesión (el instructor pide 3 o 4), uno por prompt:
   1. `Cambia el color de fondo a un rosado claro`
   2. `Un morado oscuro también`
   3. `Necesito que le cambies el color de fondo a un gris oscuro`
   4. `Ahora necesito que cambies el color a negro`
4. Tras cada cambio, recargar el navegador para verlo.

> Planifica en tu cabeza antes de escribir cada prompt: **todo esto se paga en tokens**. Aquí se hace solo con fines didácticos.

## `/rename`: nombrar la sesión
- Tras 2 o 3 prompts es fácil olvidar qué se está haciendo, sobre todo con **multiagentes o varias instancias** de Claude.
- `/rename` sin argumentos: Claude **sugiere un nombre** automáticamente (p. ej. `color background changes`).
- `/rename <nombre>`: lo fijas tú. Conviene que describa lo que pasa en esa ventana.

## `/rewind`
### Cómo abrirlo
| Forma | Nota |
|-------|------|
| `/rewind` | Comando explícito |
| **`Escape` `Escape`** (doble) | Atajo, el más rápido. Solo entra en `/rewind` si el prompt está **vacío** |

- Si hay texto escrito en el prompt, el doble `Escape` **lo borra** (también es un atajo útil).
- Se muestra el historial de la conversación: cada prompt con el **número de líneas modificadas** (p. ej. 1 añadida, 1 eliminada).
- Seleccionar un punto y pulsar `Enter`.

### Opciones al restaurar
| Opción | Efecto |
|--------|--------|
| Restaurar código y conversación | Ambos vuelven al punto elegido |
| Restaurar solo la conversación | El código se queda como está |
| Restaurar solo el código | La conversación se queda como está |
| Resumir hasta este punto (*summarize*) | Condensa la conversación desde ahí |
| Nada | Cancelar. `Escape` otra vez sale sin cambios |

### Punto clave: se restaura el estado **anterior** al prompt elegido
- Si eliges el prompt «gris oscuro» y restauras código y conversación, vuelves al estado **justo antes de enviarlo**: el fondo queda **morado** (el anterior) y el prompt de gris reaparece en la caja de texto para reenviarlo o editarlo.
- Elegir el prompt «morado oscuro» ⇒ el código vuelve a **rosado**.

### Qué se pierde
- Todo lo posterior al punto elegido (historial **y** cambios de código) **se pierde**. En el ejemplo, tras volver al morado ya no existe el negro ni el gris.
- No hay "rehacer" fiable: **tener cuidado** al usarlo.
- `/clear` también borra el historial, así que tras limpiar no hay nada a lo que volver.

## `/rewind` no sustituye a Git
- Es útil como red de seguridad **dentro de la sesión**, pero no es control de versiones.
- Recomendación del instructor: cuando tengas una versión que funciona de un código generado por Claude, haz un **`commit`**.

## Resumen
1. Varios cambios encadenados en una sesión; `/rename` para identificarla.
2. Doble `Escape` (prompt vacío) o `/rewind` para volver atrás.
3. Elegir un prompt restaura el estado **antes** de enviarlo.
4. Lo posterior se pierde: confirmar antes de restaurar.
5. Versión buena ⇒ `commit`.
