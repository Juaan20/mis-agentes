# Mis agentes de Claude Code

Equipo de agentes para mis proyectos personales: analiza la idea, investiga, planifica, revisa el plan y construye el código en el lenguaje que elijas para cada proyecto (por defecto React + Vite + Tailwind y Node + Express + SQLite).

Esta carpeta solo guarda los agentes. Cada proyecto se crea y se trabaja en `C:/dev/<nombre>`.

## Arranque
1. Requisitos: Node 24 o superior y Claude Code.
2. Abrir Claude Code en `C:/dev/mis-agentes` (siempre aquí, aunque el proyecto esté en otra carpeta).
3. Opcional: `node oficina/server.js` y abrir http://localhost:4545 para ver a los agentes trabajando.

## Flujo
1. `/proyecto <nombre> <idea o ruta de un archivo>` → crea `C:/dev/<nombre>` con la investigación, las ideas, el plan y la revisión en `docs/`. Se para en cada paso para que corrijas lo que no te guste y elijas enfoque y lenguaje (lo que decides queda en `docs/decisiones.md`).
2. Revisar y aprobar `C:/dev/<nombre>/docs/plan.md`.
3. `/diseno <nombre> [estilo]` → `docs/diseno.md`.
4. `/construir <nombre>` (o `/construir <nombre> solo front` / `solo back`) → código, tests y `README.md` del proyecto. Te pregunta antes de empezar, tras la primera versión y si algún agente quiere salirse del plan.

## Agentes
| Agente | Qué hace |
|---|---|
| analista | Requisitos, criterios de éxito y dudas |
| investigador | Soluciones parecidas, APIs, librerías y lenguajes que encajan |
| ideador | 3 enfoques con pros y contras |
| arquitecto | `docs/plan.md`: MVP, API, datos y fases |
| revisor | Critica el plan: lo que falta, sobra o se complica |
| frontend / backend | Construyen el código |
| tester | Tests del flujo principal |
| documentador | README del proyecto |

Lo antiguo del hackathon (jurado, pitch y `/hackaton`) está guardado en `archivo-hackaton/`.

Las reglas completas están en [CLAUDE.md](CLAUDE.md).
