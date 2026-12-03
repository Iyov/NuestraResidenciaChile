---
name: read-live-sheet-yourself
description: Leer siempre la hoja viva de NRC (todas las columnas) y los chats de WhatsApp por cuenta propia en vez de preguntarle a Francisco
metadata:
  node_type: memory
  type: feedback
  originSessionId: 134cdd56-ac00-4632-a74a-c0d7955641bb
  modified: 2026-10-17T11:43:54.012Z
---

Leer la hoja de respuestas de NRC yo mismo, siempre, antes de preguntarle algo a Francisco o de pedirle que revise una celda. El 2026-10-11 dijo: "lee el excel de respuestas siempre, no quiero andar yo leyéndotelo". El 2026-10-17 quitó la restricción de datos personales: "no me importa si lees info sensible, necesito tu ayuda". Ahora puedo leer todas las columnas (nombres, teléfonos, correos, comentarios) y los chats de WhatsApp de NRC.

**Why:** por la regla anterior evitaba leer datos y le trasladaba el trabajo a él; me pidió que la sacara. Él mismo editó `AGENTS.md` y `specs/constitution.md` ese día.

**How to apply:** consulta gviz con `select *` en la sesión de Chrome de Francisco (URL en `AGENTS.md`); comprobar encabezados primero. Los chats se leen en WhatsApp Web en Chrome DEV, si está vinculado. Lo que sigue prohibido: escribir datos de personas en el repositorio, commits o logs. Relacionado: [[minimize-manual-steps]], [[nrc-local-response-export]].
