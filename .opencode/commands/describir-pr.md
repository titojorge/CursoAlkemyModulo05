---
description: Redacta la descripción de un Pull Request a partir del diff de la rama
---

Lee el diff de la rama actual contra `main`, `AGENTS.md`, `package.json` y (si existe) el issue indicado por el usuario.

Redactá la descripción del PR con estas secciones:
- ## Qué cambia
- ## Por qué
- ## Cómo probarlo
- ## Riesgos

Reglas:
- Usá solo comandos que existan en `package.json` en "Cómo probarlo".
- Basate en el diff real; no inventes contexto ni motivaciones.
- Si falta el "por qué" o hay ambigüedad de negocio, preguntá antes de cerrar la descripción.
- Mantené el texto breve, concreto y en español.
