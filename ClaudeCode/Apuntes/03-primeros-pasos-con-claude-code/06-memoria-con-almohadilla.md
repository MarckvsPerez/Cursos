# 06 · Memoria rápida con `#` y dónde se guarda

> Pedirle a Claude que recuerde una regla («siempre respóndeme en inglés»), ver **dónde** la graba (memoria del proyecto vs `CLAUDE.md`) y cómo borrarla.

## Refuerzo: contexto
- `/clear` **al empezar cada nueva implementación**.
- `/context` para ver qué se envía y cómo se consume el contexto.
- **No esperar al 95-97 %**: ahí Claude se confunde y da resultados menos acertados.
- **Por encima del ~50 %** conviene pensar en compactar (se verá más adelante).

## Qué va en `CLAUDE.md`
Reglas de arquitectura, objetivos, cómo quieres que responda y reglas globales que gobiernan toda la aplicación. Ver [nota 05](05-clear-init-y-claude-md.md).

## Añadir una regla sobre la marcha
Si Claude resuelve algo de una forma que no quieres, o quieres que recuerde algo siempre: escribir `#` seguido de la instrucción.

```
# Quiero que siempre me respondas en inglés
```

- En modo **Accept edits on** (`Shift + Tab`) lo aplica sin preguntar.
- **El destino no es predecible**: puede ir a la **memoria** o al `CLAUDE.md`. Hay que mirar siempre qué pasó (`Ctrl + O` expande el detalle).

### Resultado en el ejemplo
- Respondió «lo tengo, siempre te responderé en inglés» y mostró `wrote 2 memories`.
- Lo grabó en la **memoria del proyecto**, **no** en `CLAUDE.md` (que no cambió).

| Destino | Ruta |
|---------|------|
| Memoria del proyecto | `~/.claude/projects/<ruta-del-proyecto>/memory/MEMORY.md` |
| `CLAUDE.md` del proyecto | `./CLAUDE.md` |
| `CLAUDE.md` global | `~/.claude/CLAUDE.md` |

## Encontrar los archivos
- Si no sabes dónde se guardan, **pregúntale a Claude**: «dame el *path* de los archivos globales de Claude».
- Abrir la carpeta: Mac `Cmd + Shift + G` en el Finder y pegar la ruta; Windows, pegarla en la barra del explorador.
- Dentro de `projects/` hay una carpeta por proyecto con su `memory/MEMORY.md`.
- Abrirlo muestra la regla grabada («responder siempre en inglés»).

## Borrar una memoria
- Sin miedo: si algo está mal, **borra el archivo** `MEMORY.md` (o edítalo).
- Después `/clear` y probar con una pregunta en español: «¿Cuál es la idea general de este proyecto?».
- Si **sigue respondiendo en inglés**: `/clear` otra vez, o cerrar y reabrir Claude Code. Puede conservar historial de la sesión anterior.

## Resumen
1. `/clear` al iniciar algo nuevo; `/context` para vigilar; compactar pasado el ~50 %.
2. `# regla` pide a Claude que recuerde algo para siempre.
3. Puede acabar en **memoria del proyecto** o en `CLAUDE.md`: comprobar dónde.
4. Las memorias son archivos editables y borrables en `~/.claude/projects/.../memory/`.
5. ¿No sabes dónde está algo? Pregúntaselo a Claude.
