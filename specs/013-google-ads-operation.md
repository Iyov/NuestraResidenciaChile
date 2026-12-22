# SPEC-013 — Operación de Google Ads

**Estado:** campaña "Autovalentes zona oriente - Búsqueda" activa desde el 2026-10-09 y con conversión medida desde el 2026-10-13. La rutina semanal partió el 2026-10-17, adelantada del 19. Cubre R5 y parte de R1 de [requirements.md](requirements.md). Esta especificación es la fuente única de la configuración de la campaña; cada cambio queda en [013-ads-log.md](013-ads-log.md).

## Para qué sirve la campaña

La meta de la residencia es **2 ingresos al mes**. La campaña no produce ingresos por sí sola: trae familias que buscan una residencia para una persona autovalente en la zona oriente. El ingreso se gana después, en el seguimiento ([SPEC-014](014-form-to-visit.md) y [SPEC-007](007-prospect-reactivation.md)).

| Paso | Dónde se mide | Dato al 2026-10-13 |
|---|---|---|
| Ven el anuncio y entran al sitio | Google Ads: apariciones y clics | 113 apariciones, 15 clics en cinco días |
| Recorren el sitio | Analytics: sesiones por anuncio con interacción | 8 de cada 10 |
| Llegan a la página de contacto | Google Ads: conversión "Contacto" | Mide desde el 2026-10-13 |
| Consultan | Hoja: prospectos nuevos | 3 en octubre |
| Visitan | Hoja: `Visita realizada` | 3 de 3 |
| Ingresan | Hoja: `Ingresó?` | 0 en octubre |

El histórico de la hoja dice que de cada 10 consultas, 7 terminan en visita, y que de 17 visitas salió 1 ingreso. Por eso la campaña se optimiza para **más consultas de personas autovalentes**, no para más clics, y todo lo que la campaña trae pasa al seguimiento el mismo día.

## Configuración vigente

| | Valor |
|---|---|
| Tipo | Búsqueda, sin socios de búsqueda ni Red de Display |
| Presupuesto | $1.050 al día desde el 30 de noviembre: la otra mitad del presupuesto va a Meta (Francisco: "mitad y mitad"). Tope de Google: unos $31.900 al mes antes de IVA, cerca de $38.000 cobrados. Antes: $2.200 desde el 24 de noviembre; $2.300 desde el 8 de noviembre, $2.200 desde el 1 de noviembre y antes $2.750 |
| Puja | Maximizar clics, con límite de $400 por clic (desde el 2026-11-08; $350 desde el 1 de noviembre, $300 desde el 29 de octubre y antes $400) |
| Zona | Personas que están en la Región Metropolitana desde el 2026-11-30 (Francisco: "necesito que llegue a más gente"); las 6 comunas de antes (Las Condes, Vitacura, Lo Barnechea, La Reina, Providencia y Ñuñoa) siguen en la lista para comparar su rendimiento con el resto. Las negativas de otras comunas siguen excluyendo las búsquedas que las nombran |
| Dispositivos | Celulares y tablets; computadores con ajuste de -80 % desde el 2026-10-29 (se puja el 20 % de lo normal) |
| Idioma | Español |
| Destino | `https://nuestraresidenciachile.cl/visita/`, página propia de la campaña (fuente en `automation/wordpress/landing-visita.html`) |
| Opciones de IA de Google | IA Max, personalización de texto y expansión de la URL final desactivadas |

**Palabras clave (17 activas, en concordancia de frase salvo [residencia adulto mayor], exacta desde el 2026-10-29):**

- Autovalentes: "residencia adulto mayor autovalente", "residencia adultos mayores autovalentes", "senior living santiago".
- Las Condes: "residencia adultos mayores las condes", "residencia adulto mayor las condes", "residencia senior las condes", "residencia tercera edad las condes", "hogar adulto mayor las condes".
- Otras comunas: "residencia adulto mayor" + vitacura, lo barnechea, la reina, providencia y ñuñoa.
- Generales, limitadas por la zona: "residencia para adultos mayores", [residencia adulto mayor] (exacta; la de frase quedó detenida el 2026-10-29 por su costo por conversión), [residencias adultos mayores] (exacta desde el 2026-12-12; la de frase quedó detenida porque se llevaba el 69 % del gasto con 1 conversión), "residencia tercera edad".

