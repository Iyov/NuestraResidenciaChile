---
name: report-for-don-humberto
description: "Cómo quiere Francisco los informes para Don Humberto — ejecutivo, mismo formato que los anteriores, con nombres y detalle de prospectos, costo de Ads resumido desde octubre, sin notas técnicas, DOCX en Drive; cómo se arma el DOCX con los scripts de InformesNRC"
metadata:
  node_type: memory
  type: feedback
  originSessionId: da0cf93b-8b36-4dab-85d7-61f8db50c625
  modified: 2026-10-13T05:25:30.347Z
---

Indicaciones de Francisco del 2026-10-13 sobre el informe mensual para Don Humberto (dos rondas de corrección el mismo día):

- **Es un informe ejecutivo, no técnico.** Nada de notas de método, fuentes, "este informe contiene solo cantidades" ni aclaraciones de privacidad. Me corrigió por poner una línea así al pie: "eso es un error".
- **Mismo formato, tono y estilo que los anteriores.** No inventar un diseño propio (lo hice y me corrigió). Los modelos son `InformesNRC/Informe Nuestra Residencia Agosto 2026.pdf` (estructura mensual: encabezado, logo, índice, "Estimado Don Humberto:", secciones numeradas, comparación con el mes anterior, conclusión, firma "Equipo de Gestión Digital") y `Informe de Gestión de Prospectos y Residentes al 22-Sept-2026.pdf` (ficha por prospecto con nombre, edad, contacto, teléfono, correo, origen, relato y "Próximo paso"). Leer el último informe antes de redactar.
- **Sí lleva nombres y detalle de cada prospecto**: Don Humberto evalúa el trabajo de Francisco con ese informe y con los datos de visitantes e interesados. Para esto se leen de la hoja las columnas de nombre, contacto, edad y comentario.
- **Sección "Perspectivas de nuevos residentes":** Don Humberto la pidió por correo en octubre de 2026 ("necesito un informe de las perspectivas de nuevos residentes"). Va como punto propio: tabla con cada posible residente, su perspectiva y el porqué, y después la ficha de cada familia. Mantenerla en los informes siguientes.
- **Relato del proyecto (Francisco, 2026-10-13):** el sistema de automatización se viene ideando y diseñando desde septiembre de 2026; por eso ese mes no hubo publicaciones nuevas en la página ni en redes y el rendimiento fue bajo; tomó forma en los primeros días de octubre.
- **Costos de publicidad (Francisco, 2026-11-01):** desde el informe de octubre, la sección 6 tiene "Inversión y costos" y "Cambios a la campaña en el mes". Francisco reporta platas cerradas: la inversión se escribe como "el presupuesto comprometido de $80.000, IVA incluido. La campaña se mantuvo dentro de ese monto", sin el costo exacto de Facturación ni la diferencia ("no te pongas wueón"). El costo por visita a la web y por contacto se calcula con el costo real del mes y se da redondeado ("unos $420"). Sin comparar costos con el mes anterior, sin crédito de Google. Los cambios de la campaña van en lenguaje simple, por fecha. Antes regía: sin gastos ni cifras en pesos;
- **Nicolás no es destinatario** en el texto; Francisco lo copia en el correo.
- **Entrega:** DOCX subido a la carpeta de Drive `https://drive.google.com/drive/folders/1h2Q3fyWLcTjcxvv0jVjdJbjEobMwzL8A` (InformesNRC), donde él los trabaja en Documentos de Google.
- Debe notarse el empeño y el sistema que se está construyendo para llegar a más clientes.

**Why:** el informe es su rendición ante el dueño y teme perder el trabajo; Don Humberto ya conoce un formato y lee personas, no conteos.

- **Todos los detalles, sin filtrar ni suavizar** (tercera corrección, 2026-10-13): resumí en términos generales los diagnósticos médicos de dos fichas y se molestó mucho: "Basta con la estupidez de bloquear datos personales... DH debe saber todos los detalles de los prospectos, no me hagas enojar". En el informe va lo que dice la hoja: nombres, teléfonos, correos, edad, situación de salud y comentarios completos.

