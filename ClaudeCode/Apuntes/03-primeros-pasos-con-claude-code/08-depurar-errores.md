# 08 · Depurar errores con Claude

> Romper el juego a propósito, pasarle a Claude el error de la consola (o describir el síntoma cuando no hay error) y volver a una versión que funciona.

## Antes de empezar
- `/clear`: esta tarea no tiene relación con las clases anteriores.
- Claude es especialmente bueno manejando **errores, excepciones** y detectando cuándo algo sale mal.

## Experimento 1: error visible en consola
1. En `game.js`, borrar las declaraciones `keys` y `justPressed` y guardar (opcional: hacer *commit* para dramatizar).
2. Recargar el juego: ya no funciona.
3. Abrir las herramientas de desarrollo (clic derecho → *Inspeccionar* → consola). Conviene aprender el atajo.
4. Error: `justPressed is not defined`, con su *stack trace*.

### Cómo pasarle el error a Claude
| Opción | Cómo | Nota |
|--------|------|------|
| **Texto** | Copiar el error de la consola y pegarlo | **Preferible**: más fácil de procesar |
| **Captura** | `Cmd + Shift + 4` en Mac (en Windows hay atajo equivalente); también vale el portapapeles | Claude debe extraer la imagen; el profesor supone que gasta más tokens, sin afirmarlo |

- Decirle **qué hiciste**: «Cargué la aplicación y en la consola aparece este error».
- Ser conciso, pero lo más específico posible. Con el contexto Claude localiza el archivo y la línea (`game.js`, línea 20).
- Resultado: `keys` y `justPressed` estaban **referenciados pero no declarados**; los añadió y el juego volvió a funcionar.
- Revisar el código reconstruido en `game.js`.

## Experimento 2: fallo sin error en consola
1. Borrar los `window.addEventListener` (los *listeners* del teclado) y guardar.
2. Recargar: el movimiento y el disparo no responden y **no hay error**.
3. `/clear` otra vez (contexto distinto).
4. Prompt (síntoma + dato útil):
   > Actualmente el juego no reacciona cuando toco las teclas direccionales o la barra espaciadora. No dispara, no pasa nada. No hay ningún error en consola.

- Claude lee `game.js`, ve que faltan los *listeners* del teclado y los reconstruye. **Puede que el código no sea idéntico al original**.
- El juego vuelve a funcionar.

### Dar contexto suficiente
- Un «solvéntame el error» a secas hace que Claude **gaste tokens leyendo todo el proyecto**, peor en un monolito.
- Incluir síntomas, qué esperabas y qué descartaste («no hay errores en consola»; imágenes si ayudan).

## Red de seguridad
- Control de versiones, y **leer** lo que cambia Claude.
- `Ctrl + Z` en el editor o recuperar el código fuente original del proyecto.
- Ver también [`/rewind`](02-rewind-y-rename.md).

## *Commits* cuando funciona
- Con el proyecto funcionando, **hacer *commit***. **No guardar cambios si el juego está roto.**
- Hay quien le dice a Claude «haz un *commit*». El profesor prefiere hacerlo fuera, para no gastar tokens:
  1. Consola de Git, o
  2. *Source Control* de VS Code (`View: Source Control`): revisar el *diff*, generar el mensaje con el editor, **revisar el mensaje**, sincronizar.
- Reconoce que él no revisa tanto sus mensajes, y que es un fallo.
- Más adelante: pedirle a Claude que revise el historial de *commits* («antes funcionaba, ahora no») e integrar Git.

## Resumen
1. `/clear` al cambiar de tarea.
2. Error en consola → pega el **texto** (mejor que una captura) y di qué hiciste.
3. Sin error → describe el síntoma, lo esperado y lo descartado.
4. Un «arréglalo» sin contexto quema tokens leyendo el proyecto.
5. *Commit* solo cuando funciona; haz el *commit* tú, no Claude.
