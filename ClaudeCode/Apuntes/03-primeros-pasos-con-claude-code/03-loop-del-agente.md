# 03 · El *loop* del agente: cómo resuelve Claude Code lo que le pides

> Qué ocurre entre que envías un prompt y recibes la respuesta. Entenderlo explica el consumo de tokens y dónde se puede intervenir (herramientas, MCP, *hooks*).

> La clase usa un sitio web externo (enlace en el material) que puede dejar de existir. Lo importante es el modelo mental.

## Punto de partida
- Tras `/clear` el contexto **no está realmente vacío**: siempre viajan el *system prompt* de Anthropic, la memoria global (`CLAUDE.md` global) y algo de información adicional en cada prompt (ver [04 de la sección 01](../01-instalacion-y-consumo/04-contexto-y-tokens.md)).
- Ejemplo de prompt: *«Busca todos los comentarios `TODO` dentro de mi `src` y créame un resumen»*.

### `src` es solo un texto
- Escribir `src` no es una etiqueta: es un *string* que Claude interpreta como directorio.
- Si el proyecto es monolítico o tiene **varios directorios `src`**, buscará en todos. En *plan mode* te preguntará cuál (o si todos).
- Buena práctica: referenciar el directorio con **`@`** y su ruta concreta. Solo decir «en todos los `src`» si de verdad quieres todos.

## Las fases del ciclo
| # | Fase | Qué pasa |
|---|------|----------|
| 1 | **Prompt** | Lo que escribes |
| 2 | **Preparación del mensaje** | Se separa, se procesa y se agrupan los *attachments*. **Aún no sale a la nube** |
| 3 | **Historial** | El mensaje se añade al historial conversacional (como un *array* de mensajes usuario / IA, igual que en un chat propio) |
| 4 | **Ensamblado del envío** | Al historial se le suman `CLAUDE.md`, reglas de memoria, *system prompt*, herramientas e información de MCP. **Todo esto viaja en cada petición** |
| 5 | **API** | Primera interacción con los servidores de Anthropic |
| 6 | **Respuesta y tokens** | Se devuelve el consumo de tokens y, si hay modo *thinking*, el razonamiento |
| 7 | **Uso de herramientas** | Claude pide leer archivos, ejecutar comandos, llamar a un MCP… y recibe el resultado |
| 8 | **¿Fin del bucle?** | Si falta trabajo (más archivos que revisar), **vuelve a empezar** desde la API |
| 9 | ***Render* de la salida** | Aquí se aplican técnicas de reducción de salida como `caveman` |
| 10 | ***Hooks*** | Acciones automáticas al terminar |
| 11 | **Espera** | Queda a la espera del siguiente mensaje |

- Las fases 5-8 forman el **bucle interno**: una conversación de ida y vuelta **automática** que depende de las herramientas disponibles.
- Se puede ver el detalle de lo que ocurre, pero sucede de forma automática en segundo plano.
- Si le falta información, **te la pide** y se repite el proceso completo con tu respuesta.

## Por qué importa
- Cada vuelta del bucle es una **petición completa** a la API: historial + contexto fijo. De ahí el coste (ver [05](../01-instalacion-y-consumo/05-reducir-consumo-tokens.md)).
- Un prompt con la información necesaria **evita vueltas** y preguntas de vuelta.
- Tu trabajo diario consiste en dar el contexto justo para que el bucle termine en pocas iteraciones.

## *Hooks* (se verán más adelante)
Permiten **detonar una acción cuando Claude termina**. Ideas del instructor:
- **Sonido o aviso** de «ya terminé»: útil con varias instancias abiertas, para saber cuál está libre y lanzarle el siguiente prompt.
- **Compactar** la conversación.
- **Revisión de código por un agente distinto** al que lo escribió.
- **Pruebas automáticas** del código generado.

## Después del ciclo
- Puedes enviar otro mensaje (sigue en el mismo historial) o hacer `/clear` y empezar de cero.

## Resumen
1. Prompt → preparación local → historial → se ensambla todo el contexto → API.
2. Bucle automático: herramientas y MCP hasta que no quede trabajo.
3. *Render* de la salida → *hooks* → espera.
4. Referenciar directorios con `@`; dar contexto completo para reducir iteraciones.
