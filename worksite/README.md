# Worksite Mobile Landing

Proyecto Node.js + Express que entrega un sitio ligero diseñado para verse impecable desde un celular y subir rápido.

## Estructura
- `server.js`: servidor Express que sirve el contenido estático de `public/`.
- `public/index.html`: landing responsive con secciones de hero, servicios, galería y CTA.
- `public/styles.css`: estilos mobile-first y optimizados para fotos, botones grandes y contraste.

## Características
- Hero con CTA y tarjeta de energía.
- Tres cards de servicios que enumeran tu oferta laboral.
- Galería con fotos de Unsplash listas para usar.
- CTA final que invita a enviar imágenes por correo.
- Footer con el año actual inyectado por JavaScript.

## Preparar y subir
1. Instala dependencias:
   ```bash
   cd worksite
   npm install
   ```
2. Arranca el servidor para probarlo en tu escritorio o teléfono (usa `http://<ip>:3000` si quieres ver desde otro dispositivo en la misma red):
   ```bash
   npm start
   ```
3. Para subirlo a producción, despliega el contenido completo (`worksite/`) a tu hosting Node.js (Vercel, Railway, Fly, Render, etc.) o exporta la carpeta `public/` si prefieres otro servidor.
4. Cambia las URLs de las fotos en `public/index.html` si quieres usar tus propias imágenes antes de publicar.

## Personalización rápida
- Edita textos en el `<main>` para detallar tu propuesta.
- Reemplaza las imágenes en la galería con tus propias URL (por ejemplo, de tu Google Drive o CDN).
- Ajusta los colores en `styles.css` para que coincidan con tu marca.

Listo para subir y compartir en tu teléfono."}