# SPEC-002 · Anexo A — Base de respuestas para WhatsApp (borrador)

**Estado:** base definida con Francisco el 2026-10-08. **Ninguna respuesta está en uso:** el asistente no está desplegado. Las filas `aprobada` son las que `automation/whatsapp/` puede enviar; una fila `pendiente` necesita el visto bueno de su dueño. Al 2026-10-08 todas las filas están aprobadas.

Las respuestas se armaron con lo que NRC ya publica: el sitio (`nuestraresidenciachile.cl`, inicio y `/contact/`, leídos el 2026-10-08) y `Brochure/Brochure Nuestra Residencia Chile 2026.pdf`, más lo indicado por Francisco. No se revisaron `Brochure/BROCHURE MEMBRESIAS.pdf`, los brochures full/lite ni el contrato.

## Cómo se usa

- El asistente **no redacta hechos**: clasifica el mensaje entrante en una fila de esta tabla y envía su texto aprobado, o deriva a Francisco. Si duda entre dos filas, deriva.
- Estados por fila: `pendiente` → `aprobada` (con fecha y quién aprobó) → `retirada`. Solo las `aprobada` se envían.
- Los hechos variables (precios, disponibilidad, horarios) llevan dueño y fecha de revisión; vencida la fecha, la fila vuelve a `pendiente`.

## Tono

Definido por Francisco el 2026-10-08: cálido, humano y respetuoso. Referencia suya: *"Hola, buenas tardes! Mucho gusto, hablas con Francisco Barrientos, asesor de Nuestra Residencia Chile, ¿con quién tengo el gusto de hablar?"*

- Tuteo respetuoso, frases cortas, sin jerga comercial ni presión.
- Saludo según la hora de `America/Santiago` (buenos días / buenas tardes / buenas noches), solo en el primer mensaje del chat.
- Preguntar el nombre solo cuando no se sabe; si viene del formulario, saludar con él (MSG-06).
- Todos los textos van en primera persona, como Francisco (ver Identidad).
- Cada respuesta termina ofreciendo ayuda o un paso siguiente, no una venta.

## Identidad

Decidido por Francisco el 2026-10-08: el asistente escribe **como Francisco Barrientos**, asesor de NRC y responsable de todas sus comunicaciones virtuales; no se presenta como asistente virtual. Los textos son los que Francisco aprobó y él puede tomar cualquier chat en cualquier momento.

- Si alguien pregunta directamente si habla con una persona, un bot o una IA, el asistente no contesta: deriva de inmediato y responde Francisco en persona.
- El asistente no improvisa datos personales de Francisco (dónde está, qué hizo, opiniones); eso también se deriva.

## Respuestas candidatas

