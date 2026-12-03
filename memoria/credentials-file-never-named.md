---
name: credentials-file-never-named
description: Las credenciales del proyecto están en .env; Toto.txt salió del proyecto y no se nombra en el repo público
metadata:
  node_type: memory
  type: feedback
  originSessionId: 94a23735-496e-47c6-bace-82f59f730fee
  modified: 2026-10-13T02:21:36.371Z
---

El archivo de credenciales `Toto.txt` ya no está en el proyecto: Francisco lo sacó el 2026-10-12 (tenía también credenciales de otros clientes). Las de este proyecto están en `.env`. Si reaparece, no leerlo ni copiarlo a prompts, logs, pruebas ni commits. `data/` puede tener datos personales de prospectos o residentes: mismo cuidado.

Tampoco nombrarlo ni describirlo en `README.md`, `AGENTS.md`, `MEMORY.md`, specs, comentarios ni mensajes de commit: el repo es público y Francisco lo llamó el 2026-10-12 "estupidez, peligrosa para la seguridad" cuando lo vio en el README.

Desde el 2026-10-12 las credenciales de este proyecto están también en `.env` (raíz, ignorado por git), copiadas del bloque NRC de `Toto.txt` (líneas 1–22) sin mostrar valores: `NRC_SITE_URL`, `NRC_WP_ADMIN_URL`, `NRC_WP_USER`/`NRC_WP_PASSWORD`, `NRC_WP_USER_2`/`NRC_WP_PASSWORD_2`/`NRC_WP_EMAIL_2`, `NRC_GMAIL_USER`/`NRC_GMAIL_PASSWORD`, `NRC_MAIL_USER`/`NRC_MAIL_PASSWORD`. Ningún código lo lee todavía. `Toto.txt` tiene además credenciales de otros clientes de Francisco: usar `.env`, no ese archivo. Si hay que inspeccionarlos, hacerlo con scripts que impriman solo nombres y largos, nunca valores (el 2026-10-12 un enmascarado mal hecho mostró parte de una clave).

**Why:** anunciar en un repo público que existe un archivo de credenciales y cómo se llama es darle una pista a un atacante.

**How to apply:** en la documentación usar reglas genéricas ("no leer credenciales"). `.gitignore` lo excluye con `/*.txt` para no escribir el nombre; no agregar archivos `.txt` versionados en la raíz sin ajustar esa regla. Ver [[local-only-folders-undocumented]] y [[commits-only-as-iyov]].
