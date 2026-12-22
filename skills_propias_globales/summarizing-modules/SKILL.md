---
name: Summarizing Modules
description: Use when the user asks for a module summary for their own reading, when a stage closes, or when a module changes and its summary must be updated. Triggers: resumen del módulo, resumen_docs_usuario, cierre de etapa.
---

# Summarizing modules for the user

A module summary is one page the owner reads to remember what was built and why. It is not a diff
summary, not an agent handoff and not API reference.

## Where it lives

`<project user docs>/resumen_docs_usuario/<module>.md`, one file per module, in the user's
language. Never in the repo. Apex Orders: `~/Desktop/apex-orders-docs/resumen_docs_usuario/`.

## Required structure

Every summary has these sections, in this order:

1. **Architecture** — plain language: what talks to what and why.
2. **Diagram** — ASCII, followed by one line per box and arrow.
3. **Technologies** — names only, no explanation.
4. **Endpoints** — method, path, what it does, and **who calls it**.
5. **Data structures** — every table, cache, queue or message shape created or reused:
   what it is for, its fields, and a small example (one row or one payload). If none were
   created, say "none".
6. **Key pieces** — at most 10 marked **Key**; every other piece gets one line.
7. **Refactor** — the problem, the goal, whether it was achieved.
8. **Pending / improvements / stages** — each with its status; a suspended stage says
   "suspended until further notice", never "pending".
9. **Update date** — at the end of the file.

## Rules

- Write for a reader who will not open the code. No code blocks except the diagram and the
  one-line examples of the data structures.
- At most 10 key items. If everything is key, nothing is.
- "Who uses it" is part of every endpoint; an endpoint without a caller is unfinished.
- A field list without an example is incomplete: show one realistic row or payload.
- Include reused structures the module depends on (for example an existing outbox table), not
  only the new ones.
- Update the file in the same change that modifies the module, and bump the date.
- Evaluated but rejected ideas stay documented as rejected; they are not silently dropped.
- A deferred idea is not a plan: mark it optional and do not implement it here.

## Common mistakes

- A list of commits or files instead of the module's story.
- Copying the API contract; the owner wants the purpose.
- Listing columns without saying what they are for or showing a row.
- Leaving a stale summary after a change.