| ID | Consulta | Respuesta propuesta | Fuente | Dueño | Estado |
|---|---|---|---|---|---|
| FAQ-01 | ¿Dónde están? | Estamos en Camino Las Flores 10961, Las Condes, Santiago. Si quieres, te ayudo a coordinar una visita para que conozcas el lugar. | Sitio, brochure | Don Humberto | aprobada (Don Humberto, 2026-10-08, informado por Francisco) |
| FAQ-02 | ¿Cómo agendo una visita? | ¡Con mucho gusto! Las visitas son de lunes a viernes, entre 10:00 y 11:30 en la mañana o entre 14:00 y 16:00 en la tarde. Cuéntame qué día y hora te acomoda y te confirmo la visita. | Francisco, SPEC-003 | Francisco | aprobada (Francisco, 2026-10-08) |
| FAQ-03 | ¿Reciben visitas sábado, domingo o festivo? | Las visitas son solo de lunes a viernes, entre 10:00 y 11:30 en la mañana o entre 14:00 y 16:00 en la tarde. Busquemos juntos un horario que te acomode dentro de esos días. | Francisco, SPEC-003 | Francisco | aprobada (Francisco, 2026-10-08) |
| FAQ-04 | ¿Para quién es la residencia? | Nuestra Residencia es un espacio de vida para personas mayores autovalentes que quieren mantener su autonomía. Para ver si es el lugar adecuado para tu familiar, prefiero que lo conversemos con calma. | Sitio, brochure | Don Humberto | aprobada (Don Humberto, 2026-10-08, informado por Francisco) |
| FAQ-05 | ¿Qué tipos de habitación hay? | Tenemos habitación individual y habitación doble comunicada, que son dos habitaciones unidas por una puerta interior. Cada una tiene baño privado con barras de apoyo, aire acondicionado y WiFi, y se puede amoblar con pertenencias propias. | Brochure 2026 | Don Humberto | aprobada (Don Humberto, 2026-10-08, informado por Francisco) |
| FAQ-06 | ¿Qué incluye la estadía? | Incluye tres comidas diarias, limpieza y lavado de ropa de cama, actividades diarias, WiFi y acceso a los jardines y áreas comunes. | Brochure 2026 | Don Humberto | aprobada (Don Humberto, 2026-10-08, informado por Francisco) |
| FAQ-07 | ¿Qué actividades hay? | Hay un programa diario con actividad física, estimulación cognitiva, talleres culturales de música, arte, literatura, filosofía y astronomía, y encuentros sociales. | Sitio, brochure | Don Humberto | aprobada (Don Humberto, 2026-10-08, informado por Francisco) |
| FAQ-08 | ¿Cuánto cuesta? | La habitación individual tiene un valor mensual de 32 UF + IVA. Como referencia, hoy eso equivale a cerca de $1.570.000 con el IVA incluido; el monto en pesos varía un poco cada mes porque la UF cambia. Si quieres, te explico el detalle. | Francisco | Don Humberto | aprobada (Francisco, 2026-10-08; 32 UF + IVA confirmado por Don Humberto ese día; redacción aprobada por Francisco, 2026-10-09; monto en pesos recalculado ese día a pedido de Francisco); monto en pesos revisado el 2026-11-12 (UF $41.316,06 → $1.573.316, sigue en $1.570.000); revisar antes del 2026-12-08 |
| FAQ-09 | ¿Cómo los contacto por otro medio? | Puedes escribirnos a nuestraresidenciachile@gmail.com o llenar este formulario: https://forms.gle/bJNaxL4PXUPeByEi8 | Francisco, sitio | Francisco | aprobada (Francisco, 2026-10-08) |
| FAQ-10 | ¿Tienen sitio web o más información? | Claro, puedes ver más en https://nuestraresidenciachile.cl/ | Sitio | Francisco | aprobada (Francisco, 2026-10-08) |
| FAQ-11 | ¿Quién está detrás de la residencia? ¿Qué experiencia tienen? | Tenemos más de 15 años de experiencia. Lo mejor es que vengas a conocernos y lo converses directamente con el equipo. | Don Humberto | Don Humberto | aprobada (Don Humberto, 2026-10-08, informado por Francisco) |
| FAQ-12 | ¿Tienen seguridad? | Contamos con seguridad 24/7 y con personal capacitado para emergencias. | Sitio, brochure | Don Humberto | aprobada (Don Humberto, 2026-10-08, informado por Francisco; redacción aprobada por Francisco, 2026-10-09) |
| FAQ-13 | ¿Qué profesionales forman el equipo? | Contamos con acompañamiento profesional: un equipo multidisciplinario que incluye enfermeras y kinesiólogos, entre otros profesionales. | Sitio (inicio) | Don Humberto | aprobada (Don Humberto, 2026-10-08, informado por Francisco; redacción aprobada por Francisco, 2026-10-09) |
| FAQ-14 | ¿Cómo es la alimentación? | Los menús son diseñados por nutricionistas, con opciones adaptadas a necesidades especiales. | Sitio, brochure | Don Humberto | aprobada (Don Humberto, 2026-10-08, informado por Francisco; redacción aprobada por Francisco, 2026-10-09) |
| FAQ-15 | ¿El lugar es accesible? | Sí, la residencia es accesible para personas con movilidad reducida. | Sitio, brochure | Don Humberto | aprobada (Don Humberto, 2026-10-08, informado por Francisco; redacción aprobada por Francisco, 2026-10-09) |
| FAQ-16 | ¿Cuántas habitaciones tienen? | La residencia cuenta con 32 habitaciones. La disponibilidad va cambiando, así que eso te lo confirmo yo directamente. | Sitio | Don Humberto | aprobada (Don Humberto, 2026-10-08, informado por Francisco; redacción aprobada por Francisco, 2026-10-09) |
| FAQ-17 | ¿Aceptan mascotas? | Por ahora la residencia no recibe mascotas. Si quieres, te cuento todo lo demás que incluye la estadía o coordinamos una visita para que la conozcan. | Don Humberto, Frank | Don Humberto | aprobada (Don Humberto, 2026-11-07: "hasta ahora no hemos aceptado"; lo pondrá en discusión, pero cree que no; Frank confirmó ese día) |
| FAQ-18 | ¿Cuáles son las condiciones? ¿Cómo se paga? | El contrato es mes a mes, con aviso de término de 15 días. El mes se paga por anticipado el día de ingreso, por transferencia, y se pide una garantía de un mes. Antes del ingreso hay una evaluación sin costo. El valor está en UF y se paga en pesos con la UF del día de ingreso. | Don Humberto | Don Humberto | aprobada (condiciones de Don Humberto, 2026-11-01 a 2026-11-03; redacción usada por Francisco con prospectos el 2026-11-07) |

