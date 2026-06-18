---
name: diseno-newsletter
description: >
  Da forma visual a la newsletter de la Ruta del Vino de Rueda en HTML para
  correo. Define paleta, tipografía, espaciado y componentes (cabecera, "Los 5
  de la semana", tema, agenda, CTA, pie) con una estética premium y sobria,
  inspirada en la de Pago de Carraovejas pero adaptada a una marca cálida de
  anfitrión. Úsala cuando haya que maquetar o rediseñar el envío, generar el
  HTML final a partir del borrador, o mantener la coherencia visual entre números.
---

# Skill · Diseño de la newsletter (Ruta del Vino de Rueda)

## Objetivo

Convertir el borrador de texto (el que produce el cerebro `claude.md`) en un
**HTML de correo** elegante, legible en el móvil y coherente número a número.
La referencia estética es **Pago de Carraovejas**: premium, sobrio, con peso de
la fotografía y mucho aire. La adaptamos a nuestra voz cálida: tomamos su
elegancia, no su frialdad.

## Cuándo se ejecuta

Después de la redacción, como último paso antes de dejar el borrador programado.
También a mano para rediseñar o probar variantes.

## Principios de diseño (lo que tomamos de la referencia)

- **Sobriedad premium.** Menos es más: pocos elementos, bien colocados, con aire
  generoso alrededor. Nada recargado.
- **La fotografía manda.** Una imagen grande de viñedo o bodega abre el envío y
  marca el tono. Tonos cálidos de tierra y dorado de la hora mágica.
- **Jerarquía clara.** Antetítulo en versal espaciada, titular en serif, cuerpo
  limpio. Se entiende de un vistazo qué es cada cosa.
- **Una sola columna, móvil primero.** Vertical, de arriba abajo, 3 minutos de
  lectura. Ancho máximo 600 px.
- **Elegancia con calidez.** Fondo oscuro y noble en cabecera y pie, cuerpo en
  marfil para leer cómodo. El dorado es el acento, nunca el protagonista.

## Sistema visual (tokens)

> Inspirado en la estética de Pago de Carraovejas y adaptado a la marca. Valores
> concretos para usar tal cual en el CSS del correo.

**Paleta**

| Uso | Color | Hex |
|---|---|---|
| Fondo profundo (cabecera, pie, CTA) | Negro tierra | `#1c1a17` |
| Verde botella (acento oscuro opcional) | Verde meseta | `#2c352b` |
| Fondo de lectura (cuerpo) | Marfil | `#f5efe4` |
| Fondo exterior | Arena | `#e7ddcc` |
| Texto principal sobre claro | Tinta cálida | `#26221d` |
| Texto secundario | Tinta suave | `#5c554a` |
| Acento / detalles | Dorado vendimia | `#c2a25c` |
| Texto sobre oscuro | Marfil claro | `#efe6d4` |

**Tipografía** (solo fuentes seguras para correo)

- **Titulares y antetítulos:** serif elegante — `Georgia, 'Times New Roman', serif`.
- **Cuerpo, etiquetas y CTA:** sans limpia — `Helvetica, Arial, sans-serif`.
- **Antetítulo (kicker):** versales, `letter-spacing: 3px`, tamaño 11–12 px,
  color dorado. Imita el "ENOTURISMO RIBERA DEL DUERO" de la referencia.
- Titular principal 26–30 px, peso normal (la elegancia está en la serif, no en
  la negrita). Cuerpo 15–16 px, interlineado 1.6.

**Espaciado y forma**

- Contenedor 600 px, centrado, esquinas redondeadas suaves (8–10 px).
- Padding interior generoso: 32 px laterales en cuerpo; 36–40 px en cabecera.
- Separadores de sección: filete fino dorado, no líneas gruesas.
- Botón CTA tipo "píldora" (`border-radius: 30px`), fondo oscuro, texto marfil.

## Componentes (mapa con la estructura del newsletter)

Sigue el orden fijado en `claude.md` §7.

1. **Cabecera.** Fondo oscuro `#1c1a17`. Antetítulo dorado en versales + titular
   serif "La Ruta del Vino de Rueda" + fecha en cursiva marfil. Si hay foto de
   apertura, va a sangre justo debajo (viñedo/bodega, tono cálido).
2. **Entradilla.** Cuerpo marfil, saludo cálido de 2–3 frases.
3. **Los 5 de la semana.** Lista numerada con círculo dorado/oscuro. Cada ítem:
   etiqueta de categoría (píldora), titular serif, 1–2 frases y enlace de fuente.
   Separadores finos entre ítems.
4. **El tema de la semana.** Bloque destacado con filete lateral dorado sobre
   fondo ligeramente más cálido que el cuerpo.
5. **El apunte del anfitrión.** Texto corrido, con su enlace.
6. **Para tu agenda.** Lista limpia, fecha en negrita, enlace por cita.
7. **CTA + cierre.** Botón píldora oscuro centrado + firma en cursiva.
8. **Pie legal.** Fondo oscuro o arena, texto pequeño: mayores de 18 años,
   consumo responsable y baja. Mención de proyecto independiente si procede.

## Reglas

- **Compatibilidad de correo primero.** CSS en `<style>` y, para elementos
  críticos, estilos en línea. Nada de fuentes externas ni JavaScript. Imágenes
  con `alt` y ancho fluido (`max-width:100%`).
- **Accesibilidad.** Contraste alto texto/fondo; nunca texto dorado claro sobre
  marfil (el dorado es para detalles, filetes y versales sobre oscuro).
- **Coherencia.** Mismos tokens en cada número. Si se cambia un color, se cambia
  aquí, no ítem a ítem.
- **Sobriedad.** Un único acento (dorado). Sin degradados chillones, sin sombras
  duras, sin más de un botón CTA.
- **Fiel a la voz.** El diseño es premium pero acogedor: la copa medio llena, no
  el lujo distante. Si una decisión visual enfría el tono de anfitrión, se suaviza.

## Entregable

Un archivo `newsletter-AAAA-MM-DD.html` autocontenible, listo para previsualizar
en el navegador y para pegar en la herramienta de envío. Se guarda en la raíz del
proyecto junto al borrador `.md` de esa semana.
