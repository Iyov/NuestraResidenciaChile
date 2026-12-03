---
name: use-chrome-dev-browser
description: Chrome DEV es el navegador oficial del proyecto NRC; todo clasp push está autorizado sin preguntar
metadata:
  node_type: memory
  type: feedback
  originSessionId: da0cf93b-8b36-4dab-85d7-61f8db50c625
  modified: 2026-12-02T15:15:31.023Z
---

**Chrome DEV es el navegador oficial del proyecto** (Francisco, 2026-10-12, 2026-10-13 y de nuevo el 2026-11-04: "NRC usa el chrome dev para claude code navegador"). Todo el trabajo de NRC con el navegador va ahí, desde la primera acción de cada sesión, sin preguntarle cuál usar: hoja viva, editor de Apps Script, Google Ads, Analytics y Drive se operan ahí. Tiene la sesión de la cuenta NRC.

- Si la lista de navegadores muestra uno llamado "Chrome DEV", seleccionarlo directo. Si solo aparecen nombres genéricos ("Browser 1/2"), usar `switch_browser` y pedirle un clic en Connect en Chrome DEV; él no distingue los navegadores por deviceId.
- Antes de la primera acción en el navegador, comprobar que es Chrome DEV. El navegador marcado "inUse" o "elegido la última vez" no lo garantiza: el 2026-10-29 se usó "Browser 2" sin comprobar y Francisco detuvo la sesión ("abre el chrome en el navegador correcto"). Tras `switch_browser` quedó como "Chrome DEV".
- Comprobación barata antes de leer nada: abrir Gmail y mirar el título de la pestaña; debe decir `nuestraresidenciachile@gmail.com`. Otros navegadores conectados tienen el Gmail personal de Francisco o el de USACH. El 2026-11-04 el navegador "inUse" era el personal y Francisco lo detuvo ("es el Chrome DEV"). Chrome DEV ha tenido el deviceId `1cac30b3-60b8-4142-9b92-59133b7affdc` (2026-11-02 y 2026-11-04); si aparece en `list_connected_browsers`, seleccionarlo con `select_browser` aunque otro esté "inUse", y confirmar con el título de Gmail.
- **Única excepción: el Gmail de USACH** (`mail.google.com/mail/u/1`, avisos del Banco de Chile, hilos con Don Humberto sobre honorarios) está en el navegador **"Chrome Trina"**, y ahí solo se lee (Francisco, 2026-12-02: "SIEMPRE debes ocupar el Chrome DEV para este proyecto, solo para leer el USACH sirve el Chrome Trina"). Chrome DEV solo tiene la cuenta NRC: `u/1` redirige a NRC. Para llegar a Chrome Trina, usar `switch_browser`; él hace clic en Connect. Terminada la lectura, volver a Chrome DEV (`select_browser` con su deviceId) para todo lo demás, incluidos los borradores.

**`clasp push` autorizado de forma permanente** (Francisco, 2026-10-13): "Autorizo todos los clasp push, no necesito que me andes preguntando a cada rato". No pedir confirmación antes de subir código a los proyectos de Apps Script de NRC; las funciones que haya que ejecutar se corren desde el editor en Chrome DEV.

**Why:** quiere menos pasos manuales y menos preguntas ([[minimize-manual-steps]]).

**How to apply:** probar localmente, subir y avisar después qué se subió. Si el entorno bloquea el push (pasó el 2026-10-13), eso no es una negativa de Francisco: decirle que es el clasificador y que puede agregar una regla de permiso. Relacionado: [[read-live-sheet-yourself]].