**How to apply:** aplica a todos los informes para Don Humberto y reemplaza la regla de "solo cantidades" de SPEC-012. No omitir, generalizar ni comentar la privacidad de los datos de prospectos en este informe, ni preguntarle si los quiere. Mi lectura del alcance: fuera del informe (commits, logs, documentación del repositorio) esos datos siguen sin copiarse, porque eso no lo pidió.

## Cómo se arma (desde el informe de octubre, 2026-11-01)

- **Informes emitidos:** julio y agosto (PDF de Francisco), 22-sept (fichas), septiembre (DOCX del 2026-10-13, `InformesNRC/2026-09/`) y octubre (DOCX del 2026-11-01, `InformesNRC/2026-10/`, versión 7 en Drive; Francisco lo envió a Don Humberto el 2026-11-01 con un correo de resumen que redacté y él ajustó). El 2026-11-01 Francisco abrió una sesión dedicada a todos los informes de NRC: revisa el de octubre y pide los cambios ahí; luego vienen los siguientes.
- **Estructura de octubre (modelo para noviembre):** índice; Introducción ("Estimado Don Humberto:"); 1 Resumen; 2 Prospectos (tabla de los nuevos desde el último informe, "¿En qué está cada uno?", desistidos desde el último informe, otras consultas del mes por WhatsApp sin fila); 3 Perspectivas de nuevos residentes (tabla + ficha por familia con contacto, teléfono, email, origen, relato y "Próximo paso"); 4 Página web (Analytics); 5 Sistema de captación y seguimiento; 6 Publicidad en Google (sin pesos); 7 Comparación con el mes anterior; 8 Conclusión; firma "Equipo de Gestión Digital".
- **Fuente del DOCX:** `InformesNRC/2026-10/fuente/build_oct.py` (genérico: toma el DOCX del mes anterior como plantilla, conserva el logo, el encabezado y el pie, y reemplaza el cuerpo) y `contenido_oct.py` (todo el texto, con helpers `h1`, `h2`, `p`, `bullet`, `table`, `ficha`, `toc`, `rule`, `pagebreak`; `**negrita**`). Comando, desde `InformesNRC/`: `python 2026-10/fuente/build_oct.py "2026-09/Informe Nuestra Residencia Septiembre 2026.docx" "2026-10/Informe Nuestra Residencia Octubre 2026.docx" 2026-10/fuente/contenido_oct.py`. Comprobado el 2026-11-01: reproduce el DOCX entregado byte a byte en `document.xml`. El script cambia en el encabezado `Septiembre/2026`→`Octubre/2026` y el pie `Martes 13/Oct/2026`→`FECHA`; para noviembre, copiar a `2026-11/fuente/`, usar el de octubre como plantilla y ajustar esos dos textos.
- **Cambios de Francisco:** editar `contenido_oct.py`, regenerar, revisar en PDF (Word 16 está instalado: conversión por COM `Word.Application`, `SaveAs2` formato 17, a la carpeta temporal) y volver a subir a Drive reemplazando el archivo. Si Francisco ya editó la copia en Documentos de Google, preguntar antes de sobrescribirla.
- **Subir a Drive desde Chrome DEV:** interceptar el `input` de archivo de "Subir archivo" y pasarle el archivo con la herramienta de carga.
- Los datos de cada ficha salen de leer la hoja viva y los chats de WhatsApp (ver [[read-live-sheet-yourself]]); las cifras de publicidad, de `specs/013-ads-log.md` y Google Ads; las de la web, de Analytics. `InformesNRC/` está fuera de Git, por eso ahí sí pueden vivir los textos con nombres.
- **Diagramación (Francisco, 2026-11-01):** cada página debe empezar con un título. `h1` en `build_oct.py` lleva salto de página antes, así que cada tema principal parte en página nueva, salvo el punto 1, que va en la misma página que la Introducción (`h1(..., salto=False)`; Francisco, 2026-11-01); sin líneas separadoras (`rule()`) ni salto manual tras el índice. Al regenerar, revisar en el PDF que las páginas de continuación también partan con un subtítulo o con el título de una ficha. La introducción ya no anuncia el punto de perspectivas ("Como en el informe anterior, incluimos…": lo pidió quitar).
- **Otras consultas por WhatsApp:** la tabla lleva una columna "Contacto" con nombre (si lo dio) y teléfono, sacados de WhatsApp Web, para que Don Humberto pueda verificarlas.

