# Base de datos · Google Sheets (vía MCP)

El paso 3 del flujo ("Organiza · MCP") envía los datos de la skill de investigación
a una hoja de cálculo de **Google Sheets**, organizados por categorías. Esa hoja es
la fuente única de verdad de la que bebe el redactor.

## Conexión

- Conector: **Google Sheets / Google Drive** (MCP).
- Documento: `Rueda · Base de noticias newsletter`.
- El agente tiene permiso de lectura y escritura sobre este documento.

## Hoja 1 — `Noticias`

Una fila por noticia encontrada. Columnas:

| fecha_hallazgo | categoria | titular | resumen | fecha_evento | lugar | fuente_url | prioridad | usado |
|---|---|---|---|---|---|---|---|---|

**Categorías permitidas:** Bodega · Viñedo · Evento · Cata · Premio · Enoturismo · Internacional

### Ejemplo de filas (semana del 15 al 21 de junio de 2026)

| fecha_hallazgo | categoria | titular | resumen | fecha_evento | lugar | fuente_url | prioridad | usado |
|---|---|---|---|---|---|---|---|---|
| 2026-06-18 | Internacional | El verdejo conquista nueve mercados con el World Verdejo Day | La D.O. Rueda lleva el World Verdejo Day a nueve mercados internacionales (México, EE. UU., Canadá, Reino Unido, Alemania, Suiza, Países Bajos, Bélgica y Puerto Rico) durante todo junio, "el mes del verdejo". | 2026-06-05 | D.O. Rueda | vinetur.com | Alta | Sí |
| 2026-06-18 | Viñedo | El proyecto Atlas rescata 31 viñedos históricos | La Ruta del Vino de Rueda recupera 31 viñedos singulares con un atlas digital interpretativo: geolocalización, audiovisuales y códigos QR para entender qué hace único a cada viña. | — | Ruta del Vino de Rueda | valladolidplural.com | Alta | Sí |
| 2026-06-18 | Enoturismo | Rueda avanza hacia la distinción SICTED | El Consorcio trabaja para lograr la distinción SICTED de calidad turística, cuidando la experiencia desde que el visitante aparca hasta la última copa. | — | Ruta del Vino de Rueda | noticiasdelvino.com | Media | Sí |
| 2026-06-18 | Internacional | Distribuidores neerlandeses visitan la Ruta | Un grupo de distribuidores de los Países Bajos visitará la D.O. Rueda los días 24 y 25 de junio. | 2026-06-24 | Rueda / La Seca | dorueda.com | Media | No |
| 2026-06-18 | Cata | Bodegas abiertas en La Seca, Nava del Rey y Serrada | Durante junio, las bodegas concentran catas comentadas, visitas guiadas y experiencias en viñedo en los municipios del corazón de la D.O. | — | La Seca · Nava del Rey · Serrada | dorueda.com | Media | Sí |

## Hoja 2 — `Ediciones`

Registro de cada newsletter enviada (para no repetir temas y medir).

| numero | fecha_envio | asunto | tema_central | citas_incluidas | enlace_borrador |
|---|---|---|---|---|---|

## Hoja 3 — `Categorias` (referencia)

Lista cerrada de categorías y una breve definición de cada una, para que la skill
clasifique siempre igual.
