# Portafolio de Javier Senabre Urrea

Portafolio personal estático, publicado en GitHub Pages (`chispa4013.github.io`). Un único `index.html` (HTML + CSS + JS inline, sin build ni dependencias). Bilingüe ES/EN. Asistido por IA.

## Comandos

- Previsualizar: `python -m http.server 8000` en la raíz y abrir `http://localhost:8000`. (Abrir con `file://` rompe algunas funciones.)
- No hay build, tests ni linter. Desplegar = `git push` a `main`.

## Estructura

```
index.html            # TODO el sitio: <style> (l.19-331), body, <script> (l.467+)
Images/               # javier.jpg, estornino.jpg, arbolado.jpg, jornada-campo.jpg, telescopio.jpg
Videos/               # phylloscopus_collybita.mp4
docs/                 # CV ES/EN (PDF), TFG y TFM (PDF)
.claude/skills/       # skills del proyecto (estética, optimización, ahorro de tokens, programación)
```

## Arquitectura de index.html

- **Secciones** (`<section id>`): `inicio`, `proyectos`, `trayectoria`, `skills`, `idiomas`, `aves`; más `<footer class="lic">` (licencias + aviso de IA). La navegación (`nav` y `.dots`) apunta a esos ids: si añades o renombras una sección, actualiza ambas.
- **Proyectos**: array JS `projects=[{t,m,img,tags,d,l,doc,vid}]`; `render()` genera tarjetas y chips de filtro. Las miniaturas son SVG generados en JS (`spec`, `scatter`, `chat`, `vr`).
- **i18n**: el HTML está en español. El diccionario `EN` (un objeto enorme en la primera línea del `<script>`) mapea **texto ES exacto → EN**. `translateStatic()` recorre nodos de texto y atributos (`aria-label`, `alt`, `data-l`, `data-m`, `title`) y los sustituye si coinciden con una clave de `EN`. Idioma en `localStorage("lang")` o `?lang=es|en`.
- **Galería de aves**: se carga desde Cloudinary (`CLOUD`, `TAG`) por lista JSON pública, sin API key.
- **Fondo animado**: canvas + escenas SVG procedurales (bosque, otoño, encinar, lago, claro, montaña) en el último IIFE; respeta `prefers-reduced-motion`.
- **Asistente estornino** (`#asst`): mascota con burbuja de ayuda; sus frases también están en `EN`.
- **Tema**: variables CSS en `:root` + `[data-theme="dark"]` + `prefers-color-scheme`. Botón `#theme` alterna.
- **Dock** flotante: correo y GitHub con botón de copiar.

## Reglas del proyecto (obligatorias)

1. **Todo texto visible nuevo en español debe tener su entrada en `EN`** con la cadena exacta (mismos espacios internos, tildes y puntuación). Si no, en inglés aparece en español.
2. **Sin dependencias ni build.** Nada de frameworks, npm o librerías JS. Solo se permiten tipografías de Google Fonts ya presentes (Raleway, Rubik, Fraunces).
3. **Tema claro y oscuro**: usar siempre variables CSS (`var(--brand)`, `--surface`, `--ink`, `--mute`, `--line`, `--soft`); nunca colores fijos para texto o fondos de UI.
4. **Accesibilidad**: `alt` en imágenes, `aria-label` en botones de icono, foco visible, contraste AA, respetar `prefers-reduced-motion`.
5. **Móvil primero**: comprobar a 360 px de ancho; los ajustes móviles están en `@media (max-width:760px)`.
6. **Estilo de código existente**: JS ES5 (`var`, `function`), CSS minificado por línea. Mantenerlo; no reformatear el archivo entero (genera diffs enormes y gasta tokens).
7. **Licencias**: contenido CC BY-NC-ND 4.0, código MIT (texto en el footer). No cambiarlas sin que lo pida el autor.
8. **Aviso de IA**: el footer indica que la página se creó con asistencia de IA (`.ai-note`). No eliminarlo; si cambia, actualizar también su traducción en `EN`.

## Privacidad (importante, el repo es público)

- **No publicar teléfono** (se eliminó a propósito para evitar spam; hay un commit sobre ello). Ni dirección, DNI ni datos no presentes ya en la web.
- Nunca commitear secretos, `.env` ni tokens. Cloudinary se usa solo con el nombre de cloud público.
- No enviar datos personales a servicios externos desde herramientas de IA.

## Contenido y tono

- Perfil: ingeniero informático (UCLM: Grado 2020–2024, Máster MUII 2024–2026, especialidad Big Data), IA, datos y desarrollo.
- Proyectos: TFM clustering en balonmano (EHF, K-Means/Ward/DBSCAN, SHAP); TFG clasificación de aves por canto (CNN, VGG19, espectrogramas mel); generación de cantos con difusión (en curso); chatbot Panadero SL (n8n, API REST); videojuego VR en C# (Cerebroom).
- Afición: observación y grabación de aves; ave favorita: estornino negro.
- Tono: cercano, profesional, frases cortas, sin exageraciones. No inventar experiencia, cifras ni títulos. Inglés: nivel B1 (objetivo C1), reflejarlo tal cual.
- Cualquier cambio de CV o datos debe mantenerse coherente con `docs/CV_Javier_Senabre_*.pdf`.

## Skills del proyecto (`.claude/skills/`)

| Skill | Cuándo usarla |
|---|---|
| `estetica-portafolio` | Cambios visuales, colores, tipografía, layout, animaciones, modo oscuro |
| `optimizacion-web` | Rendimiento, peso de imágenes/vídeo, Core Web Vitals, SEO, accesibilidad |
| `ahorro-tokens` | Antes de tareas grandes: cómo leer/editar `index.html` (112 KB) sin gastar contexto |
| `programacion-portafolio` | Añadir proyectos, secciones, traducciones, funciones JS/CSS |

## Flujo de trabajo recomendado

1. Localizar con `Grep` la zona exacta; leer solo ese rango (`Read` con `offset`/`limit`). `index.html` tiene líneas de miles de caracteres: nunca lo leas entero.
2. Editar con `Edit` (cambios mínimos). Evitar reescribir el archivo.
3. Verificar en navegador (claro/oscuro, ES/EN, móvil).
4. Commits en español, descriptivos y cortos, como el historial existente.
