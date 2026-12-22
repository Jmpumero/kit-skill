# Pendiente — retomar mejoras de agentes

> **Estado:** bundle actualizado el 2026-12-17. 10 skills y 5 agentes sincronizados con la
> configuración local de OpenCode (fuente de verdad), `AGENTS.md` portable e `INSTALL.md` para
> instalación asistida por agente. `judgment-day` probada de punta a punta (dos jueces, JSON,
> ledger, permisos) y `work-unit-commits` añadida.

## Lo que ya está

- 10 skills copiadas desde `~/.config/opencode/skills/`: las 7 originales más `summarizing-modules`,
  `judgment-day` y `work-unit-commits`.
- 5 agentes copiados desde `~/.config/opencode/agents/`: `code-auditor`, `audit-fixer`,
  `audit-explorer`, `jd-judge-a` y `jd-judge-b`.
- Los jueces leen `~/Desktop/*-docs/**` (convención portable) en vez de una ruta de proyecto.
- `language-policy` sincronizada: la ruta de auditorías pasa a `~/Desktop/code-audits/<repo>/`.
- `authoring-skills` con presupuesto de cuerpo y frontmatter (≤250 caracteres) y modo audit-only.
- `diagnosing-bugs` con la sección "Before you propose a fix" (mecanismo vs síntoma, test que fija
  el bug, anti-overengineering).
- `feature-planning` con la tabla de delegación por razón.
- `judgment-day` con su `references/judge-contract.md` y la prueba real sobre un commit de Apex
  Orders. Los jueces devolvieron JSON válido, el ledger se escribió y `git status` quedó intacto.
- `AGENTS.md` portable en la raíz del kit (adaptado del global, sin base ni rutas de Apex) e
  `INSTALL.md`, runbook en inglés para que un agente instale el kit como global en OpenCode u otro
  arnés. Los terceros se instalan con el resto y el runbook verifica su repo de origen antes.
- Revisión 2026-12-17 de los terceros contra su `HEAD`: sin cambios de contenido; `ORIGEN.md` fija
  los commits actuales de `obra/superpowers` (`522986d`) y `vercel-labs/agent-skills` (`18e8440`).
- `crossing-the-surface` validada por un fallo real: un módulo con 24 pruebas de servicio en verde
  y dos bugs de transporte (ruta de socket anidada y frame ya parseado por el framework). La
  encontró el usuario a mano.

## Lo que falta, en orden

1. **Micro-probar los disparadores de las skills nuevas.** `authoring-skills` exige 5 repeticiones
   por variante y un control sin guía. Aplica a `judgment-day` y `summarizing-modules`.
2. **Verificar los adaptadores** contra la documentación vigente de cada arnés. Las rutas de
   Claude Code y el formato de Cursor cambian; confirmarlas antes de publicar.
3. **Escribir el adaptador de Cursor** de verdad: convertir una skill a `.mdc` con `description`,
   `globs` y `alwaysApply`. Hoy es una guía, no una conversión probada.
4. **Añadir un chequeo de frontmatter** (script mínimo): cada `SKILL.md` con `name` y una
   `description` que empiece por *Use when* y no resuma el flujo.
5. **Versionar el bundle**: `git init`, primer commit y etiqueta `v1.0.0`.
6. **Decidir el idioma del manifiesto** si el equipo destino no habla español; las skills ya están
   en inglés, el manifiesto no.
7. **Probar los agentes en otro arnés o máquina.** Los modelos de los jueces son ejemplos
   (`opencode-go/...`); verifica que el proveedor destino los expone o ajusta el `model:`. Los
   agentes de Claude Code y Cursor no se convierten solos.

## Decisiones tomadas

- El kit **no** se monta dentro de `~/.config/opencode/skills/`: eso mezcla instalación con
  distribución y no viaja.
- La fuente de verdad es `~/.config/opencode` (skills y agentes se copian de ahí al kit). La única
  excepción es `AGENTS.md`, que en el kit vive en versión portable.
- La instalación es asistida por agente con `INSTALL.md`, sin script; las skills de terceros se
  instalan siempre, verificando antes su repo de origen.
- Los overlays de proyecto y los agentes de proyecto nunca se copian al bundle. Los agentes
  globales y portables sí.
- Una sola fuente por skill (`SKILL.md`); los adaptadores traducen, no duplican.
- `judgment-day` es opt-in: cuesta dos revisiones completas y no debe activarse sola.

## Contexto del proyecto de origen

Apex Orders. Módulo de chat: `apps/api/src/modules/chat/`, dashboard `/chat`, migración
`20261202160955_add_chat_module`. La prueba de `judgment-day` se hizo sobre el rango
`2e86081..a9b7cb4`; dejó un hallazgo HIGH confirmado sobre el deep link de notificaciones.
