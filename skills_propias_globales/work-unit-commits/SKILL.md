---
name: Work Unit Commits
description: Use when splitting work into commits or PRs, when a change approaches about 400 lines, or when deciding what belongs in the same commit. Triggers: commit splitting, work units, stacked PRs, chained PRs, reviewable commits, dividir commits.
---

# Work unit commits

A commit is one deliverable behavior, fix, migration or docs unit. A reviewer
should understand why it exists from its diff and message alone.

## Rules

| Rule | Requirement |
|---|---|
| Commit by work unit | One purpose per commit. Never split by file type (`models`, then `services`, then `tests`) when no slice works alone. |
| Tests with code | The test for a behavior travels in the same commit as the behavior. |
| Docs with the change | Docs travel with the feature or workflow they explain. |
| Tell a story | Applying only this commit must leave the repository coherent. |
| Rollback boundary | Name the files and behavior removable without reverting unrelated work. |
| Evidence | Record the focused test command and its exact result, or an explicit `N/A` with the reason. |
| Conventional message | `type(scope): outcome`, in English. The message explains the outcome, not the file list. |

The ~400 authored changed lines budget (additions plus deletions, generated
files excluded) is a **planning heuristic**, never a reason to delete comments,
blank lines, docs or tests, or to compress code. Slice by work unit; if the
correct solution exceeds the budget, say why and continue.

## Checklist before committing

- [ ] One clear purpose; the repo still makes sense after this commit alone.
- [ ] Tests or docs for this unit are included when they exist.
- [ ] Rollback boundary named.
- [ ] Focused test command and exact result recorded.
- [ ] Runtime or surface evidence recorded, or `N/A` with the reason.
- [ ] `git diff --stat` reviewed for files that do not belong to the unit.

## Splitting examples

| Weak split | Better split |
|---|---|
| `add models` | `feat(auth): add token validation model and tests` |
| `add services` | `feat(auth): wire token validation into login` |
| `add tests` | tests included with each behavior |
| `update docs` | docs included with the change they explain |

## Chained PRs

When the change exceeds the budget, choose one strategy and keep it:

| Situation | Action |
|---|---|
| ≤400 lines and focused | Single PR. |
| >400, each slice can land independently | Stacked PRs to the base branch. |
| >400, the feature must integrate before the base | Feature branch chain with a draft tracker PR. |
| Generated, vendor or migration diff cannot split | Ask the maintainer for `size:exception`. |
| No cohesive split fits after one honest pass | Deliver the best split, report the overage and recommend `size:exception`. |

Every child PR states its start, end, prior dependency, follow-up work and what
is out of scope. The dependency diagram marks the current PR with `📍`. A
polluted diff is a base bug: retarget or rebase until only this unit appears.

## Boundaries

- Planning a commit never authorizes it. Commit only with explicit approval,
  and never `git add -A` or `git add .`.
- A bug found outside the unit is reported, not bundled.
- A high-risk unit gets its own commit so it can be reviewed or reverted alone.
