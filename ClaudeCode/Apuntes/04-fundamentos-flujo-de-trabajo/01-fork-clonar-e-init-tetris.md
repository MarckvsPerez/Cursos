# 01 · *Fork*, clonar el proyecto Tetris y `/init`

> Preparar el proyecto `claude-tetris`: hacer *fork* en GitHub, clonarlo en local como `03-tetris`, inicializarlo con `/init`, usar Claude para explorar el código y jugar la versión con *glitches* intencionados.

## 1. *Fork* del repositorio
Repositorio de partida (material adjunto): `DevTalles-corp/claude-tetris`.

**¿Por qué *fork*?** Para tener el código **en tu propio repositorio** y poder configurarlo y modificarlo. Más adelante se **integrará con GitHub**.

| Paso | Detalle |
|------|---------|
| 1 | Clic en **Fork** |
| 2 | Nombre libre (en el curso: `claude-tetris`) |
| 3 | Copiar **solo la rama `main`** |
| 4 | Esperar (proyecto muy pequeño, tarda poco) |

- La rama `main` de `devtalles-corp` no cambia: el *fork* es seguro.
- **Verificar** que el repositorio muestre **tu usuario**, el icono de *fork* y el texto «forked from…». Trabajar sobre el del profesor es el error típico.

## 2. Clonar en local
1. En **tu** *fork*: botón verde **Code** → copiar la URL.
2. Terminal (Warp, PowerShell, etc.) → `cd` a la carpeta del curso.
3. Clonar en un directorio con otro nombre:

```bash
git clone <URL-de-tu-fork> 03-tetris
cd 03-tetris
```

- Cambiar el nombre del directorio **no cambia el nombre del repositorio**, solo la carpeta local.
- Abrir la carpeta en VS Code (aceptar «Confiar en los autores») para ver qué hay.

> Aunque hagas *vibe coding* con agentes, **cuanto más sepas del lenguaje y de programación, mejores instrucciones podrás dar** al agente. Aquí el código es JavaScript y no hace falta dominarlo, pero ayuda.

## 3. Abrir Claude Code y `/init`
Lanzar `claude` dentro de la carpeta y confiar en ella.

### Revisar el modelo al abrir
- Al reabrir Claude Code **comprobar el modelo/plan activo**. A veces un proyecto cambia solo de `opusplan` (o el modelo que usabas) a otro. Ver [`opusplan`](../01-instalacion-y-consumo/07-configuracion-caveman-y-modelo.md).

### `/init`
- Recomendado **siempre** al empezar con un código base existente.
- Barre el código, lee `README.md` y demás archivos, y analiza estructura y arquitectura para crear `CLAUDE.md`.
- Permitir la edición en la sesión, o activar *auto edit on* con `Shift + Tab` para ahorrar preguntas.
- Más detalle en [`/clear`, `/init` y `CLAUDE.md`](../03-primeros-pasos-con-claude-code/05-clear-init-y-claude-md.md).

### Revisar el `CLAUDE.md` generado
Contenido típico en este proyecto:
- No hay *build step*: abrir `index.html` o `python3 -m http.server` (puerto 8000).
- Archivos, constantes y estructura del juego.

> El contenido **puede variar** según lo que decida el modelo. Revisarlo contra la estructura real del proyecto; se irá actualizando.

## 4. Preguntar a Claude por el código
Tras `/clear`, usar Claude como **lector/analista** del código base:

| Pregunta de ejemplo | Qué obtienes |
|---------------------|--------------|
| ¿Cómo se crean las piezas y formas de Tetris? | Explicación con **referencias a líneas** (p. ej. líneas 18–27) |
| ¿Se puede crear una figura nueva que no exista en Tetris? | Propuesta concreta (p. ej. la pieza **U**) |

- Las piezas son **un arreglo de arreglos** (matriz por forma): decisión de diseño de este proyecto.
- Si Claude ofrece añadir la pieza y solo era una pregunta → **decir que no**, y `/clear`.
- Muy útil para **analizar y leer** código que no conoces.

### Skill `caveman` (opcional)
- Reduce los *tokens* de **salida**; el *payload* de entrada crece un poco, pero los *tokens* de salida son **más caros**, así que compensa.
- No es obligatorio instalarlo. Ver [configuración de caveman](../01-instalacion-y-consumo/07-configuracion-caveman-y-modelo.md).

## 5. Jugar al Tetris
Abrir `ClaudeCode/03-tetris/index.html` en el navegador.

| Control | Acción |
|---------|--------|
| Flechas | Mover / girar |
| Espacio | Caída instantánea (*hard drop*) |

- Jugarlo un rato: comprobar controles, redimensionar la ventana, ver cómo se comporta.
- **Tiene *glitches* intencionados**. Ejemplo: al bajar una pieza, la siguiente aparece y **cambia de forma** de manera anómala. Se corregirán en próximas clases usando Claude.

## Resumen
1. Hacer **fork** de `DevTalles-corp/claude-tetris` (solo `main`) y comprobar que es **tu** repositorio.
2. `git clone <tu-fork> 03-tetris`: el directorio local puede llamarse distinto.
3. Al abrir Claude Code, **vigilar el modelo activo**.
4. `/init` genera `CLAUDE.md`; revisarlo y ajustarlo.
5. Con `/clear`, usar Claude para **preguntar y entender** el código (con referencias a líneas) sin modificarlo.
6. El juego trae **errores intencionados** que se arreglarán después.
