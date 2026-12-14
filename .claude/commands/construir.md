---
description: Fase de código de un proyecto personal - construye en C:/dev/<nombre> según docs/plan.md, parando para preguntarme antes de empezar, al acabar cada parte y si algo se sale del plan
argument-hint: "<nombre-del-proyecto> [opcional: solo front | solo back | instrucciones extra]"
---
Vamos a construir un proyecto personal a partir de su `docs/plan.md`, que ya está aprobado. Argumentos: $ARGUMENTS

La primera palabra es el **nombre** del proyecto y el resto, instrucciones extra. La carpeta del proyecto es `C:/dev/<nombre>` (PROYECTO). Todo el código va ahí, nunca en `mis-agentes`. Si falta el nombre, enséñame las carpetas de `C:/dev` que tengan `docs/plan.md` y pregúntame cuál. Pasa siempre la ruta de PROYECTO a cada subagente.

## Cómo funcionan las PARADAS
En cada **PARADA** no sigas por tu cuenta: enséñame un resumen corto y pregúntame con AskUserQuestion «Sigue» o «Quiero cambiar algo». Si quiero cambiar algo, apúntalo en `PROYECTO/docs/decisiones.md`, pide al agente correspondiente que lo cambie y vuelve a enseñármelo. Repite hasta que diga «Sigue».

**Si un agente se quiere salir del plan** (otra librería, cambiar la API, otra estructura, quitar algo...), no lo decide él: para y te lo cuenta. Tú me lo preguntas a mí con las opciones y sus pros y contras. Si digo que sí, cambia primero `docs/plan.md`, apúntalo en `docs/decisiones.md` y luego sigue el agente.

## Pasos
1. Comprueba que existe `PROYECTO/docs/plan.md`. Si no existe, di que primero hay que ejecutar `/proyecto <nombre> <idea>` y para. Si el proyecto tiene interfaz y no existe `PROYECTO/docs/diseno.md`, pregunta si se ejecuta antes `/diseno <nombre>` (recomendado) o si se sigue con el estilo por defecto.
2. **PARADA 1 — Antes de empezar.** Enséñame qué se va a construir: stack, partes (front, back u otras según el plan), fases y lo que quedará funcionando al final de cada una. Si PROYECTO no es un repositorio git, pregúntame en esta misma parada si lo inicializamos ahí (`git init` + `.gitignore` adecuado al stack, que siempre incluya `.env`).
3. **En paralelo** (en el mismo mensaje), salvo que las instrucciones extra digan "solo front" o "solo back":
   - `frontend`: "Proyecto en PROYECTO. Construye `frontend/` siguiendo `docs/plan.md`, `docs/diseno.md` y `docs/decisiones.md`."
   - `backend`: "Proyecto en PROYECTO. Construye `backend/` siguiendo `docs/plan.md` y `docs/decisiones.md`."
   Si el plan no tiene front y back separados (p. ej. un script, una app de escritorio o una CLI), usa el agente que encaje y dile qué parte construir.
4. Si algún agente vuelve diciendo que necesita salirse del plan, pregúntamelo (ver arriba) antes de seguir.
5. Integración: arranca las partes en segundo plano y comprueba que se hablan entre sí según el contrato de la API. Si no cuadran, corrige el lado que se desvía del plan.
6. **PARADA 2 — Primera versión.** Dime qué funciona, qué es todavía de mentira (mock) y cómo probarlo yo: qué terminal, qué carpeta y qué comando, y qué URL abrir. Pregúntame si algo no me gusta antes de pasar a los tests.
7. **En paralelo**:
   - `tester`: "Proyecto en PROYECTO. Escribe y ejecuta los tests según `docs/plan.md`."
   - `documentador`: "Proyecto en PROYECTO. Escribe el `README.md` según `docs/plan.md` y lo que hace realmente el código."
8. **PARADA 3 — Final.** Resúmeme el estado de los tests, los bugs arreglados, lo que queda pendiente y los siguientes pasos de «Más adelante». Pregúntame si seguimos con algo de «Más adelante» o lo dejamos aquí.
