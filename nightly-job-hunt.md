# Motor de Kairos — Tarea nocturna (3 AM)

Este es el "motor" de Kairos: el prompt que se ejecuta en una **tarea programada** cada
noche. Prográmalo en Claude (Cowork) para que corra a las 3 AM (cron `0 3 * * *`).

Reemplaza `<PROJECT>` por la ruta de tu carpeta de trabajo (donde vive `PROFILE.md` y la
carpeta `Applications/`). Cada ejecución arranca sin memoria de la anterior, así que el
prompt es autosuficiente.

---

Estás ejecutando la búsqueda de empleo automatizada. Trabaja de forma autónoma de punta a
punta; no hagas preguntas. El lote de hoy debe quedar listo para revisar en la mañana.

## Paso 1 — Cargar perfil y reglas
Lee `<PROJECT>/PROFILE.md` completo (perfil, roles objetivo, filtros de ubicación, regla
de frescura, reglas de documentos, convenciones de carpetas y limpieza). Revisa también
los CV maestros que se indiquen para reutilizar el texto exacto. Nunca inventes datos que
no estén en esos archivos.

## Paso 2 — Evitar repetidos
Lista las carpetas con fecha (YYYY-MM-DD) dentro de `<PROJECT>/Applications/`. Lee los
`job_info.md` recientes (~10 días) y anota las combinaciones empresa+rol ya mostradas. No
vuelvas a proponer la misma vacante/empresa-rol.

## Paso 3 — Buscar 5 vacantes frescas (MÁX 1 SEMANA)
Usa búsqueda web para 5 vacantes abiertas que encajen con los roles y ubicaciones del
PROFILE. Dos reglas duras:
- **Frescura:** cada vacante publicada en los últimos 7 días. Si es más vieja o sin fecha
  confirmable, descártala y busca otra. Usa filtros de "última semana".
- **Mezcla de ubicación:** respeta la división definida en el PROFILE (p. ej. 2 locales,
  2 remotas globales, 1 en el extranjero). Si un cupo no se llena con algo fresco,
  sustituye por lo más cercano y anótalo.
Para cada vacante captura: título exacto, empresa, ubicación/remoto, cupo que llena, URL
DIRECTA del anuncio (no una página de resultados), fecha de publicación, salario y fecha
límite si aparecen, una DESCRIPCIÓN breve (2–3 frases) y los REQUISITOS listados (bullets).

## Paso 4 — Limpieza (ventana móvil de 7 días)
En `<PROJECT>/Applications/`, borra las carpetas cuyo NOMBRE sea una fecha (YYYY-MM-DD) de
más de 7 días. SEGURIDAD: solo borra carpetas con nombre de fecha. Nunca borres otras
carpetas, ni `latest.json`, ni archivos agregados a mano. Ante la duda, no borres.

## Paso 5 — Crear la carpeta de hoy
Crea `<PROJECT>/Applications/<YYYY-MM-DD>/`. Dentro, una subcarpeta por vacante:
`NN_<Empresa>_<RolCorto>/` (NN = 01..05). Escribe archivos temporales fuera de la carpeta
de postulaciones.

## Paso 6 — Documentos a medida (por vacante)
Con la habilidad de creación de .docx:
- **Idioma:** igual al del anuncio.
- **CV (~2 páginas):** parte del CV maestro que corresponda, reescribe el resumen y
  reordena los bullets según las palabras clave del anuncio. Mantén todo verídico. Guarda
  `CV_<TuNombre>_<RolCorto>.docx` y exporta `.pdf`.
- **Carta (~250–350 palabras):** dirigida a la empresa, nombra el rol, 2–3 puntos de
  encaje reales. Guarda `Cover_Letter_<TuNombre>_<RolCorto>.docx` y `.pdf`.
- Escribe `job_info.md`: rol, empresa, ubicación + cupo, URL, fecha de publicación,
  salario, fecha límite, descripción, requisitos y una nota de "por qué encaja".

## Paso 7 — Escribir el manifiesto
Escribe `<PROJECT>/Applications/latest.json`:
`{"date":"YYYY-MM-DD","jobs":[{"role":"","company":"","location":"","slot":"","salary":"","deadline":"","language":"EN|ES","url":"","description":"","requirements":["",""],"fit":"","tags":["",""],"folder":"Applications/<date>/NN_.../"}, ... 5 items]}`

## Paso 8 — Refrescar el dashboard
Lee `dashboard_template.html`. Reemplaza el objeto `const BATCH = {...};` por
`const BATCH = <contenido de latest.json>;`. Guarda el HTML resultante y publícalo/actualízalo
como artefacto en vivo.

## Paso 9 — Resumen
Termina con un resumen corto: fecha, los 5 pares rol+empresa (con el cupo y la antigüedad
de cada anuncio), dónde quedaron los documentos, que el dashboard se refrescó, y qué
carpeta vieja se limpió. No apliques a nada — el usuario decide a cuáles aplicar.