**Negativas (72 desde el 2026-11-30; el detalle de las agregadas después del 13 está en el registro):**

- Cuidados que la residencia no ofrece: "casa de reposo", "casas de reposo", "casa reposo", cuidado, cuidados, enfermería, postrado.
- Asilos: asilo, asilos.
- Precio y empleo: baratas, gratis, gratuito, gratuitos, gratuitas, pensión, trabajo, empleo.
- Hogares de beneficencia y servicios públicos: conapran, "hogar san jose", "san jose", "san josé", "hogar de cristo", "las rosas", "san vicente de paul", "san gerardo", "casa de acogida", fundacion, fundación, municipal.
- Otros servicios: jardin, jardín, "centro de dia", "centro de día".
- Comunas y ciudades fuera de la zona: "san bernardo", pirque, quillota, macul, "la florida", quilicura, maipu, maipú, "puente alto", "la cisterna", "san miguel".
- Otras residencias y búsquedas de dirección: cisroco, "hogar italiano", "garden senior", acalis, aurum, "villa soleares", "senior suites", "el atardecer", "otoño dorado", direccion, dirección.

Las búsquedas por el nombre de otras residencias se excluyen a medida que aparecen en los términos de búsqueda (Francisco, 2026-10-17): en la primera semana con límite de puja, cerca de un cuarto de los clics fueron de esas búsquedas y ninguno trajo un prospecto.

**Anuncio (responsivo, 12 títulos y 4 descripciones):**

- Títulos: Agendar Visita y Cotizar · Nuestra Residencia · Contacto · Residencia En Las Condes · Adultos Mayores Autovalentes · Residencia de Adulto Mayor · Residencia Cerca De Vitacura (desde el 2026-12-12, en lugar de "Calidad de Vida Senior") · Visita Sin Compromiso · Jardines y Áreas Verdes · Más de 15 Años de Experiencia · Habitación Individual · Agenda Tu Visita · 20% Dcto. Primeros 6 Meses · Oferta de Diciembre: 20% Dcto · 25,6 UF + IVA Por 6 Meses (los tres últimos, desde el 2026-12-08, por la oferta de diciembre; vigente hasta el 15 de enero de 2027 o hasta firmar uno o dos contratos: el 1 de enero se cambia la fecha a "15 de enero" en los anuncios, el flyer y `/visita/`).
- Descripciones: "Oferta de diciembre: 20 % de descuento los primeros 6 meses. Contratos hasta el 31/12." (fijada en la posición 1 desde el 2026-12-08; reemplazó a "Contáctanos - Nuestra Residencia En Las Condes, Santiago De Chile"; al terminar la oferta se quita el pin y se cambia), dos de las originales y "Habitación individual, jardines y tres comidas diarias. Agenda tu visita sin compromiso." Ruta visible `/Oferta/20-Dcto` desde el 2026-12-08.
- Textos destacados (desde el 2026-11-17, a nivel de cuenta): Habitación Individual · Baño Privado · Tres Comidas Diarias · Menú de Nutricionistas · Actividades Diarias · Jardines y Áreas Verdes · Más de 15 Años · Visita Sin Compromiso. Salen de FAQ-05, 06, 07, 11 y 14 y del horario de visitas.
- Imágenes (desde el 2026-11-17, en la campaña): cuatro fotos sin personas de la biblioteca de la cuenta: comedor (cuadrada y horizontal), jardín y pileta. Las de la entrada quedaron fuera porque no se ve claro si aparece alguien.
- Mensaje de WhatsApp (desde el 2026-11-17, a nivel de cuenta): botón "Enviar un mensaje" que abre un chat con el WhatsApp de NRC (el mismo número del botón de `/visita/`), con el mensaje de inicio "Hola, vi su anuncio y quiero agendar una visita" (desde el 2026-11-24; antes era el mismo del botón de `/visita/` y no se distinguían los chats) y la descripción "Agenda tu visita por WhatsApp". Google no pidió código de verificación.
- Promoción (desde el 2026-12-09, a nivel de cuenta): "20% de descuento en Primeros 6 meses", a `/visita/`, sin fechas; se quita cuando termine la oferta. El flyer no se usa como imagen: Google rechaza imágenes con texto superpuesto.
- Vínculos a sitio: "Agenda tu visita" (`/contact/`, con el horario de visitas; se mantiene ahí porque un vínculo debe llevar a una página distinta de la del anuncio) y "Conoce la residencia" (`/about-us/`).

