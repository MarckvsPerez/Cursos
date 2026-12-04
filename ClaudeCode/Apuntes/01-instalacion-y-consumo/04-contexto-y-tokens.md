# 04 · Cómo crece el contexto y el consumo de tokens

> Clase clave de la sección: aplica a Claude Code y a cualquier herramienta que use un LLM.

## Los LLM son *stateless*
- El modelo **no guarda estado** entre peticiones: no recuerda nada por sí solo.
- Por eso, en **cada mensaje** se reenvía todo el historial conversacional + el mensaje nuevo.
- Ciclo: empaquetas el mensaje → viaja al modelo → responde → esa respuesta pasa a formar parte del historial → el siguiente mensaje viaja con TODO lo anterior.

```
Petición 1:  [msg1]
Petición 2:  [msg1 + resp1 + msg2]
Petición 3:  [msg1 + resp1 + msg2 + resp2 + msg3]
...  → crece en cada turno
```
- Aunque solo te importe lo último, para el modelo **todo el historial sigue siendo relevante** (es su única "memoria"), y lo pagas en tokens cada vez.

## Qué viaja en cada petición
**Fijo (siempre se envía, `/clear` NO lo borra):**
| Componente | Qué es |
|------------|--------|
| **System prompt** | Instrucciones de Anthropic que gobiernan al modelo |
| **System tools** | Definiciones de herramientas integradas (`grep`, `bash`, lectura de archivos…) |
| **Archivos de memoria** | `CLAUDE.md` (global, local y por proyecto) y la *auto memory* |
| **Definiciones de MCP** | Cada servidor MCP conectado manda la definición de **todas** sus herramientas (p. ej. un MCP de Gmail: enviar, etiquetar, spam…) |
| **Skills y agentes** | Definiciones de *skills* y de *custom agents* / subagentes |

**Variable (es lo que `/clear` SÍ borra):**
| Componente | Qué es |
|------------|--------|
| Historial de mensajes | Tus prompts y las respuestas de Claude |
| Contexto adicional | Archivos leídos, PDFs, imágenes |
| Resultados de herramientas | Salida de `bash`, `grep`, lecturas de archivos… |

- Las imágenes/PDFs pesan al enviarse la primera vez; después se maneja el texto extraído, no se reenvía la imagen una y otra vez.

## Qué hacer
- Ejecutar **`/clear`** al terminar cada tarea: vacía historial, respuestas, contexto adicional y resultados de herramientas.
- Ser **eficiente con lo fijo**: mantener solo los MCP, skills y agentes que de verdad usas (cada uno suma tokens en CADA petición).
- Preferir **herramientas de línea de comandos (CLI) antes que MCP** cuando sea posible. Los MCP son útiles, pero hay que saber cuándo compensan.
- *Auto memory*: Claude va guardando preferencias ("respóndeme siempre en español", "resuelve este problema así") como pequeños fragmentos de markdown. También viaja en cada petición; no es gigante, pero se puede limpiar (se verá más adelante).

## Ideas clave
- Pocos mensajes pueden agotar tu cuota si el contexto fijo es grande o el historial no se limpia.
- `/clear` no es "borrar todo": solo borra la parte variable.
- Próxima clase: recomendaciones oficiales del equipo de Claude para reducir el consumo de tokens, y cómo desactivar MCP.

Relacionado: [02 · Consumo y precios](02-consumo-precios.md) (por qué los tokens cuestan dinero y cómo ver el uso con `/usage`).
