# EM.E Store

Tienda estática (HTML + CSS + JS). El contenido se administra desde Google Sheets y los pedidos llegan por Netlify Forms.

## 1. Conectar la hoja de Google (una sola vez)
1. Sube `EME-panel-tienda.xlsx` al Google Drive del dueño. Ábrelo y elige **Archivo → Guardar como Hojas de cálculo de Google**.
2. **Compartir → Acceso general → Cualquier persona con el enlace → Lector.** (Solo el dueño y tú como Editores.)
3. Copia el ID de la hoja: es lo que está entre `/d/` y `/edit` en la dirección.
   `https://docs.google.com/spreadsheets/d/ESTE_ES_EL_ID/edit`
4. En `index.html`, busca `const SHEET_ID = "";` y pega el ID entre las comillas.
5. Crea en Drive una carpeta **Fotos EM.E** para las fotos de productos y clientes.

Si `SHEET_ID` está vacío, la web muestra los productos de ejemplo que trae el código.

## 2. Desplegar en Netlify
1. Sube esta carpeta a un repositorio de GitHub (puedes dejar fuera el .xlsx).
2. Netlify → Add new site → Import from Git → el repo. Build command: vacío. Publish directory: `.`
3. Pedidos por correo: Site configuration → Forms → activar **Form detection**. Luego Forms → Form notifications → Email notification, formulario `pedido`, correo del dueño. Vuelve a desplegar una vez después de activarlo.

## 3. Uso diario (dueño)
Todo se edita en la hoja. La pestaña **Instrucciones** explica cómo agregar productos con foto. Los cambios se ven al recargar la web (1 a 5 minutos).

## Estructura
- `index.html` — la web completa (6 páginas: #inicio, #tienda, #personaliza, #promo, #drop, #ayuda)
- `img/` — radiografías del hero y del efecto rayos X (reemplazables con el mismo nombre)