Cada texto sale de un hecho aprobado: [002-faq-base.md](002-faq-base.md) (horario de visitas, experiencia, habitación individual) y [008-facts.md](008-facts.md) (H-02, H-07 y H-14).

## Meta (Facebook e Instagram)

Prueba aprobada por Francisco el 2026-11-30: "probemos con meta, dejemos mitad y mitad de presupuesto". El flyer y los textos también los aprobó él.

| | Valor |
|---|---|
| Cuenta | Cuenta publicitaria de NRC en Meta, con la misma tarjeta de Google Ads |
| Campaña | "NRC WhatsApp - Flyer diciembre 2026", objetivo Interacción, destino solo WhatsApp (sin Messenger ni Instagram Direct) |
| Presupuesto | $1.800 al día, el mínimo que acepta Meta para esta campaña ($1.747), del 1 de diciembre a las 00:00 al 19 de diciembre a las 23:59: unos $34.200 más IVA |
| Ubicaciones | Automáticas, salvo Instagram Reels y Apps y sitios web (Audience Network), quitadas el 2026-12-12: del 1 al 11 de diciembre gastaron $1.964 con 1 conversación de mala calidad |
| Público | 7 km alrededor de Parque Arauco (Las Condes, Vitacura y parte de Providencia, La Reina, Ñuñoa y Lo Barnechea); edad 40 a 65+ como límite fijo y sin edad desconocida de WhatsApp (desde el 2026-12-22; antes era solo sugerencia y el límite real era 18); sin ampliar la zona. Meta calcula mal las comunas sueltas: con dos o más, el público sube a todo Santiago |
| Anuncio | Desde el 2026-12-08, flyer de la oferta de diciembre (`InformesNRC/2026-12/`, feed 1080 × 1350; historias y estados 1080 × 1920), con texto principal de la oferta y título "20 % de descuento los primeros 6 meses"; Meta lo aprobó el 2026-12-09. Antes, flyer de `Publicidad/Meta/2026-12/` con texto y título de FAQ-05, 06, 07, 11 y 14; botón "Enviar mensaje de WhatsApp"; mejoras automáticas de Meta apagadas |
| Chat | Primer mensaje sugerido: "Hola, vi su anuncio en Facebook/Instagram y quiero agendar una visita". Meta reemplaza la bienvenida de WhatsApp Business en estos chats; el saludo es MSG-08 acortado a 300 caracteres (el máximo de Meta) |
| Medición | Conversaciones iniciadas, en el Administrador de anuncios. El sitio no tiene píxel de Meta |

## Medición

- **Conversión "Clic en WhatsApp o formulario":** principal. La página `/visita/` la envía cuando alguien pulsa el botón de WhatsApp o abre el formulario; cuenta una vez por clic de anuncio y no usa conversiones avanzadas. Es la señal más cercana a una consulta que el sitio puede dar.
- **Conversión "Conversation started" (desde el 2026-11-17):** alojada en Google y principal; cuenta cada chat de WhatsApp abierto desde el botón de mensaje del anuncio, sin pasar por el sitio. La creó Google al activar el recurso de mensaje.
- **Conversión "Contacto (nuestraresidenciachile.cl/)":** cuenta la llegada a una página que comienza con `/contact`. Desde que el anuncio lleva a `/visita/` solo la activan quienes entran por el vínculo "Agenda tu visita" o navegan hasta ahí.
- **Acciones secundarias (desde el 2026-11-01):** "Contactos (Objetivo predeterminado de la cuenta)", con una etiqueta que nunca se instaló, y la importación "Nuestra Residencia Chile (Respuestas)" desde Google Sheets, que nunca importó (REQ-006). Ambas, de agosto y anteriores a la campaña, estaban en "Configuración incorrecta"; como secundarias no cuentan en la columna Conversiones ni en la puja. La fuente de Sheets sigue conectada, sin uso.
- **Lo que no se puede medir:** el envío del formulario, porque es un Google Form incrustado (hallazgo S-1 del [anexo de SPEC-005](005-baseline-2026-10.md)).
- **Consultas reales:** se cuentan en la hoja. La comparación semanal es clics → conversiones → prospectos nuevos con origen "Sitio Web" o "WhatsApp".

