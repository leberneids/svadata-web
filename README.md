# svadata.com

Web pública de **SVA Data**. Sitio estático, sin build: lo que hay en el repo es
exactamente lo que se sirve.

```
index.html          portada: HTML, CSS y JS en un solo fichero (el esquema del hero y las
                    maquetas del portal van escritos dentro)
servicios.html      redirección a /#empezamos (la página se fundió con la portada el 2026-09-17)
assets/styles.css   estilos de la versión anterior — sin uso desde 2026-12-18
assets/app.js       animaciones de la versión anterior — sin uso desde 2026-12-18
assets/sva-favicon.svg
assets/img/og-planta.png   imagen para redes (Open Graph) — la única de img/ en uso
assets/img/sva-logo.png    logo para datos estructurados
assets/img/portal-*.webp   capturas de la versión anterior — sin uso
assets/build_shots.py      legado: capturaba el portal para esas .webp — sin uso
assets/build_hero_iso.py   legado: generaba la isométrica del hero antiguo; el bloque
                           que reescribía (`hero-dia`) ya no existe — sin uso
CNAME               dominio principal para GitHub Pages — no borrar
robots.txt · sitemap.xml
contenido_web.md    copy en markdown, fuente de los textos
```

## Desplegar

`git push` a `main`. GitHub Pages reconstruye en ~1 minuto y publica en
<https://svadata.com>. No hay panel que tocar.

## Maquetas y capturas

Las maquetas del portal de la portada están **escritas a mano en HTML dentro de
`index.html`** sobre un taller sintético (CNC-01…08), nunca datos de un cliente; no
hay comando que las regenere. Las capturas `.webp` y `build_shots.py` son de la
versión anterior de la página. Si algún día vuelven a hacer falta capturas reales
del portal, el procedimiento (datos de demo incluidos) está en el runbook del vault,
`02_Projects/00_Guias/03_desplegar_web_svadata.md`.

## Desarrollo local

Abrir `index.html` en el navegador, o servir la carpeta:

```bash
python3 -m http.server 8000
```

## Notas

- Una dependencia externa: Fontshare (Switzer). Sin tipografía monoespaciada.
- El fichero `CNAME` es lo que ata el dominio al sitio. Si se borra, Pages deja de
  servir en `svadata.com`.
- Sitio estático: no procesa formularios y no debe contener nunca claves ni tokens
  (el navegador los descargaría, quedando públicos).
