# Instalar en arneses que solo leen AGENTS.md

Codex y otros arneses no cargan skills bajo demanda: solo leen `AGENTS.md` (o su equivalente) en
cada sesión. La conversión es mecánica, pero se pierde la carga progresiva.

## Regla de conversión

1. Una sección `##` por skill, con el título de la skill.
2. Conserva el cuerpo, quita el frontmatter.
3. Elimina tablas largas: deja solo la regla y los dos o tres casos que más se incumplen.
4. Máximo ~15 líneas por skill. Si no cabe, no es una regla: es una skill.

## Ejemplo

```markdown
## Superficies

Toda superficie nueva (ruta, socket, cola, cron, migración, CLI) lleva una prueba que la cruza de
punta a punta en el mismo cambio. El coste decide el alcance, nunca la existencia.

No cuenta: un test de servicio, afirmar que la ruta existe, mockear el transporte, la prueba manual.

No digas "verificado" sin haber cruzado la superficie.
```

## Agentes

`AGENTS.md` no define agentes. Las skills que dependen de subagentes, como `judgment-day`, no
funcionan en un arnés que solo lee `AGENTS.md`.

## Aviso

Este formato se carga siempre: cada línea ocupa contexto en todas las sesiones. Si el `AGENTS.md`
crece, vuelve al formato de skills o divide por proyecto.
