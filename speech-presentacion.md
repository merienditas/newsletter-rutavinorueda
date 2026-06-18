# Speech de defensa · Newsletter Ruta del Vino de Rueda

> Guion hablado para acompañar `presentacion-ruta-rueda.pptx`. Duración: ~5 min.
> Una diapositiva por bloque. Habla natural, sin leer. Los tiempos son orientativos.

---

## Diapositiva 1 · Portada · (~30 s)

"Buenas. Os presento mi práctica: una newsletter dominical de la **Ruta del Vino
de Rueda**, sobre el verdejo y el enoturismo de la zona. Pero lo importante no es
la newsletter en sí, sino que la escribe **un agente autónomo** que configuré en
Cowork: investiga, redacta y maqueta él solo, cada semana. Yo solo reviso y
publico. Os voy a enseñar cómo lo monté con los **cuatro testigos** del ejercicio."

## Diapositiva 2 · El proyecto y el modelo de negocio · (~45 s)

"Primero, el porqué. Mi regla de partida es esta: **una newsletter que no vende,
invita**. Antes de tocar nada, definí el modelo de negocio sobre tres pilares.
**Público:** siempre mayor de edad, con tres lectores tipo, de los más jóvenes que
buscan escapada a los prejubilados que viajan entre semana. **Monetización:** es
indirecta, la newsletter no cobra; lo que hace es empujar reservas, dar a conocer
citas de pago y dar visibilidad a las bodegas. Y la **propuesta de valor:** un
único canal, cada domingo, con lo que de verdad pasa en la Ruta, verificado y con
su fuente. Esto es lo que orienta todo lo demás."

## Diapositiva 3 · Testigo 1 · El entorno · (~40 s)

"**Primer testigo: el entorno.** Lo primero que hice fue crear una carpeta nueva y
vacía, exclusiva para el proyecto, y apuntar el selector de carpetas de Cowork
**solo ahí**. Así el agente queda encapsulado: no tiene acceso al resto del disco,
solo a su espacio de trabajo. Esa es la red de seguridad. Aquí tenéis las dos
capturas: la carpeta vacía al principio, y la misma carpeta con toda la
documentación que el agente fue generando dentro."

## Diapositiva 4 · Testigo 2 · El cerebro · (~70 s)

"**Segundo testigo: el cerebro, el archivo `claude.md`.** Este es el ADN de marca,
y lo más importante del proyecto. Aquí no escribí un manual yo de memoria: dejé que
la IA me entrevistara para definir el propósito, el estilo y las reglas. El tono lo
fijé como un **anfitrión local** de la Ruta: cercano, entusiasta, que invita en
lugar de vender, que habla de tú y en 'nosotros'. La regla de oro está escrita
ahí: ante la duda, escribo como alguien que conoce la Ruta y quiere compartirla, no
como un periodista ni como un marketer. Y cumple la **regla innegociable del
ejercicio**: el archivo tiene 105 líneas, por debajo del tope de 200. [Aquí abro
`claude.md` y lo enseño.]"

## Diapositiva 5 · Testigo 3 · La orquestación (MCP) · (~70 s)

"**Tercer testigo: la orquestación, skills y MCP.** Creé una **skill de
investigación** que le dice al agente cómo rastrear y sintetizar las noticias de la
semana sobre Rueda: las busca, **verifica la fuente** y las clasifica por
categoría. Y conecté por **MCP** la base de datos: Google Drive y Sheets. La skill
vuelca cada noticia clasificada a la hoja, y de ahí lee el redactor el material ya
verificado. La regla que no se salta nunca: **sin fuente, no entra**; prefiero una
noticia menos que un error. [Aquí enseño el panel de conexiones con el MCP activo y
abro el `SKILL.md`.]"

## Diapositiva 6 · Testigo 4 · El resultado · (~70 s)

"**Cuarto testigo: el resultado.** El disparador que elegí es un **cron: todos los
domingos a las seis de la tarde**. El agente se despierta solo en la nube, sin mi
ordenador encendido. El flujo completo es: despierta, investiga, organiza los datos
en Sheets, y redacta y maqueta el borrador en mi tono. ¿El entregable? Una
newsletter vertical, pensada para el móvil, que abre siempre con **'Los 5 de la
semana'** y donde cada noticia enlaza a su fuente. El diseño lo da una skill propia,
con una estética cuidada. [Aquí abro el HTML del newsletter en el navegador.] Esto
lo ha escrito el agente; yo solo valido y publico."

## Diapositiva 7 · Cierre · (~25 s)

"Y eso es todo: **entorno, cerebro, skills, MCP y routine**. Así configuré mi
primer agente autónomo. La herramienta hace el trabajo pesado, pero el criterio
—el tono, el negocio y la exigencia con las fuentes— lo pongo yo. Gracias."

---

## Notas para defenderte de preguntas

- **¿Por qué un cron y no un webhook?** No hay app externa que dispare el envío; el
  ritmo es puramente semanal, así que el reloj (cron) es lo natural.
- **¿El agente envía solo?** No. Deja un **borrador programado**; siempre lo revisa
  y publica una persona. Nunca se autoenvía.
- **¿Cómo evitas que invente datos?** La regla está en el cerebro: si una noticia
  no tiene fuente verificada, no entra. Cada número cita sus enlaces.
- **¿Es oficial de la D.O.?** No, es un **proyecto independiente** de práctica; lo
  dejo claro en el pie de la newsletter.
- **¿200 líneas?** El `claude.md` tiene 105: deliberadamente por debajo del tope
  para no sobrecargar la ventana de contexto.
