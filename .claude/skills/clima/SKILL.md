---
name: clima
description: Consulta el clima actual y la previsión de una ciudad. Usar cuando se pregunte por el tiempo, el clima o la temperatura de un lugar, o con /clima <ciudad>.
argument-hint: "[ciudad]"
---

# Clima

Ciudad solicitada: $ARGUMENTS

1. Si no se indica ciudad, pregúntala y espera la respuesta.
2. Acepta solo letras, espacios, guiones, apóstrofos, puntos y comas. Rechaza cualquier otra cosa.
3. Sustituye los espacios por `+` y consulta wttr.in (no necesita API key):

```bash
curl -sS --fail --max-time 15 "https://wttr.in/CIUDAD?format=j1&lang=es"
```

4. Responde en español y de forma breve:
   - Lugar encontrado (`nearest_area`), para detectar ciudades mal interpretadas.
   - Ahora (`current_condition`): estado, temperatura y sensación en °C, humedad y viento en km/h.
   - Hoy y mañana (`weather`): mínima, máxima y probabilidad de lluvia.
5. Si la petición falla, dilo con el error. No inventes datos.
