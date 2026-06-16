# Generador de QR

Generador de códigos QR **100% local, ilimitado y sin caducidad**. Pega una URL y obtén un código QR que siempre funciona.

🔗 **Página en vivo:** https://aravenab.github.io/generador-qr/

Creado por **Tomás Aravena**.

## Características

- **Infinito / no expira** — el QR contiene la URL directamente, así que no depende de ningún servidor ni servicio externo. Mientras la página de destino exista, el QR funciona para siempre.
- **Ilimitado** — genera todos los QR que quieras, sin cuotas ni límites diarios.
- **Funciona sin internet** — el motor de generación está incrustado dentro del propio HTML (sin CDN ni dependencias externas).
- **Parámetros UTM opcionales** — `utm_source`, `utm_medium` (por defecto `qr-code`), `utm_campaign`, `utm_term` y `utm_content` para seguimiento de campañas.
- **Corrección de errores máxima (30%)** — tolera desgaste, manchas o un logo encima y sigue escaneando.
- **Descarga en PNG** (hasta 4096 px) **y SVG** (vectorial), colores personalizables y copia al portapapeles.

## Uso

### En la web
Entra a https://aravenab.github.io/generador-qr/

### En local
Descarga `index.html` y ábrelo con doble clic en cualquier navegador. No necesita servidor ni conexión.

## Créditos

El motor de codificación QR usa la librería [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) de Kazuhiko Arase (licencia MIT), incrustada en el código.
