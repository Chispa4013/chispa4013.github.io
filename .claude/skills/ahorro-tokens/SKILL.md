---
name: ahorro-tokens
description: Técnicas para trabajar en este repo gastando pocos tokens (leer por rangos, buscar con Grep, ediciones mínimas, gestión de contexto, subagentes, /clear y /compact). Úsala antes de cualquier tarea que implique leer o modificar index.html, que es grande y tiene líneas muy largas.
---

# Ahorro de tokens

`index.html` ocupa ~112 KB y varias líneas miden miles de caracteres (el diccionario `EN`, los SVG y el CSS de máscara). Leerlo entero cuesta decenas de miles de tokens.

## Reglas de lectura

1. **Buscar antes de leer**: `Grep` con patrón concreto (`id="aves"`, `var projects`, `.fav{`) y luego `Read` con `offset` y `limit` pequeños.
2. **Mapa de zonas** (aprox., verificar con Grep porque cambia):
   - CSS: líneas 19–331
   - HTML del cuerpo: 334–465 (secciones desde la 348)
   - JS: 467 en adelante; diccionario `EN` en la línea 468 (¡enorme!), proyectos ~504, galería ~520, fondo/escenas al final
3. **No leer la línea de `EN` entera.** Para comprobar si existe una clave: `Grep` con `-o` y `output_mode: content` sobre el texto exacto.
4. Usar `Grep -o` o `cut -c1-200` cuando solo se necesite el inicio de líneas largas.
5. No releer un archivo recién editado: `Edit` ya falla si no aplica.

## Reglas de edición

- `Edit` con `old_string` corto y único; nunca reescribir el archivo completo con `Write`.
- No reformatear, reindentar ni minificar: provoca diffs enormes.
- Agrupar cambios relacionados (HTML + su CSS + su traducción `EN`) en una misma tanda de ediciones.
- Una sola vez al final: verificar con `git diff --stat`, no con `git diff` completo.

## Gestión de contexto

- `CLAUDE.md` es de carga obligatoria en cada turno: mantenerlo < 200 líneas, solo lo que no se pueda deducir del código. Lo específico de un flujo va en una skill (se carga bajo demanda).
- `/clear` entre tareas no relacionadas; `/compact` con instrucciones de foco ("conserva decisiones y rutas") cuando la conversación sea larga.
- `/context` para ver qué ocupa espacio y `/usage` para el consumo.
- Delegar a un **subagente** las búsquedas amplias o salidas largas (comparar versiones, auditar todo el HTML) para que no entren en el contexto principal.
- Filtrar la salida de comandos (`| head`, `--stat`, `-o`) antes de que llegue al chat.
- Evitar bucles de corrección: leer bien el código y planificar antes de editar; cada corrección añade contexto.
- Pedir primero un plan breve para cambios grandes (nueva sección, rediseño) y aprobarlo antes de implementarlo.
- Para tareas sencillas (cambiar un texto, un enlace) basta un modelo pequeño; reservar el modelo grande para diseño o lógica compleja.

## Prompts eficientes

- Concretos: "en `#proyectos`, añade el proyecto X con estas etiquetas" mejor que "mejora la web".
- Indicar el archivo y la zona si se conoce; adjuntar solo el fragmento necesario, no el archivo.
- Pedir respuestas cortas: "solo el diff", "sin explicación" cuando no haga falta.

## Fuentes

- Guías de ahorro de tokens en Claude Code: https://composio.dev/blog/ways-to-cut-token-consumption-in-claude-code
- https://kdnuggets.com/7-practical-ways-to-reduce-claude-code-token-usage
- Firecrawl, eficiencia de tokens: https://www.firecrawl.dev/blog/claude-code-token-efficiency
