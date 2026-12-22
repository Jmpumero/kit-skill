# Changelog

## 2026-12-17 — v0.5.0

- Sincronizado con la configuración global (fuente de verdad): `agents/audit-fixer.md` y
  `agents/jd-judge-b.md` puestos al día; las 10 skills propias y los 5 agentes quedan idénticos a
  `~/.config/opencode/`. README actualizado con el modelo vigente de `jd-judge-b`
  (`opencode-go/hy4-flash#high`).
- Añadido `AGENTS.md` portable: versión del global sin las partes atadas a Apex Orders (rama base
  definida por el perfil del proyecto, docs en `~/Desktop/<proyecto>-docs/`).
- Añadido `INSTALL.md`: runbook para que un agente instale el kit como global. OpenCode completo
  (skills, agentes, `AGENTS.md`, terceros); Claude Code, Codex/AGENTS.md y Cursor documentan qué
  pierden. Nunca toca `opencode.json`, `cli.json` ni secretos y no pisa archivos existentes sin
  avisar.
- Skills de terceros: se instalan junto con las propias y `INSTALL.md` verifica su repo de origen
  antes de copiarlas. Revisión 2026-12-17: `wondelai/skills` y `anthropics/skills` siguen en el
  mismo commit; `obra/superpowers` y `vercel-labs/agent-skills` avanzaron de commit sin cambiar
  sus archivos, y `ORIGEN.md` fija los nuevos SHA.

## 2026-12-08 — v0.4.0

- Añadidos los 5 agentes globales en `agents/`: `code-auditor`, `audit-fixer`, `audit-explorer`,
  `jd-judge-a` y `jd-judge-b`.
- Los jueces leen `~/Desktop/*-docs/**` (convención portable) en vez de una ruta de proyecto.
- README con tabla de agentes, dependencias y ajustes por máquina (modelos, rutas, agente oculto).
- Adaptadores actualizados: OpenCode instala agentes; Claude Code, Cursor y AGENTS.md explican qué
  se pierde.
- Reglas para añadir un agente: sin paths de proyecto, mínimo privilegio, modelo como ejemplo.

## 2026-12-08 — v0.3.0

- Añadida `work-unit-commits`: commits por unidad de comportamiento, tests y docs con el código,
  presupuesto de ~400 líneas como heurística y tabla de decisión para PRs encadenados.
- `authoring-skills`: límite duro de 250 caracteres en la descripción (lo único que cuesta contexto
  siempre) y presupuesto de cuerpo según tipo: 180–450 tokens para disciplinas que cargan cada
  sesión, sin tope para procesos bajo demanda con ejemplos en `references/`. Modo audit-only para
  skills existentes.
- `diagnosing-bugs`: sección "Before you propose a fix" con mecanismo vs síntoma, el test que fija
  el bug y la prueba anti-overengineering.
- `feature-planning`: tabla de delegación por razón (exploración, escritores paralelos, verificador
  independiente).
- Descripciones recortadas a ≤250 caracteres sin perder disparadores.
- Las mejoras de `code-auditor` y `audit-fixer` no viajan en el kit: son agentes.

## 2026-12-08 — v0.2.0

- Añadida `judgment-day` con `references/judge-contract.md`: revisión adversarial ciega de dos
  jueces con modelos distintos, fusión por coincidencia, ledger y ronda 2 acotada.
- Añadida `summarizing-modules`: resumen de módulo para el dueño, fuera del control de versiones.
- Sincronizada `language-policy`: la ruta de auditorías pasa a `~/Desktop/code-audits/<repo>/`.
- Documentado que los agentes no viajan en el bundle y que `judgment-day` requiere dos agentes
  jueces y un tool de preguntas.
- `judgment-day` probada en OpenCode 2.2.6 sobre un commit real: dos jueces, JSON válido, ledger
  escrito y repositorio intacto.

## 2026-12-02 — v0.1.0

- Bundle creado en el Escritorio con 7 skills portables exportadas desde la configuración local.
- Añadida `crossing-the-surface`, nacida de un fallo real: un módulo con 24 pruebas de servicio en
  verde y dos bugs de transporte que encontró el usuario a mano.
- Añadidos `README.md`, `PENDIENTE.md` y cuatro guías de instalación en `adapters/`.
- Pendiente: probar disparadores, verificar adaptadores, versionar en git.
