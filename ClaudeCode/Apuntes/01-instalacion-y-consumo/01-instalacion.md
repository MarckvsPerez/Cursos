# 01 · Instalación y primer uso

## Instalación
- Usar el instalador oficial (macOS/Linux/Windows) del quickstart: se **autoactualiza**.
- Homebrew y Winget funcionan, pero **no** se actualizan solos.
- Verificar: `claude --version`. Si no lo reconoce, reabrir la terminal.

## Requisitos
- Necesita suscripción **Pro** o superior (el tier gratuito NO incluye Claude Code).
- Recomendado empezar con la opción más barata que lo incluya.

## Primeros pasos
```bash
mkdir 01-first-code && cd 01-first-code   # trabajar siempre dentro de un directorio
claude auth login                          # autentica vía navegador
claude                                     # arranca la sesión
```
- Claude Code accede a **todo el directorio** donde se lanza → cuidado con dónde lo ejecutas.
- Claude Code es un *harness*: envoltorio de los modelos de Anthropic orientado a código.

## Modelos
- `/model` lista los modelos disponibles.
- `/model opusplan` → Opus para planificar, Sonnet para el resto.
- Hay modelos más caros y más baratos; elegir según la tarea.

## Prueba
- Enviar `ping` y esperar `pong` confirma que funciona.

## Pendiente (próximos videos)
- Configuración global, local y por proyecto (p. ej. idioma de respuesta).
