# Mis agentes: reglas para mis proyectos personales

Esta carpeta (`C:/dev/mis-agentes`) solo guarda los agentes, los comandos y la oficina. **Los proyectos no se crean aquí**: cada uno vive en su propia carpeta `C:/dev/<nombre>`. Claude se abre siempre en `mis-agentes` y trabaja sobre esa carpeta.

## Flujo
1. `/proyecto <nombre> <idea>` → crea `C:/dev/<nombre>` y hace la fase de idea: analista + investigador → PARADA → ideador → PARADA (elijo enfoque y lenguaje) → arquitecto → revisor → PARADA → el arquitecto aplica las mejoras que elijo. Deja todo en `C:/dev/<nombre>/docs/` y termina con `docs/plan.md`.
2. Reviso y apruebo `docs/plan.md` (se puede editar a mano).
3. `/diseno <nombre> [estilo]` → pregunta cómo quiero que se vea y genera `docs/diseno.md` (paleta, fuentes, componentes).
4. `/construir <nombre>` → fase de código con PARADAS antes de empezar, tras la primera versión y al final. Luego tests y README.

## Paradas y decisiones
- En cada PARADA Claude me enseña un resumen y me pregunta antes de seguir. Si algo no me gusta, el agente lo rehace.
- Lo que decido se apunta en `C:/dev/<nombre>/docs/decisiones.md` y manda sobre lo que recomiende cualquier agente.
- Si un agente de código necesita salirse del plan, para y me lo pregunta; no decide solo.

## Rutas
- Todo lo que generen los agentes (docs, código, git) va en `C:/dev/<nombre>`, nunca en `mis-agentes`.
- Al llamar a un subagente, pásale siempre la ruta del proyecto. Las rutas de su archivo son relativas a ella.
- Los comandos de terminal se ejecutan dentro de la carpeta del proyecto (`cd C:/dev/<nombre>/backend && ...`).

## Oficina pixel-art (opcional)
- `node oficina/server.js` y abrir http://localhost:4545: se ve en directo qué agente trabaja y qué hace.
- Funciona con los hooks de `.claude/settings.json`. Si el servidor está apagado, Claude Code sigue igual.
- Tests: `node --test oficina/estado.test.js`. No es parte de los proyectos: no la toques al construir.

## Stack
El lenguaje y el stack **se eligen en cada proyecto**: en `/proyecto` el investigador propone los que encajan y yo elijo en la PARADA 2. No des por hecho React. Si no hay motivo para otro, este es el de por defecto:
- **Frontend** (`frontend/`): React + Vite + Tailwind CSS v4 (plugin `@tailwindcss/vite`). JavaScript, no TypeScript, salvo que el plan diga lo contrario.
- **Backend** (`backend/`): Node 24 + Express. Base de datos: `node:sqlite` (incluido en Node, sin dependencias nativas).
- **Tests**: Vitest en ambos. Backend con `supertest`; frontend con Testing Library.
- El frontend llama al backend por `/api/...` usando el proxy de Vite (`server.proxy`) → sin problemas de CORS en desarrollo.

## Reglas
- Prioridad: que el flujo principal funcione > lo demás del MVP > «Más adelante».
- El contrato de la API vive en `docs/plan.md`. Front y back lo cumplen tal cual; si hay que cambiarlo, se cambia primero ahí.
- Nada de features que no estén en el plan. Las ideas nuevas van a la sección «Más adelante» del plan.
- Datos de ejemplo (seed) realistas: la app tiene que verse llena desde el primer arranque.
- Nunca subir `.env` ni claves. Usar `.env.example`.
- Commits pequeños y frecuentes, mensajes en español, en el repositorio del proyecto.
- Idioma: español de España en textos de la app y en documentación.
