---
name: Judgment Day
description: Use only when the user explicitly asks for judgment day, dual review, adversarial review or "juzgar" a target. Two blind judges with different models review one frozen target; agreement blocks. Triggers: judgment day, revisión dual, dos jueces.
---

# Judgment day

Two blind judges, different models, same frozen target. **Agreement is the
signal:** only findings both judges confirm can block. The parent never fixes,
never commits and never launches a fixer.

**Cost:** two full reviews. This skill is opt-in; never start it on your own.

## 0. Judge check (round 1 only)

Skip this step when the user asked not to be interrupted, or when this is a
scoped re-judgment (round 2), which uses the models recorded in the ledger.

1. Read the `model:` line from `~/.config/opencode/agents/jd-judge-a.md` and
   `~/.config/opencode/agents/jd-judge-b.md`.
2. Ask with the `question` tool:

   ```
   Judges: A = <model A>, B = <model B>. Continue with these models?
   [Continue] [Change models] [Cancel]
   ```

3. On **Change models**: do not edit the files. Stop and show the two paths,
   the exact `model:` line in each, and this instruction: edit, save (OpenCode
   reloads agents on save) and say "ready". Then re-read both files to confirm
   the new lines before continuing.
4. On **Cancel**: stop.
5. If the two models are identical, say so in one line: corroboration is weaker
   because both judges share the same model.

## 1. Freeze the target

Run the branch preflight when the project defines a base branch and you are
judging the current branch tip: load `repo-preflight` and stop when the branch
is behind. For a historical commit or range, record that the base is
intentionally old and continue.

Supported targets:

- **Uncommitted:** `git status --porcelain`, `git diff | git hash-object --stdin`,
  `git diff --cached | git hash-object --stdin`. Record the three values.
  Untracked files are part of the target only if they are listed in
  `git status`.
- **Commit:** `git rev-parse <sha>`.
- **Range:** `git merge-base <base> <head>` and `git rev-parse <base> <head>`.
- **Branch vs base:** `git merge-base <base> <branch>` and
  `git rev-parse <branch>`.

Record the exact target in the ledger. Do not launch the judges until the
target is resolved.

## 2. Launch both judges in the same turn

Launch `jd-judge-a` and `jd-judge-b` with the runtime's subagent tool, **both in
the same message**, with the same target, scope and project skill paths. Each
judge reads `skills/judgment-day/references/judge-contract.md`; do not restate
the contract in the prompt.

Pass:

- the frozen target (range, commit, or uncommitted plus the recorded state);
- the repository path;
- the exact `SKILL.md` paths of the project skills that apply to the target;
- any authorized exclusion.

Do not read either result before both dispatches are sent. If a judge fails,
returns invalid JSON or reports an incomplete inspection, relaunch it once. If
it fails again, report the judgment as incomplete and stop: no partial judgment.

## 3. Merge

Normalize every finding by `location` and `claim`:

- Both judges report the same location and substantially the same failure:
  **confirmed**. If they disagree on severity, take the higher one and record
  both values in the ledger.
- Only one judge reports it: **suspect**. Never blocking.
- Same location with incompatible claims: **contradiction**. Escalate to the
  user; do not pick a side.
- Only `introduced` findings can block. `pre-existing` and `unknown` are
  advisory.
- Confirmed `CRITICAL` or `HIGH`: blocking. Everything else: advisory.

If both return no findings, the verdict is approved with zero findings.

## 4. Write the ledger

Path: `~/Desktop/code-audits/<repo>/judgment-<scope>-<YYYYMMDD-HHMM>.md`, with
`<repo>` from `git rev-parse --show-toplevel` basename. Sanitize `<scope>`
(`feature/web-push` becomes `feature-web-push`; use `uncommitted`, the commit
hash, or `range-<base>-<head>`).

The ledger is an English inter-agent artifact and reuses the report shape
`audit-fixer` already reads. Use exactly these sections:

```markdown
# Judgment Day Ledger

## Metadata
- Repository: <name and path>
- Target: <uncommitted | commit <sha> | range <base>..<head>>
- Base: <sha or n/a>
- HEAD: <sha>
- Round: 1 of 2
- Judges: jd-judge-a = <model>, jd-judge-b = <model>
- Method: read-only static review; no tests, builds or commands beyond read-only git
- Overall risk: CRITICAL | HIGH | MEDIUM | LOW | CLEAN

## Summary
- Confirmed: <n>
- Suspect: <n>
- Contradictions: <n>
- Info: <n>

## Findings
### [JD-001] <short title>
- Severity: CRITICAL | HIGH | MEDIUM | LOW | SUGGESTION
- Confirmed by: A + B
- Evidence class: deterministic | inferential
- Causal disposition: introduced | pre-existing | unknown
- Blocking: yes | no
- Location: `path:line`
- Problem: <what is wrong>
- Evidence: <exact symbols and conditions traced>
- Impact: <who breaks, what data or behavior is at risk>
- Recommended fix: <smallest concrete change>
- Verification: <exact command or scenario for the fixer>

## Suspects (one judge)
### [JD-002] <short title>
- Reported by: A | B
- Severity: ...
- Location: ...
- Claim: ...

## Contradictions
### [JD-003] <short title>
- A says: ...
- B says: ...
- Location: ...

## Info
<confirmed suggestions or non-blocking findings, or none>

## Round 2
<not run in round 1>

## Verdict
JUDGMENT: APPROVED ✅ | JUDGMENT: ESCALATED ⚠️
```

Never paste secret values. Write nowhere else.

## 5. Report to the user

In Spanish: target, judges and models, confirmed/suspect/contradiction counts,
top blocking findings, and the ledger path. End with the instruction to open
`audit-fixer` manually if they want corrections. Do not launch any fixer, do
not commit and do not push.

## 6. Round 2 — scoped re-judgment

Only when the user asks, with the ledger path and the fix range:

1. Read the ledger's `Judges:` line. If the current agent files no longer match
   those models, stop and ask: restore the recorded models, or start a new
   judgment day. Changing models mid-judgment is a new round 1.
2. Launch both judges again with only the requested IDs, their frozen rows and
   the fix delta. Tell them to return one resolution per ID: `verified`,
   `corroborated` or `regression`, and no new findings.
3. Append a `## Round 2` section to the ledger. Never rewrite round 1.
4. Verdict: every blocked ID verified and no regression means approved.
   Anything else is escalated.
5. No round 3 exists. If round 2 fails, the verdict is escalated.

## Verdict

Last line of the report:

```
JUDGMENT: APPROVED ✅
```

or

```
JUDGMENT: ESCALATED ⚠️
```

Informational only: it authorizes no commit, push, PR or release.

## Boundaries

- Read-only except the ledger under `~/Desktop/code-audits/`.
- No fixes, no staging, no commits, no fixer launched.
- No network beyond `git fetch` in the preflight.
- If a rule here conflicts with the project's `AGENTS.md`, the project wins and
  you say so.

## Failure modes

| Symptom | Action |
|---|---|
| Target changes while judges run | Recompute the recorded state; if it changed, discard both judgments and ask to rerun |
| One judge invalid or incomplete | Relaunch once, then declare the judgment incomplete |
| A judge hits the step cap and returns prose plus JSON | Extract the JSON object; if it is valid and `inspection.status` is `complete`, use it and note the cap in the ledger. Otherwise relaunch once with a narrower target |
| Judges contradict | Escalate; do not choose |
| User asks to change models mid-run | Stop; it is a new round 1 |
| Ledger path not writable | Report the exact error; do not write elsewhere |
