---
name: whatsapp-audio-transcription
description: Cómo transcribir audios de WhatsApp de prospectos en el computador de Francisco (faster-whisper local)
metadata:
  node_type: memory
  type: reference
  originSessionId: 6e62f9d4-92d5-4051-a34c-05fad63b5ee1
  modified: 2026-11-04T19:04:49.140Z
---

Francisco pidió el 2026-11-04 instalar un programa para transcribir audios de WhatsApp: se instaló `faster-whisper` (pip --user, modelo `small`, corre en CPU y sin enviar nada afuera).

Pasos que funcionaron:
1. En WhatsApp Web (Chrome DEV, [[use-chrome-dev-browser]]): pasar el mouse sobre el audio → "Menú contextual del mensaje" → Descargar. Chrome DEV guarda en `D:\Downloads` como `WhatsApp Ptt <fecha> at <hora>.ogg`.
2. Mover el archivo a la carpeta temporal de la sesión y correr `python C:/Users/Francisco/.claude/nrc-tools/transcribir.py <archivo.ogg> small` (sin `-I`: el paquete está en el site de usuario).
3. Borrar el audio después de transcribir; la transcripción no va al repositorio ([[read-live-sheet-yourself]]).

El script decodifica con PyAV a mano porque `faster_whisper.decode_audio` falla con la versión de PyAV instalada (`metadata_errors`).
