# 09 · Depurar con el historial de Git y mencionar archivos con `@`

> Un cambio roto llega a `commit` y a GitHub sin que nadie lo revise. Claude lo localiza leyendo el historial de Git, y con `@` se le apunta a un archivo concreto.

## Antes de empezar
- `/clear` para empezar una conversación nueva. El profesor insiste en hacerlo siempre para que se convierta en hábito.

## El ejercicio: un *commit* roto
1. En `game.js`, borrar toda la sección de *inputs* (los *listeners* del teclado).
2. Recargar: el movimiento ya no funciona.
3. Hacer *commit* desde el control de versiones de VS Code (botón de estrellas = mensaje generado).
4. El mensaje generado fue «se removió los *listeners* redundantes». **No era cierto**: no eran redundantes.
5. Sincronizar: el cambio roto sube a GitHub.

> **Lee siempre los mensajes de *commit***. Aquí se pulsó el botón y se guardó sin leer. Con *Continuous Integration*, el fallo se despliega y el juego deja de funcionar.

## Pedirle a Claude que lo arregle
- Activar **`plan mode`** (`Shift + Tab`) para que profundice más.
- Clave: decir que **antes funcionaba**. Ejemplo:
  > El juego ya no reacciona: las teclas direccionales ni la espaciadora disparan, pero esto funcionaba antes de los últimos cambios que hicimos.
- Eso debería bastar para que busque en el historial. Si no lo hace, añadir:
  > Revisa también el historial de cambios de Git, porque puede que ahí esté la pista de lo que sucedió.

### Qué hace Claude
- Lee la carpeta `.git` (está oculta; el árbol de cambios vive ahí).
- Ejecuta `git log --oneline`, localiza el *commit* sospechoso y lo revisa.
- Conclusión: el *commit* que «removió *listeners* redundantes» eliminó los de `keydown`, `keyup` y `justPressed`.
- Al terminar el plan, pregunta cómo ejecutarlo:

| Opción | Efecto |
|--------|--------|
| Autoaceptar cambios | Aplica la reversión sin preguntar |
| Aceptar manualmente | Pide confirmación en cada edición |
| `ultra plan` | Modo nuevo; se verá más adelante |

- Resultado: revierte el cambio y el juego vuelve a funcionar. Claude también pone un **nombre de contexto** a la sesión.

## Proyectos grandes
- Funciona igual con un archivo o con cientos.
- Con muchos archivos o un monolito, **apunta y orienta** a Claude hacia dónde mirar, para que no gaste tokens leyendo todo.

## Mencionar archivos con `@`
- `@` + nombre del archivo: autocompleta (`@game.js`; escribir `.js` también lo sugiere, pero es mejor el nombre).
- Claude sabe que ese es el archivo en cuestión.
- Ejemplo: «Comprueba `@game.js`: ¿está bien formateado?».

## Cierre
- Esta conversación no tiene que ver con la anterior: `Esc` `Esc` y `/clear` para vaciar el contexto.

## Resumen
1. `/clear` al empezar.
2. Lee los mensajes de *commit* antes de guardar y sincronizar.
3. Si algo dejó de funcionar: «**antes funcionaba, ahora no**» y, si hace falta, «revisa el historial de Git».
4. Claude usa `git log` para encontrar el *commit* culpable y puede revertirlo.
5. En proyectos grandes, apunta con `@archivo`.
