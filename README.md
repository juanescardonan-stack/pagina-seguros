# JCE Seguros — sitio web

Sitio web de JCE Seguros, agencia asesora de planes de salud y seguros SURA en Colombia.

**Sitio publicado:** https://www.jceseguros.com.co

**Repositorio:** https://github.com/juanescardonan-stack/pagina-seguros

## Qué es

Sitio estático: HTML y CSS, con un poco de JavaScript dentro de cada página. No hay nada que instalar ni compilar. Tiene 22 páginas y una página de error 404.

- Responsive: celular, tableta, portátil y pantallas grandes (menú desplegable en pantallas pequeñas).
- Botón flotante de WhatsApp en todas las páginas.
- Íconos vectoriales con una animación corta al pasar el cursor.
- Accesibilidad revisada con criterios WCAG 2.1 AA: contraste, foco visible y navegación con teclado.
- Respeta `prefers-reduced-motion`.

## Estructura

| Carpeta o archivo | Contenido |
|---|---|
| `index.html` | Inicio |
| `poliza-de-salud-sura/` | Todos los planes de salud y tabla comparativa |
| `poliza-de-salud-clasica-sura/`, `poliza-de-salud-global-sura/`, `plan-salud-modular-sura/`, `salud-para-todos-integral-sura/`, `salud-para-dos-sura/`, `salud-a-tu-alcance-sura/` | Una página por plan |
| `anexo-odontologico-sura/`, `asistencia-en-viaje-sura/`, `emergencias-medicas-domicilio-988/`, `directorio-medico-sura/` | Coberturas y servicios |
| `blog/` | Portada del blog y 6 artículos |
| `nosotros/`, `contacto/`, `politica-de-privacidad/` | Páginas de la agencia |
| `styles.css` | Todos los estilos del sitio |
| `img/`, `favicon.ico` | Imágenes e íconos de pestaña |
| `sitemap.xml`, `robots.txt` | Archivos para buscadores |
| `404.html` | Página de error |
| `CNAME`, `.nojekyll` | Configuración de GitHub Pages (no borrar) |
| `licencias/` | Licencia de los íconos |
| `.htaccess` | Solo sirve en servidores Apache; GitHub Pages no lo usa |

## Datos de contacto

- WhatsApp y teléfono: +57 316 374 9544
- Correo: jceseguros@outlook.com

Están repetidos en todas las páginas. Para cambiarlos hay que reemplazarlos en todos los archivos `.html`. El número aparece de dos formas: `573163749544` en los enlaces y `+57 316 374 9544` en el texto.

## Editar contenido

- **Textos**: directamente en el `index.html` de cada página.
- **Menú y pie de página**: están repetidos en todas las páginas; un cambio ahí hay que hacerlo en todos los archivos `.html`.
- **Estilos**: todos en `styles.css`.
- **Imágenes**: en `img/`. Para cambiar una, reemplaza el archivo manteniendo el nombre y la proporción.
- **Página nueva**: copia la carpeta de una página parecida, cambia su contenido (también el título, la descripción y la dirección canónica del `<head>`) y agrégala a `sitemap.xml`. Si es un artículo, agrega además su tarjeta en `blog/index.html`.

## Formularios

**Cotización (inicio y `contacto/`).** Abre WhatsApp con el mensaje armado (nombre, ciudad, plan de interés y mensaje); no requiere servidor.

## Publicar un cambio

El sitio se publica con GitHub Pages desde la rama `main` (carpeta raíz). Para subir un cambio:

```bash
git add .
git commit -m "Describe el cambio"
git push
```

Normalmente el sitio se actualiza uno o dos minutos después del `push`.

## Buscadores y vista previa al compartir

- Cada página tiene título y descripción propios, datos estructurados JSON-LD y Open Graph + Twitter Card. Todas usan la misma imagen al compartir: `img/og-compartir.jpg` (1200×630).
- `sitemap.xml` lista las 21 páginas que deben aparecer en Google (la política de privacidad queda fuera a propósito). Al crear una página nueva hay que agregarla ahí.
- Para forzar que WhatsApp/Facebook refresquen la vista previa tras un cambio, usa https://developers.facebook.com/tools/debug/ (botón "Scrape again").
- El sitio está verificado en Google Search Console y el sitemap ya fue enviado.

## Ver el sitio en el computador

Abre `index.html` con doble clic. Los enlaces se adaptan solos cuando el sitio se abre como archivo local.

## Créditos

- Íconos: [Phosphor Icons](https://phosphoricons.com), licencia MIT. Van incrustados como SVG en cada página; el texto de la licencia está en `licencias/phosphor-icons-MIT.txt`.
- Los logos y afiches de SURA pertenecen a sus titulares.
