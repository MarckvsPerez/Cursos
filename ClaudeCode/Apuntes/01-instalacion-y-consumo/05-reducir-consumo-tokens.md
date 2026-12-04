# 05 · Reducir el consumo de tokens (documentación oficial, parte 1)

> Clase opcional: volver a ella cuando se agote la cuota diaria o semanal. Basada en la sección "reducir el uso de tokens" de la documentación oficial de Anthropic. Continúa en la siguiente clase.

## Comandos clave
| Comando | Para qué sirve |
|---------|----------------|
| `/clear` | Purga el contexto y la conversación actual. **Usarlo constantemente** al terminar cada tarea, para no reenviar historial que ya no importa |
| `/context` | Muestra qué hay en el contexto y cuántos tokens ocupa cada parte |
| `/rename [nombre]` | Renombra la sesión. Sin nombre, Claude sugiere uno según la conversación |
| `/compact` | Compacta el contexto de la conversación (resumen automático) |
| `/model` | Cambia el modelo según la tarea |
| `/mcp` | Lista los servidores MCP y permite habilitarlos/deshabilitarlos |
| `/cost` | **No aplica con suscripción**: solo para uso por API / Enterprise |

## `/context`: ver dónde se van los tokens
- Muestra un desglose y un gráfico con: *system prompt*, *tools*, archivos de memoria, *skills*, mensajes y espacio libre.
- Memoria global, de proyecto y de proyecto local aparecen en líneas separadas (se gestionará en próximas secciones).
- Las *skills* y los MCP habilitados consumen tokens aunque "no tengas nada"; los MCP conectados pero deshabilitados no consumen.
- Pagamos por token, así que conviene revisar este desglose.

## `/rename` y retomar sesiones
- Útil sobre todo con **varias instancias de Claude Code** abiertas a la vez, o para recordar de qué iba una sesión.
- Dejarlo vacío (`/rename`) genera un nombre sugerido a partir de la conversación.
- Para retomar una sesión por su nombre al abrir Claude Code:
```bash
claude --resume <nombre-de-la-sesion>
```
- Referenciar archivos en el prompt con `@`: `@index.html`.

## `/compact`
- Resume el contexto cuando la conversación ya es muy larga y aún hay que seguir con ella.
- **Contra:** decide Claude qué conservar; tenemos poca injerencia y **se puede perder contexto**.

## Elegir el modelo adecuado
- `/model` para ajustar según la tarea.
- Preferencia del instructor: **`opusplan`** (Opus en *plan mode*, Sonnet para lo demás). Es una preferencia personal, no una verdad absoluta.

## Reducir la carga de MCP
- Los MCP consumen **muchos tokens** (definiciones de todas sus herramientas en cada petición). Cuanto más grande el MCP, más contexto.
- **Preferir herramientas CLI** (GitHub CLI, AWS CLI, gcloud…): Claude ya sabe usarlas y es mucho más barato. Alternativa: crear o pasar una *skill*.
- **Deshabilitar los MCP que no uses:** `/mcp` → seleccionar el servidor → *Enter* para deshabilitarlo; `Esc` para salir, flechas para navegar.

## Resumen de buenas prácticas
1. `/clear` entre tareas.
2. `/context` para auditar qué pesa.
3. `/rename` + `--resume` para no arrastrar conversaciones largas innecesariamente.
4. `/compact` con cautela (puede perder detalle).
5. Modelo adecuado a la tarea (`/model`, `opusplan`).
6. MCP solo los necesarios; CLI y *skills* antes que MCP.

Relacionado: [04 · Contexto y tokens](04-contexto-y-tokens.md) (qué viaja en cada petición) y [02 · Consumo y precios](02-consumo-precios.md).
