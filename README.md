# Ruta de reparto

App web (un solo `index.html`, sin servidor ni claves) para planificar la ruta diaria de entregas y recogidas a partir del Excel de operaciones.

## Uso
1. Abre la app (GitHub Pages o el `index.html` en Chrome/Edge/Safari con Internet).
2. Carga el Excel: export de operaciones (`Operation Type`, `Loading/Unloading Address`…) o el Excel de paradas revisado.
3. Opcional: **Añadir albaranes (PDF o foto)**. Lee la dirección de entrega (o de recogida si sale de nuestro almacén), CP, municipio, bultos, kg y referencias; revisas los datos y pulsas «Añadir». Funciona también sin Excel. Los PDF con texto se leen exactos; las fotos pasan por OCR en el propio navegador (Tesseract.js), sin subir la imagen a ningún sitio.
4. Revisa las paradas en amarillo: edita la dirección o arrastra el pin. Las correcciones se guardan en el navegador.
5. Pulsa **Calcular ruta**: orden de paradas, ETA, ventanas horarias, carga del camión, enlaces a Google Maps y exportación CSV.

## Pantalla de la oficina (panel de despacho)
- **Barra superior:** 📄 Excel, 📷 Albarán, ＋ Parada, **Calcular ruta** y **📲 Enviar al repartidor**. Este último abre un panel con WhatsApp, Email, Compartir, Copiar enlace, los tramos de Google Maps y «Exportar CSV».
- **Franja de resumen:** paradas, km, salida → regreso, carga máxima y avisos (EURAPID, direcciones dudosas, fuera de ventana, esperas, ya hechas con «Incluir/Quitar»).
- **Izquierda:** «Ajustes» plegados en una línea (almacén, salida, min/parada, capacidad, orden y Google), filtros Todas / Entregas / Recogidas / Con aviso, y la lista compacta. Al pulsar una parada se abren sus acciones (Navegar, Waze, teléfono, hecho) y el mapa se centra en ella. Las de dirección dudosa salen siempre abiertas para corregirlas.
- **Derecha:** el mapa a toda altura. Al pulsar un pin, se resalta su parada en la lista.
- En pantallas estrechas el mapa va arriba y la lista debajo.

## Operaciones ya hechas y prioridades
- La app lee la columna «Last Trace Status Name» del export. Quedan fuera de la ruta: las recogidas en estado *Pick up done*, *Inbound* u *Outbound* (ya están en plataforma) y las entregas en *End of life cycle*, *POD Available* o *Delivered*. El botón «Incluirlas» las vuelve a meter.
- Si todas las operaciones constan como hechas (un export posterior al viaje), se muestran todas con un aviso.
- Las órdenes con `sla = PRIO` llevan la etiqueta PRIO.
- Las órdenes con la misma calle y número en el mismo CP se agrupan en una sola parada, aunque estén escritas de otra forma («C. FUNDICIONES» / «CALLE FUNDICIONES, S/N»).

## En el móvil del repartidor
- **Waze:** junto a «Navegar» en cada parada, y junto a «Ir a la siguiente parada». Si la dirección es fiable usa coordenadas; si no, el texto de la dirección.
- **Reoptimizar desde aquí:** pide la ubicación del móvil y vuelve a ordenar solo las paradas pendientes, desde donde está y con vuelta al almacén. Las ya resueltas quedan arriba. Las horas y los km se calculan desde ese momento, y en el mapa sale un punto morado donde estaba. Mover una parada a mano o «Volver al orden de la oficina» deshace este cálculo.
- **No realizada:** desplegable con el motivo (Ausente, Cerrado, Rechaza la mercancía, Dirección incorrecta, No da tiempo u Otro, con texto libre). Guarda la hora, cuenta como resuelta para «la siguiente» y se puede deshacer. «Hecho» también guarda la hora.

