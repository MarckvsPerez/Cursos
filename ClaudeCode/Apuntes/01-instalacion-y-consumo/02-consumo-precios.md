# 02 · Consumo de servicio y precios

> Los modelos y precios cambian constantemente: revisar siempre la **documentación oficial de Claude** (sección de modelos/pricing) en el momento de usarlo. Las cifras de abajo son las del video.

## Modelos: cuál usar
| Modelo | Perfil | Cuándo |
|--------|--------|--------|
| **Opus** | Insignia, máximo razonamiento | Tareas pesadas y complejas |
| **Sonnet** | Equilibrio calidad/precio (~USD 3 por millón de tokens de entrada) | Uso general; es el que se usa en `opusplan` |
| **Haiku** | Rápido y barato (tipo "flash") | Lectura de documentos, generación simple; NO razonamiento pesado |

## Cómo se cobra
- Se paga **por millón de tokens (MTok)**.
- 1 token ≈ 3/4 de palabra (en inglés). No hay forma exacta de predecir cuántos consume una consulta.

| Concepto | Qué es |
|----------|--------|
| **Base input** | Lo que TÚ envías (texto, documentos, contexto) |
| **Cache writes** (5 min / 1 h) | Coste de guardar contexto en caché |
| **Cache hits / refresh** | Coste de LEER de la caché (mucho más barato) |
| **Output tokens** | Lo que genera el modelo |

- **Output ≈ 5x más caro que input** (ej. USD 25/MTok de salida en Opus en el video) → reducir la salida ahorra mucho.
- **Caché:** escribir es caro, leer es barato. Compensa cuando reenvías MUCHAS veces el mismo contexto pesado (un PDF, un documento base). Es un balance: no cachear todo.

## Ver el consumo
**Web:** claude.ai → icono de usuario (abajo izquierda) → *Settings* → *Usage*
- Límite de sesión y semanal, límite aparte por modelo (p. ej. Sonnet).
- Incluye herramientas beta/preview (p. ej. Claude Design).
- Ejecución de rutinas (tareas programadas).

**Terminal:**
- `/usage` → planes y límites (navegar con flechas; pestañas de *status*, config, uso y *stats*).
- `/clear` → vacía el contexto y empieza de cero (se verá en detalle en la próxima sección).

## Uso extra (CUIDADO)
- Se puede habilitar un **extra usage** con un límite de gasto para cuando se agota la cuota.
- Se factura al consumirlo; es MUY fácil descontrolarse. Fijar un límite bajo.
- Ojo con la moneda de la cuenta (en el video: dólares canadienses).
- Ejemplo del instructor: acabó gastando USD 72 extra y optó por el plan de USD 100 (Max x5) en vez del de USD 20 + extras.

## Ideas clave
- Elegir el modelo según la tarea (no Opus para todo).
- Menos salida = menos coste.
- Cachear solo contexto grande y reutilizado.
- Revisar `/usage` con frecuencia: es fácil volverse adicto y recibir una factura inesperada.
