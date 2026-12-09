# rutalab-shipping-docs

Documentación de API **ficticia** creada para las pruebas de QA de IonMind Sentinel (IONF-1583).
No corresponde a ningún servicio real; los dominios `*.example` no existen y los carriers
(Andes Express, Cóndor Post, Paloma Cargo, Kestrel Freight) son inventados.

Publicada con GitHub Pages (rama `main`, carpeta raíz).

## Contenido

- HTML estático puro, sin JavaScript ni recursos externos. Estilos compartidos en `assets/style.css`
  (rutas relativas, el sitio se sirve bajo `/rutalab-shipping-docs/`).
- Base URL documentada: `https://api.rutalab.example/v2` — 35 endpoints, cada uno con ancla propia.
- Páginas: `index` (overview, entornos, paginación, errores, idempotencia, rate limits), `authentication`,
  `shipments`, `rates`, `labels`, `tracking`, `addresses`, `parcels`, `customs`, `pickups`, `returns`,
  `manifests`, `webhooks`, `changelog`.
- `changelog.html` es el que vigila Sentinel: sus entradas (`<h2>` fecha + `<p>`) no se editan al rediseñar.
