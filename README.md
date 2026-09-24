# La Sacramental — sitio web (Jekyll)

Sitio estático de La Sacramental, generado con Jekyll y publicado en GitHub Pages
(dominio propio: lasacramental.com).

## Previsualizar en local

    bundle install
    bundle exec jekyll serve --livereload

Abre http://localhost:4000

Si en Windows el navegador no recarga solo al guardar, usa:

    bundle exec jekyll serve --livereload --force_polling

## Estructura

- `_config.yml` — configuración del sitio
- `_layouts/default.html` — plantilla base (head + nav + contenido + footer + scripts)
- `_includes/` — piezas reutilizables (head, nav, footer, scripts, schema)
- páginas (`index.html`, `about.html`, `catalogue.html`, `contact.html`, `404.html`)
- assets (`style.css`, fuentes, imágenes, favicons) se copian tal cual
