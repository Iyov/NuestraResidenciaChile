---
name: commit-means-push
description: "En el repo de NRC, commit y push a main después de cada cambio, sin esperar a que lo pida; sin ramas"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 51e36aa3-4eeb-452f-b256-8f18655f4276
  modified: 2026-12-03T10:23:30.284Z
---

En el repositorio de Nuestra Residencia Chile, trabajar siempre en `main`: no crear ramas separadas. **Cada vez que se cambie algo en el repo (código, specs, MEMORY.md), hacer commit y `git push origin main` de inmediato, sin esperar a que Francisco lo pida** (2026-11-30: "sube todo a GH siempre que se haga un cambio").

**Why:** el 2026-10-08 pidió push junto con cada commit y nada de ramas; el 2026-11-30 extendió la regla a todo cambio, para no tener que pedirlo cada vez. Es un repo de una sola persona.

**How to apply:** al terminar cada cambio, commitear en `main` (como Iyov y en español, ver [[commits-only-as-iyov]]) y hacer push. Si el push da 403, la cuenta activa de `gh` es `franciscobarrientoscaceres`: `gh auth switch -u Iyov`, push y volver con `gh auth switch -u franciscobarrientoscaceres`. Nunca subir datos de personas ni lo que está ignorado en git. No cubre push forzado ni otras operaciones destructivas.

**Notas del asistente en el repo (Francisco, 2026-12-03: "sube toda la memoria del proyecto y el conocimiento a GH"; eligió subirlas todas, aunque el repo es público).** Las notas de esta carpeta tienen una copia en `memoria/` del repositorio. Cada vez que se cree o cambie una nota, hay que copiarla también ahí, en el mismo commit y push. En la copia se reemplazan los nombres, teléfonos y correos de terceros (prospectos, contactos) por marcadores, y se comprueba que no haya valores de credenciales.
