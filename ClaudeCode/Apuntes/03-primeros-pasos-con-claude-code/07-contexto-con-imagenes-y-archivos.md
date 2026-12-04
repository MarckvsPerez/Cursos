# 07 · Dar contexto con imágenes, texto y archivos

> Pegar imágenes, bloques de texto y archivos en el prompt, pedir un cambio visual en Asteroids y deshacerlo con `/rewind` cuando no convence.

## Antes de empezar
- `/clear` **al iniciar cada conversación nueva**: contexto limpio, Claude enfocado en lo importante.

## El ejercicio
Una imagen de un asteroide (en el material adjunto). Los asteroides del juego tienen formas variadas, pero **ninguna** como esa. Objetivo: añadirla como una variante de asteroide **grande**.

- No quiero la imagen dentro del proyecto (una carpeta `resources/` sería una opción, pero aquí no tiene sentido). Se le pasa a Claude **como contexto**, sin guardarla en el repo.

## Formas de pasar contexto
| Qué pegas | Cómo | Qué ocurre |
|-----------|------|------------|
| **Imagen** | Copiar la imagen (`Ctrl + C`) y pegar en la terminal | Aparece como `Image #N`; Claude numera las imágenes según el contexto |
| **Bloque de texto** (p. ej. de `game.js`) | Copiar y pegar | Claude lo **compacta** en una referencia para no ocupar espacio |
| **Archivo** (JS, PDF, SVG…) | Copiar el archivo en el Finder y pegar | Pega la **ruta (*path*)**, no el contenido; Claude lee el archivo por su cuenta |

- Dos `Backspace` borran un bloque pegado.
- `Esc` dos veces **purga todo el prompt** (también la imagen: hay que volver a pegarla).
- Con una ruta, Claude ya tiene la referencia y todo lo relacionado con ese archivo pasa a ser contexto.

## Prompt usado
> Necesito que implementemos la imagen que te acabo de proporcionar y que sea un asteroide grande de las variaciones que tenemos actualmente.

- Antes de tocar código lo ideal es usar el **plan mode** (`Shift + Tab`). Aquí se saltó porque el cambio es pequeño y Claude ya conoce el tamaño de los asteroides.
- Regla: **siempre `plan mode` cuando vayas a buscar o modificar código.**

## Resultado
- Claude lee la imagen, detecta los patrones y crea un **polígono irregular** con generación aleatoria, añadiendo un nuevo tipo de asteroide con «piquito».
- **No es idéntico** a la imagen; se podría insistir hasta que lo sea.
- Crítica del profesor: el código usa **abreviaturas** poco legibles. Se deja así, pero se puede pedir que las cambie.

## Si no te gusta: deshacer
Sin *commit* previo y con el resultado peor que antes:
1. `Esc` dos veces → elegir el mensaje donde pediste el cambio.
2. `Enter` → **restaurar código y conversación**.
3. Recargar el juego: vuelve todo a como estaba.

- Se pagó por el experimento (tokens), pero revertir es muy fácil. Ver [`/rewind`](02-rewind-y-rename.md).
- **Después de un `/rewind` no se puede volver** a ese código.
- Si el resultado te gusta: **haz *commit*** de los cambios antes de seguir.
- Conclusión: trabaja **siempre con Git**.

## Más contexto
- Imágenes, rutas, PDFs: dáselos a Claude y observa qué hace.
- Peor caso: usa una ruta relativa para leerlo, o carga un *skill* si no sabe abrir ese tipo de archivo.

## Resumen
1. `/clear` al iniciar cada conversación.
2. Imagen → pegar; texto largo → se compacta; archivo → se pega su **ruta**.
3. `Esc` ×2 purga el prompt; `Backspace` ×2 borra un bloque.
4. Cambios sobre código → `plan mode`.
5. ¿No convence? `Esc` ×2 → restaurar código y conversación. ¿Convence? *Commit*.
