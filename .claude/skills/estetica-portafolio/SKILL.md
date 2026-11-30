---
name: estetica-portafolio
description: Guía de diseño visual del portafolio (paleta verde, tipografías, modo claro/oscuro, animaciones, accesibilidad visual). Úsala al cambiar colores, tipografía, espaciados, layout, tarjetas, animaciones o el aspecto en móvil.
---

# Estética del portafolio

Identidad: naturaleza, aves y bosque; sobrio y profesional con toques cálidos. Prioriza legibilidad sobre decoración.

## Sistema de diseño existente (reutilizar, no reinventar)

- **Color**: variables en `:root` (`--bg --surface --ink --mute --line --brand --soft --sh`). Marca verde `#2f6b4f` (claro) / `#7fc29b` (oscuro). Colores de escena: `--water --crop --rock --dry --earth --autumn`.
- **Tipografía**: títulos Fraunces (serif) en `h1,h2`; subtítulos y UI Raleway; cuerpo Rubik 16px/1.6. No añadir más familias.
- **Forma**: radios 10–22px, sombra `var(--sh)`, bordes `1px solid var(--line)`. Tarjetas `.card/.skc/.proj`, chips `.chip`, píldoras `.pills span`.
- **Layout**: `.wrap` máx. 1000px; cada sección ocupa `min-height:100svh` con scroll-snap en escritorio.
- **Movimiento**: transiciones cortas (.15–.3s) y revelado `.rev`. Toda animación nueva debe quedar anulada en `@media (prefers-reduced-motion:reduce)`.

## Reglas

1. **Siempre variables CSS**; prohibido `#fff`/`#000` fijos en texto o fondos de UI (solo sobre imágenes/gradientes oscuros ya existentes).
2. **Probar claro y oscuro** al tocar cualquier color. Si añades un color nuevo, define su par en los tres lugares: `:root`, `@media (prefers-color-scheme:dark)` y `:root[data-theme="dark"]`.
3. **Contraste AA**: texto normal ≥ 4.5:1, texto grande y componentes de UI (bordes de botones, iconos, foco) ≥ 3:1. `--mute` sobre `--bg` es el par más justo: no aclararlo.
4. **Foco visible** siempre (`:focus-visible` ya definido); la cabecera sticky no debe tapar el elemento enfocado (WCAG 2.2, 2.4.11).
5. **Jerarquía**: un solo `h1`; `h2` por sección; máx. 2 pesos tipográficos por bloque; líneas de texto ≤ 62–72ch.
6. **Espaciado en escala** de 4/8px (8, 12, 16, 20, 24, 32, 48, 64); no valores arbitrarios.
7. **Menos es más**: evitar más de un elemento animado llamativo por pantalla (ya existen fondo, rayos, asistente y `.hook`).
8. **Móvil**: objetivos táctiles ≥ 44px, sin scroll horizontal, revisar a 360px y en apaisado bajo (`max-height:480px`).
9. **Imágenes**: mantener proporciones (retrato 4/5, tarjetas 4/3 o 16/10), `object-fit:cover`, esquinas redondeadas coherentes.

## Antes de dar por terminado

- [ ] Se ve bien en claro y oscuro
- [ ] Se ve bien a 360px y a 1280px
- [ ] Contraste y foco comprobados
- [ ] Animaciones respetan reduced-motion
- [ ] No se rompió ningún texto traducido (ver `programacion-portafolio`)

## Fuentes

- WCAG 2.2 (W3C): https://www.w3.org/WAI/standards-guidelines/wcag/new-in-22/
- WebAIM, WCAG 2.2: https://webaim.org/standards/wcag/wcag22