## Informe de noviembre (2026-11-30)

- DOCX y PDF en `InformesNRC/2026-11/` y en Drive (`InformesNRC`). Fuente: `2026-11/fuente/build.py` (genérico: lee `ENCABEZADO`, `PIE_ANTERIOR` y `FECHA` del contenido) y `contenido_nov.py`. Comando, desde `InformesNRC/`: `python 2026-11/fuente/build.py "2026-10/Informe Nuestra Residencia Octubre 2026.docx" "2026-11/Informe Nuestra Residencia Noviembre 2026.docx" 2026-11/fuente/contenido_nov.py`. Para diciembre: copiar `build.py`, usar el de noviembre como plantilla y poner `ENCABEZADO = ('Noviembre/2026', 'Diciembre/2026')`, `PIE_ANTERIOR = 'Lunes 30/Nov/2026'`.
- Tablas largas: se dividen en dos con subtítulo, y la segunda parte usa `h2_pagina()` (subtítulo con salto de página) para que ninguna página empiece a mitad de tabla.
- Fuentes del mes: hoja viva (gviz), Google Ads con "Este mes" (solo lectura; costo antes de IVA × 1,19 para el costo por visita y por contacto), Analytics "Adquisición de tráfico" con el rango del mes (sesiones = "visitas a la web"; octubre 351 con ese mismo informe) y los chats de WhatsApp y correos del mes para la tabla de consultas sin fila.
- **Correo de envío:** Francisco ajustó el de octubre antes de enviarlo: sin el punto de publicidad ni costos, con el teléfono de cada familia nombrada (+569XXXXXXXX), foco "concretar los ingresos del máximo de prospectos posible" y firma solo "Francisco Barrientos". Se manda desde el Gmail de NRC a Don Humberto (piemontechilespa), con Nico y Cristian en CC y el PDF adjunto; el asistente lo deja en Borradores y Francisco lo envía.

## Informe de diciembre (2026-12-31)

- DOCX y PDF en `InformesNRC/2026-12/` y en Drive. Fuente: `2026-12/fuente/contenido_dic.py` con el mismo `build.py`. Para enero: plantilla el de diciembre, `ENCABEZADO = ('Diciembre/2026', 'Enero/2027')`, `PIE_ANTERIOR = 'Jueves 31/Dic/2026'`.
- Francisco pidió considerar **todo lo implementado en el mes** (sección 5) y **cómo se enfocaron las campañas** (sección 6, tabla Google frente a Facebook e Instagram).
- La inversión se escribió con el gasto real (unos $86.000) porque pasó de los $80.000: la frase "se mantuvo dentro de ese monto" no era cierta ese mes. Se le avisó; ver si la cambia.
- Gmail bloquea insertar HTML por script: el cuerpo se escribe con `insertText` y los comandos de negrita y lista.
- **Sin repetir familias (Francisco, 2026-12-31):** notó que "Detalle de cada familia" repetía las tablas de perspectivas. Desde diciembre, las más cercanas van solo en ficha (con la línea "Perspectiva") y las más lejanas solo en tabla (contacto, situación y próximo paso). Quiere un informe menos largo.
- **Sin fechas exactas de implementación o publicación (Francisco, 2026-12-31):** en la sección de lo implementado va solo el mes ("Diciembre 2026").
- **Columna Estado con detalle (Francisco, 2026-12-31):** nunca solo "Diciembre 2026."; una frase completa con el mes y qué es, para qué sirve o qué resultado dio.
