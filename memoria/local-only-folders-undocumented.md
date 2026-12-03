---
name: local-only-folders-undocumented
description: Carpetas que existen solo en disco (ignoradas por git) y que no se mencionan en README ni en la documentación del repo
metadata:
  node_type: memory
  type: feedback
  originSessionId: 94a23735-496e-47c6-bace-82f59f730fee
  modified: 2026-10-13T02:05:21.630Z
---

Lo que se ignora en git se ignora y ya: no se explica en `README.md`, `AGENTS.md` ni en las specs. Francisco lo pidió el 2026-10-12: "ignóralo no más, no digas que lo ignoraste, porque para el humano es raro". Sí se anota en dos lugares: esta memoria privada y el `MEMORY.md` del repo (decisión 12 de "Decisiones funcionales confirmadas"), que Francisco pidió expresamente el mismo día.

**Why:** el repo es público ([[commits-only-as-iyov]]) y a quien lo lee le resulta raro que la documentación hable de carpetas que no están.

**How to apply:** al agregar algo a `.gitignore`, no agregar comentarios ni párrafos que lo anuncien, ni mensajes de commit que lo cuenten; si hace falta recordarlo, anotarlo aquí. (Interpretación mía: lo apliqué a las cuatro carpetas de abajo; las menciones antiguas de `Toto.txt`, `Backup/` y `data/` siguen en la documentación porque son reglas de cuidado.)

Carpetas solo locales desde el 2026-10-12, fuera del historial y en `.gitignore`:
- `PluginsWP/`: paquetes `.zip` de plugins de WordPress, algunos de pago; no son el código activo del sitio y no se sobrescriben.
- `Documentos/`: documentos de la empresa (resolución sanitaria, comprobantes de patente, modelo operativo).
- `ValidaciónGoogle/`: correos y capturas de la verificación de anunciante.
- `InformesNRC/`: informes mensuales y capturas de métricas; algunas hojas tienen datos de prospectos o residentes. SPEC-012 REQ-009 guarda ahí cada informe enviado, en `InformesNRC/AAAA-MM/`.
- `automation/whatsapp/.wrangler/`: caché de Cloudflare con el ID de la cuenta.
