---
name: investigacion-rueda
description: >
  Rastrea y sintetiza las noticias de la semana sobre la Ruta del Vino de Rueda,
  la D.O. Rueda, el verdejo, sus bodegas, viñedos, eventos y enoturismo. Clasifica
  cada hallazgo por categoría y lo prepara para volcarlo a la base de datos de
  Google Sheets que alimenta la newsletter dominical. Úsala cada domingo antes de
  redactar la newsletter, o cuando se pidan "las noticias de la semana de Rueda".
---

# Skill de investigación · Ruta del Vino de Rueda

## Objetivo

Reunir, verificar y clasificar las noticias de **los últimos 7 días** relevantes
para la newsletter de la Ruta del Vino de Rueda, y dejarlas listas en la base de
datos (Google Sheets) para que el agente redactor las convierta en newsletter.

## Cuándo se ejecuta

Disparada por el cron dominical (domingo 18:00) justo antes del paso de redacción.
También puede lanzarse a mano para preparar un número.

## Paso 1 — Buscar

Lanza búsquedas web acotadas a la última semana sobre estos frentes:

- "Ruta del Vino de Rueda" + (enoturismo OR visitas OR experiencia OR novedad)
- "D.O. Rueda" + (bodega OR premio OR añada OR verdejo OR vendimia)
- "verdejo" + (evento OR cata OR feria OR cita) + Valladolid / Castilla y León
- Municipios clave: Rueda, La Seca, Nava del Rey, Serrada, Medina del Campo, Tordesillas
- Agenda: ferias, catas, conciertos entre viñas, World Verdejo Day, vendimia

Fuentes prioritarias y fiables: rutadelvinoderueda.com, dorueda.com,
noticiasdelvino.com, vinetur.com, prensa de Valladolid/Castilla y León,
y las webs oficiales de las bodegas de la D.O.

## Paso 2 — Filtrar y verificar

Para cada noticia candidata:

- Descarta lo que tenga más de 7 días salvo que sea una cita futura aún vigente.
- Verifica fecha, lugar y nombre de bodega en la **fuente original**. Si un dato no
  se puede confirmar, NO se incluye.
- Prioriza: (1) lo que ocurre la semana que viene, (2) novedades de enoturismo
  con gancho para el visitante, (3) reconocimientos y premios, (4) contexto general.
- Evita meras notas comerciales o publirreportajes sin valor para el visitante.

## Paso 3 — Clasificar por categoría

Asigna a cada hallazgo **una** categoría:

`Bodega` · `Viñedo` · `Evento` · `Cata` · `Premio` · `Enoturismo` · `Internacional`

## Paso 4 — Volcar a Google Sheets (vía MCP)

Escribe cada hallazgo como una fila en la hoja `Noticias`, con estas columnas:

| Columna | Contenido |
|---|---|
| fecha_hallazgo | Fecha en que se encuentra (YYYY-MM-DD) |
| categoria | Una de las 7 categorías |
| titular | Titular corto y claro |
| resumen | 2-3 frases con lo esencial, ya en tono de la casa |
| fecha_evento | Si aplica, cuándo ocurre (YYYY-MM-DD) o "—" |
| lugar | Municipio / bodega |
| fuente_url | Enlace a la fuente verificada |
| prioridad | Alta / Media / Baja para el redactor |
| usado | Sí/No — lo marca el redactor al publicarlo |

## Paso 5 — Entregar al redactor

Devuelve un resumen breve: cuántas noticias por categoría y cuál propones como
**tema central** de la semana (la de mayor prioridad/actualidad). El redactor toma
de aquí el bloque principal y las citas de "Para tu agenda".

## Reglas

- Nunca inventes ni completes datos que falten: mejor una fila menos que un error.
- Cita siempre la fuente.
- Si una semana hay poco material, dilo: es preferible una newsletter corta y
  honesta que rellenar con paja.
