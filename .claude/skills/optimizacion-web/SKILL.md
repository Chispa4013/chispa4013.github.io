---
name: optimizacion-web
description: Optimización de rendimiento y accesibilidad del portafolio estático (Core Web Vitals, peso de imágenes y vídeo, fuentes, carga diferida). El SEO no es prioridad porque la web se comparte desde el CV. Úsala al añadir medios, revisar velocidad, preparar el despliegue o auditar la página.
---

# Optimización web

Sitio estático en GitHub Pages: sin servidor propio, así que la optimización se hace en el propio HTML y en los activos.

## Medir primero

- Lighthouse / PageSpeed Insights en **móvil**. Optimizar la métrica que falla antes de tocar nada más; no perseguir un 100 perfecto, sino pasar los umbrales de Core Web Vitals (LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1).
- Recordar que `index.html` pesa ~112 KB y lo hace todo inline: no dividir sin motivo (una petición menos).

## Imágenes

1. La imagen principal (`Images/javier.jpg`) es el candidato a LCP: mantener `fetchpriority="high"`, nunca `loading="lazy"`.
2. Resto de imágenes: `loading="lazy" decoding="async"`.
3. Poner `width` y `height` (o `aspect-ratio` en CSS) para evitar saltos de layout (CLS).
4. Formato WebP/AVIF con respaldo JPG (`<picture>`), ancho máx. real de uso (retrato ≤ 700px de ancho; fotos de galería ≤ 1600px). Objetivo: < 150 KB por imagen de contenido.
5. Galería de aves: ya se sirve por Cloudinary con `f_auto,q_auto,c_fill`. Mantener esos parámetros.

## Vídeo y audio

- `Videos/*.mp4`: `preload="metadata"`, nunca autoplay con sonido; comprimir (H.264, ≤ 1280px, CRF 26–28). Subir los pesados a Cloudinary en lugar de al repo.
- Añadir `poster` para evitar un hueco hasta que cargue.

## Fuentes

- Solo Raleway, Rubik y Fraunces. Usar `display=swap` (ya en la URL de Google Fonts) y limitar los pesos (hoy: Raleway 600/700/800, Rubik 400/500, Fraunces 600/700; **no añadir más**).
- Mantener `preconnect` a `fonts.googleapis.com` y añadir `https://fonts.gstatic.com` con `crossorigin` si no está.
- Opción avanzada: autoalojar las fuentes (WOFF2, subset latino) para eliminar peticiones de terceros.

## CSS y JS

- Animaciones solo con `transform` y `opacity` (no animar `width/height/top/left`).
- Fondo animado: ya hay modo `lite` para móvil; no añadir coste en bucle sin pausarlo cuando la pestaña está oculta o con `prefers-reduced-motion`.
- Listeners de scroll → `IntersectionObserver` (como ya se hace). Sin librerías externas.
- `will-change` solo donde ya está; usarlo en exceso consume memoria.

## SEO: no es prioridad

Los reclutadores llegan desde el enlace del CV, no desde buscadores. **No invertir tiempo ni tokens en SEO** (canonical, JSON-LD, hreflang, sitemap, palabras clave).

Solo se mantiene lo mínimo, que ya existe:
- `<title>` y `meta description` correctos.
- Open Graph (`og:title`, `og:description`, `og:image`) únicamente si se quiere una vista previa bonita al compartir el enlace por mensajería o LinkedIn; es opcional.
- `lang` dinámico (ya se actualiza en `translateStatic`).

## Accesibilidad (también es rendimiento percibido)

- `alt` descriptivo en cada `<img>`; vacío (`alt=""`) en decorativas.
- Un `h1`, jerarquía de títulos sin saltos; landmarks `header`, `main`, `footer`, `nav` con `aria-label`.
- Navegación completa por teclado; foco visible; `prefers-reduced-motion` respetado.

## Checklist de entrega

- [ ] Ninguna imagen > 200 KB sin motivo
- [ ] LCP sin `lazy`; resto con `lazy`
- [ ] Sin CLS al cargar (dimensiones definidas)
- [ ] Lighthouse móvil: Rendimiento, Accesibilidad y Buenas prácticas ≥ 90 (SEO no cuenta)
- [ ] Sin errores en consola

## Fuentes

- MDN, Web Performance basics: https://developer.mozilla.org/en-US/docs/Learn/Performance/Web_Performance_Basics
- Core Web Vitals checklist: https://www.corewebvitals.io/core-web-vitals/ultimate-checklist
