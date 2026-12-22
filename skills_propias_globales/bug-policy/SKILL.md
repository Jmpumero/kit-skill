---
name: Bug Policy
description: Decide whether a bug is yours to fix or someone else's to report. Use whenever a defect appears while working, including one you were not asked to fix. Triggers: bug, falla, error, se rompió, no funciona, reportar un bug, fuera de alcance.
---

# Bug policy

Every bug that appears during work falls into one of two tracks. Pick the track before touching
anything: it decides whether you report three lines or run a full procedure.

## Ownership

A bug is **yours** when either is true:

- your change introduced it, or
- it lives in the module you were assigned.

Anything else is **someone else's**: pre-existing, another module, another layer, another team.

## Your bugs — full procedure

1. **Delimit.** What fails? Where (file and symbol)? Under which conditions? Is it reproducible?
   If it is not, say so explicitly.
2. **Classify severity** by real impact.

   | Severity | Criterion |
   |---|---|
   | **High** | Data loss, security breach, core functionality broken, or inconsistency between environments |
   | **Medium** | Degraded functionality with a workaround, or debt that is going to bite soon |
   | **Low** | Cosmetic, dead code, minor inconsistency |

3. **Propose solutions** (at least one). For each: what changes, which files it touches, the risk
   (does it break anything existing? migration? public API? queue contract?) and the cost.
4. **Recommend** one, with the reason.
5. **Ask** with the `question` tool and wait for the decision. While you wait, continue with your
   assignment if the bug does not block it.

Report format:

```
## Bug found: <one-line title>

**Where:** `path` — `symbol`
**What happens:** <description of the defect>
**Shows up when:** <conditions / steps>
**Severity:** high | medium | low — <why>

### Impact
<what breaks, for whom, which data is left inconsistent>

### Options
**Option A — <name>**
- Files: `path` — `symbol`
- Risk: <...>
- Cost: <...>

### Recommendation
<Option X, because ...>

Shall I proceed with <X>?
```

## Someone else's bugs

Report and move on. **No options, no recommendation, no `question`, no fix.** Three lines:

**Where:** `path` — `symbol`
**What happens:** one sentence.
**Why it matters:** one sentence, or "unclear".

Then continue with your own task.

## Recording

- If the project keeps a findings log and the bug is already there with state "pending", **do not
  report it again**.
- If it is new, record it in that log as pending, and say where you recorded it.
- If the project has no log, the three lines in the conversation are the record.

## Exceptions that need no question

- The bug was introduced by your change in this session → fix it, say so, keep going.
- A trivial fix confined to the module you were assigned — no new behaviour, no contract change →
  apply it and mention it in the summary. If it grows beyond that, stop and ask.
- A style or formatting failure the formatter produces on its own → revert it.
- An import or typo that broke compilation **and that you caused** → fix it.

## Boundaries with the other skills

- **Discovering** bugs is not this skill: use an audit or review skill.
- **Diagnosing** a hard bug is `diagnosing-bugs`; diagnosis never authorises a fix.
- **Fixing** stays bounded by the project skill: scope wins over root cause. If the cause lies
  outside your assignment, it is someone else's bug — report it.
