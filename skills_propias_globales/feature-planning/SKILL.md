---
name: Feature Planning
description: Use when the request is to build or redesign something non-trivial, when architecture alternatives must be compared, or when the user asks to plan before touching code. Triggers: planificar, diseñar, diseñemos, arquitectura, plan.
---

# Feature Planning — explore, design, plan, then implement

A process for arriving at an implementation with the decisions already closed. The goal is not to
produce documents: it is to avoid writing code on top of assumptions.

**Base rule: do not assume. Ask.** Every time a real fork appears, put it to the user with
options; never pick one silently.

---

## 0. Sizing

| Size | Criterion | What happens |
|---|---|---|
| **Trivial** | Obvious change, one file, no design decisions (typo, text, one `if`, rename) | Straight ahead. Say what you touched and stop. |
| **Small** | 2–5 files, an existing pattern in the code, no new data or contracts | Just enough exploration + say what you are going to do + do it. No formal design phase. |
| **Medium / large** | New feature, module, service, integration, new table, contract change, anything crossing layers | The full process below. |

If you hesitate between small and medium, it is medium. If the user explicitly asks to design or
plan, it is medium even if it looks small.

Before phase 1:

- **Branch check.** If a branch-preflight skill exists (in this repo it is `repo-preflight`), run
  it: the branch must be current before you plan against it. Planning against stale code produces
  a plan for code that no longer exists. Without such a skill, verify yourself that the branch is
  up to date with its base.
- **Plan mode.** If the harness has one, phases 1–3 belong there. Do not create plan files unless
  the user asks; the design lives in the conversation.

---

## Phase 1 — Explore (change nothing)

Read before opining. From the repo, not from memory:

- **How the similar thing is built today.** The existing pattern beats the one you would invent.
- **Where each piece the change needs lives** (routes, data, queues, UI, config).
- **Project constraints**: architecture rules, multi-tenancy, permissions, naming conventions,
  data formats in transit, migrations, environments.
- **Who else uses what you are about to touch.** Callers, tests, fixtures, exports, configuration.
- **What can break**: data that gets destroyed or exposed, clients that stop working.

Output of this phase: a short map of "this exists, this is missing, this is reused". No proposals
yet.

Forbidden in this phase: editing files, "fixing something on the way", proposing the solution
before reading the code that conditions it.

A defect you find while exploring is **not** part of the design. Report it in three lines — use
`bug-policy` when it is available — and keep planning; it does not change the scope of what you are
designing.

## Delegation

Delegate only for a named reason; none holds by default.

| Reason | When it holds |
|---|---|
| Exploration | Understanding needs more than one inline batch (~3 calls, ~10k tokens) or more than ~5 sequential lookups. One read-only explorer returns a `path:line` map. Never delegate files you will read anyway before editing inline. |
| Parallel writers | Two or more independent units of behavior with disjoint edit surfaces, each several minutes of work (several files or ~100+ changed lines). A unit that depends on another is not independent. |
| Independent verifier | The change names a high-risk item: data, security, shared contracts, concurrency, delivery, or no test would catch a regression. Never for size or model price alone. |

File count, task size or price never decide delegation. When in doubt, work inline. A delegated
handoff names the exact files, the skill paths to load, and the verification commands.

---

## Phase 2 — Design

Present the design in the chat, not in a file, unless the user asks for a document. If they do, it
goes where phase 6 says.

### Model it as a decision tree

Every decision branches into the decisions that hang off it. The **frontier** is every decision
whose prerequisites are already settled: the questions you can ask *now* without guessing at
answers you have not heard yet.

Work the tree in **rounds**:

- Ask the whole frontier in one round. A question that depends on another question still open in
  this round belongs to a **later** round, not this one.
- Number the questions and give your recommended answer to each.
- Word each question so that "yes" accepts your recommendation.
- Wait for the answers before the next round. Recompute the frontier from what was settled.

Format:

```
❓ **Q1 — <question title>**
<question body: the options, the trade-offs, anything needed to answer>

➡️ <your recommendation and why, in one line>
```

### Facts are your job, never the user's

When a question needs a fact from the environment — a file, a migration, a test, a dependency, a
config value — go and find it. Do not ask the user for anything you can look up yourself. If the
lookup needs a sub-agent, dispatch one and keep asking the questions that do not depend on it.

### Each decision carries

1. **Why (rationale)** - the technical or business reason the option exists, stated up front.
2. **Pros** - what it buys, concretely.
3. **Cons** - what it costs, breaks, limits or leaves as debt.
4. **Example** - a short concrete example (code snippet, payload, SQL or flow) when it helps the user evaluate the option; omit only when a snippet would add nothing.
5. **A recommendation** with the reason in one line.

Never present an option as a bare sentence or a table cell: the user must be able to compare
alternatives on merits, not on labels. This applies to every phase, not only the design phase.

And always:

- **Data**: what is stored, where, with which uniqueness and lifecycle.
- **Contracts between pieces**: who produces, who consumes, in which format.
- **Permissions and multi-tenancy**: who may see or do what, and where that is enforced.
- **Errors and retries**: what is permanent, what is temporary, what is discarded.
- **What is out of scope** for this version, said explicitly.

If a decision depends on a user preference, ask **before** building on top of it.

---

## Phase 3 — Readiness gate ("≤1% ambiguity")

The user's approval criterion, and **not a measurable percentage** — never present it as a
calculation. Translate it to one question:

> Is there any open decision that could substantially change the solution?

If yes: list each one, propose an answer and wait; the design is not ready. If no: say so,
summarise what was agreed, and announce that the technical plan can start — without starting it.
Declaring a design ready with hidden material uncertainty is the serious failure of this process;
a minor, explicit one (a cosmetic detail, a value tuned while testing) is noted and does not block.

---

## Phase 4 — Technical plan ("stage 2" in the user's words)

Only when the user says so. It is an executable plan, not a second round of design. Shape it like
this:

```
## Goal
<one paragraph: what changes for the user>

## Files
| File | What changes |
|---|---|

## Order
1. <step> — depends on: <step or none>

## Data and contracts
<migration, payload shapes, queue messages, API changes>

## Errors
<what is permanent, what is temporary, what the user sees>

## Tests
<for every new surface (route, socket, queue, cron, migration, CLI) name the test that crosses it
end to end; then what else is tested and what stays uncovered. A surface without its test is a plan
that is not ready.>

## Risks and manual checks
<residual risk, how to validate by hand>

## Out of scope
<what this version does not do>
```

Still no code. A new decision at any phase — not only here — goes back to phase 2 with the user;
do not decide on the fly.

---

## Phase 5 — Implement

Only with explicit approval. Then:

- The smallest change that solves the complete problem: callers, tests and configuration included.
- Every new surface has one test that crosses it; `crossing-the-surface` owns the rule.
- No refactoring adjacent code, no "improving" what was not asked for.
- Errors and validation are not trimmed.
- A bug found is **reported**; it is not fixed on your own if it falls outside the scope.
- At the end: what was touched, what was verified, what was not checked and which risk remains.

---

## Phase 6 — Close out

- Decisions taken and why: if the project keeps a decision log or ADRs, record them there, in the
  project's own language and location.
- An approved design the user wants to keep: it goes to the project's user-documentation location,
  in the user's language — never into the repo unless they ask.
- No filler documentation and no summaries of the diff.

---

## Signs you are leaving the process

- You are writing code and questions are still open.
- You picked a behaviour or an abstraction because "it seems logical", without asking.
- You said "ready to implement" without listing what remains open.
- You started the technical plan without the user authorising it.
