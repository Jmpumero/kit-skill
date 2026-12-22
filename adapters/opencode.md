# Instalar en OpenCode

## Personal (todo el equipo)

Copia cada carpeta de `skills_propias_globales/` (y, si las usas, de `skills_terceros/`) a:

```
Windows: C:\Users\<usuario>\.config\opencode\skills\
Linux/macOS: ~/.config/opencode/skills/
```

Cada skill queda como `<skills>/<nombre>/SKILL.md`. Reinicia la sesión para que el arnés las
descubra.

## Solo para un proyecto

```
<repo>/.opencode/skills/<nombre>/SKILL.md
```

Los overlays del proyecto (comandos concretos, mapas del repo) van aquí, nunca en el bundle.

## Compartido o vendored

```
<repo>/.agents/skills/<nombre>/SKILL.md
```

## Errores comunes

- Copiar el manifiesto (`README.md`, `PENDIENTE.md`) dentro de `skills_propias_globales/`: no es una skill y
  confunde la carpeta de instalación.
- Duplicar una regla en el overlay y en la skill: la regla se queda solo en la skill; el overlay
  añade comandos.
- Instalar `apex-verification` u otro overlay fuera de su proyecto: lleva rutas y contenedores que
  no existen en otra máquina.

## Instalar agentes

Copia los archivos de `agents/` a:

```
Windows: C:\Users\<usuario>\.config\opencode\agents\
Linux/macOS: ~/.config/opencode/agents/
```

Cada archivo trae frontmatter (`mode`, `model`, `permissions`) y cuerpo (system prompt). OpenCode
los recarga al guardar.

Dependencias:

- `code-auditor` usa `audit-explorer`.
- `audit-fixer` puede usar `code-auditor` y `explore`.
- `judgment-day` necesita `jd-judge-a` y `jd-judge-b`, y un tool de preguntas para el recordatorio
  de modelos de la ronda 1.

Modelos: los jueces traen `opencode-go/...` como ejemplo. Cambia el ID por uno que tu proveedor
exponga, o borra `model:` para heredar el de la sesión. Si ambos jueces quedan con el mismo modelo,
`judgment-day` avisa: la corroboración es más débil.

Rutas: `code-auditor` escribe en `~/Desktop/code-audits/<repo>/` y `audit-fixer` lee de ahí. Los
jueces pueden leer `~/Desktop/*-docs/**` para consultar el log de decisiones del proyecto. Ajusta
esos permisos si tu convención es otra.

`audit-explorer` es un subagente oculto: no aparece en el selector, pero `code-auditor` lo lanza
por nombre.


