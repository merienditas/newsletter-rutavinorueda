# Ruta del Vino de Rueda · Newsletter autónoma

Proyecto del caso práctico: **una newsletter que se escribe sola los domingos**,
sobre vino y enoturismo de la Ruta del Vino de Rueda.

Esta carpeta es el **Testigo del entorno**: contiene toda la documentación del agente.

## El flujo, de principio a fin

```
01 · DESPIERTA      02 · INVESTIGA        03 · ORGANIZA          04 · REDACTA
   El Cron     →      La Skill        →      El MCP          →     El Borrador
domingo 18:00      busca noticias        vuelca a Google        newsletter en
(disparador)       de la semana          Sheets por categoría   tu tono (claude.md)
```

1. **Cron (disparador).** Cada domingo a las 18:00 la rutina se despierta sola.
2. **Skill de investigación.** Rastrea y sintetiza las noticias de la semana sobre
   Rueda, el verdejo, sus bodegas y el enoturismo. → `skills/investigacion-rueda/SKILL.md`
3. **MCP a Google Sheets.** Organiza los hallazgos por categorías en una hoja de
   cálculo. → `base-datos-google-sheets.md`
4. **Redacción.** El agente lee `claude.md` y redacta el borrador en tu tono, y lo
   deja programado para revisión. → `newsletter-borrador-2026-06-21.md`

## Los 4 "testigos" que pide el profesor

| Testigo | Qué enseñar | Archivo |
|---|---|---|
| **Del entorno** | Esta carpeta con toda la documentación | `README.md` + estructura |
| **Del cerebro** | El `claude.md` y la regla de <200 líneas | `claude.md` |
| **De orquestación MCP** | Conexión activa a Google Sheets + texto base de la skill | `base-datos-google-sheets.md`, `skills/investigacion-rueda/SKILL.md` |
| **Del resultado final** | Disparador (cron dominical) + borrador automático en tu ADN de marca | `newsletter-borrador-2026-06-21.md` |

> El ejercicio del Bloque 6 (pág. 43) pide diseñar la routine en 4 puntos —disparador,
> skills, apps MCP, entregable y dónde lo deja—. Esa respuesta está en `diseno-routine.md`.

### Los tres pilares del cerebro (pág. 19)

El `claude.md` cubre los tres pilares en un solo archivo (<200 líneas, regla pág. 20):

- **Perfil** → §1 "Quién soy cuando escribo" (anfitrión local de Rueda).
- **Estilo** → §2-§4 voz, reglas de estilo y vocabulario de la casa.
- **Memoria** → §5-§7 estructura fija, reglas innegociables y cómo usa la investigación.

### El minuto cero: git (pág. 9 y 14)

Antes de la demo, en tu CoWork local: `git init` dentro de esta carpeta para tener
el "salvavidas" desde el principio (checkpoints + historial reversible).

## Guion sugerido para la demo (5-7 min)

1. **(45 s) El entorno.** Abre esta carpeta: "aquí vive el agente, toda su documentación".
2. **(90 s) El cerebro.** Abre `claude.md`. Explica el tono (anfitrión local de Rueda)
   y muestra que cumple la regla de **menos de 200 líneas**.
3. **(120 s) La orquestación.** Enseña la conexión MCP a Google Sheets con las
   noticias clasificadas por categoría, y el texto base de la skill de investigación.
4. **(90 s) El resultado.** Di el disparador elegido (**cron domingos 18:00**) y
   abre el borrador de la newsletter: el resultado tangible, escrito en tu marca.
5. **(15 s) Cierre.** "Así configuré m