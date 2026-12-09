# Revisión OccurrenceTemporal_FR (Francisco Riaño) — 2026-12-09

**Estado:** NO ENVIADA. Se retiene hasta que Francisco mande el próximo avance significativo (dijo que escribe cuando lo tenga; sigue con las categorías de "adicionales"). Al recibirlo: revisar si estos puntos siguen vigentes y juntarlos con lo nuevo.

**Alcance:** `scripts/OccurrenceTemporal_FR.qmd` y `.html`, commits 26b047a (6-12, etapas 2–3) y 2119bc6 (8-12, etapa 4: taxonomía). Revisión solo lectura; los archivos `_FR` son suyos y no se editan. Copia local al día con 2119bc6 (solo difiere en CRLF).

## Puntos de fondo
1. **Fig. 1 (sección vieja "Temporal Coverage by Data Source") duplica la Fig. 3** con otro mapa de colores (Repositories morado oscuro vs azul; Herbaria azul vs verde). Quitar Fig. 1 y usar un solo mapa de colores para las fuentes en todo el documento.
2. **Literature no aparece en las figuras por año** pero sí en el UpSet (~2,600 especies): sus registros parecen no tener año usable. Decirlo explícitamente; desglosar por fuente los 262,883 registros sin año.
3. **Fig. 9 no muestra categorías epífitas:** el CSV de EpiList no trae `epiphyte_category` y el código cae en silencio a `hemi` (solo H / H?). Corregir título/leyenda o la fuente de datos, y avisar cuando haga ese cambio.
4. **Fig. 8 (coverage vs EpiList) sin denominadores:** añadir n de especies listadas por familia; revisar si los valores bajos (p. ej. Orchidaceae 33%) se deben a nombres que no coinciden. El punto al final de cada barra sobra.

## Por figura
- Figs. 2 y 4: eje desde ~1690, vacío hasta ~1830 → empezar en 1800 o anotar cuántos registros hay antes. Fig. 4 (~13.5 k especies) vs Fig. 5 (15,157): la diferencia son especies sin año; decirlo.
- Tabla 3: 0 discrepancias year/eventDate (probablemente `year` sale de `eventDate`) → una frase basta.
- Fig. 5 (rango): clara; el color repite la posición, así que el problema de daltonismo no afecta.
- Fig. 6 (UpSet): números sin separador de miles; decir cuántas especies quedan fuera por estar solo en "Other or missing".
- Fig. 7 (familia × país): escala de color no monótona (ver paleta); el 0 (azul pálido) se parece a conteos bajos.
- Erratas: "on in a different format" → "or in"; "ten years ."; "Epilist" → "EpiList".

## Ejes de años
Cumplen la regla (continuos, nunca categóricos; nada coloreado por año). Cortes desiguales: cada 20 años en Fig. 1, cada 100 en las demás. Si colorea por periodo/década: escala secuencial `#DDE6F3 → #7FA4C8 → #6A5A8F → #3F345B` (L* 91 → 66 → 42 → 25, monótona, segura con daltonismo).

## Paleta (#DDE6F3 #7FA4C8 #B59BC8 #D08AB6 #8FB79B #6A5A8F #3F345B)
Origen: lámina "Scientific Color Inspiration" basada en una portada de Nature (imagen compartida por MJCH). Simulación protan/deutan/tritan (Machado 2009), ΔE2000:
- `#7FA4C8`, `#B59BC8`, `#D08AB6` tienen casi la misma luminosidad (L* 66–68). Protanopía: azul/lavanda ΔE 0.5; deuteranopía 3.7–8.7. En la práctica la paleta distingue unos 4–5 colores. La propia lámina usa esos tonos como categorías (Compound A–E, Clusters): mismo problema.
- Fig. 3 se lee bien hoy (solo azul, verde, morado), pero Literature (rosa) y Other (lavanda) se confundirían con Repositories (azul).
- Fig. 7: la rampa va de `#7FA4C8` (L* 66) a `#B59BC8` (L* 68) → el tramo 1–~100 es solo cambio de tono. Usar la escala secuencial de arriba y blanco/gris claro para el 0.
- Fig. 9: `colorRampPalette` interpola colores para categorías → con >2 categorías salen tonos casi iguales; asignar a mano.
- **Combinación propuesta para las 5 fuentes** (ΔE ≥ 14 en todos los tipos de daltonismo): Repositories `#3F345B`, Researchers `#6A5A8F`, Herbaria `#8FB79B`, Literature `#D08AB6`, Other/missing `#DDE6F3` con borde gris. Evitar `#7FA4C8` y `#B59BC8` como categorías.
- Para "adicionales": escala secuencial para años y conteos; como mucho estos 5 colores para categorías.

## Para el reporte de fin de día (9-12)
- Revisión de OccurrenceTemporal_FR (etapas 2–4) hecha y guardada; **retenida hasta el próximo avance de FR**. 4 puntos de fondo: figura duplicada con colores distintos, Literature sin año, Fig. 9 usa `hemi` en vez de categorías, coverage sin n.
- Paleta: azul, lavanda y rosa no se distinguen con daltonismo; se propone una combinación de 5 colores y una escala secuencial.
- Nota técnica: un `git fetch --dry-run` dejó un lock; movido a `.git/stale-maintenance-lock-claude-20261209` (se puede borrar).
