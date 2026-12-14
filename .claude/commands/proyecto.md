---
description: Fase de idea de un proyecto personal - crea C:/dev/<nombre>, analiza la idea, investiga, propone enfoques y stack, y genera docs/plan.md, parando para preguntarme en cada paso
argument-hint: "<nombre-del-proyecto> <idea o ruta a un archivo con la idea>"
---
Vamos a preparar la fase de idea de un proyecto personal. Argumentos: $ARGUMENTS

La primera palabra es el **nombre** del proyecto y el resto es la **idea**. La carpeta del proyecto es `C:/dev/<nombre>` (la llamo PROYECTO abajo). Los agentes viven en `C:/dev/mis-agentes`, pero **todo lo que se genere va en `PROYECTO/docs/`, nunca en `mis-agentes`**.

Usa los subagentes indicados con la herramienta Agent y pásales siempre la ruta de PROYECTO.

## Cómo funcionan las PARADAS
En cada **PARADA** no sigas por tu cuenta:
1. Enséñame un resumen corto de lo que han escrito los agentes en ese paso (lo importante, no el documento entero) y la ruta de los archivos por si quiero leerlos.
2. Pregúntame con AskUserQuestion: «Sigue» o «Quiero cambiar algo». Añade las preguntas concretas de esa parada.
3. Si quiero cambiar algo: apúntalo en `PROYECTO/docs/decisiones.md` (una línea por decisión, con el paso en que se tomó), pide al agente de ese paso que rehaga su documento teniendo en cuenta la corrección y `docs/decisiones.md`, y vuelve a enseñármelo. Repite hasta que diga «Sigue».
4. Lo que yo decida manda sobre lo que recomiende cualquier agente.

## Pasos
1. Si falta el nombre o la idea, pídelos y para. El nombre va en minúsculas y con guiones (p. ej. `gastos-casa`).
2. Si PROYECTO ya existe y tiene `docs/plan.md`, avisa y pregunta si se sobrescribe o se usa otro nombre. Si no existe, créalo con `docs/` dentro y un `docs/decisiones.md` vacío con el título «Decisiones».
3. Guarda la idea en `PROYECTO/docs/00-idea.md`. Si es una ruta a un archivo (PDF, md, txt), léelo y copia su texto.
4. **En paralelo** (los dos en el mismo mensaje):
   - `analista`: "Proyecto en PROYECTO. Analiza la idea de `docs/00-idea.md` y escribe `docs/01-requisitos.md`."
   - `investigador`: "Proyecto en PROYECTO. Investiga la idea de `docs/00-idea.md` y escribe `docs/02-investigacion.md`, incluidos los stacks que encajan."
5. **PARADA 1 — Análisis e investigación.** Enséñame los requisitos, las dudas del analista y lo principal de la investigación. Pregúntame las dudas del analista y si hay algo de la investigación que no me guste o que falte por investigar.
6. `ideador`: "Proyecto en PROYECTO. Lee `docs/` (incluido `docs/decisiones.md`) y escribe `docs/03-ideas.md`."
7. **PARADA 2 — Enfoque y lenguaje.** Enséñame los 3 enfoques y los stacks que propone la investigación, con sus pros y contras. **Pregúntame siempre qué enfoque y qué lenguaje/stack quiero**: no des por hecho React ni ningún otro. Ofrece de 2 a 4 opciones que encajen con este proyecto (tu recomendación primero) y deja que responda otra con «Other». Apunta lo elegido en `docs/decisiones.md`.
8. `arquitecto`: "Proyecto en PROYECTO. Lee `C:/dev/mis-agentes/CLAUDE.md` y todo `docs/` y escribe `docs/plan.md` con el enfoque y el stack de `docs/decisiones.md`."
9. `revisor`: "Proyecto en PROYECTO. Revisa `docs/plan.md` y escribe `docs/04-revision.md`."
10. **PARADA 3 — Plan y revisión.** Enséñame la idea en una frase, el flujo principal, el MVP, las fases, los 3 riesgos principales y las mejoras del revisor. Pregúntame (multiSelect) qué mejoras del revisor aplico.
11. `arquitecto`: "Proyecto en PROYECTO. Actualiza `docs/plan.md` aplicando solo estas mejoras de `docs/04-revision.md`: <las que elegí>. Las demás van a «Más adelante». Añade al final una sección «Cambios tras la revisión»." Después revisa tú mismo `docs/plan.md` frente a la checklist de `docs/01-requisitos.md` y `docs/decisiones.md`. Si falta algo, pide al `arquitecto` que lo corrija.
12. **Para aquí y no escribas código.** Termina con: "El plan está en `C:/dev/<nombre>/docs/plan.md`. Cuando esté aprobado, ejecuta `/diseno <nombre>` (si tiene interfaz) y después `/construir <nombre>`. Si quieres cambiar algo, dímelo y actualizo el plan."
