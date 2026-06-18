# Diseño de la routine — "TU TURNO" (Bloque 6, pág. 43)

> Respuesta directa a los 4 puntos del ejercicio del curso INESDI × Seba Cifuentes.
> Caso real: **newsletter semanal de la Ruta del Vino de Rueda** (vino y enoturismo).

## 1. Disparador elegido

**Cron — todos los domingos a las 18:00** (`0 18 * * 0`).

Es el "reloj despertador digital" (pág. 40): la routine se despierta sola en la nube,
sin el ordenador encendido, y prepara la newsletter para el inicio de la semana.
Descartados webhook y evento de GitHub: no hay app externa ni repositorio que deba
disparar el envío; el ritmo es puramente semanal.

## 2. Skills que necesita

| Skill | Qué hace |
|---|---|
| `investigacion-rueda` | Rastrea y sintetiza las noticias de la semana sobre Rueda, el verdejo, sus bodegas, viñedos, eventos y enoturismo; verifica fuentes y clasifica por categoría. |
| *(redacción)* | No es una skill aparte: el agente redacta leyendo el cerebro `claude.md`. El "cómo se escribe" vive en el ADN de marca. |

## 3. Apps que toca vía MCP

| App (MCP) | Uso |
|---|---|
| **Google Sheets / Drive** | Base de datos de la newsletter. La skill **escribe** las noticias clasificadas por categoría en la hoja `Noticias`; el redactor **lee** de ahí el material verificado. Registra cada número en la hoja `Ediciones`. |

*(Web/búsqueda)* la usa la skill de investigación para rastrear noticias, pero no es
un MCP de aplicación: es la herramienta de búsqueda del propio agente.

## 4. Entregable y dónde lo deja

- **Entregable:** un **borrador de newsletter** (~350-550 palabras) redactado en el
  tono de la Ruta del Vino de Rueda, con asunto, tema central, agenda y cierre.
- **Dónde lo deja:** como **borrador programado**, pendiente de revisión humana antes
  del envío. Nunca se envía solo: el humano valida y publica.
- **Trazabilidad:** cada edición queda registrada en la hoja `Ediciones` de Sheets
  (número, fecha, asunto, tema central) para no repetir temas.

## El flujo, empaquetado (pág. 39 y 41)

```
Cron domingo 18:00  →  Skill investigacion-rueda  →  MCP Google Sheets  →  Redacción (claude.md)
   despierta              busca + verifica             organiza por             borrador en tu tono,
   la routine             noticias semana              categorías               programado
```

El "cerebro" (`claude.md`), el "MCP" (Sheets) y las "skills" se empaquetan y se
ejecutan en la nube de forma asíncrona. Eso es la routine.
