---
name: Domain Modeling
description: Use when domain terms are vague, overloaded or drifting from the code, or when writing GLOSSARY.md or an ADR for a decision. Triggers: glosario, ADR, ubiquitous language, domain model, terminología.
---

# Domain modeling

The codebase's vocabulary is part of its design. Fuzzy terms become fuzzy interfaces and fuzzy
tests. This skill keeps the project's glossary and decision records current while you design, so
later agents and people use the same words for the same things.

Glossary and ADRs are codebase artifacts, not user documentation: write them in English (unless
the repo already uses another convention) and keep them in version control. User guides and
summaries still belong outside version control, per `language-policy`.

## Where the files live

Follow the repository if it already has a place for them. Otherwise:

- Glossaries: `GLOSSARY.md` at the repo root.
- Decisions: `docs/adr/NNNN-<slug>.md`.

For a repo with several bounded contexts, a root `GLOSSARY-MAP.md` points to each context's
`GLOSSARY.md` and docs folder (`src/<context>/GLOSSARY.md`, `src/<context>/docs/adr/`). Follow the
map if it exists.

Create files lazily: a glossary entry when the first term is settled, the ADR folder and file when
the first decision earns one. Use the templates in [references/formats.md](references/formats.md).

## During the session

- **Challenge against the glossary.** When the user's usage conflicts with a defined term, say so
  at once: "The glossary defines cancellation as X; you seem to mean Y. Which is it?"
- **Sharpen fuzzy language.** When a term is vague or overloaded, propose a precise canonical
  term and name the alternatives it replaces. "Account" might mean the Customer or the User; those
  are different concepts.
- **Stress-test with concrete scenarios.** Invent edge cases that force boundaries between
  concepts to become explicit. If the user's scenario and the code disagree, surface the
  contradiction: "Your code cancels the whole order, but you said partial cancellation exists."
- **Check the code.** Treat an unexpected answer as a question, not as proof; verify against the
  implementation before writing the glossary.
- **Update the glossary inline.** When a term is resolved, write it immediately; do not batch terms
  at the end of the session. A glossary holds definitions only: no specs, no scratch notes, no
  implementation details.
- **Offer an ADR sparingly.** Propose one only when all three hold: the decision is hard to
  reverse, future readers will wonder why, and it resolved a real trade-off. If any is missing,
  skip it.

## Boundaries

- `feature-planning` runs the design conversation; when a decision or term closes, this skill
  records it. Do not turn ADRs into a second design process.
- ADRs state context, decision and consequences. Supersede an old ADR instead of rewriting its
  decision; update its status.
- Reading the glossary for vocabulary is not this skill: load it when the model is changing, not
  when you merely need a term.

## Red flags - stop and start over

- Writing an ADR for a reversible or uncontroversial choice.
- Promoting implementation detail (table names, endpoints, queue names) into the glossary.
- Leaving a term contradiction unresolved in conversation and still editing the glossary.
- Writing a glossary from your assumptions instead of terms the user or code confirmed.

## Before calling it done

- [ ] Every resolved term is in the glossary, with one canonical name and its aliases.
- [ ] Every ADR offered meets the three conditions and has context, decision, consequences.
- [ ] Glossary and ADR locations follow the repo convention (or the defaults above).
- [ ] The user's language and the codebase vocabulary agree.

---
Adapted from `mattpocock/skills` -> `domain-modeling` (MIT, Copyright (c) 2026 Matt Pocock).
