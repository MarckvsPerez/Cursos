# 01 · Primer código con Claude Code (`01-first-code`)

> Primera práctica real: crear una carpeta de trabajo, abrir Claude Code dentro de ella, generar un archivo y conocer los modos de permisos (`Shift + Tab`).

## Preparar la carpeta de trabajo
1. Crear una carpeta con el nombre que quieras (el instructor usa `Claude Code`) y, dentro, una subcarpeta `01-first-code`.
2. Debe estar **vacía**: borrar cualquier `index.html` de las pruebas de configuración anteriores.
3. Abrirla en VS Code (o tu editor favorito, Neovim, Vim…). Aquí el editor sirve **solo para ver los archivos**.
4. Abrir la terminal y entrar en la carpeta (`cd`, o arrastrarla a la terminal) y ejecutar `claude`.

> **Regla:** trabajar con Claude Code **siempre dentro de un directorio**. Es su ámbito de lectura y escritura.

## Anatomía de la pantalla
Parte de lo que se ve **no es de Claude Code**, sino de la terminal (Warp en la clase): barra inferior, historial de comandos, *remote control* de Warp, explorador de archivos, etc. Lo que importa es el recuadro central:

| Elemento | Qué indica |
|----------|-----------|
| Nombre y **versión** | Se actualiza con frecuencia (ventaja de ser una CLI) |
| **Modelo** | El que se está usando |
| **Nivel de esfuerzo** (*effort*) | Más esfuerzo = más tokens, mejores resultados. Menos = menos tokens, peores resultados |
| **Plan** y **carpeta** | Suscripción activa y directorio de trabajo |

- El instructor trabaja normalmente con el esfuerzo **mínimo**; se ajusta según la tarea.
- Se puede mostrar el **consumo de contexto** en la parte inferior mediante una extensión (se verá más adelante).

## Atajos de entrada
Escribir `?` muestra la lista de comandos y atajos. Los cinco clave:

| Atajo | Función |
|-------|---------|
| `/` | Ejecutar comandos |
| `@` | Referenciar archivos o rutas |
| `&` | Mandar una tarea al *background* de inmediato |
| *by the way* (`/btw`) | Resolver una duda mientras Claude trabaja, sin interrumpirlo |
| `Shift + Tab` | Cambiar de modo de permisos (ver más abajo) |

- Se pueden **arrastrar archivos, documentos e imágenes** al prompt, o copiarlos (`Ctrl + C`) y pegarlos (`Ctrl + V`): pasan al contexto.
- También se pueden pegar rutas.

## Ejercicio: crear un contador
Prompt usado:

> Necesito que me crees un archivo .html y dentro de él haz un contador, algo superbásico, no hace falta que apliques ningún estilo, algo simple, lo más simple posible y que funcione.

- Claude crea `contador.html` con la estructura y los botones (incrementar / decrementar).
- Antes de escribir, **pide permiso**. Opciones:
  | Respuesta | Efecto |
  |-----------|--------|
  | Sí | Solo esta vez; preguntará de nuevo |
  | Sí, y permitir ediciones en esta sesión | No vuelve a preguntar por escrituras mientras dure la sesión |
- Se ve el **consumo de tokens** y el **tiempo de ejecución** de la tarea.
- Para probarlo: doble clic en `contador.html` y se abre en el navegador. No hay *live reload*; depende de la tecnología del proyecto.

## Segunda petición en la misma sesión
> Necesito que le pongas un fondo oscuro y que el texto se pueda ver bien en ese fondo oscuro.

- Todo lo anterior (prompt, respuesta, archivo creado) **sigue formando parte del contexto** de esta conversación.
- Normalmente conviene limpiar con `/clear` al terminar una tarea (ver [04 de la sección 01](../01-instalacion-y-consumo/04-contexto-y-tokens.md)), pero aquí se mantiene a propósito para encadenar el cambio.
- Si Claude da un error al editar, **lo detecta y lo corrige solo**.
- Recargar el navegador para ver el modo oscuro; el contador sigue funcionando.
- **Revisar siempre qué modificó.** Se verá en detalle más adelante.

## Modos de permisos: `Shift + Tab`
Pulsar `Shift + Tab` en Claude Code alterna entre los modos (se ve abajo, o solo aparece `?`):

| Modo | Comportamiento |
|------|----------------|
| *Default* | Pregunta antes de editar y antes de ejecutar comandos |
| **`accept edits on`** | Edita archivos **sin preguntar**, pero sigue pidiendo confirmación para comandos de *shell* |
| **`plan mode`** | **Solo lectura**: no modifica nada hasta que apruebes el plan |

### Por qué el *plan mode* es indispensable en tareas grandes
- Claude puede interpretar tu petición de forma más compleja de lo que querías.
- Sin plan, empieza a ejecutar y **quema tokens** en algo que luego descartas ("eso no era lo que quería").
- Con plan, ves **qué va a hacer antes de hacerlo** y lo corriges.
- Más adelante se verá cómo evitar las confirmaciones de forma segura.

## Resumen
1. Carpeta vacía propia + `claude` dentro.
2. Leer la cabecera: versión, modelo, *effort*, plan.
3. `/`, `@`, `&`, `/btw`, `Shift + Tab`.
4. Permisos de edición por sesión; revisar siempre los cambios.
5. `plan mode` antes de tareas pesadas.
