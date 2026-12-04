# 10 · Nueva funcionalidad: *power-up* de disparo triple (rama + `plan mode`)

> Flujo completo para añadir una *feature* en Asteroids: rama de Git, prompt largo, `plan mode`, iterar el plan, revisar, probar, *commit*, *merge* y borrar la rama.

## Antes de empezar
- `/clear` para vaciar el contexto.
- Material: un **Gist** con ideas de *power-ups*: escudo temporal, **disparo triple**, *slow motion*, bomba nova, hiperpropulsión. Pensados como objetos flotantes con figuras geométricas que aparecen al destruir un asteroide o de forma aleatoria.
- Se implementa **disparo triple**; el resto es **tarea**: elegir otro *power-up* del Gist (o inventarlo) y hacerlo igual.
- El profesor generó el *prompt* del Gist con ayuda de una IA. Ver el curso de ingeniería de *prompt*.

## 1. Rama de Git (siempre)
Aunque Claude permita revertir, **Git es el punto de control real**.

```bash
git checkout -b 01-powerup-triple-shot
```

- Prefijo numérico (`01-…`) para escribirlo rápido con `Tab`.
- Se puede pedir a Claude que la cree, pero **quema tokens** en algo que tarda una fracción de segundo.
- Más adelante: varios agentes con varias ramas a la vez.

## 2. Prompt
- Copiar la especificación del Gist y pegarla (si es larga se compacta).
- Empezar con «Vamos a implementar la siguiente funcionalidad» y añadir condiciones propias:
  > El *power-up* debe aparecer cuando se destruye un asteroide, de forma aleatoria, una sola vez por juego.
- Especificación del Gist: la nave dispara **tres balas en abanico** simultáneamente.

## 3. `plan mode` (`Shift + Tab`)
Obligatorio al tocar código: se revisa antes de que Claude edite.
- Claude lee `game.js` y analiza cómo funciona el juego. Cuanto más contexto, **menos iteraciones**.
- Con muchas líneas de salida, subir con *scroll*. Aquí ayuda `caveman` y pedir concisión.
- El plan incluye: clase `PowerUp`, método `draw`, cambios en `Ship`, etc. **Léelo entero**.
- Al final pregunta: aceptar y autoeditar, aceptar manualmente, volver a planear o indicarle cambios.

### Iterar el plan
Seguir en `plan mode` y pedir ajustes antes de aceptar:
> El *power-up* no debe durar 10 segundos, solo 5.

- Claude actualiza el plan («5 segundos y vuelve a una bala»). Revisar cada vez.
- Aceptar con autoedición cuando esté bien.

## 4. Implementación
- Seguir los cambios en **Source Control** de VS Code: constantes (`TRIPLE_SPREAD`, duraciones…), clase nueva, etc.
- **Pensar a futuro**: habrá más de un *power-up*. Claude creó un arreglo `powerUps`, lo que hace más barata la siguiente implementación.
- Resumen final: *drop* con **15 %** de probabilidad al destruir cualquier asteroide, **una vez por partida**.

## 5. Probar e iterar
- Recargar y jugar. Aparece con su icono; disparo triple con *timer* visible (si no lo pone, pedirlo: «impleméntame un *timer* de la duración del *power-up*»).
- En la prueba no volvió a aparecer. Nueva petición, de nuevo con `plan mode`:
  > Asegúrate de que aparezca **al menos una vez por nivel**.
- Revisar de nuevo las modificaciones. Al aceptar el cambio, elegir la opción de no volver a preguntar.
- Probar otra vez: aparece, con duración y *timer*.

## 6. Cerrar la *feature*
1. *Commit* («implementación del *triple shot*»), desde Claude o desde VS Code. Leer el mensaje.
2. No se publica la rama; ya está terminado el trabajo.
3. Integrar y limpiar:

```bash
git checkout main
git merge 01-powerup-triple-shot
git branch -d 01-powerup-triple-shot
```

- `Tab` autocompleta nombres de rama.
- `push` de `main` es opcional. El profesor no lo hace para compartir el código original.
- El profesor tiene una rama con tres *power-ups* en su repositorio para la próxima clase.

## Resumen
1. `/clear` y **rama nueva** antes de empezar.
2. Prompt con especificación + reglas propias.
3. **`plan mode`**: leer el plan, pedir cambios y aceptar solo cuando esté bien.
4. Pensar a futuro (extensible) y **revisar siempre** el código.
5. Probar; si falla, pedir el ajuste, otra vez con `plan mode`.
6. *Commit* → `checkout main` → `merge` → `branch -d`.
