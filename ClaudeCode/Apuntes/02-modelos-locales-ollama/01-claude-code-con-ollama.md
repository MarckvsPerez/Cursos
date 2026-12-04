# 01 · Claude Code con modelos locales y en la nube (Ollama)

> Ejecutar Claude Code (el *harness*) con modelos que **no son de Anthropic**, usando Ollama: modelos locales (consumo en tu equipo) y modelos *cloud* (consumo en la nube de Ollama, con límites).

## Idea clave
- Claude Code es el *harness* (la herramienta); el modelo es intercambiable. Ollama permite lanzar el *harness* apuntando a otro modelo.
- Útil para **seguir avanzando cuando se agota la cuota de Claude Code**.
- Los modelos de Anthropic funcionan mejor con Claude Code: **no esperar los mismos resultados** con modelos locales.
- Aunque Claude Code muestre consumo de *tokens* con un modelo local, son **tokens locales**: el esfuerzo lo hace tu equipo y no pasa por Anthropic.
- La guía de la clase (gist) está en el material adjunto; se basa en la documentación oficial. **Consultar siempre la documentación oficial** de Ollama: los modelos disponibles cambian con el tiempo.

## Instalación de Ollama
1. Descargar desde la página de Ollama para tu sistema operativo (hay instalador).
2. Abrir la aplicación y revisar los *Settings*.
3. **Ventana de contexto:** mínimo **64k**. El instructor usa **128k** porque su equipo (M4 Max) lo permite.
   - Depende de tu *hardware* (memoria, GPU) y del modelo. Investigar el modelo antes de elegirlo.
4. Comprobar la versión: `ollama --version` → debe ser **superior a 0.11**.
   - Si aparece el error de que `ollama launch` no se encuentra, la versión es antigua: actualizar.

## Descargar modelos
| Comando | Qué hace |
|---------|----------|
| `ollama pull qwen3.5` | Descarga el modelo local (unos 12 GB; paciencia) |
| `ollama rm <modelo>` | Elimina un modelo |

- También se puede buscar el modelo en el panel visual de Ollama y descargarlo con un clic.
- Si ya lo tienes descargado, `pull` lo indica y no repite la descarga.

## Modelos locales vs. cloud
| | Local | Cloud (`:cloud`) |
|---|-------|------------------|
| Dónde se ejecuta | Tu equipo | Infraestructura de Ollama |
| Velocidad | Lenta (en la demo, ~35 s en una M4 Max para una tarea trivial) | Mucho más rápida |
| Coste | Gratis (consume tu hardware) | Cuenta de Ollama + **límites de uso** |
| Requisito | Descargar el modelo | Autenticarse en Ollama |
| Recomendado para Claude Code | Alternativa | **Sí**, es lo que recomienda la documentación |

- Los modelos cloud se identifican con el *tag* `cloud` (p. ej. `qwen3.5:cloud`).
- La documentación incluye una descripción de para qué sirve cada modelo.
- Elección de la clase: **Qwen 3.5**. Variante más ligera para laptops o equipos modestos; las variantes grandes son mucho más pesadas.

### Planes de Ollama Cloud
- Hace falta una **cuenta de Ollama** (autenticación).
- El *tier free* permite **uso ligero**: no sirve para volcar un repositorio de miles de archivos.
- El límite **no se mide por tokens, sino por uso de GPU**.
- Las sesiones se reinician cada **5 horas**; el límite semanal, cada **7 días**.
- Precios y tablas comparativas: página *Ollama pricing* (pueden cambiar; verificar).

## Lanzar Claude Code con Ollama
```bash
cd ~/Desktop/01-first-code        # carpeta de pruebas con un index.html
ollama launch claude --model qwen3.5          # local
ollama launch claude --model qwen3.5:cloud    # cloud
```
> Sintaxis exacta de flags: confirmar en la documentación oficial o en el gist de la clase; la clase solo dicta el comando como "`ollama launch claude` + modelo".

- Comprobar el modelo activo con **`/model`**: aparece como modelo personalizado (p. ej. `qwen3.5` o `Qwen 3.5 Cloud`).
- `ollama launch` también sirve para otros *harness* (p. ej. Codex), pero el curso se centra en Claude Code.

## Ejercicio de la clase
Proyecto `01-first-code` con un `index.html` cuyo `<body>` tiene "Hola Mundo" y un párrafo "Hello World".

Prompt: `@index.html` + *añade al menos cinco "Hola Mundo" en diferentes idiomas*.

| Modelo | Resultado |
|--------|-----------|
| `qwen3.5` (local) | ~35 s; eligió él los idiomas (francés, alemán…) con buen resultado. Pidió permiso de escritura: se concede para la sesión |
| `qwen3.5:cloud` | Notablemente más rápido; mismos cinco idiomas |

Salir de la sesión: `Ctrl + C` varias veces. Limpiar consola: `Ctrl + L`.

## Volver a los modelos de Anthropic
- Lanzar simplemente **`claude`** (sin `ollama launch`) restaura el modelo oficial de Anthropic.
- El instructor seguirá el curso con modelos de Anthropic, principalmente **`opusplan`** (ver [07 de la sección 01](../01-instalacion-y-consumo/07-configuracion-caveman-y-modelo.md)).
- **Verificar siempre qué modelo estás ejecutando** (`/model`) antes de empezar.

## Resumen
1. Ollama ≥ 0.11, contexto ≥ 64k.
2. Local = gratis pero lento y exigente; cloud = rápido pero con límites y cuenta.
3. `ollama launch claude` + modelo; confirmar con `/model`.
4. `claude` a secas vuelve a Anthropic.

Relacionado: [02 · Consumo y precios](../01-instalacion-y-consumo/02-consumo-precios.md), [04 · Contexto y tokens](../01-instalacion-y-consumo/04-contexto-y-tokens.md).