## Añadir paradas con la ruta ya hecha
- **Oficina:** con «+ Añadir parada a mano», o con un albarán en PDF o foto. Si la ruta ya está calculada, se conserva el orden (también el que hayas cambiado a mano) y la parada nueva entra en el hueco que menos km añade. En modo «entregas primero» respeta las dos fases. Sale marcada como NUEVA. «Calcular ruta» vuelve a optimizar todo. Después hay que **reenviar el enlace** al repartidor.
- **Repartidor (móvil):** con «+ Añadir parada», debajo de la lista. **«📷 Hacer foto del albarán»** abre la cámara y **«Elegir foto o PDF»** abre la galería. El texto se reconoce en el propio móvil (la foto no se envía a ningún sitio) y rellena empresa, dirección, CP, población, teléfono, bultos, kg y nº de albarán. El repartidor lo revisa y pulsa «Añadir a mi ruta». Si el albarán ya está en la ruta, avisa. Se localiza la dirección y la parada entra entre las pendientes, en el hueco más corto. Queda guardada en su móvil, con la etiqueta AÑADIDA y un botón «Quitar». La oficina no se entera.

## Enviar la ruta al repartidor
Tras calcular la ruta, «📲 Enviar al repartidor» (WhatsApp, email, Compartir o Copiar enlace) genera un enlace con la ruta comprimida tras `#r=`. El repartidor lo abre en el móvil y ve solo su ruta: orden, horas, mapa, «Ir a la siguiente parada», Navegar por parada y marcas de «hecho» (guardadas en su móvil). La ruta va dentro del enlace (unos 2.000–2.500 caracteres para 17 paradas).

**Enlace corto** (casilla marcada por defecto): la app lo acorta con [is.gd](https://is.gd), o con v.gd si is.gd falla, y envía algo como `https://is.gd/Ab12Cd` (unos 20 caracteres). Si los dos fallan, se envía el enlace largo y se avisa. Al acortar, is.gd guarda el enlace largo y, con él, la ruta (clientes, direcciones y teléfonos). Si no se quiere, basta con desmarcar la casilla.

## Teléfonos y llamadas
- Se leen del Excel (columnas de teléfono o números en las instrucciones), del Excel de paradas (columna «Teléfono») y del albarán (campo TEL: junto a la dirección).
- En la oficina se pueden escribir o corregir a mano: quedan guardados por empresa en ese navegador.
- El repartidor tiene botón «Llamar» en cada parada con teléfono.

## Verificación con Google (opcional)
En «Opciones avanzadas» se puede guardar una clave de la API de Google Places. Con ella, las direcciones dudosas se buscan por nombre de empresa en la zona del CP (máx. 12 km), se marcan «verificada en Google» y se completa el teléfono si falta. La clave solo vive en ese navegador y no viaja en los enlaces al repartidor. Sin clave, cada parada dudosa tiene «Ver empresa en Google» y «Buscar teléfono».

## Servicios usados (gratuitos, públicos)
- Geocodificación: Nominatim (OpenStreetMap), máx. 1 petición/s, limitada a la zona de cada código postal.
- Optimización de ruta: servidor de demostración de OSRM (sin garantías de disponibilidad).
- Mapa: OpenStreetMap / CARTO / Esri con cambio automático.
- Lectura de albaranes: pdf.js (PDF con texto) y Tesseract.js (fotos y PDF escaneados).
- Si el servidor de rutas no responde, la ruta se calcula en el navegador (línea recta, km estimados).

## Limitaciones
- Un solo vehículo; el optimizador no respeta ventanas horarias (solo avisa; se reordena a mano con ↑ ↓).
- Los datos y correcciones viven solo en el navegador de cada usuario.

## Privacidad
Los Excel se procesan en el navegador y no se suben a ningún sitio. La única excepción es el enlace corto de la ruta enviada (ver arriba), que se puede desactivar. `.gitignore` impide versionar `.xlsx`/`.csv`.
