# 06 · Revisar la rama de Claude y cerrar el *issue* con un *pull request*

> Claude resolvió el *issue* en una rama aparte. Antes de unirla: probarla en local, abrir el *pull request*, esperar el *code review* y hacer *merge* con criterio. Continúa la [integración con GitHub](05-integracion-github.md).

## Probar la rama en local
La solución puede variar entre ejecuciones; lo que importa es que **cumpla el requerimiento** (que el juego muestre su título).

Copia el nombre de la rama desde GitHub:

```bash
git fetch
git checkout <rama-de-claude>
```

- No hay que crearla: ya existe en el remoto y Git genera la copia local que la sigue.
- `git fetch` asegura que tu repositorio conoce las ramas nuevas.
- Prueba el resultado: abre `index.html` (o levanta el servidor). Comprueba el cambio **y** que nada se haya roto.
- Sería ideal tener pruebas automáticas.
- Se lo podrías pedir a Claude, pero es gastar *tokens* en algo trivial.

## Borrar la rama local (opcional)

```bash
git checkout main
git branch -d <rama-de-claude>
```

| Cuidado | Detalle |
|---------|---------|
| `-d` | Borra solo la rama **local**, no la remota |
| Seguridad | `-d` se niega si hay commits sin integrar ni subidos; `-D` fuerza el borrado |
| `main` | No la borres |
| `Tab` | Autocompleta el nombre de la rama |

## Crear el *pull request*
Un *pull request* propone llevar la rama a `main`.

- Incluye `Fixes #2` en la descripción: enlaza el PR con el *issue* y lo **cierra automáticamente** al hacer *merge* en la rama por defecto.
- Al crearlo se dispara el ***workflow* de *code review***, que usa tu suscripción.

## Esperar la revisión

| Paso | Detalle |
|------|---------|
| 1 | Seguir la tarea en `Actions` (progreso, errores, modelo) |
| 2 | **No** hacer *merge* aunque el botón esté disponible (tarda entre 2 y 5 minutos) |
| 3 | Si encuentra problemas: corregir en la misma rama o rechazar el PR |
| 4 | Si está limpio: *merge* y borrar la rama |

> Un *review* sin hallazgos **no demuestra** que el código sea correcto. La decisión de unirlo sigue siendo tuya.

## Traer los cambios

```bash
git checkout main
git pull
```

- Cambian `index.html` y `style.css`; recarga el Tetris y verás el título.
- El *issue* aparece cerrado y enlazado al PR.
- `main` suele estar conectada a un flujo de **CI/CD**: lo que unes puede acabar desplegado.

## Lo que viene
Reutilizar el *token* creado en la instalación. Está en `Settings` → `Secrets and variables` → `Actions`, con el nombre `CLAUDE_CODE_OAUTH_TOKEN`.

- Su valor **no se puede volver a ver**, pero los *workflows* sí pueden usarlo.
- Si lo renombras o recreas con otro nombre, actualiza las referencias en los YAML.

## Resumen
1. No unas la rama de Claude sin probarla.
2. `git fetch` + `git checkout <rama>` para revisarla en local.
3. `git branch -d` borra solo la rama local.
4. `Fixes #N` cierra el *issue* al hacer *merge*.
5. Espera el *code review* antes de unir, sin delegar en él tu criterio.
6. Tras el *merge*: `git checkout main` y `git pull`.
7. El *token* queda como secreto `CLAUDE_CODE_OAUTH_TOKEN`.
