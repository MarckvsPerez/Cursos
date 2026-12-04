# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Qué es este repo

Repositorio de estudio del curso de Claude Code (en español). No es una aplicación: son apuntes en Markdown más dos ejercicios independientes. No hay build, lint ni tests.

## Estructura

- `ClaudeCode/Apuntes/` — notas del curso, una carpeta por sección (`01-instalacion-y-consumo`, `02-modelos-locales-ollama`, `03-primeros-pasos-con-claude-code`), un `.md` por clase numerado (`NN-tema.md`).
- `ClaudeCode/Apuntes/README.md` — índice con una tabla por sección. **Al añadir una nota, añadir su fila al índice** con enlace relativo.
- `ClaudeCode/01-first-code/contador.html` — ejercicio: contador en un solo HTML.
- `ClaudeCode/02-asteroids/` — clon de Asteroids de terceros (canvas + JS vanilla, sin dependencias). Tiene su propio `.git` y su `README.md`.

## Convenciones de los apuntes

- Idioma: español. Cada nota empieza con `# NN · Título`, una cita `>` de resumen, secciones con tablas y termina con `## Resumen` numerado.
- Enlaces entre notas con rutas relativas (p. ej. `[loop del agente](03-loop-del-agente.md)`).
- Los apuntes se generan a partir de transcripciones de clases pegadas por el usuario: condensar, no transcribir.

## Ejecutar los ejercicios

- `contador.html` y `02-asteroids/index.html`: abrir directamente en el navegador.
- Asteroids con servidor local: `npx serve .` dentro de `ClaudeCode/02-asteroids` (puerto 3000).
- `02-asteroids/game.js` (~423 líneas): todo el juego en un archivo; clases `Ship`, `Asteroid`, `Bullet`, `Particle`; entidades eliminadas se marcan con el flag `.dead`; espacio toroidal (*wrapping* de bordes).
