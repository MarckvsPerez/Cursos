# 04 · `/resume`, proyecto existente (Asteroids) y tareas en *background*

> Retomar una sesión cerrada, abrir Claude Code en un proyecto que no conoces para que te lo explique, ejecutar comandos con `!` y gestionar tareas en segundo plano (`Ctrl + B`, `/tasks`).

## Cerrar y retomar sesiones
- Cerrar Claude Code: `Ctrl + C` varias veces.
- Al salir muestra cómo **volver a la misma conversación** (mismo contexto e historial):
  | Forma | Nota |
  |-------|------|
  | `/resume` | Dentro de Claude Code |
  | `claude --resume <nombre>` | Desde la terminal, con el nombre de la sesión |
- Si no pusiste nombre con `/rename` ([02](02-rewind-y-rename.md)), cuesta saber cuál es cuál; igualmente se muestra el **id de la sesión**.

## Preparar el proyecto del ejercicio
Repositorio de un juego de asteroides hecho con Claude (enlace en el material). Se desconoce cómo funciona, y esa es la gracia.

| Opción | Pasos |
|--------|-------|
| **Descarga** | Bajar el `.zip`, descomprimir, renombrar a `02-asteroids` (o el nombre que quieras) y colocarlo en la carpeta `ClaudeCode` |
| **Fork + clon** | `git clone <url-de-tu-fork>` dentro de `ClaudeCode`, renombrar la carpeta a `02-asteroids`. Es equivalente, pero ya tienes control de versiones |

- No hace falta instalar nada.
- **No borrar el proyecto**: la siguiente clase continúa con él.

## Entrar y pedir una explicación
1. `cd 02-asteroids` y ejecutar `claude`.
2. Claude pregunta si **confías en el directorio** → `Yes`. (Es una medida de seguridad: solo confiar en código que conoces.)
3. **Comprobar el modelo** antes de empezar: uno muy caro consume cuota innecesariamente en una tarea de exploración.
4. Prompt:
   > Necesito que me des información de cómo funciona esta aplicación. No sé qué tecnología se está usando ni cómo funciona.
- Claude lee archivos y usa herramientas (`Bash`, lectura) por su cuenta: es el [loop del agente](03-loop-del-agente.md).
- Mientras trabaja, abrir la carpeta en VS Code. Es pequeña; conviene saber qué hay (`README.md`, `index.html`…), pero para eso se lo pides a Claude.
- Claude es especialmente bueno **explicando una base de código ajena**.

### Resultado de la exploración
| Aspecto | Detalle |
|---------|---------|
| Stack | HTML5 `Canvas` + JavaScript *vanilla*, **sin dependencias** |
| Código | Todo en `game.js` (~423 líneas) |
| Clases | `Ship`, `Asteroid`, `Bullet`, `Particle` |
| Otros | *Game loop*, detección de colisiones, movimiento |
| Decisiones | Sin módulos ni *bundler* (se abre directo en el navegador); *flag* `.dead` para marcar entidades eliminadas |

- Con `caveman` activo el resumen sale más corto.

## Probar el juego
- Doble clic en `index.html` (no hay *bundle*), o servirlo según indique el `README.md`: `npx serve .`.

## Comandos de shell con `!`
- Escribir `!` al inicio del prompt ejecuta el comando en la shell **y su salida pasa al historial conversacional**.
- Ejemplo: `! npx serve .` → sirve el juego en `localhost:3000`.
- Problema: `npx serve .` **no termina nunca**. Cada recarga y cada log siguen alimentando el contexto.

## Tareas en *background*
| Acción | Cómo |
|--------|------|
| Mandar a *background* un comando en ejecución | **`Ctrl + B`** |
| Ver las tareas activas | **`/tasks`** |
| Detener una tarea | En `/tasks`, seleccionarla y pulsar **`X`** |
| Alternativa | Pedirle a Claude: «Necesito detener mis tareas de background» |

- Al mandarla a *background* da un **id** y la salida se escribe en un archivo temporal (`/private/tmp/claude/...`).
- El juego sigue funcionando en `localhost:3000` aunque la tarea esté en segundo plano; al pulsar `X` deja de responder.

### Recomendación: no uses Claude Code para procesos infinitos
- Abre **otra pestaña de terminal** (`Cmd + T` / `Ctrl + T`) y ejecuta ahí el servidor.
- Así **no mandas contexto innecesario** a Claude (más tokens, más coste).
- Si necesitas una parte de la salida (para depurar), **cópiala y pégala** en el prompt.

## Seguir preguntando
- Ejemplo: «¿Hay algún comando para levantar la aplicación?». Claude responde con `npx serve`, `python -m http.server` o abrir el archivo directamente.
- Ejercicio propuesto: preguntar lo que sea del juego (cómo funcionan las teclas direccionales, cómo ocurre la colisión, cómo se renderiza, tamaño…).

## Resumen
1. `/resume` o `claude --resume` para retomar sesiones.
2. Proyecto desconocido → pedirle a Claude que lo explique; vigilar el modelo.
3. `!comando` ejecuta en shell y la salida entra al contexto.
4. `Ctrl + B` manda a *background*; `/tasks` para ver y detener (`X`).
5. Procesos infinitos: **en otra terminal**, no en Claude Code.
