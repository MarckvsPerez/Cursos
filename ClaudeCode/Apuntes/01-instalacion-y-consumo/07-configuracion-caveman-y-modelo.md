# 07 · Configuración inicial: skill `caveman` y modelo `opusplan`

> Última clase de la sección. Dos configuraciones mínimas recomendadas para reducir el gasto de tokens desde el inicio.

## Por qué: la salida cuesta 5 veces más que la entrada
| Tipo | Qué es | Precio (según la clase) |
|------|--------|-------------------------|
| *Input tokens* | Lo que envías: pregunta, imágenes, contexto | USD 5 |
| *Output tokens* | Lo que devuelve Claude | USD 25 |

- Reducir la **salida** es lo que más ahorra. Además, respuestas más concisas son más fáciles de leer.
- Los precios pueden cambiar: verificar en la página oficial de precios de Anthropic.

## Skill `caveman` (hombre de las cavernas)
- Hace que Claude responda de forma **mucho más simple y condensada**, sin relleno.
- Ejemplo del curso: preguntar por el *re-render* de React. Con la skill, la respuesta es una lista corta (`setState` llamado → cambio de props → cambio de contexto → re-render del padre…).
- Las cifras de ahorro de la web de la skill son optimistas; el instructor comprobó un ahorro real, aunque menor.

### Contrapartida
- Las *skills* forman parte del **contexto fijo** (ver [04](04-contexto-y-tokens.md)): viajan en **cada petición**.
- Se **suben los input tokens** para **bajar los output tokens** (que son los caros). Compensa si la usas constantemente.
- Regla: cada skill instalada de forma **global** va siempre en tu contexto. Instalar solo las que de verdad usas.

### Niveles
| Modo | Resultado |
|------|-----------|
| `light` | Respuesta algo más concisa |
| **`full`** | Preferido por el instructor: conciso pero comprensible |
| `ultra` | Aún más condensado (`caveman ultra`); puede perder contexto o claridad |

## Instalación
1. Salir de Claude Code (`Ctrl + C`, o `Esc` varias veces).
2. Buscar `caveman` en **skills.sh** (enlace en el material de la clase) y copiar el comando de instalación (es un `npx …`; por eso se instaló Node).
3. Pegarlo en la terminal y seguir el asistente:
   - **Agente donde usarla:** marcar **Claude Code** con la barra espaciadora y `Enter`.
   - **Alcance:**
     | Opción | Cuándo |
     |--------|--------|
     | **Por proyecto** | Recomendado por defecto, sobre todo si la skill es muy específica |
     | **Global** | Para skills de uso constante, como `caveman` (la elección del instructor) |
   - **Método de instalación:** `symlink` (recomendado): una única fuente de la verdad, más fácil de actualizar. *Copy to all agents* duplica información.
4. Confirmar con `Enter`. Volver a abrir `claude` y comprobar que aparece `caveman`.
- Se le puede pedir que **la active siempre al empezar**; eso se verá más adelante.

### Seguridad: qué skill instalar
- Instalar **solo la de Matt Pocock o la de Julius** (misma skill; Matt Pocock parece haberla incorporado a su conjunto).
- Ambas valen para el curso. La de Julius se instala desde su repositorio de GitHub (enlace en el material).
- **No instalar ninguna de otra persona** (ver [06](06-reducir-consumo-tokens-2.md): precaución con *plugins* y skills de origen dudoso).
- No hay skill "buena" o "mala" en absoluto: depende de tu flujo. Incluso puede convenir **crear las tuyas** (se verá más adelante).

## Modelo adecuado a la tarea: `opusplan`
- Opus es muy potente en razonamiento, pero **consume mucha cuota**.
- Lo razonable: **modelo fuerte para planificar** y **modelo más barato para ejecutar** el plan; los modelos actuales ya resuelven bien la mayor parte.
- Configuración: `/model` → **`opusplan`** (Opus en *plan mode*, Sonnet para el resto).
- Usar siempre el último y más grande probablemente dé mejores resultados, pero agota la cuota y te impide avanzar tanto.
- Decisión a tu criterio según necesidad; es una recomendación, no una regla.

## Checklist de la sección
1. `/clear` entre tareas y `/context` para auditar.
2. MCP solo los necesarios; CLI y skills antes que MCP.
3. Skill `caveman` (modo `full`), instalada de **Matt Pocock o Julius**.
4. `/model` → `opusplan`.

Relacionado: [05](05-reducir-consumo-tokens.md), [06](06-reducir-consumo-tokens-2.md), [02 · Consumo y precios](02-consumo-precios.md).
