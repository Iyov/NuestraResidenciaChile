---
name: commits-only-as-iyov
description: Commits y push solo con la cuenta personal Iyov (usach), con mensajes en español; sin línea Co-Authored-By de Claude ni otras cuentas
metadata:
  node_type: memory
  type: feedback
  originSessionId: 94a23735-496e-47c6-bace-82f59f730fee
  modified: 2026-11-01T14:39:15.648Z
---

Francisco pidió el 2026-10-12 que cada commit y push a GitHub sea con su cuenta personal `Iyov` (francisco.barrientos@usach.cl) y que no aparezca ninguna otra cuenta en los commits.

**Why:** quiere que el historial muestre solo su cuenta. La única otra identidad que aparecía era el trailer `Co-Authored-By: Claude ... <noreply@anthropic.com>`; se quitó de todo el historial ese día.

Los mensajes de commit se escriben en español (Francisco, 2026-10-12: "todos los commit deben quedar en español"; ese día se tradujeron los 32 existentes). Estilo usado: infinitivo ("Agregar…", "Registrar…"), cuerpo en español.

**How to apply:** no agregar `Co-Authored-By` ni otra atribución a los mensajes de commit de este repo. Antes de hacer commit, comprobar que `git config user.email` sea el correo usach (el global es otro correo, laboral; el local del repo lo corrige). Desde el 2026-10-12 el repo es `Iyov/NuestraResidenciaChile` (antes `franciscobarrientoscaceres/nuestra-residencia-chile`; se transfirió, se renombró y la cuenta anterior quedó sin acceso). Es público desde ese día: `PluginsWP/`, `Documentos/`, `ValidaciónGoogle/` e `InformesNRC/` se sacaron del historial y quedan solo en disco (en `.gitignore`); revisar que nada delicado entre a un commit. `gh` tiene ambas cuentas iniciadas y la activa debe ser `Iyov`. Lo que importa es el correo usach (cuenta personal), no el nombre del autor: un commit con nombre "Francisco Barrientos" y correo usach está bien y no se reescribe (Francisco, 2026-11-01). El nombre local del repo quedó en `Iyov` ese día. Ver [[commit-means-push]].