Notas de las filas:

- **FAQ-08:** el asistente informa siempre y solo el precio de la habitación individual (decisión de Francisco, 2026-10-08). El valor real es 32 UF + IVA; el monto en pesos ya incluye el IVA y es solo una referencia (aclarado por Francisco, 2026-10-08). Cálculo del 2026-10-09: UF $41.130,94 × 32 × 1,19 = $1.566.266, que se comunica redondeado a la decena de mil más cercana, $1.570.000, para que se entienda de un vistazo (Francisco, 2026-10-09). Antes decía $1.550.000. En cada revisión mensual se recalcula igual, y RS-03 de SPEC-008 lleva el mismo monto. La doble comunicada nunca se ha contratado y es poco probable que se pida; su valor de referencia es $2.500.000 mensuales por ambas habitaciones (valor promocional) y el asistente no lo envía: si alguien pregunta por la doble, deriva a Francisco. Desde el 2026-11-02 el brochure 2026 muestra para la individual "32 UF + IVA" y "Aprox. $1.570.000 con IVA (valor UF al 02/11/2026)" en vez de $1.500.000 (Francisco, 2026-11-02); la doble sigue en $2.500.000. No consta si los $2.500.000 de la doble incluyen IVA ni hasta cuándo rige la promoción; esas preguntas, la cuota de ingreso y las formas de pago se derivan.
- **FAQ-11:** Don Humberto indicó el 2026-10-08 que se diga "más de 15 años de experiencia" y nada más: sin cargos, lugares ni su nombre. Si preguntan más detalle, se deriva.
- **FAQ-12 a FAQ-16:** frases que NRC ya publica en el sitio y el brochure; Don Humberto pidió agregarlas todas el 2026-10-08. Cotejadas el 2026-10-09 con el sitio público y el brochure 2026: FAQ-12, 14 y 15 repiten lo publicado en ambos; FAQ-16 sale del sitio ("32 Habitaciones disponibles"); FAQ-13 sigue la lista de la página de inicio, y el brochure y otras páginas publican otra (geriatras, psicólogos, terapeutas ocupacionales, nutricionistas y especialistas en cultura y arte, sin psiquiatras, neurólogos, kinesiólogos ni enfermeras). Describen la residencia en general: si el mensaje habla de la situación de una persona (una enfermedad, silla de ruedas, medicamentos, una emergencia), se sigue derivando a Francisco, y ninguna de estas respuestas dice si alguien puede ingresar.
- **FAQ-13:** redacción de Francisco (2026-10-09): nombra solo enfermeras y kinesiólogos. Las demás especialidades que publica el sitio (geriatras, psiquiatras, neurólogos) no se mencionan; si alguien pregunta por una de ellas, se deriva.
- **FAQ-16:** informa el total de habitaciones, no cuántas hay libres; la disponibilidad se sigue derivando.
- **FAQ-17:** si Don Humberto cambia el criterio, se actualiza esta fila. Una consulta por un animal de asistencia o terapia se deriva.
- **FAQ-18:** resume las condiciones vigentes de las cotizaciones (ver `MEMORY.md`, "Cotizaciones"). Los acuerdos especiales (garantía distinta, pago en pesos con reajuste, canje) se derivan a Don Humberto. `automation/whatsapp/classifier.cjs` (archivado) no reconoce FAQ-17 ni FAQ-18: esas consultas las sigue respondiendo Francisco con estos textos.

## Mensajes fijos del asistente

