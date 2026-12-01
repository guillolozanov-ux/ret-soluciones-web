# RET Soluciones — sitio web

Sitio estático (HTML + `styles.css` + `script.js`, sin build) de RET Soluciones, empresa de ciberseguridad e infraestructura gestionada en Barranquilla. Páginas: `index`, `conocenos`, `xdr`, `dlp`, `iaas`, `ciberseguridad`, `aliados` y `contacto`; los componentes animados viven en `assets/js/` y los tokens del sistema de diseño (colores, espaciado, tipografía, duraciones) en `:root` de `styles.css`. El despliegue a producción lo hace cPanel con `.cpanel.yml`, que copia solo `assets/`, `*.html`, `styles.css`, `script.js` y `.htaccess`. Al cambiar `styles.css` o `script.js`, subir el `?v=` de su enlace en todos los HTML.

## UX

Todo trabajo de interfaz sigue @docs/UX_LAWS.md y debe pasar su checklist de revisión antes de darse por terminado. Ante un choque, mandan los tokens del sistema de diseño: se ajusta dentro de ellos, sin inventar valores nuevos.
