# 04 · `/loop`, `/schedule` y el primer *skill* (`/clima`)

> Tareas que se repiten (`/loop` dentro de la sesión, `/schedule` como rutinas) y creación de un comando propio a nivel de proyecto pidiéndoselo a Claude. Antes de empezar: `/clear`.

## `/loop`: repetir mientras la sesión está abierta
- Ejecuta un *prompt* o un comando cada cierto intervalo (antes conocido como *proactive*).
- Se puede pedir en lenguaje natural:

```text
/loop Cada minuto, dime la temperatura y el clima en Ottawa, Canadá
```

- No hace falta *API key*: Claude consulta una API gratuita. Puede pedir permiso para acceder a internet.
- Crea una tarea tipo *cron* asociada a la **sesión**. En el proyecto aparece `.claude/scheduled_tasks.lock`.
- Los comandos permitidos quedan en `.claude/settings.local.json`.
- Comprueba **dónde** crea las cosas: una ruta con `~` (o `C:\Users\...`) es **global**.

### Cómo detenerlo
- En clase se interrumpe con `Ctrl + C`.
- Pide a Claude que elimine la tarea recurrente y confirma que ya no existe.
- Si no la reconoce, cierra la sesión y abre otra.
- Cada ejecución **consume cuota**: no lo dejes activo sin necesidad.

## `/loop` frente a `/schedule`

| | `/loop` | `/schedule` |
|---|---------|-------------|
| Dónde vive | En la sesión abierta | Rutinas ligadas a la cuenta de `claude.ai` |
| Uso | Vigilar algo mientras trabajas | Tareas periódicas con agentes, sin abrir `claude` |
| Acceso a MCP | El de la sesión | Los agentes pueden usar servidores MCP conectados |
| Coste | Consume cuota | Consume cuota |

- En la demo `/schedule` falló por la conexión con `claude.ai`; se verá más adelante.

### Ejemplo real del profesor (Coding Challenges)
- Rutina diaria que lanza **cinco agentes**.
- Uno crea ejercicios de programación y otro genera preguntas a partir de un Markdown con pruebas técnicas.
- En una ejecución detectó un problema de *copyright* (Amazon) y **no publicó** ese ejercicio.

## Crear un *skill*: `/clima`
No hace falta usar `/skills` para crearlo: basta con **describir lo que necesitas**.

```text
Créame un skill, a nivel de proyecto, para consultar el clima de una ciudad
```

| Paso | Detalle |
|------|---------|
| 1 | Dar acceso a `.claude/` (la carpeta del proyecto) |
| 2 | Se crea `.claude/commands/clima.md` |
| 3 | El **nombre del archivo** es el nombre del comando: `/clima` |
| 4 | Admite argumento: `/clima Tokyo`, `/clima Ciudad de México` |
| 5 | Pedir que la ciudad por defecto sea la tuya (en el curso, Ottawa) |
| 6 | Si no aparece, salir y volver a abrir `claude` |

- Al usarlo pide permiso para `curl` (y puede usar `python3`). Para revocarlo, quita la regla de los permisos (ver [`/permissions`](02-atajos-de-prompt-y-comandos-iniciales.md)).
- Para borrarlo: pedírselo a Claude o eliminar el archivo, y recargar Claude Code.

> **Nota:** en las versiones actuales, los comandos de `.claude/commands/` y los *skills* (`.claude/skills/<nombre>/SKILL.md`) se invocan igual con `/nombre`. Lo creado en clase es el formato de **comando**; el de *skill* permite además acompañarlo con archivos de apoyo.

## Lo que viene
Volver al Tetris, que **sigue con el *glitch*** sin resolver, y trabajarlo con Claude Code.

## Resumen
1. `/loop` repite una instrucción en un intervalo mientras la sesión está abierta.
2. `/schedule` crea rutinas periódicas con agentes y MCP, sin abrir `claude`.
3. Ambos consumen cuota.
4. Para crear un comando, descríbeselo a Claude e indica **nivel de proyecto**.
5. `.claude/commands/clima.md` da lugar a `/clima`, con argumento opcional.
6. Reiniciar Claude Code si el comando nuevo no aparece; revisar los permisos concedidos.
