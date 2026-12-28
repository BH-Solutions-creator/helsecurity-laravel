# HEL Security — sitio web

Sitio oficial de HEL Security (seguridad electrónica). Es un sitio estático: HTML, CSS y JavaScript, sin servidor ni base de datos. Se puede alojar gratis en GitHub Pages, Netlify o Cloudflare Pages.

## Qué tiene

- Servicios: alarmas, cámaras/CCTV, monitoreo, control de acceso, perímetro y niebla disuasiva.
- Catálogo de productos con filtros por categoría y por tipo de cliente (casa / empresa).
- **Armado de presupuesto**: el visitante elige equipos, completa sus datos y envía el pedido por WhatsApp (o por mail, cuando haya uno cargado).
- Botón flotante de WhatsApp y diseño adaptado a celulares.

## Cómo editar

Casi todo se cambia desde **`js/datos.js`**:

- `CONTACTO`: WhatsApp, mail e Instagram. Si `email` está vacío, el sitio oculta el mail y el botón "Enviar por mail".
- `PRODUCTOS`: para agregar un producto, copiá un bloque, cambiá los datos y subí la foto a `img/`.

## Verlo en tu computadora

Abrí `index.html` en el navegador, o levantá un servidor local:

```bash
python3 -m http.server
```

## Publicación en Netlify

El repo ya trae `netlify.toml`, así que no hay que configurar nada a mano:

1. En [app.netlify.com](https://app.netlify.com), **Add new project → Import an existing project → GitHub**.
2. Elegí el repo `helsecurity-laravel` y la rama `master`.
3. Dejá vacío el comando de build y el directorio de publicación (los toma del `netlify.toml`) y tocá **Deploy**.

Cada vez que se suba un cambio a `master`, Netlify actualiza el sitio solo.

**Mientras está en desarrollo**, el sitio pide a los buscadores que no lo indexen (`robots.txt` y el encabezado `X-Robots-Tag` en `netlify.toml`). Al lanzarlo oficialmente hay que quitar esas dos cosas.
