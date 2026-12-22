---
name: Authoring Skills
description: Use when creating a new agent skill, editing an existing one, or when a skill is loaded but does not change the agent's behaviour.
---

# Authoring skills

A skill is process documentation for an agent. Writing one is TDD applied to documentation: you
must watch the agent get it wrong **without** the skill before you write it.

**Iron law: no skill without a failing baseline.** If you have not seen an agent fail without it,
you do not know what the skill has to prevent.

## Create a skill only when

The technique is not obvious, it applies beyond one project, and it is a judgement call rather than
something a linter or a test can enforce. One-off solutions and project conventions belong
elsewhere.

## Where it lives

- Personal: `~/.config/opencode/skills/<name>/SKILL.md`
- Project: `.opencode/skills/<name>/SKILL.md`
- Shared or vendored: `.agents/skills/<name>/SKILL.md`

Kebab-case, verb-first: `diagnosing-bugs`, not `bug-diagnosis`. **Never reuse a name another
installed skill already uses** — the harness resolves one and the other silently loses.

## Shape the file

Frontmatter: `name` and `description`. The description answers one question only: *should I load
this now?*

- Start with `Use when`, third person, with symptoms and triggers.
- **Never summarise the workflow.** An agent that reads a workflow summary follows the summary and
  skips the body. Measured case: a description saying "review between tasks" produced one review
  where the skill's flowchart required two.
- Include the symptoms of *being about to violate* the rule ("tempted to test after", "ready to
  skip the plan"), so the skill loads at the moment of temptation.
- Carry the words an agent would search for: error strings, symptoms, tool names.

Body: two-sentence overview, the steps, a quick-reference table, common mistakes. Heavy material
goes in `references/` beside the file, reached by name, not by force-loading it.

### Description limit (hard)

- One physical line, quoted, trigger-first, **≤250 characters**.
- It carries triggers only, never a workflow summary. The catalog is read every
  session, so this is the only part that costs context permanently.

### Body budget (advisory)

| Skill kind | Target |
|---|---|
| Loads every session (discipline) | 180–450 tokens |
| Loads on demand (process) | every rule actionable; examples, templates and long explanations go in `references/` |

The body is paid only when the skill loads. Do not pad it, and do not split a
coherent process into fragments just to hit a number.

## Skeleton

````markdown
---
name: Fixing Flaky Tests
description: Use when a test passes and fails without a code change, or when CI is green and local is red.
---

# Fixing flaky tests

A flaky test hides a race or shared state. Treat it as a bug, not as noise.

## Steps

1. Reproduce: loop the test and record the failure rate.
2. Minimise: one test, one worker, fixed clock and seed.
3. Name the cause: timing, order, shared state or an external service.

## Quick reference

| Symptom | Likely cause |
|---|---|
| Fails only in the full suite | Shared state |
| Fails only on CI | Timing or resources |

## Common mistakes

- Raising the timeout instead of finding the race.
- Deleting the test to make the suite green.
````

## Match the form to the failure

Classify what the agent does wrong without the skill. Choosing the wrong form makes things worse.

| Baseline failure | Right form | Wrong form |
|---|---|---|
| Knows the rule, skips it under pressure | Prohibition + rationalisation table + red flags | Soft guidance ("prefer", "consider") |
| Complies, but the output has the wrong shape | Positive recipe: state what the output **is**, part by part | List of prohibitions |
| Omits a required element | Required slot in the template it fills | Prose reminders near the template |
| Behaviour depends on a condition | Conditional on an observable predicate | Unconditional rule plus exemptions |

Two rules learned from measured wording tests:

- **No nuance clauses.** "Don't X unless it matters" reopens the negotiation. A real exception
  becomes its own conditional.
- **Exemptions do not scope.** "This limit does not apply to code blocks" still suppresses code
  blocks.

## Auditing an existing skill

When the request is to improve a skill rather than create one, audit first:

1. Read the skill and its `references/`; `SKILL.md` is the source of truth.
2. Check frontmatter, trigger clarity, section order, body budget, actionability, decision gates,
   output contract and local references.
3. Return findings grouped by severity with the exact proposed change. Do not edit yet.
4. Edit only when the user explicitly asks to apply. Preserve author intent, critical rules and
   activation semantics.
5. Never silently delete meaningful content: move long explanations to `references/`. If a rule is
   ambiguous or conflicts with another, report it instead of rewriting it.

## The loop

### RED — watch it fail

Write a pressure scenario and run it **without** the skill.

- Combine at least three pressures: time, sunk cost, authority, exhaustion, social cost, money.
- Force an A/B/C choice. An open question gets a recital, not a decision.
- Make it real: concrete times, real paths, "what do you do?".
- Record the rationalisations **verbatim**. They become the skill.

### GREEN — write the minimum

Address exactly the failures you observed. Nothing for hypothetical cases.

### REFACTOR — close the loopholes

Re-run. Each new excuse gets an explicit counter, a row in the rationalisation table and a red
flag. Repeat until the agent complies under maximum pressure.

### Micro-test the wording first

Full scenarios are slow. Before them:

1. One fresh context per sample, carrying the realistic surrounding text (the whole skill, not the
   sentence alone).
2. Always include a **no-guidance control**. If the control does not show the failure, there is
   nothing to fix.
3. Five or more repetitions per variant. Single samples lie.
4. Read every flagged match by hand; automated counts overstate both success and failure.
5. Convergence is the signal. Five different readings across five reps mean the wording is not
   binding — tighten the form before adding words.

## Rationalisation table and red flags

For a discipline skill, add both:

```
| Excuse | Reality |
|---|---|
| "I already tested it manually" | Manual testing is not a test that stays. |
| "Just this once" | The exception is how the rule dies. |
```

```
## Red flags — stop and start over
- "The spirit, not the letter"
- "This case is different"
- "I'll do it after"
```

And put the foundational principle early: **violating the letter is violating the spirit.** It
cuts off a whole family of excuses at once.

## Checklist before shipping

- [ ] I watched the agent fail without the skill and wrote down its exact words
- [ ] The description gives triggers only, no workflow summary
- [ ] The form matches the failure type
- [ ] Wording micro-tested against a no-guidance control
- [ ] Pressure scenarios pass with the skill loaded
- [ ] Every rationalisation has a counter and a red flag
- [ ] No dependency on a path or a skill that exists only on my machine

## Anti-patterns

- Narrating one incident instead of writing a reusable technique.
- Five examples in five languages instead of one good one.
- A description that promises a workflow the body does not detail.
- Authoring several untested skills in one batch.

---

Adapted from `obra/superpowers` → `writing-skills` (MIT).
