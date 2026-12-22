# OpenCode Skill Kit

Colección portable de skills y agentes de proceso para agentes de código. Cada pieza nació de un
fallo real, no de una teoría: por eso son cortas y cada regla tiene la excusa que silencia.

Este bundle se exportó desde la configuración local de OpenCode para poder llevarlo a otra PC,
otro arnés o otro proyecto.

## Contenido

### Skills (11)

| Skill | Evita |
|---|---|
| `crossing-the-surface` | declarar terminada una función sin cruzar la superficie real (ruta, socket, cola…) |
| `repo-preflight` | planificar o codificar sobre una rama atrasada respecto a su base |
| `feature-planning` | escribir código sobre suposiciones; presentar opciones sin pros, contras ni ejemplo |
| `bug-policy` | arreglar un defecto ajeno o parchearlo en silencio |
| `diagnosing-bugs` | adivinar la causa en vez de aislarla |
| `domain-modeling` | términos del dominio sin fijar o decisiones durables sin glosario ni ADR |
| `language-policy` | mezclar el idioma del usuario con el de los artefactos |
| `authoring-skills` | escribir skills sin un fallo previo que las justifique |
| `summarizing-modules` | resúmenes de módulo que copian el diff o se quedan obsoletos |
| `judgment-day` | aprobar con un solo revisor; revisión adversarial ciega con dos modelos |
| `work-unit-commits` | commits que mezclan capas o que no se pueden revertir por separado |

### Agentes (5)

| Agente | Qué hace | Depende de |
|---|---|---|
| `code-auditor` | Auditoría read-only de cambios, commits, rangos o ramas; escribe un reporte en inglés. | `audit-explorer` |
| `audit-fixer` | Convierte findings asignados en fixes verificados, con gate de aprobación. | `code-auditor`, `explore` |
| `audit-explorer` | Búsqueda read-only de símbolos y callers para el auditor. | — |
| `jd-judge-a` | Juez ciego A de `judgment-day`. | `judgment-day` |
| `jd-judge-b` | Juez ciego B de `judgment-day`. | `judgment-day` |

## Instalación

### Asistida por un agente (recomendada)

Copia o clona esta carpeta en la PC destino, abre tu arnés de código en ella y pídele:

> Lee `INSTALL.md` e instala este kit como global en este arnés.

[INSTALL.md](INSTALL.md) es el runbook del instalador: elige el destino según el arnés (OpenCode
completo; Claude Code, Codex/AGENTS.md y Cursor con lo que cada uno soporta), instala nuestras
skills, los agentes, `AGENTS.md` y las skills de terceros, y no toca `opencode.json` ni secretos.
Antes de copiar las skills de terceros comprueba si su repo de origen tiene una versión más nueva
que la fijada en [`skills_terceros/ORIGEN.md`](skills_terceros/ORIGEN.md). El resto de esta sección
describe la copia manual.

### Skills

Copia las carpetas de `skills_propias_globales/` a la ruta que use tu arnés. Cada adaptador explica la suya:

- [OpenCode](adapters/opencode.md)
- [Claude Code](adapters/claude-code.md)
- [AGENTS.md genérico (Codex y otros)](adapters/agents-md.md)
- [Cursor](adapters/cursor.md)

`skills_terceros/` se instala también, pero no es nuestro: son copias literales de su
repo de origen, con el commit y la licencia de cada una en
[`skills_terceros/ORIGEN.md`](skills_terceros/ORIGEN.md). Antes de instalarlas, `INSTALL.md`
comprueba su repo de origen por si hay una versión más nueva que el commit fijado. Antes de
redistribuir el kit, revisa ahí la licencia; actualízalas desde la fuente, no editando la copia.

`skills_opcionales/` no trae código: es un catálogo de enlaces y la condición para
instalar cada skill según las tecnologías del repo. El agente lo consulta con
[`skills_opcionales/CATALOGO.md`](skills_opcionales/CATALOGO.md) y propone, no instala.