| ID | Cuándo | Texto propuesto | Estado |
|---|---|---|---|
| MSG-01 | Primer mensaje de un chat, cuando no se sabe el nombre | ¡Hola, buenas tardes! Mucho gusto, hablas con Francisco Barrientos, asesor de Nuestra Residencia Chile, ¿con quién tengo el gusto de hablar? | aprobada (Francisco, 2026-10-08) |
| MSG-02 | Número que no está en la hoja, una vez por chat: después de la primera respuesta o en lugar de una derivación | Para poder atenderte mejor, ¿me ayudas completando este formulario breve? https://forms.gle/bJNaxL4PXUPeByEi8 Apenas lo reciba, me pongo en contacto contigo. | aprobada (Francisco, 2026-10-08) |
| MSG-03 | Consulta fuera de la base o derivada | Gracias por tu consulta. Déjame revisarlo bien para darte la información correcta; te respondo a la brevedad. | aprobada (Francisco, 2026-10-08) |
| MSG-05 | La persona solo saluda o dice su nombre, ya saludada | Mucho gusto. Cuéntame, ¿en qué te puedo ayudar? | aprobada (Francisco, 2026-10-08) |
| MSG-06 | Primer mensaje de un chat, cuando el nombre ya está en el formulario | ¡Hola {nombre}, buenas tardes! Mucho gusto, hablas con Francisco Barrientos, asesor de Nuestra Residencia Chile. | aprobada (Francisco, 2026-10-09) |
| MSG-07 | Persona nueva (sin fila en la hoja) que pide visita o evaluación | ¡Hola {nombre}, buenas tardes! Te saluda Francisco Barrientos, de Nuestra Residencia Chile, una residencia para personas mayores autovalentes en Las Condes. Con gusto coordinamos una visita. Las visitas son de lunes a viernes, entre 10:00 y 11:30 o entre 14:00 y 16:00. Para agendarla, ¿me ayudas con estos datos? Tu nombre y apellido; tu email; nombre y edad de la persona mayor; si es autovalente, es decir, si se maneja de forma independiente en su día a día. Y cuéntame qué día y hora te acomoda. | aprobada (Francisco, 2026-10-19; él mismo lo envió ese día) |
| MSG-08 | Mensaje de bienvenida de WhatsApp Business (automático, a contactos nuevos) | ¡Hola! Gracias por escribir a Nuestra Residencia Chile, una residencia para personas mayores autovalentes en Las Condes, es decir, que se manejan de forma independiente en su día a día. Te saluda Francisco Barrientos; te respondo a la brevedad. Si quieres conocernos, las visitas son de lunes a viernes, entre 10:00 y 11:30 o entre 14:00 y 16:00. Para coordinarla, ¿me ayudas con tu nombre y apellido, tu email, el nombre y la edad de la persona mayor, y si es autovalente? | activa: Francisco la activó en el teléfono (confirmado el 2026-11-01); propuesta el 2026-10-29, basada en MSG-07 |
| MSG-09 | Persona nueva que pregunta por los planes por día o las estadías temporales | ¡Hola{ nombre}! Te saluda Francisco Barrientos, de Nuestra Residencia Chile, en Las Condes. Los planes son para personas mayores autovalentes: estadía de día, de 10:00 a 19:00, con desayuno, almuerzo y cena, 1,3 UF + IVA por día (1,5 UF + IVA los fines de semana); plan mensual de día, de lunes a viernes, 18 UF + IVA; día y noche, con habitación y todas las comidas, 3 UF + IVA por día (10 % de descuento en más de 3 días y 15 % en más de 7). En temporada alta, como enero y febrero, hay un recargo de 15 %. Para orientarte: ¿qué plan te interesa y desde qué fecha? ¿Qué edad tiene la persona mayor y es autovalente? ¿Y dónde viste los planes? | propuesta (2026-12-28), sin aprobar; comidas de la estadía de día confirmadas por Nico el 2026-12-29 |

MSG-07 pide en el chat los datos del formulario para que el prospecto se pueda ingresar a la hoja (Francisco, 2026-10-19): nombre y apellido, email, nombre del adulto mayor, si es o no autovalente y su edad. El teléfono no se pide: se toma del mismo chat, y el origen es WhatsApp. Los datos se piden cuando la persona quiere visitar; quien solo pregunta precio o disponibilidad no se ingresa todavía. Con los datos y la intención de visita, se ingresa por el formulario. En WhatsApp, a quien pide visita se le envía MSG-07 en vez del enlace de MSG-02. Si no se sabe el nombre, el saludo va sin `{nombre}`.

MSG-02 depende de SPEC-004: el formulario aún no tiene aviso de privacidad aprobado.

