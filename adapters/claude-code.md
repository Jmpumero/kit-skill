# Instalar en Claude Code

Claude Code usa el formato Agent Skills: la misma carpeta con `SKILL.md` y frontmatter `name` /
`description`.

## Personal

```
~/.claude/skills/<nombre>/SKILL.md
```

## Proyecto

```
<repo>/.claude/skills/<nombre>/SKILL.md
```

## Notas

- El cuerpo del `SKILL.md` se reutiliza tal cual; no hay que reescribirlo.
- Los `references/` que acompañen a una skill viajan dentro de su carpeta.
- Para reglas que deben estar siempre presentes (no bajo demanda), Claude Code usa `CLAUDE.md`;
  ahí conviene poner solo recordatorios cortos, no la skill completa.

## Agentes

Claude Code no usa los agentes de OpenCode: su formato es `.claude/agents/*.md` con `name`,
`description`, `tools` y `model`. La conversión no es mecánica y este kit no la incluye. Las skills
siguen funcionando; `judgment-day` no, porque depende de los dos jueces.

> Verifica la ruta vigente en la documentación de Claude Code antes de publicar el kit: las rutas
> de skills han cambiado más de una vez.