Resumen de las tres carpetas:

| Carpeta | Qué es | Quién la instala |
|---|---|---|
| `skills_propias_globales/` | Nuestras 11 skills de proceso | Siempre |
| `skills_terceros/` | 8 skills de terceros ya descargadas, con commit y licencia | Sí, con las propias; antes se verifica su repo de origen |
| `skills_opcionales/` | Solo enlaces: 10 entradas (9 instalables + 1 deprecada) que aún no se copian | Solo si el repo usa esa tecnología |

### Agentes

Los agentes son de OpenCode: fijan `mode`, `model` y `permissions`, y no se convierten a una skill.
Copia los archivos de `agents/` a:

```
Windows: C:\Users\<usuario>\.config\opencode\agents\
Linux/macOS: ~/.config/opencode/agents/
```

En otro arnés hay que traducirlos; los adapters explican qué se pierde.

## Ajustes al instalar

- **`AGENTS.md` portable.** El `AGENTS.md` de la raíz del kit es la versión portable del global:
  conserva las reglas de siempre (preflight, planificación, estilo, idioma, permisos y git) sin
  las partes atadas a Apex Orders. La rama base la define el perfil del proyecto (si no,
  `origin/develop` y luego `origin/main`) y la documentación del usuario vive en la carpeta que
  designe el proyecto (si no, `~/Desktop/<proyecto>-docs/`). Es el único archivo que no se copia
  literal del global.
- **Modelos de los jueces.** `jd-judge-a` trae `opencode-go/deepseek-v4.1-flash#max` y
  `jd-judge-b` `opencode-go/hy4-flash#high` como ejemplo. Cambia el ID por uno que tu
  proveedor exponga, o borra `model:` para heredar el de la sesión. Si ambos quedan con el mismo
  modelo, `judgment-day` avisa: la corroboración es más débil.
- **Rutas de auditoría.** `code-auditor` escribe en `~/Desktop/code-audits/<repo>/` y `audit-fixer`
  lee de ahí. Ajusta los permisos y las rutas si tu sistema no tiene `~/Desktop`.
- **Documentación del proyecto.** Los jueces pueden leer `~/Desktop/*-docs/**` para consultar el
  log de decisiones. Si tu convención es otra, ajusta ese permiso.
- **Ruta de los agentes.** `judgment-day` lee los jueces en `~/.config/opencode/agents/`. Si los
  instalas en otra ruta, ajusta el paso 0 de la skill.

## Lo que NO va en el kit

Los **overlays de proyecto**. En Apex Orders viven en `.opencode/skills/`:

- `apex-verification`: comandos concretos del repo (contenedores, bases de prueba).
- `apex-orders`: mapa del monorepo.

Un overlay puede añadir comandos, pero nunca repetir la regla: una sola dueña por regla.

Los agentes de proyecto (por ejemplo `apex.md`) tampoco viajan: son de un repo y de un flujo.

## Reglas para añadir una skill

1. Ver un agente fallar sin ella y anotar sus excusas textuales. Sin baseline, no hay skill.
2. La descripción lleva solo disparadores, nunca el resumen del flujo, y no pasa de 250 caracteres.
3. Prohibiciones cuando el fallo es de disciplina; receta positiva cuando la salida tiene mala forma.
4. Sin cláusulas de matiz ni exenciones condicionadas.
5. Lo pesado va en `references/` al lado del archivo.

## Reglas para añadir un agente

1. Sin rutas ni skills de un proyecto concreto; si un path es una convención, documéntalo.
2. Permisos de mínimo privilegio: `*: deny` y permite solo lo que el agente necesita.
3. El `model:` es un ejemplo, no una dependencia; documenta cómo cambiarlo.
4. Nombra las skills y agentes de los que depende.

## Estado

Ver [PENDIENTE.md](PENDIENTE.md) y [CHANGELOG.md](CHANGELOG.md).
