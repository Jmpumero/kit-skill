---
name: Diagnosing Bugs
description: Use when a bug resists a quick fix, works in one environment but not another, or the cause is not obvious from the stack trace. Triggers: bug, falla, error, no funciona, regresión, se rompió, lento, performance, intermitente.
---

# Diagnosing bugs

A loop, not a guess. The goal is to turn "it does not work" into a command that goes **red** for
this bug and green without it, before changing any code.

**Redact before you show.** Write `<REDACTED>` in place of secrets in every command, output and
captured artifact you display. Build loops against environment variables so credentials stay in
the environment, not in the transcript. If the redacted output is not enough, say so and ask.

## The loop

### 1. Build a red loop

Find the cheapest command that fails **because of this bug** and passes otherwise: one test, one
HTTP call, one script, one SQL query.

- **Match the reported symptom.** The loop must assert what the user actually sees (the message,
  the wrong value, the timing), not just "it errored". A loop that catches a nearby failure
  proves the wrong bug.
- **Seen red is the gate.** Run it and show the command with its redacted output before going
  further. Write the command down: it is your proof and becomes the regression test. Reading
  code to build a theory before this command exists is the failure this skill prevents.
- **Tighten it.** Faster (cache setup, narrow the scope), sharper (assert the exact symptom),
  more deterministic (pin clock, seed, randomness, network).
- **Intermittent? Raise the reproduction rate first.** Loop the trigger, parallelise, add stress,
  narrow the timing window. Debug against a high-rate flake, not a 1% rumour.
- **No obvious loop?** Try, in order: a failing test at the closest seam; an HTTP/curl call
  against the dev server; a CLI or one-off script over a fixture; a headless browser script; a
  replay of a captured request, event or trace; a throwaway harness that calls the buggy path
  directly; a diff of old vs new output for the same input. If the bug only happens in Docker or
  another environment, the loop runs there.
- **Cannot build a loop at all?** Stop and say what you tried. Ask for access to the reproducing
  environment, a redacted capture (HAR, log, dump) or permission to add temporary instrumentation.
  Do not move to hypotheses without a loop.

### 2. Minimise

Shrink until the smallest case still fails: fewer fields, fewer callers, one record instead of a
page, one branch instead of the flow. A minimal case usually reveals the cause on its own. Keep
cutting until every remaining piece is load-bearing.

### 3. Hypothesise

Write three to five candidate causes, ranked by likelihood, each with the observation that would
**disprove** it. A single hypothesis anchors on the first plausible idea. Show the ranked list to
the user before testing: they often know one is already ruled out or where a deploy landed. Do
not block on their answer.

Never change two things at once: if it starts working, you will not know which one fixed it, and
if it does not, you have two new suspects.

### 4. Instrument at the boundaries

Log or assert where data crosses a boundary: request in, service call, query, queue message,
response out. Not inside every function.

- Prefer adding one assertion over adding ten prints.
- Tag every temporary log with a unique prefix such as `[DEBUG-a4f2]`, so cleanup is one grep.
- Check the data shape first. Most "impossible" bugs are a shape or type mismatch, a `string`
  carrying a decimal, a timezone shift, or a null that was assumed present.
- For performance regressions, measure a baseline first (timing harness, profiler, query plan);
  logs and bisection come after.

### 5. Fix the cause

The fix addresses what the evidence shows, not what looks plausible. If the cause lives outside
the assigned scope, **report it**; do not patch around it (see `bug-policy` when it is available).

If a patch is genuinely unavoidable, say why and leave a `shortcut:` comment naming the limit and
when to revisit.

### 6. Keep the test

The red loop becomes a permanent test at the seam where behaviour is visible, not at the
internals. The test must exercise the same bug pattern as the call site. If the only available
seam is too shallow to reproduce that chain, say so: the missing seam is itself a finding, not a
reason to keep a test that proves nothing.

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

## Done when

- [ ] The original reproduction no longer reproduces (re-run the loop from step 1).
- [ ] The regression test fails without the fix and passes with it, or the missing seam is
      documented.
- [ ] Temporary `[DEBUG-...]` instrumentation and throwaway harnesses are removed.
- [ ] The confirmed cause is stated in the commit or PR message.

## Anti-patterns

- Changing several things and re-running the suite until it passes.
- "Printf everywhere" with no hypothesis to confirm.
- Fixing the symptom at the call site because the cause sits in another module.
- Declaring victory when the test passes but the reproduction was never replicated.
- Leaving debug output or throwaway scripts in the tree.

---
Adapted from `mattpocock/skills` -> `diagnosing-bugs` (MIT, Copyright (c) 2026 Matt Pocock).
