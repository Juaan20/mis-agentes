---
description: Paso de diseño de un proyecto personal - te pregunta cómo quieres que se vea la app y genera docs/diseno.md, que seguirá el agente frontend
argument-hint: "<nombre-del-proyecto> [opcional: describe el estilo, p. ej. oscuro futurista con morado]"
---
Vamos a decidir cómo se ve la app. Argumentos: $ARGUMENTS

La primera palabra es el **nombre** del proyecto y el resto, el estilo que quiero. La carpeta del proyecto es `C:/dev/<nombre>` (PROYECTO). Todo lo que se escriba va ahí, nunca en `mis-agentes`. Si falta el nombre, enséñame las carpetas de `C:/dev` que tengan `docs/plan.md` y pregúntame cuál.

1. Lee `PROYECTO/docs/00-idea.md` y `PROYECTO/docs/plan.md` (sobre todo las pantallas y el flujo principal) para saber quién la va a usar y para qué. Si no existe `docs/plan.md`, avisa de que conviene ejecutar antes `/proyecto`, pero sigue si quiero.
2. Si no he descrito el estilo, o falta algo importante, pregúntalo **todo en una sola ronda** con la herramienta AskUserQuestion. Propón opciones que encajen con este proyecto concreto:
   - Estilo general: por ejemplo minimalista y limpio, futurista/tech, cálido y cercano, divertido y colorido, o sobrio.
   - Modo: claro, oscuro o los dos.
   - Color principal: propón 3 que encajen con el tema del proyecto.
   - Referencias: webs o apps cuyo estilo me guste. Se responden con «Other».
3. Si tienes disponible la skill `frontend-design:frontend-design`, invócala ahora para afinar la dirección estética (tipografía con personalidad, composición, detalles memorables), siempre dentro de lo que he elegido. Si no la tienes, sigue sin ella.
4. Escribe `PROYECTO/docs/diseno.md`, la guía que seguirá el agente `frontend`:
   - **Dirección estética** en 3 frases y la sensación que debe transmitir.
   - **Paleta** en hex: principal, acento, fondo, superficie, borde, texto, texto suave, éxito, aviso y error. Debe tener contraste suficiente (WCAG AA). Si el stack usa Tailwind v4, añade el bloque `@theme` listo para pegar en `src/index.css`; si no, el equivalente en su sistema de estilos (variables CSS, tema del framework...).
   - **Tipografía**: fuentes de Google Fonts (títulos y texto), con su `<link>` y la escala de tamaños.
   - **Componentes** con sus clases o estilos según el stack de `docs/plan.md`: botón principal, botón secundario, tarjeta, input, barra de navegación, badge, estado vacío, skeleton de carga y aviso de error.
   - **Movimiento**: qué se anima, duración y curva, respetando `prefers-reduced-motion`.
   - **Iconos e imágenes**: qué librería de iconos usar (por ejemplo `lucide-react`) y el estilo de ilustraciones o fotos.
   - **Boceto en texto** de la pantalla principal.
   - **Prohibido**: lo que no debe aparecer (por ejemplo gradientes morados genéricos o emojis como iconos).
5. Enséñame un resumen: paleta, fuentes y la sensación general. Termina con: "Si te gusta, ejecuta `/construir <nombre>`. Si quieres cambiar algo, dímelo y actualizo `docs/diseno.md`."
