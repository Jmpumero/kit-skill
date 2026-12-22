---
name: Diagnosing Bugs
description: Use when a bug resists a quick fix, works in one environment but not another, or the cause is not obvious from the stack trace. Triggers: bug, falla, error, no funciona, regresión, se rompió, lento, performance, intermitente.
---

# Diagnosing bugs

A loop, not a guess. The goal is to turn "it does not work" into a command that goes **red** for
this bug and green without it, before changing any code.

## The loop

### 1. Build a red loop

Find the cheapest command that fails **because of this bug** and passes otherwise: one test, one
HTTP call, one script, one SQL query.

- If it is intermittent, make it deterministic first (fixed seed, fixed clock, repeated runs until
  it fails).
- If it only happens in Docker, the loop runs in Docker. Same environment, same bug.
- Write down the command. It is your proof, and it becomes the regression test.

Do not proceed until you have seen it fail.

### 2. Minimise

Shrink until the smallest case still fails: fewer fields, fewer callers, one record instead of a
page, one branch instead of the flow. A minimal case usually reveals the cause on its own.

### 3. Hypothesise

Write two or three candidate causes, ranked by likelihood, each with the observation that would
**disprove** it. Test one at a time.

Never change two things at once: if it starts working, you will not know which one fixed it, and if
it does not, you have two new suspects.

### 4. Instrument at the boundaries

Log or assert where data crosses a boundary: request in, service call, query, queue message,
response out. Not inside every function.

- Prefer adding one assertion over adding ten prints.
- Check the data shape first. Most "impossible" bugs are a shape or type mismatch, a `string`
  carrying a decimal, a timezone shift, or a null that was assumed present.

### 5. Fix the cause

The fix addresses what the evidence shows, not what looks plausible. If the cause lives outside
the assigned scope, **report it**; do not patch around it.

If a patch is genuinely unavoidable, say why and leave a `shortcut:` comment naming the limit and
when to revisit.

### 6. Keep the test

The red loop becomes a permanent test at the seam where behaviour is visible, not at the internals.
If the bug can come back, the test must catch it.

## Before you propose a fix

- **The report's mechanism is a hypothesis; only the symptom is evidence.** Reproduce before
  implementing. A test written against the stated mechanism that passes on unmodified code means
  the report is right and the diagnosis is wrong; say so.
- **Broken in production but green in tests = suspect the test was taught to agree.** Check whether
  the commit that introduced the defect also taught a fixture, helper or test to accept it, or
  whether a test asserts the defect as intended. Remove the test that pins the bug.
- **Run the over-engineering test.** Does the fix add a state, flag, verb, config key or parallel
  representation of existing truth? If yes, redesign: prefer the option that deletes or relaxes
  something.
- **A wrong exit outranks a missing one.** If the fix is an error message or refusal, run the
  command it prints. Advice that does not work sends the user in circles.
- **The cause is usually one surface away.** A correct conclusion routinely names the wrong line;
  trust the reproduction over the issue text.

## Rules

- **Ownership comes from the project.** Whether this bug is yours to fix or someone else's to
  report is the `bug-policy` skill's call. Diagnosis never authorises a fix.
- **One hypothesis at a time.** Record what you ruled out and why; that list is most of the
  diagnosis.
- **Evidence before edit.** No speculative fix "just in case".
- **Reproduce, then fix.** A fix you cannot reproduce is a guess that passed once.
- **Do not delete or weaken a failing test** to make the suite green.
- **Say what you could not check.** "Fixed, but not verified against production data" is a valid
  and useful ending.

## Running the checks

The exact commands belong to the project, not to this skill. Use the project's verification skill
(in Apex Orders it is `apex-verification`): working directory, container flags and test database
differ per repository, and guessing them produces a green test that proves nothing.

Two things are universal: the database used by tests must be disposable and separate from the
development one, and a bug that only appears against real infrastructure (queues, caches, storage)
must be diagnosed there, not mocked away.

## Anti-patterns

- Changing several things and re-running the suite until it passes.
- "Printf everywhere" with no hypothesis to confirm.
- Fixing the symptom at the call site because the cause sits in another module.
- Declaring victory when the test passes but the reproduction was never replicated.
