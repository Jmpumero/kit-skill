# Origen de las skills de terceros

Descargadas el 2026-12-09 directamente de su repositorio, sin copias locales ni
ediciones, y revisadas contra su `HEAD` el 2026-12-17. Cada una queda fijada al
commit indicado: para actualizarla, descarga de nuevo desde la misma ruta y sube
el SHA de este archivo.

| Skill | Repositorio | Ruta | Commit | Licencia | Archivos |
|---|---|---|---|---|---|
| `clean-code` | https://github.com/wondelai/skills | `clean-code/` | `436074a` | MIT | 7 |
| `refactoring-patterns` | https://github.com/wondelai/skills | `refactoring-patterns/` | `436074a` | MIT | 7 |
| `clean-architecture` | https://github.com/wondelai/skills | `clean-architecture/` | `436074a` | MIT | 7 |
| `software-design-philosophy` | https://github.com/wondelai/skills | `software-design-philosophy/` | `436074a` | MIT | 7 |
| `domain-driven-design` | https://github.com/wondelai/skills | `domain-driven-design/` | `436074a` | MIT | 7 |
| `test-driven-development` | https://github.com/obra/superpowers | `skills/test-driven-development/` | `522986d` | MIT | 2 |
| `web-design-guidelines` | https://github.com/vercel-labs/agent-skills | `skills/web-design-guidelines/` | `18e8440` | sin declarar | 2 |
| `frontend-design` | https://github.com/anthropics/skills | `skills/frontend-design/` | `c82f95b` | Apache 2.0 (`LICENSE.txt`) | 2 |

## Notas por skill

- **Revisión 2026-12-17**: `wondelai/skills` (`436074a`) y `anthropics/skills` (`c82f95b`)
  siguen en el mismo commit. `obra/superpowers` avanzó a `522986d` y
  `vercel-labs/agent-skills` a `18e8440`, pero los archivos de
  `test-driven-development` y `web-design-guidelines` no cambiaron; se actualiza
  el commit fijado.
- **Cluster Clean Code (5 skills, commit `436074a`)**: `clean-code`,
  `refactoring-patterns`, `clean-architecture`, `software-design-philosophy` y
  `domain-driven-design` se citan solo entre ellas; verificado, no queda ninguna
  referencia fuera del cluster. Se actualizan juntas: son un mismo commit del
  mismo repo y sus descripciones se refieren unas a otras. Si se instala solo
  `clean-code`, su `description` nombrará dos skills ausentes.
- **`test-driven-development`**: dos archivos; el `SKILL.md` manda leer
  `writing-good-tests.md`. Vienen juntos, así que la referencia no queda muerta.
- **`web-design-guidelines`**: esta versión **trae las reglas vendorizadas** en
  `references/command.md` y prohíbe descargarlas de la red. Licencia: no hay campo
  ni en la skill ni en `vercel-labs/agent-skills`; el archivo de reglas procede de
  `vercel-labs/web-interface-guidelines`, que es MIT.
- **`frontend-design`**: el frontmatter dice "Complete terms in LICENSE.txt"; ese
  archivo es **Apache 2.0**. Al redistribuir, conserva el `LICENSE.txt` y marca
  los cambios.

## Actualizar una skill

1. Consulta el commit actual del repo de origen (`git ls-remote <url> HEAD`).
2. Descarga de nuevo la ruta indicada, sobrescribiendo la carpeta.
3. Comprueba que los archivos listados siguen existiendo y actualiza `Commit` y
   la fecha de este archivo.
