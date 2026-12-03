---
name: nrc-local-response-export
description: Ruta de la copia local (xlsx) de la hoja de respuestas del formulario NRC y cómo usarla sin exponer datos
metadata:
  node_type: memory
  type: reference
  originSessionId: 51e36aa3-4eeb-452f-b256-8f18655f4276
  modified: 2026-10-08T17:52:55.880Z
---

La copia local de la hoja de respuestas del Google Form de NRC está en `data/Nuestra Residencia Chile (Respuestas) 2026-10-08.xlsx` (indicado por Francisco el 2026-10-08).

- Tiene una sola pestaña, `Respuestas de formulario 1`; `#` está en la columna B y `Marca temporal` en la A.
- Contiene datos reales de prospectos: leer solo encabezados/conteos, nunca volcar filas a prompts o logs. Está excluida por `.gitignore`.
- Es una exportación, no la hoja viva: no ejecuta Apps Script ni tiene formulario vinculado, así que no sirve como copia de prueba en la nube para SPEC-001.
