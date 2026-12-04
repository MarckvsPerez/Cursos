# 03 · Flujo de trabajo diario (`/clear`, `/compact`, `/memory`, `/resume`, `/copy`, `/effort`…)

> Segunda página de la hoja de atajos: comandos agrupados por categoría para saber cuáles se usan **en el día a día**. Idea central: **abusa de `/clear`**, usa `/compact` con cuidado y conoce dónde vive la memoria y el historial.

## Gestión del contexto

| Comando | Qué hace | Cuidado |
|---------|----------|---------|
| `/clear` | Vacía el contexto. **Abusa de él** al empezar tareas nuevas. | — |
| `/compact` | Reduce la ventana de contexto resumiendo la conversación. | Puede perder contexto que Claude considera poco valioso pero **a ti sí te importa**. |
| `/config` | Permite activar el *auto compact*. | A veces útil, a veces no. |
| `/recap` | Recapitula lo ocurrido en la conversación. | Si hay mucho ruido, el resumen también lo tendrá. |

- Cuando la conversación crece demasiado (la barra de contexto está llena), `/compact` baja la ventana para mantener el hilo.
- Si el resumen automático descarta algo importante, mejor `/clear` + reinyectar lo esencial.

## `/memory`
- Muestra un selector con las memorias disponibles y sus *paths*:
  - **User memory**: global.
  - **Project memory**: por proyecto.
  - **Auto memory**: carpeta de memoria automática (se puede abrir el directorio para revisarla o modificarla).
- La carpeta contiene también las **conversaciones** del proyecto.
- Si borras esos archivos, Claude pierde referencias e índices de lo hablado, pero puedes **purgar o cambiar** la memoria cuando quieras.
- Con `#` se escribe una memoria rápida (p. ej. «respóndeme siempre en español»).

## Modos y sesiones

| Comando | Para qué |
|---------|----------|
| `/plan` | Entra directamente en *plan mode*. Útil para decir «cada vez que hagas este trabajo, pasa a plan». |
| `/resume` | Retoma una conversación anterior (lista de sesiones). |
| `/add-dir <ruta>` | Añadir otro repositorio o carpeta a la sesión. |

### Retomar conversaciones
- Al salir con `Ctrl + C` dos veces, Claude muestra el comando de reanudación con el **UUID** de la sesión.
- Dos formas de volver:
  - Dentro de Claude: `/resume` → elegir la conversación.
  - Desde la terminal: `claude --resume <UUID>`.
- El historial se guarda **en local** (en el directorio de memoria), no depende de la nube.

## Extraer la conversación

| Comando | Resultado |
|---------|-----------|
| `/copy [N]` | Copia al *clipboard* la última respuesta; con `N`, la respuesta número `N` empezando por la última (`/copy 2` = la penúltima). Conserva el formato Markdown (bloques ```` ```json ````, ```` ```python ````…). |
| `/export [archivo]` | Exporta la conversación completa como **texto plano**, al *clipboard* o a un archivo. |

- **Ventaja de `/copy` sobre `Ctrl + C`:** ya incluye las marcas de código con el lenguaje identificado.
- `/export` sirve para conservar la conversación completa si algo dicho fue importante.

## Apariencia y entrada

| Comando | Para qué |
|---------|----------|
| `/color <nombre>` | Cambia el color de las líneas del *input* (`red`, `blue`, `purple`, `orange`…). `default` restaura el valor original. |
| `/keybindings` | Abre los atajos de teclado (**globales**, no por proyecto). Si cometes un error, `/doctor` lo repara. |
| `/focus` | Requiere configuración previa (terminal en *fullscreen rendered*, `/tui`). Poco usado. |
| `/voice` | Dictado manteniendo pulsado el espaciador. Admite 20 idiomas, incluido el español (ajuste `language`; sin él, inglés). Requiere sesión de `claude.ai`; se desactiva repitiendo `/voice`. |

- `Escape` interrumpe a Claude mientras responde.

## Rendimiento y coste

| Comando | Para qué |
|---------|----------|
| `/fast` | Respuestas más rápidas con **el mismo modelo**, a **mayor coste** (en suscripciones se paga con créditos de uso). |
| `/effort` | Cambia el nivel de esfuerzo en un selector visual. Más esfuerzo = más *tokens*. |
| `/usage-credits` (antes `/extra-usage`) | Abre la web para habilitar consumo extra tras agotar la cuota (**implica pagar más**). |

- Recomendación del profesor: dejar el esfuerzo en **`medium`**; subirlo al máximo puntualmente si una tarea no se resuelve y luego volver a `low`/`medium`. También existe el modo de *extended thinking*.
- Casi todos los argumentos entre corchetes (`[N]`) son **opcionales**: sin argumento se abre el modo visual.

## Otros (se verán más adelante)
- `/skills`: lista de *skills*.
- Tareas en *background* (ya usadas).
- `/agents`: en versiones actuales solo muestra un recordatorio; los agentes se piden a Claude o se editan en `.claude/agents/`.
- `/loop`, `/schedule`, `/batch`.

## Resumen
1. `/clear` a menudo; `/compact` con cuidado (puede perder contexto valioso); el *auto compact* se activa en `/config`.
2. `/memory` da acceso a la memoria global, de proyecto y automática; todo está en local y se puede purgar.
3. `/resume` o `claude --resume <UUID>` recuperan una conversación guardada.
4. `/copy` mantiene el formato de código; `/export` da texto plano.
5. `/recap` resume la sesión; `/plan` entra en *plan mode*.
6. `/color`, `/keybindings`, `/focus` y `/voice` son de comodidad; `/voice` admite español configurando `language`.
7. `/fast` (más rápido y más caro) y `/effort` (calidad y *tokens*); `medium` como punto de partida; `/usage-credits` cuesta dinero.
