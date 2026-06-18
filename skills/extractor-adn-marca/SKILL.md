---
name: extractor-adn-marca
description: >
  Dada la URL de una bodega, ruta del vino o marca de enoturismo, extrae y
  documenta su ADN de marca: posicionamiento, voz y tono, vocabulario propio,
  valores, arquitectura de experiencias y señales visuales. Devuelve una ficha
  estructurada lista para usar como guía de redacción, referencia competitiva o
  inspiración. Úsala cuando se pida "analiza el ADN de marca de [URL]",
  "saca el tono de esta web" o "estudia cómo comunica esta bodega". Incluye un
  ejemplo trabajado con Pago de Carraovejas.
---

# Skill · Extractor de ADN de marca (enoturismo)

## Objetivo

Convertir cualquier web de bodega o ruta del vino en una **ficha de ADN de marca**
reutilizable: una radiografía de cómo se posiciona, cómo suena y con qué palabras
habla, para poder redactar en su estilo, compararla o inspirarse en ella sin
copiarla.

## Cuándo se ejecuta

A demanda, cada vez que se entrega una URL (o varias) y se pide entender o
documentar su marca. No requiere base de datos ni cron.

## Paso 1 — Capturar la fuente

1. Descarga el contenido de la URL (web_fetch). Si la página es client-rendered y
   vuelve vacía o como cáscara, reintenta con las herramientas de navegador
   (Chrome MCP) para ver el texto ya renderizado.
2. Recoge también, si existen y aportan: páginas de "Historia", "Equipo",
   "Filosofía", "Sostenibilidad", el pie de página y los textos de las
   experiencias. El ADN se ve mejor en varios textos que en uno solo.
3. No inventes: trabaja solo con lo que la web dice de verdad. Si un eje no se
   puede sostener con el texto, se marca como "no observado".

## Paso 2 — Analizar los 6 ejes del ADN

Para cada eje, **cita evidencia textual** de la web (palabras o frases literales).

1. **Posicionamiento y promesa.** ¿Qué vende y a quién? ¿Lujo, cercanía,
   autenticidad, vanguardia, familiar? ¿Cuál es la promesa central al visitante?
2. **Voz y tono.** ¿Trata de tú o de usted? ¿Habla en "nosotros"? Registro
   (cálido, solemne, técnico, aspiracional), longitud de frase, uso de
   exclamaciones y emojis, grado de apelación a los sentidos.
3. **Vocabulario de la casa.** Lista las palabras y expresiones recurrentes y
   propias de la marca, y las que evita. Anota los términos "bandera" que se
   repiten como sello.
4. **Valores y pruebas.** Qué principios reivindica (sostenibilidad, territorio,
   innovación, gastronomía, familia, consumo responsable) y con qué pruebas los
   respalda (sellos, certificaciones, premios, datos).
5. **Arquitectura de experiencias / producto.** Cómo nombra y ordena su oferta,
   rango de precios, jerarquía (de la entrada al producto estrella), condiciones
   y llamadas a la acción.
6. **Señales visuales y de formato.** Lo deducible del texto y los metadatos:
   paleta y estética (claro/oscuro), tipo de imágenes, idiomas, estructura de la
   página, presencia en redes.

## Paso 3 — Sintetizar la regla de oro

En una sola frase, captura el alma de la marca: *"Si dudas entre X e Y, esta marca
elige siempre Z"*. Es el atajo que resume su tono mejor que ninguna lista.

## Paso 4 — Entregar la ficha

Devuelve la ficha en este formato (Markdown), lista para guardar:

