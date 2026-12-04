# 05 · Integración de Claude con GitHub

> Instalar la aplicación de Claude en tu repositorio para invocarlo con `@claude` desde *issues* y *pull requests*. Se ejecuta en GitHub Actions, no en tu máquina.

## Antes de empezar
- Confirma que trabajas sobre **tu** repositorio (tu *fork*), no el del profesor:

```bash
git remote -v
```

- No hace falta preguntárselo a Claude: es gastar tokens en algo que `git` responde gratis.

## Instalación: `/install-github-app`
Dentro de Claude Code, escribe `/github` y selecciona el comando que aparece.

| Paso | Qué hacer |
|------|-----------|
| 1 | Elegir el repositorio actual (o indicar otro) |
| 2 | En GitHub, configurar la aplicación en tu usuario |
| 3 | Dar acceso **solo al repositorio** (`claude-tetris`), no a toda la cuenta, y guardar |
| 4 | Volver a la terminal y pulsar `Enter` |
| 5 | Seleccionar los *workflows*: mención `@claude` y *code review* |
| 6 | Crear un ***long-lived token*** y autorizarlo en la web de Claude |
| 7 | Revisar y hacer *merge* del *pull request* que añade los *workflows* |

- El *token* usa tu **suscripción**: no necesitas crear una *API key*.
- La aplicación obtiene permisos sobre código, *issues*, *pull requests* y más. Por eso conviene limitarla a repositorios concretos (**mínimo privilegio**).
- Antes de hacer *merge*, espera a que terminen las comprobaciones del *pull request* (hasta unos 5 minutos).
- Después puedes borrar la rama y traer los cambios:

```bash
git pull
```

## Los dos *workflows*
Quedan en `.github/workflows/` y corren sobre Ubuntu.

| Archivo | Cuándo se dispara | Qué hace |
|---------|-------------------|----------|
| `claude-code-review.yml` | Eventos de *pull request* | Revisa el código |
| `claude.yml` | Mención `@claude` en *issues*, *pull requests* o sus comentarios | Atiende lo que le pidas |

- Los disparadores exactos están en la sección `on:` y en la condición `if:` de cada YAML: **léelos**.
- El modelo y el comportamiento se pueden configurar en esos archivos (en la demo usa Sonnet).

## Habilitar *issues* en un *fork*
Los *forks* traen los *issues* desactivados.

1. `Settings` → sección `Features`.
2. Marcar **Issues** (los *wikis* no se usan).
3. Recargar la página: aparece la pestaña `Issues`.

## Probarlo
1. Crear un *issue* deliberadamente vago, como lo haría un *Project Manager*:
   - Título: `Falta el título del juego`
   - Descripción: `Hace falta el título para que la gente sepa que está jugando Tetris`
2. Comentar:

```text
@claude Analiza este requerimiento
```

3. Seguir la ejecución en la pestaña `Actions`.
4. Ver el progreso en el propio *issue*: Claude actualiza su comentario (recarga la página).

| Detalle | Nota |
|---------|------|
| Autocompletado | `@claude` no aparece al escribir `@`: escríbelo completo y sin errores |
| `#2` | Es el número que GitHub asigna a *issues* y *pull requests* (numeración compartida), no algo de Claude |
| Tiempo | Tarda porque hay que levantar el *runner* antes de conectar con Claude |
| Coste | Cada ejecución consume cuota de tu suscripción |

## Lo que viene
Verificar los cambios que proponga Claude **antes de aceptarlos**. Más adelante: mejorar *issues* vagos con Claude y reutilizar el *long-lived token*.

## Resumen
1. Comprueba con `git remote -v` que es tu repositorio.
2. `/install-github-app` instala la aplicación y prepara los *workflows*.
3. Limita el acceso a los repositorios que necesites.
4. Haz *merge* del *pull request* de instalación y luego `git pull`.
5. En un *fork*, habilita *Issues* en `Settings`.
6. Invoca a Claude escribiendo `@claude` y sigue el progreso en `Actions` o en el *issue*.
7. No aceptes sus cambios sin revisarlos.
