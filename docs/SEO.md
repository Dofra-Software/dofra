# SEO técnico del sitio

Estrategia general y decisiones de marketing: `../marketing/` (fuera del repo, en la carpeta Dofra).

## Prerenderizado (HTML con contenido)
- `npm run build` hace `vite build`, después `vite build --ssr src/entry-server.tsx --outDir dist-ssr` y por último `node scripts/prerender.mjs`.
- `prerender.mjs` renderiza cada ruta (inicio y páginas legales) en un proceso de Node propio, con un `window` mínimo, y escribe el resultado dentro de `<div id="root">` en `dist/<ruta>.html`. Al terminar borra `dist-ssr/`.
- `src/main.tsx`: en el inicio, con idioma español, usa `hydrateRoot` (React se engancha al HTML sin redibujar). Con otro idioma guardado o en las páginas legales (dependen del ancho de pantalla) usa `createRoot`, que reemplaza el HTML previo.
- **Regla para el código nuevo:** no leer `window`, `document` ni `localStorage` durante el render (solo dentro de `useEffect` o de eventos). Si no, el prerenderizado falla o la hidratación no coincide.
- El aviso «useLayoutEffect does nothing on the server» durante la compilación es esperable y no afecta el resultado.
- Si se agrega una ruta en `src/routes.ts`, sumarla también a `ROUTES` en `scripts/prerender.mjs`.

## Metadatos y datos estructurados (`index.html`)
- `title` y `description` incluyen Córdoba. Para el español, `LANGUAGES.es` en `src/App.tsx` debe coincidir, porque la aplicación los reescribe en el navegador.
- JSON-LD `WebSite` + `ProfessionalService` (nombre, logo, área de servicio, fundadoras y `sameAs` con Instagram, LinkedIn y GitHub). Al sumar perfiles, como el Perfil de Empresa de Google, agregarlos a `sameAs`. Validar con https://search.google.com/test/rich-results y https://validator.schema.org/.
- `prepare-static-site.mjs` rechaza scripts en línea, salvo `application/ld+json`.
- `og:image` = `public/og-image.png` (1200×628), generada desde `../google-perfil/_fuente/portada.html`, con el logo «Pistas» reemplazado sobre la imagen (4 líneas).

## Favicons
- Desde el 23/12/2026 los íconos usan el logo «Pistas» (la «d» hecha de líneas) sobre #0B1930: `favicon.ico`, `favicon-48.png` y `favicon.svg` con 2 líneas; `icon-192.png` y `apple-touch-icon.png` con 3, igual que `dofra-logo.png`. Menos líneas en tamaños chicos para que no se empasten.
- No usar `dofra-logo.png` (la «d» blanca sobre transparente) como favicon: no se ve sobre fondo blanco, como en los resultados de Google.
