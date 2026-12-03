---
name: sheets-one-cell-at-a-time
description: "Al editar la hoja viva desde Chrome, escribir una celda por vez; las tabulaciones quedan dentro de la celda"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 6e62f9d4-92d5-4051-a34c-05fad63b5ee1
  modified: 2026-11-04T20:02:42.966Z
---

Al escribir en Google Sheets con la extensión de Chrome, `type` con tabulaciones ("76 años\tSi\t02/11/2026") no salta de celda: deja todo el texto, tabs incluidos, en la primera celda. Pasó el 2026-10-31 con los ID 26 y 27 y hubo que rehacer siete celdas.

**Why:** un dato mal puesto en la hoja viva rompe la lectura de `Reactivation.gs` (por ejemplo, sin `Fecha Visita` se prepara un recordatorio el día de la visita).

El 2026-11-04 se hizo clic en el cuadro de nombre antes de que la hoja terminara de cargar: el texto "O12" quedó escrito en el encabezado A1 ("Marca temporal") y hubo que restaurarlo.

Ese mismo día el cuadro de nombre quedó en (50,68) en vez de (60,130) porque Francisco ocultó los menús de Sheets con el botón de flecha (punta hacia arriba) de la esquina superior derecha; puede tenerlos ocultos o visibles, así que no confiar en coordenadas fijas; un clic que no seleccionó el texto dejó "A1O29" y Enter creó un rango con nombre "A1O29" sobre A1. Antes de escribir en el cuadro de nombre, ubicarlo con `find` ("Name box") y seleccionar todo su texto (Ctrl+A).

**How to apply:** cuadro de nombre → celda → texto → Enter, una celda a la vez. Después de abrir la hoja, esperar unos 5 segundos y hacer zoom al cuadro de nombre para confirmar que muestra la celda pedida antes de escribir; al terminar, comprobar con una consulta gviz que cada columna tenga su valor. Relacionado: [[read-live-sheet-yourself]].

**Teléfonos (2026-12-02):** un teléfono escrito como `+569 …` se interpreta como fórmula y queda `#ERROR!`. Escribirlo con apóstrofo inicial (`'+569 XXXX XXXX`) para que quede como texto, y comprobar con gviz.
