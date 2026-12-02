# JCE Seguros — sitio web

Sitio web de JCE Seguros, agencia asesora de planes de salud y seguros SURA en Colombia.

**Sitio publicado:** https://www.jceseguros.com.co

**Repositorio:** https://github.com/juanescardonan-stack/pagina-seguros

## Qué es

Sitio estático: solo HTML y CSS, sin compilación ni dependencias. Tiene 22 páginas y una página de error 404.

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
| `CNAME`, `.nojekyll` | Configuración de GitHub Pages |
| `licencias/` | Licencia de los íconos |
| `.htaccess` | Solo sirve en servidores Apache; GitHub Pages no lo usa |

## Publicar un cambio

El sitio se publica con GitHub Pages desde la rama `main` (carpeta raíz). Para subir un cambio:

```bash
git add .
git commit -m "Describe el cambio"
git push
```

Normalmente el sitio se actualiza uno o dos minutos después del `push`.

## Dominio

- La dirección principal es `www.jceseguros.com.co`; `jceseguros.com.co` redirige a ella.
- El archivo `CNAME` le indica el dominio a GitHub Pages. No hay que borrarlo.
- En GoDaddy hay cuatro registros A en `@` (`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`) y un CNAME `www` que apunta a `juanescardonan-stack.github.io`.

## Buscadores

- El sitio está verificado en Google Search Console y el sitemap ya fue enviado.
- `sitemap.xml` lista las 21 páginas que deben aparecer en Google (la política de privacidad queda fuera a propósito). Al crear una página nueva hay que agregarla ahí.

## Datos de contacto que aparecen en el sitio

- WhatsApp y teléfono: +57 316 374 9544
- Correo: jceseguros@outlook.com

Están repetidos en todas las páginas. Para cambiarlos hay que reemplazarlos en todos los archivos `.html`.

## Ver el sitio en el computador

Abre `index.html` con doble clic. Los enlaces se adaptan solos cuando el sitio se abre como archivo local.

## Créditos

- Íconos: [Phosphor Icons](https://phosphoricons.com), licencia MIT. Van incrustados como SVG en cada página; el texto de la licencia está en `licencias/phosphor-icons-MIT.txt`.
- Los logos y afiches de SURA pertenecen a sus titulares.
