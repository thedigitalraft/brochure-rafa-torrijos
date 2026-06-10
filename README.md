# Brochure Interactivo — Rafa Torrijos

Flipbook HTML5 interactivo generado a partir de `BROCHURE - RAFA TORRIJOS.pdf`.
Sin suscripciones, sin marcas de agua, 100% tuyo. Pesa ~1.6 MB.

**🔴 En vivo:** https://thedigitalraft.github.io/brochure-rafa-torrijos/
**Repo:** https://github.com/thedigitalraft/brochure-rafa-torrijos
(cada `git push` a `main` republica automáticamente)

## Qué incluye

- **Intro animada**: typewriter "IA CON CRITERIO" + contadores de impacto animados.
- **Flipbook 3D**: pasa páginas con clic, flechas del teclado, o arrastrando el borde como un libro real (también en móvil con el dedo).
- **Hotspots clicables**:
  - Página 4: cada formato salta a su página de detalle.
  - Página 11: email, WhatsApp (con mensaje precargado), web y LinkedIn abren de verdad.
- **Quiz "¿Qué formato necesitas?"**: 3 preguntas → recomienda Keynote / Sesión Ejecutiva / MAESTRI.A. y ofrece CTA directo a WhatsApp con el resultado en el mensaje. Máquina de generar leads calificados.
- **Modo presentación** (▶): pasa las páginas solo, ideal para dejarlo corriendo en una pantalla.
- **Extras**: sonido de página (sintetizado, sin archivos), índice de miniaturas, pantalla completa, compartir enlace, deep-links (`#p=7` abre directo en la página 7), confetti al llegar al final.

## Cómo verlo

Doble clic en `index.html`. Funciona offline.

## Cómo publicarlo (gratis, 2 minutos)

1. Entra a **https://app.netlify.com/drop**
2. Arrastra la carpeta `BROCHURE-INTERACTIVO` completa.
3. Listo: te da una URL pública (puedes conectar tu dominio, p. ej. `brochure.rafatorrijos.ai`).

Alternativas: Vercel, GitHub Pages, Cloudflare Pages — cualquier hosting estático sirve.

## Cómo actualizarlo cuando cambie el PDF

Regenera las imágenes de las páginas (requiere Python + PyMuPDF):

```
python -c "import fitz,os; doc=fitz.open(r'..\BROCHURE - RAFA TORRIJOS.pdf'); [p.get_pixmap(matrix=fitz.Matrix(1500/p.rect.width,1500/p.rect.width)).save(f'pages/page-{i+1:02d}.jpg', jpg_quality=82) for i,p in enumerate(doc)]"
```

Si cambia el número de páginas, ajusta `const N = 11` en `index.html`.
Los hotspots se definen en el objeto `HOTSPOTS` (coordenadas en % de la página).

## Trucos

- `F` = pantalla completa · `←/→` = navegar · `Home/End` = portada/final
- Para compartir una página concreta: añade `#p=NÚMERO` a la URL.
