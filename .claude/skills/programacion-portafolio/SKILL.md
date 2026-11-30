---
name: programacion-portafolio
description: Convenciones de código y recetas para modificar index.html (añadir proyectos, secciones, habilidades, traducciones ES/EN, imágenes, enlaces y funciones JS/CSS). Úsala siempre que haya que editar el HTML, CSS o JS del portafolio.
---

# Programación del portafolio

HTML + CSS + JS inline en `index.html`, JS ES5 sin dependencias. Mantener ese estilo.

## Principios

- **Mínimo cambio**: tocar solo lo necesario; no refactorizar ni reformatear el resto.
- **Sin build, sin npm, sin frameworks.** Compatible con navegadores actuales sin transpilar.
- **Seguro**: asignar texto con `textContent`; usar `innerHTML` solo con cadenas propias (SVG generados). Enlaces externos con `target="_blank" rel="noopener"`.
- **Tolerante a fallos**: `localStorage` siempre en `try/catch` (ya se hace).
- **Semántico**: `section`, `article`, `nav`, `button` para acciones, `a` para navegar.

## Recetas

### Traducción (obligatoria con cualquier texto nuevo)
1. Escribir el texto en español en el HTML/JS.
2. Añadir `"Texto ES exacto":"English text"` al objeto `EN` (primera línea del `<script>`). La clave debe coincidir carácter por carácter con el nodo de texto recortado.
3. En JS dinámico usar `tl("Texto ES")`; en HTML estático basta la entrada en `EN` (se traduce solo).
4. Comprobar con `?lang=en`.

### Añadir un proyecto
Añadir un objeto a `projects` (array en el script): `{t:"Título",m:"Contexto",img:scatter|chat|vr|function(){return spec(N,bool)},tags:["Python",...],d:"Descripción",l:"url GitHub",doc:"docs/archivo.pdf",vid:"Videos/x.mp4"}`. Las etiquetas de `tags` generan los chips automáticamente. Traducir `t`, `m`, `d` y las etiquetas nuevas. Dejar `l:""` si aún no hay repositorio.

### Añadir una habilidad
Añadir `<span>` dentro de la `.pills` de la tarjeta `.skc` adecuada (o crear tarjeta copiando una existente con su icono SVG). Traducir si no es un nombre propio.

### Añadir una sección
1. `<section id="nueva"><div class="wrap"><h2>…</h2>…</div></section>` dentro de `<main>`.
2. Enlace en `nav` (`<a class="h" href="#nueva">`) y punto en `.dots` (`data-l` + `aria-label`).
3. Traducir título, subtítulo y etiquetas. El script ya aplica `rev` y el scrollspy a todas las `main section`.
4. Las secciones pares reciben fondo alterno automáticamente (`:nth-of-type(even)`).

### Añadir una imagen
Colocar en `Images/` (optimizada, ver `optimizacion-web`), usar `alt` descriptivo (traducido), `loading="lazy" decoding="async"` salvo la LCP.

### Fotos y vídeos de aves
No van al repo: se suben a Cloudinary con la etiqueta `portafolio-aves`; la galería los lista sola. Leyenda opcional con el contexto `caption`.

## Antes de terminar

- [ ] Sin errores en consola (F12)
- [ ] Probado `?lang=es` y `?lang=en`
- [ ] Probado tema claro y oscuro
- [ ] Probado en ancho móvil (360px)
- [ ] Navegación por teclado y foco correctos
- [ ] Sin teléfono, secretos ni datos personales nuevos
- [ ] Mensaje de commit en español, corto y descriptivo

## Fuentes

- Formato de skills (Agent Skills): https://agentskills.io/specification
- MDN, desarrollo web: https://developer.mozilla.org/
