# Onda

Radios del mundo sobre un globo. Web app personal pensada para el iPhone.

## Cómo funciona

- Instalada en la pantalla de inicio se abre a pantalla completa y sigue sonando con la pantalla bloqueada, con controles en la pantalla de bloqueo.
- Las emisoras vienen de radio-browser.info, un directorio abierto y gratuito. La primera vez descarga todas las emisoras con coordenadas (tarda un poco), las guarda en el teléfono y se actualiza sola cada 10 días o desde Ajustes.
- Gira el globo con un dedo: el punto que queda dentro del círculo central se selecciona y su lista aparece abajo. También puedes tocar un punto.
- Pellizca para acercar o alejar: el zoom sigue a los dedos, así que lo que tienes debajo se queda ahí. Doble toque sobre un punto lo centra y acerca.
- Favoritas, recientes, filtros y la última emisora se guardan solo en el dispositivo. Desde Ajustes puedes exportar e importar las favoritas.
- Las emisoras que solo emiten por HTTP (sin cifrar) no se pueden reproducir dentro de una página HTTPS. Onda prueba primero la versión HTTPS; si no existe, ofrece abrir el enlace directo en Safari.

## Archivos

- `index.html`: la app completa.
- `vendor/globe-three.min.js`: globe.gl y three.js empaquetados.
- `img/earth.jpg`: textura del globo, generada a partir de Natural Earth.
- `data/cities.json`: 7.281 ciudades con zona horaria, para agrupar emisoras y mostrar la hora local.
- `sw.js` y `manifest.webmanifest`: lo necesario para instalarla y abrirla sin conexión.

## Licencia

El código de Onda se publica con licencia MIT (ver `LICENSE`): cualquiera puede usarlo, copiarlo y modificarlo siempre que conserve el aviso de copyright. Las librerías y datos de terceros que incluye mantienen sus propias licencias, recogidas en `THIRD_PARTY_NOTICES.md`.
