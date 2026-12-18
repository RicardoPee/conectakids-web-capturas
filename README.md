# Conecta Kids · capturas de la web y de la asistente de WhatsApp

Capturas de la web del **Cuna Jardín Conecta Kids** (Santiago, Cusco), un nido para niños de 2 a 5 años, y de los flujos de n8n de su [asistente de WhatsApp](#la-asistente-de-whatsapp-n8n).

La web es una sola página, con una red de puntos animada (WebGL) que se transforma mientras bajas: el niño en movimiento, el cerebro, el corazón y el globo de conversación. Los paisajes del Cusco (Vinicunca y Machu Picchu) están dibujados con puntos. Todo el contacto es por WhatsApp.

> Las capturas de la web son de la **vista previa**, con fotos de referencia (Pexels) en lugar de las del kinder. El código es privado; aquí solo están las capturas. La dirección, el correo y los números de registro del kinder están borroneados.

## Secciones

| Sección | Computadora (1440 px) | Celular (390 px) |
|---|---|---|
| **Inicio** | <img src="escritorio/00-inicio.png" width="520"> | <img src="celular/00-inicio.png" width="180"> |
| **Propuesta: tres pilares** | <img src="escritorio/01-propuesta.png" width="520"> | <img src="celular/01-propuesta.png" width="180"> |
| **Cuerpo** | <img src="escritorio/02-cuerpo.png" width="520"> | <img src="celular/02-cuerpo.png" width="180"> |
| **Mente** | <img src="escritorio/03-mente.png" width="520"> | <img src="celular/03-mente.png" width="180"> |
| **Corazón** | <img src="escritorio/04-corazon.png" width="520"> | <img src="celular/04-corazon.png" width="180"> |
| **Aulas por edad** | <img src="escritorio/05-aulas.png" width="520"> | <img src="celular/05-aulas.png" width="180"> |
| **Beneficios (Vinicunca)** | <img src="escritorio/06-beneficios.png" width="520"> | <img src="celular/06-beneficios.png" width="180"> |
| **Un día en el kinder** | <img src="escritorio/07-un-dia.png" width="520"> | <img src="celular/07-un-dia.png" width="180"> |
| **Curso vacacional** | <img src="escritorio/08-vacacional.png" width="520"> | <img src="celular/08-vacacional.png" width="180"> |
| **Matrícula** | <img src="escritorio/09-admision.png" width="520"> | <img src="celular/09-admision.png" width="180"> |
| **Galería** | <img src="escritorio/10-galeria.png" width="520"> | <img src="celular/10-galeria.png" width="180"> |
| **Preguntas frecuentes (Machu Picchu)** | <img src="escritorio/11-preguntas.png" width="520"> | <img src="celular/11-preguntas.png" width="180"> |
| **Visítanos** | <img src="escritorio/12-contacto.png" width="520"> | <img src="celular/12-contacto.png" width="180"> |
| **¿Conversamos?** | <img src="escritorio/13-cierre.png" width="520"> | <img src="celular/13-cierre.png" width="180"> |
| **Pie de página** | <img src="escritorio/14-pie.png" width="520"> | <img src="celular/14-pie.png" width="180"> |

## Más capturas

- [`tableta/`](tableta): las mismas secciones en una tableta (834 px).
- [`pagina-completa/`](pagina-completa): la página entera de arriba abajo en [computadora](pagina-completa/escritorio.png), [tableta](pagina-completa/tableta.png) y [celular](pagina-completa/celular.png), sin la red animada (como la ve un equipo sin WebGL).

## La asistente de WhatsApp (n8n)

Las familias escriben al WhatsApp del kinder y les responde una asistente con IA. Hace cuatro cosas principales:

- cuenta cómo es el kinder;
- calcula la edad del niño y el aula que le toca;
- da los costos;
- agenda visitas.

Cuando hace falta, pasa la conversación a la directora, que sigue todo desde un panel.

**Hecha con:** n8n, Evolution API (WhatsApp), PostgreSQL, Redis y Gemini.

> Son capturas del flujo que está en uso, dibujado en un n8n aparte, sin credenciales ni datos de familias.
> - **Las notas de colores se agregaron solo para estas capturas**, para explicar cada parte.
> - Se separaron tres pares de nodos que en el lienzo original quedan uno encima del otro.

### El mapa completo

Es un solo flujo de **126 nodos**:

- el camino de cada mensaje, de izquierda a derecha;
- el reloj de avisos y los errores, abajo.

<img src="asistente-whatsapp/01-mapa-completo.png" width="100%">

### Por partes

**1, 2 y 3 · Entrada, ¿contesta el asistente?, y texto, audio e imagen**

<img src="asistente-whatsapp/02-entrada-y-contexto.png" width="100%">

**4 · Agrupar mensajes y tomar el turno**

<img src="asistente-whatsapp/04-agrupar-y-turno.png" width="100%">

**5 y 6 · Comandos, paso a la directora, filtro anti-manipulación y el asistente con sus 12 herramientas**

<img src="asistente-whatsapp/05-comandos-filtro-y-asistente.png" width="100%">

**7 · Guardia final, envío y cola**

<img src="asistente-whatsapp/06-envio-y-cola.png" width="100%">

**8 y 9 · Reloj cada 5 minutos, órdenes de la directora y errores**

<img src="asistente-whatsapp/03-reloj-ordenes-y-errores.png" width="100%">

### Lo más importante del diseño

- **La IA nunca calcula.** Edades, aulas, costos y fechas salen de la base de datos.
- **Una familia no puede tocar los datos de otra.** A quién pertenece cada conversación lo decide el flujo, no la IA.
- **Nada sale dos veces.** Cada respuesta se registra antes de enviarse, y cada aviso tiene una clave única.
- **La directora manda.** Si escribe a mano en un chat, el asistente se calla ahí por 12 horas, o hasta que ella lo devuelve con #bot.
- **Privacidad.** Pide permiso antes de guardar datos, y la familia puede pedir que se borren escribiendo ELIMINAR MIS DATOS.

## Cómo está hecha la web

- HTML, CSS y JavaScript sin framework, armada con Vite.
- La red de puntos es WebGL propio; si el equipo no puede, se ven dibujos fijos en SVG.
- Política de seguridad estricta (CSP), HTML validado y pruebas de accesibilidad.
- Publicada en Cloudflare Pages.