Las respuestas `aprobada` se envían a cualquier número, esté o no en la hoja (decisión de Francisco, 2026-10-08): son datos públicos. Al número que no está en la hoja se le ofrece además el formulario (MSG-02), una sola vez: justo después de su primera respuesta, o en lugar de la derivación si su primera consulta no tiene respuesta aprobada. Si insiste, se deriva. Un reclamo, una petición de no ser contactado o la pregunta por persona o sistema se derivan sin enviar el formulario.

El nombre se pregunta solo cuando no se sabe (decisión de Francisco, 2026-10-08). Si el número está en la hoja, el saludo es MSG-06 y `{nombre}` es el primer nombre de `Tu Nombre y Apellido`; si ese campo no parece un nombre, o el número no está en la hoja, el saludo es MSG-01. El saludo se envía una vez por chat, así que la pregunta no se repite. El asistente no guarda el nombre que la persona escribe en el chat.

En MSG-01 y MSG-06, "buenas tardes" se reemplaza por "buenos días" o "buenas noches" según la hora. MSG-03 se envía una sola vez por consulta derivada. MSG-05 se envía una sola vez por chat; si la persona vuelve a saludar sin hacer una consulta, se deriva a Francisco. No existe MSG-04; se eliminó al decidir que el asistente responde a cualquier hora.

## Siempre se deriva a Francisco (sin respuesta del asistente más allá de MSG-03)

- Salud, diagnósticos, medicamentos, movilidad, autovalencia o si la persona "califica".
- Disponibilidad de habitaciones, fechas de ingreso, reservas y cotizaciones personalizadas.
- Precio de la habitación doble comunicada, descuentos, formas de pago, cuota de ingreso, contratos y cualquier excepción comercial.
- Reclamos, urgencias, mensajes de residentes o de sus familias sobre la estadía actual.
- Preguntas sobre si se habla con una persona o con un sistema automático, y preguntas personales a Francisco.
- Audios, imágenes, documentos y cualquier mensaje que no sea texto claro.
- Peticiones de borrar datos o de no ser contactado (además se registra para Francisco con prioridad).

## Hechos publicados que pasaron a la tabla

Hasta el 2026-10-08 estas frases del sitio y del brochure quedaban fuera, reservadas a validación humana por la constitución (principios 2 y 5). Don Humberto las validó ese día y ahora son FAQ-12 a FAQ-16: seguridad 24/7 y personal capacitado para emergencias, composición del equipo, menús diseñados por nutricionistas, accesibilidad para movilidad reducida y las 32 habitaciones. La experiencia quedó como "más de 15 años" (FAQ-11); el sitio dice "experiencia combinada" y el brochure "trayectoria", y no se modifican.

## Decisiones resueltas (Francisco, 2026-10-08)

- **Precio:** habitación individual 32 UF + IVA mensuales; cerca de $1.570.000 con IVA incluido al 2026-10-09 (antes $1.550.000), solo como referencia; el asistente informa siempre este valor. Doble comunicada: $2.500.000 mensuales por ambas habitaciones (valor promocional), solo como referencia interna; nunca se ha contratado. El brochure 2026 muestra la individual en 32 UF + IVA desde el 2026-11-02.
- **Horario de visitas:** lunes a viernes, 10:00–11:30 y 14:00–16:00.
- **Correo:** `nuestraresidenciachile@gmail.com`. La página `/contact/` del sitio se deja tal cual.
- **Horario de atención:** la comunicación virtual no tiene horario; el asistente responde a cualquier hora. El único horario que se informa es el de visitas.
- **Tono:** cálido, humano y respetuoso (ver sección Tono).
- **Presentación:** el asistente escribe siempre como Francisco Barrientos, no como asistente virtual (ver sección Identidad). Francisco lo reafirmó el 2026-10-08 al revisar D-1; la revisión de Toto sigue abierta.
- **Respuestas a números desconocidos y nombre en el saludo:** ver las notas bajo "Mensajes fijos del asistente".

- **Respuestas descriptivas y experiencia (Don Humberto, informado por Francisco):** aprobó FAQ-01, 04, 05, 06 y 07 tal cual, fijó la experiencia en "más de 15 años" sin más detalle, confirmó el precio de 32 UF + IVA y pidió agregar las frases publicadas (FAQ-12 a FAQ-16). Con esto se cierra D-2.

## Decisiones abiertas

- **D-1 Revisión legal de la identidad.** Incluir en la revisión de Toto (SPEC-004) si el aviso de privacidad o las reglas de WhatsApp Business exigen informar que parte de las respuestas son automáticas.
