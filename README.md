# Landing personal — Mariana Bolio Zamora

Sitio de una sola página (`index.html`), sin frameworks ni build step. Listo para publicarse en GitHub Pages tal cual.

## Archivos

- `index.html` — la landing completa (HTML + CSS + JS embebidos), enfocada en Project Manager + Operations Manager.
- `Mariana-Bolio-CV-ES.pdf` / `Mariana-Bolio-CV-EN.pdf` — CV ATS-safe (una columna, sin tablas) en español e inglés. El botón de descarga de la landing cambia automáticamente según el idioma seleccionado.
- `Mariana-Bolio-CV-ES.docx` / `Mariana-Bolio-CV-EN.docx` — versiones editables en Word de los mismos CVs.
- `og-image.png` — imagen de vista previa para LinkedIn/WhatsApp/redes al compartir el link.
- `favicon-32x32.png`, `apple-touch-icon.png`, `icon-512.png` — íconos del sitio.
- `robots.txt`, `sitemap.xml` — indexación en buscadores.
- `README.md` — este archivo.

**Importante:** en `index.html` hay varias URLs de ejemplo (`https://marianabolio.github.io/`) en las etiquetas `canonical`, `og:url`, `og:image`, `twitter:image` y en el JSON-LD, además de la URL del `Sitemap` en `robots.txt`. Reemplázalas por tu URL real una vez publiques el sitio (búscalas con Ctrl+F por `marianabolio.github.io`).

## Publicar en GitHub Pages (5 minutos)

1. Crea un repositorio nuevo en GitHub, por ejemplo `marianabolio.github.io` (si usas exactamente `tu-usuario.github.io` como nombre, la web queda en la raíz de ese dominio sin subcarpeta) o cualquier otro nombre como `portfolio`.
2. Sube estos archivos a la raíz del repositorio (`index.html` y `Mariana-Bolio-CV.pdf` deben quedar en el nivel superior, no dentro de una subcarpeta):
   ```bash
   git init
   git add index.html Mariana-Bolio-CV-ES.pdf Mariana-Bolio-CV-EN.pdf og-image.png favicon-32x32.png apple-touch-icon.png icon-512.png robots.txt sitemap.xml README.md
   # los .docx son opcionales para el repo público; súbelos solo si quieres que sean descargables también
   git commit -m "Landing personal"
   git branch -M main
   git remote add origin https://github.com/TU-USUARIO/TU-REPO.git
   git push -u origin main
   ```
3. En GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)`** → Save.
4. Espera 1–2 minutos. Tu sitio quedará publicado en:
   - `https://TU-USUARIO.github.io/TU-REPO/` (repo normal), o
   - `https://TU-USUARIO.github.io/` (si el repo se llama exactamente `TU-USUARIO.github.io`).

## Dominio propio (opcional)

Si compras un dominio (ej. `marianabolio.com`):

1. Crea un archivo `CNAME` en la raíz del repo con una sola línea: `marianabolio.com`.
2. En tu proveedor de dominio, añade un registro `A` apuntando a las IPs de GitHub Pages (`185.199.108.153`, `.109.153`, `.110.153`, `.111.153`) o un `CNAME` a `TU-USUARIO.github.io` si usas un subdominio (`www`).
3. En **Settings → Pages**, escribe tu dominio en el campo "Custom domain" y activa "Enforce HTTPS".

## Editar contenido

- Todo el texto en español vive directamente en el HTML dentro de cada sección (`<section>`).
- Las traducciones al inglés están en el objeto `translations.en` al final del archivo — si cambias un texto en español, actualiza también su clave correspondiente ahí.
- Las 3 métricas destacadas (600 apartamentos, 150–250 interacciones diarias, equipo de 10 personas) están en la sección `<section class="metrics">`.
- El color de acento se controla con la variable `--accent` en `:root` dentro del `<style>`.

## Notas

- No requiere build, npm ni dependencias — es HTML/CSS/JS puro más Google Fonts (Sora + Inter) por CDN.
- Funciona sin conexión salvo por la carga de las fuentes web.
