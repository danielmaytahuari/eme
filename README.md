# EM.E Store

Tienda estática (HTML + CSS + JS, sin dependencias). Lista para Netlify.

## Antes de publicar
En `index.html`, sección "Configuración del negocio" (inicio del `<script>`):
- `WHATSAPP`: número del dueño, formato 51XXXXXXXXX
- `YAPE_NUM`: número de Yape/Plin
- `SHIP_LIMA`, `FREE_FROM`, `NAME_FEE`: envío, envío gratis desde, recargo por nombre
- `DROP_END`: fecha de cierre del drop
- Precios en `PRODUCTS` y `PACKS`

## Desplegar
1. Sube esta carpeta a un repositorio de GitHub.
2. En Netlify: Add new site → Import from Git → elige el repo. Build command: vacío. Publish directory: `.`
3. Pedidos por correo: Netlify → Site configuration → Forms → activar "Form detection". Luego en Forms → Form notifications → Add notification → Email notification, formulario `pedido`, correo del dueño.

Cada pedido confirmado llega al panel de Netlify (Forms → pedido) y por correo.