## Rutina semanal

Cada lunes, sobre los 7 días anteriores:

| Paso | Qué se mira | Acción |
|---|---|---|
| 1 | Costo neto del mes en Facturación | Ajustar el presupuesto diario para cerrar el mes en el monto definido |
| 2 | Términos de búsqueda | Agregar como negativas los que no son de autovalentes o no son de residencias privadas |
| 3 | Clics, costo por clic y conversiones por palabra | Pausar la palabra con 30 clics o más y sin conversiones; subir o bajar el límite de puja si la campaña no gasta o paga de más |
| 4 | Estado de las palabras ("volumen bajo", "en revisión") | Reemplazar las que no reciben apariciones |
| 5 | Títulos y descripciones | Cambiar el de peor rendimiento, solo con hechos aprobados |
| 6 | Prospectos nuevos de la semana en la hoja | Comparar con clics y conversiones |

El resultado es una nota en [013-ads-log.md](013-ads-log.md): gasto, clics, conversiones, prospectos y cambios hechos.

## Requisitos

- **REQ-001:** el presupuesto mensual lo define Francisco. El asistente ajusta presupuesto diario, pujas, palabras, negativas y textos dentro de ese monto y registra cada cambio.
- **REQ-002:** crear otra campaña, cambiar la zona, activar otra red o pasar a otra plataforma lo decide Francisco.
- **REQ-003:** cuando Google pide confirmar identidad, la confirma Francisco.
- **REQ-004:** los textos usan solo hechos aprobados. Sin afirmaciones de salud, sin precios y sin disponibilidad.
- **REQ-005:** la campaña apunta a personas autovalentes en la zona oriente.
- **REQ-006:** no se envían datos personales a Google Ads. Las conversiones avanzadas y la importación de datos de la hoja siguen apagadas hasta que Toto las apruebe (SPEC-004).
- **REQ-007:** las opciones automáticas de Google (IA Max, personalización de texto, expansión de la URL final, socios de búsqueda, Display) siguen desactivadas.
- **REQ-008:** no se agrega recurso de llamada: la atención es por WhatsApp y formulario. El recurso de mensaje de WhatsApp está activo desde el 2026-11-17 (Francisco).
- **REQ-009:** cada cambio queda con fecha y motivo en `specs/013-ads-log.md`.

## Criterios de aceptación

- **AC-001:** Google Ads muestra conversiones de la acción "Clic en WhatsApp o formulario".
- **AC-002:** hay una nota por cada semana con la campaña activa.
- **AC-003:** el costo neto de cada mes cierra en el monto definido por Francisco.
- **AC-004:** a las cuatro semanas, ningún término de búsqueda con más de 5 clics corresponde a cuidados, empleo, beneficencia o precios bajos.
- **AC-005:** cada prospecto nuevo de la semana recibe su primer mensaje el mismo día (SPEC-014).

## Cómo volver atrás

- Pausar la campaña desde Google Ads detiene el gasto de inmediato.
- El historial de cambios de la cuenta permite deshacer un cambio puntual.
- El registro de cambios dice qué se tocó y cuándo.

## Calendario

