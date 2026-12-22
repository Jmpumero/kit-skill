# Instalar en Cursor

Cursor no lee `SKILL.md`: usa reglas en `.cursor/rules/*.mdc`, con su propio frontmatter.

## Formato destino

```markdown
---
description: Toda superficie nueva lleva una prueba que la cruce de punta a punta
globs:
alwaysApply: false
---

# Superficies

Toda superficie nueva (ruta, socket, cola, cron, migración, CLI) lleva una prueba que la cruza de
punta a punta en el mismo cambio. El coste decide el alcance, nunca la existencia.
...
```

- `description`: el disparador, no el resumen del flujo.
- `globs`: vacío si la regla aplica a todo el repo; si solo toca el backend, `src/api/**`.
- `alwaysApply: true` solo para reglas de dos o tres líneas; una skill completa siempre ocupa
  contexto y se paga en cada petición.

## Conversión

1. Copia el cuerpo de la skill sin el frontmatter de Agent Skills.
2. Traduce `name`/`description` al frontmatter MDC.
3. Recorta tablas y ejemplos largos: Cursor no tiene carga progresiva.
4. Si la regla solo aplica a ciertos archivos, exprésalo en `globs` en vez de en el texto.

## Agentes

Cursor no tiene el mismo modelo de subagentes y permisos. Los agentes de OpenCode no se convierten
a reglas `.mdc`; si necesitas la revisión dual de `judgment-day`, replícala como comando o flujo
propio.

> Verifica el formato vigente de `.mdc` en la documentación de Cursor antes de publicar: no es
> estable entre versiones.
