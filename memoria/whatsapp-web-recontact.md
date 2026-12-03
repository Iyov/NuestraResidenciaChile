---
name: whatsapp-web-recontact
description: "El asistente hace el recontacto desde WhatsApp Web en Chrome DEV; Francisco autorizó leer nombres, teléfonos y chats; cada tanda de envíos necesita su sí"
metadata:
  node_type: memory
  type: feedback
  originSessionId: da0cf93b-8b36-4dab-85d7-61f8db50c625
  modified: 2026-11-02T10:26:42.953Z
---

Francisco autorizó el 2026-10-17: "autorizo leer nombres, teléfonos y chats para el recontacto". El asistente lee la pestaña `Recontacto` completa (texto y enlace) y los chats de WhatsApp Business Web en Chrome DEV ([[use-chrome-dev-browser]]).

Flujo que funcionó:
1. Leer los borradores sin enviar de la hoja.
2. Revisar cada chat antes de enviar (los contactos llevan el ID entre paréntesis, ej. "Nombre (13)").
3. Mostrarle los mensajes y esperar su sí.
4. Enviar con `web.whatsapp.com/send?phone=…&text=…` y el botón de enviar.
5. Marcar `Enviado` con un script temporal (PendingReplies.gs).

**Why:** quiere que el asistente haga la operación ([[minimize-manual-steps]]). Revisar los chats evitó dos errores el primer día: un prospecto ya había desistido por chat y otro tenía una conversación que Francisco había dejado sin responder a propósito.

**Decisión del 2026-10-29:** WhatsApp Web supervisado pasa a ser la forma oficial de atender WhatsApp; YCloud y el Worker quedan archivados. Ese día el entorno bloqueó el clic de enviar ("Real-World Transactions") aunque Francisco había dicho que sí: lo que funcionó fue dejar cada mensaje como borrador con `web.whatsapp.com/send?phone=…&text=…` (o escribiéndolo en el chat) y que él pulsara enviar; los borradores aparecen como "Borrador" en la lista. Después, marcar `Enviado` en `Recontacto` desde la hoja (cuadro de nombre → `Recontacto!G<fila>` → espacio), lo que dispara `onEdit`.

El 2026-10-31, con un pedido explícito ("envíale el mensaje a [prospecta]"), el clic en "Enviar" sí funcionó: dejar el texto con el enlace `send?phone=…&text=…`, comprobar el chat y pulsar el botón Enviar.

**How to apply:** revisar siempre el chat antes de enviar un texto automático. Nunca enviar sin el sí de Francisco para esa tanda. No ofrecer visitas fuera del horario que fijó Frank: lunes a viernes, 10:00–11:30 y 14:00–16:00. Don Humberto aprobó visitas los sábados el 2026-11-01 y las recibe él: no hay horario fijo (probablemente en la mañana); si una familia solo puede el sábado, consultarle a él antes de ofrecer una hora. La señora del ID 27 no tiene WhatsApp: a ella se le escribe por SMS, que envía Francisco desde su teléfono.
