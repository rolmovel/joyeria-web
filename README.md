# Atelier Nordlys — web de demostración para orfebre (Efektive)

Sitio estático sin build, listo para GitHub Pages (rutas relativas).
Nombre, textos y piezas son de muestra; ilustraciones SVG propias, sin fotos de terceros.

## Ver en local
```bash
cd ~/workspace/joyeria-web
python3 -m http.server 8765
# abrir http://localhost:8765
```

## Estructura
- `index.html` — landing (hero, sobre la artesana, galería, proceso, encargo, contacto)
- `assets/styles.css`, `assets/app.js` — diseño e interacción, selector DA/EN
- `data/products.js` — catálogo: cada pieza es un producto (SKU, slug, categoría,
  materiales, precio DKK, stock, madeToOrder). `catalogueMode: true` oculta precios;
  ponerlo a `false` muestra precios con la misma data (base de la futura tienda).
- JSON-LD de productos generado desde el catálogo (sin ofertas en modo catálogo).
- Formulario de contacto sin backend: compone un `mailto:` con el mensaje.

## Pendiente para publicar (cuando Rodrigo dé el OK)
1. Crear repo nuevo en GitHub (p. ej. `joyeria-web`) y subir estos archivos.
2. Activar GitHub Pages (Settings → Pages → rama `main`, carpeta raíz).
3. Sustituir nombre/textos/fotos reales de la clienta y su email en el formulario.
4. Tienda futura: activar precios (`catalogueMode: false`) y añadir pasarela
   (p. ej. WooCommerce si se migra a WordPress, o checkout externo) — presupuestar aparte.

## v2 editorial (29 dic 2026)
Rediseño premium en local, sin publicar: hero a pantalla completa con foto real de taller, manifiesto, 3 colecciones (Kyst/Sten/Arv), galería asimétrica tipo revista con fichas, artesana con foto, proceso oscuro con fotos, encargos/oro heredado a pantalla completa, materiales responsables, cita/contacto, DA/EN.
Fotos de muestra Pexels con crédito en el pie (Tima Miroshnichenko, alleksana, kjewelry accessories, cottonbro studio, Aesthetics Life, Eugenia Remark, Nati, Olya Prutskova) en assets/img/.
data/products.js mantiene catálogo-producto (SKU, precio DKK, stock, madeToOrder, image, collection) con catalogueMode:true; pasar a false muestra precios.
Vídeo: presentacion-joyeria-v2.mp4 (32 s, 1280×720).
Pendiente para GitHub Pages: crear repo nuevo, subir archivos, activar Pages (main, raíz), sustituir marca/fotos/textos de muestra por los reales de la clienta.

## v3 — CMS ligero sin servidor (29 dic 2026)
Administración con **Decap CMS** en `/admin`: formularios básicos en español para
todo el catálogo (foto, nombre DA/EN, materiales, descripción, colección, categoría,
precio DKK, stock, madeToOrder, SKU) y textos principales (hero, manifiesto,
colecciones, galería, artesana, encargos) en DA/EN. Diseño bloqueado: la clienta
solo edita contenido, nunca la plantilla.

- Contenido editable en `data/products.json` y `data/texts.json`; la web los carga
  al abrir. Fotos subidas van a `assets/img/uploads/`.
- **Demo local real** (lo que muestra `presentacion-joyeria-v3.mp4`, 57 s):
  `local_backend: true` + `npx decap-server` guarda de verdad en los archivos
  locales, sin cuenta. Verificado: pieza nueva con foto subida apareció primera
  en la galería y el título del hero cambió en la web. Tras grabar, la demo se
  revirtió (commit + revert en el git local) para dejar la muestra limpia.
- **Producción GitHub Pages + CMS**: crear repo, subir, activar Pages (main, raíz),
  poner el repo real en `admin/config.yml` (ahora placeholder `TU-USUARIO/joyeria-web`)
  y configurar autenticación GitHub para la clienta: cuenta GitHub propia como
  colaboradora del repo, o acceso intermediado (p. ej. un pequeño proxy OAuth /
  servicio tipo DecapBridge) si no quiere cuenta. Cada guardado = commit, con
  historial y vuelta atrás. Sin servidor propio que mantener.
- Pendiente al conectar: redimensionado/compresión de fotos al subir (Decap sube
  el archivo tal cual; conviene instruir o añadir un paso de optimización),
  sustituir marca/fotos/textos de muestra, y decidir la venta online fase 2
  (e-commerce embebido de cuota fija o servicio propio; sin decidir).

## Publicación (29 dic 2026)
- Repo: https://github.com/rolmovel/joyeria-web (público)
- Web en vivo: https://rolmovel.github.io/joyeria-web/
- Panel CMS: https://rolmovel.github.io/joyeria-web/admin/
- `admin/config.yml` apunta a `rolmovel/joyeria-web`, rama `main`.
- Pendiente acceso CMS de la clienta (sin dar acceso a nadie todavía):
  cuenta GitHub propia como colaboradora del repo, o acceso intermediado
  (proxy OAuth / DecapBridge) si no quiere cuenta GitHub.
- Marca «Atelier Nordlys», fotos y textos siguen siendo de muestra.