```
# ADN de marca · [Nombre]
Fuente: [URL] · Fecha de análisis: [YYYY-MM-DD]

## En una frase
[Regla de oro del tono]

## Posicionamiento y promesa
[2-3 frases + evidencia]

## Voz y tono
[Rasgos + evidencia]

## Vocabulario
- Palabras propias: ...
- Palabras que evita: ...
- Términos bandera: ...

## Valores y pruebas
[Valores + sellos/premios que los respaldan]

## Arquitectura de experiencias
[Oferta, jerarquía, precios, CTA]

## Señales visuales y de formato
[Estética, idiomas, redes, estructura]

## Qué tomar prestado / qué evitar
[Recomendación accionable para quien encarga el análisis]
```

## Reglas

- Cita siempre evidencia literal de la web; nada de impresiones sin respaldo.
- Distingue lo observado de lo inferido. Lo que no se sostiene en el texto, fuera.
- Si el encargo es para inspirar otra marca, cierra con "qué tomar prestado y qué
  evitar" para no clonar la voz ajena.
- Respeta la propiedad intelectual: el resultado es un análisis, no un copia-pega
  de sus textos.

---

## Ejemplo trabajado · Pago de Carraovejas

> Fuente: https://www.pagodecarraovejas.com/enoturismo/ · Análisis: 2026-06-18

**En una frase.** Si duda entre vender una visita o regalar una experiencia
memorable, Pago de Carraovejas elige siempre lo segundo: la excelencia inmersiva
por encima del simple recorrido ("Nuestro objetivo no es sólo dar a conocer
nuestra finca… sino que… disfruten de una experiencia inmersiva").

**Posicionamiento y promesa.** Enoturismo premium de alta gama en la Ribera del
Duero (Peñafiel). Promete "experiencias singulares que son inolvidables",
elaboradas con "una atención exquisita a cada detalle". No vende plazas: vende
identidad, terruño y alta cocina unidos.

**Voz y tono.** Habla en primera persona del plural ("nuestra finca", "nuestros
vinos") y de tú al visitante, pero con registro **solemne y aspiracional**, no
campechano. Frases cuidadas, vocabulario refinado, cero emojis, sin exclamaciones
de marketing. Apela a lo sensorial desde la elegancia, no desde la euforia.

**Vocabulario.** Palabras bandera: **Alma** (paraguas de todos sus proyectos),
**singular**, **emblemático**, **terruño/terruños**, **esencia**, **identidad**,
"historia y vanguardia", "experiencia inmersiva", "atención exquisita". Evita el
lenguaje barato de oferta y la urgencia chillona; cuando limita plazas lo dice
sobrio ("Plazas limitadas").

**Valores y pruebas.** Sostenibilidad y propósito respaldados con pruebas reales:
sello **B-Corp**, **Wine in Moderation** ("El vino solo se disfruta con
moderación"), secciones de Sostenibilidad e Innovación, proyectos financiados por
la UE (FEDER). Gastronomía como valor central vía el **Restaurante Ambivium**.
Territorio y familia (experiencia infantil "Evi").

**Arquitectura de experiencias.** Jerarquía clara de menor a mayor exclusividad:
*Paisajes con Alma* (85 €, 4 vinos) → *Edición Cuesta de las Liebres* (110 €,
8 vinos con su icono) → *Grandes Crus de Alma* (135 €, 7 vinos con alta cocina) →
eventos singulares (*Experiencia Eclipse*, 700 €) y *Ambivium* (desde 180 €).
CTA elegante y doble: "RESERVAR o REGALAR". Bilingüe castellano/inglés.

**Señales visuales y de formato.** Estética oscura y sobria, logo en blanco,
fuerte peso de la fotografía (webp de viñedo y bodega), web por secciones con
anclas, presencia en Facebook, X, Instagram y YouTube bajo el handle
@almacarraovejas.

**Qué tomar prestado / qué evitar.** *Prestar:* la disciplina de respaldar cada
valor con una prueba (sello, premio, certificación) y la jerarquía nítida de
experiencias con CTA "reservar o regalar". *Evitar* si tu marca es cercana y de
plaza de pueblo: su registro solemne y aspiracional chocaría con un tono de
anfitrión; quédate con la estructura, no con la voz.