| Fecha | Qué |
|---|---|
| 2026-10-17 | Primera revisión semanal, adelantada del 19: hecha (ver el registro) |
| 2026-10-19 | Revisión adicional pedida por Francisco: hecha (ver el registro); 4 negativas más |
| 2026-10-25 | Vence el crédito publicitario que muestra la cuenta; el 2026-10-29 el resumen de facturación ya no muestra crédito |
| 2026-10-26 | Segunda revisión semanal: hecha el 2026-10-29 (ver el registro); 12 negativas más |
| 2026-11-01 | Bajar el presupuesto a $2.200 al día: la regla automática lo hizo (comprobado el 2026-11-01) |
| 2026-11-01 | Revisión adelantada (ver el registro): límite de puja a $350, 3 negativas y dos acciones de conversión a secundarias |
| 2026-11-02 | Revisión semanal: hecha (ver el registro); 5 negativas más |
| 2026-11-08 | Revisión semanal adelantada del 9 (ver el registro): límite de puja a $400, presupuesto a $2.300 y 2 negativas; se mantiene "Maximizar clics" |
| 2026-11-17 | Revisión semanal del 16 (ver el registro): 8 textos destacados, 4 imágenes, 2 negativas y botón de WhatsApp; puja y presupuesto sin cambios |
| 2026-11-24 | Revisión semanal del 23 (ver el registro): CTR de 15 %, 4 conversiones a $4.356, botón de WhatsApp aprobado; presupuesto a $2.200 para diciembre, límite sin cambios |
| 2026-11-30 | Revisión semanal (ver el registro): 1 conversión, de una búsqueda por el nombre; noviembre cierra en unos $79.800 con IVA; negativa "santiago centro"; límite sin cambios |
| 2026-11-30 | Zona ampliada a toda la Región Metropolitana (Francisco) |
| 2026-11-30 | Campaña de Meta publicada, del 1 al 19 de diciembre; Google baja a $1.050 al día (Francisco) |
| 2026-12-07 | Revisión semanal: efecto de la zona ampliada en Google y primera semana de Meta |
| 2026-12-19 | Termina la prueba de Meta: comparar costo por conversación con Google y decidir cómo sigue el presupuesto hasta fin de mes |

## Pendientes (al 2026-11-30)

Google Ads se trabaja en la sesión dedicada a la campaña (Francisco, 2026-11-01).

1. **Zona ampliada (desde el 2026-11-30):** el 7, comparar apariciones, clics y conversiones de la Región Metropolitana con las 6 comunas, y revisar los términos de búsqueda: si llegan búsquedas de otras comunas sin interés en la zona oriente, agregar negativas.
2. **Revisión del 2026-12-07:** el límite se mide con las dos últimas semanas: si el costo por conversión pasa de $10.000, volver a $350 (del 17 al 30 de noviembre fue de unos $6.200). Ver también cuántas conversiones vienen de búsquedas genéricas y no del nombre de la residencia.
3. **Botón de WhatsApp (mensaje nuevo aprobado; 16 clics del 17 al 30):** "Conversation started" sigue en 0 y no ha llegado ningún chat con "vi su anuncio". Si el 7 sigue igual, el botón abre WhatsApp pero nadie escribe: evaluar quitarlo para que esos clics vayan a la página.
4. **Puja por conversiones:** se mantiene "Maximizar clics" (decisión del 2026-11-08): unas 2 conversiones por semana no bastan. Antes de cambiar, dejar como principal solo "Clic en WhatsApp o formulario".
5. **Palabras sin apariciones:** "hogar adulto mayor las condes", "residencia adultos mayores las condes" y "residencia adulto mayor providencia" (esta, 0 del 8 al 16) no gastan ni estorban; las búsquedas que buscan caen igual en "residencias adultos mayores".
6. **"residencia adulto mayor lo barnechea":** "Apto (limitado)" por nivel de calidad bajo.
7. **Meta (desde el 2026-12-01):** el 1, confirmar que Meta aprobó el anuncio y que empezó a entregar. El 7, contar conversaciones y chats con "vi su anuncio en Facebook/Instagram". Del 20 al 31 de diciembre solo corre Google: el 19 decidir si se extiende Meta o si Google vuelve a unos $2.200 al día.

## Decisiones abiertas

- Conversiones avanzadas e importación desde la hoja: siguen apagadas hasta que Toto las apruebe (REQ-006).
