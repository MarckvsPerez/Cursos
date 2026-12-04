# 06 · Reducir el consumo de tokens (documentación oficial, parte 2)

> Continuación de [05](05-reducir-consumo-tokens.md). Es un repaso de conceptos que se desarrollan más adelante en el curso: de momento basta con saber que existen. En la próxima clase: *skills* y herramientas concretas para mitigar el gasto.

## Plugin de inteligencia de código (lenguajes con tipado estricto)
- Si usas Claude Code para programar, instala el *plugin* de **code intelligence** del lenguaje que uses (enlace en la documentación de Anthropic).
- Permite a Claude **saltar a definiciones y referencias** y localizar más rápido las piezas que debe tocar, en lugar de buscar a ciegas (menos lecturas = menos tokens).
- No hace falta instalarlo ahora: se hará al trabajar en la aplicación del curso.

### Seguridad con *plugins*
1. Usar **plugins oficiales** siempre que existan.
2. Si no, elegir los que tengan **mucha comunidad** (estrellas, uso) y estén probados por otros.
3. O los de personas de **confianza** contrastada.
- **No instalar nada sin validar**: un *plugin* malicioso (un "troyano") puede apoderarse de tu IA y de lo que ve.

## Delegar procesamiento en *hooks* y *skills*
| Pieza | Qué es | Ejemplo / beneficio |
|-------|--------|---------------------|
| **Hooks** | Proceso que se ejecuta **antes o después** de una interacción | Antes de enviar 10.000 líneas de log, un *hook* filtra solo las líneas con el error. Reduce lo que **va** al modelo y lo que **vuelve** |
| **Skills** | Habilidades que enseñan a Claude a hacer una tarea concreta | En vez de repetir cómo se hace algo cada vez, se encapsula (p. ej. lanzar un *deployment* o un CI/CD). Se pueden crear propias o usar de repositorios de confianza |

## Documentación de Anthropic en Markdown
- Cada página oficial tiene un botón para **copiar el contenido como Markdown**. Útil para pegarlo en el editor y usarlo como entrada para *skills*, *plugins* o prompts.
- **No pedir a Claude que lea sitios web enteros**: el HTML trae mucho CSS y JavaScript y sobrecarga el contexto para una consulta simple.
- Lo recomendado: un paso previo que **convierta el HTML a Markdown** limpio (se verá más adelante).

## `CLAUDE.md`
- Poner ahí las **instrucciones macro** y reglas importantes de la aplicación.
- Se **envía en todas las peticiones**, así que debe tener un tamaño razonable y reglas apropiadas (ver [04](04-contexto-y-tokens.md): memoria = parte fija).
- Si crece demasiado: separarlo en **skills** o delegarlo a **agentes personalizados**.

## Esfuerzo, modelo y pensamiento
- Se puede ajustar el **nivel de esfuerzo** y el **modelo** según la tarea.
- Para tareas críticas se puede **ampliar el pensamiento** (*extended thinking*), incluso con el modelo más potente.
- **Contra:** penaliza mucho el consumo de tokens. Usarlo con criterio.

## Subagentes
- Permiten **delegar operaciones** a agentes orquestados por el agente principal.
- Cada uno tiene **instrucciones y tarea especializadas** y solo se activa cuando tú lo pides o cuando Claude decide que lo necesita.
- Se verán en detalle más adelante.

## Buenas prácticas de trabajo
| Práctica | Por qué |
|----------|---------|
| **Prompts específicos** | Menos idas y vueltas. Existe un curso general de ingeniería de prompts como complemento |
| **Plan mode** en tareas complejas | Pedir "enséñame qué vas a hacer, hazme un plan" y **corregir antes de implementar**: implementar es otro gasto de tokens |
| **Corregir el rumbo pronto** | Evitar gastar tokens en resultados basura que luego se descartan. **Todo *output* se paga** |
| **Objetivos de verificación** | Dar a Claude una forma de **autoevaluarse** (tests, criterios de éxito) |
| **Probar incrementalmente** | No pedir "genérame un Uber sin errores": construir por pasos y ajustar el rumbo en cada uno |
| **Evitar tareas largas en segundo plano** | Aunque no mires la terminal, hay consumo en segundo plano: tiempo corriendo = tokens quemados |

## Ideas clave
- El ahorro viene de **enviar menos** (hooks, filtrar, Markdown limpio) y de **equivocarse menos** (plan mode, prompts concretos, verificación).
- Casi todo lo mencionado (hooks, skills, subagentes, `CLAUDE.md`, plan mode) tiene su sección propia más adelante.

Relacionado: [05 · Reducir el consumo (parte 1)](05-reducir-consumo-tokens.md), [04 · Contexto y tokens](04-contexto-y-tokens.md).
