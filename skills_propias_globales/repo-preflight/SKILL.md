---
name: Repo Preflight
description: Hard-stop branch freshness check before any task: fetch the base branch, compare HEAD, and stop when the branch is behind
---

# Repository preflight

This is a hard stop, not a warning. Run it as the first action of any task in a
git repository, before reading the assignment in depth, editing, auditing or
running tests.

## 1. Resolve the base branch

- The project profile defines the base. For Apex Orders it is `origin/develop`.
- If the project does not define one, try `origin/develop`, then `origin/main`.
- If neither exists, or the repository is in detached HEAD, stop and ask.

## 2. Fetch and compare

```bash
git fetch origin
git rev-parse --verify origin/develop
git rev-list --count HEAD..origin/develop
```

- `HEAD..origin/develop` counts commits in the base that the current branch does
  not have. Any value greater than `0` means the branch is behind.
- Commits in `HEAD` that are not in the base are normal on a feature branch and
  do not block the task.

Also record:

```bash
git status --porcelain
git symbolic-ref --short -q HEAD
```

A dirty working tree or a detached HEAD is a separate stop condition; report it
and ask.

## 3. Stop when behind

If the branch is behind:

1. Do not start the task. Do not edit, audit, run tests or read the report in
   depth.
2. Report:

   ```md
   ## Preflight: branch is behind

   - Branch: <branch>
   - HEAD: <short sha>
   - Base: origin/develop <short sha>
   - Behind by: <N> commits
   - Working tree: clean | dirty
   - I stopped before starting. Nothing was read, edited or tested.
   - Sync options: merge (default for published branches) or rebase.
   - Tell me which one to use; I will not run it on my own.
   ```

3. Wait for the user's instruction.

## 4. Sync only when instructed

- **Published branch:** merge the base into the branch. Do not rebase; it
  rewrites published history and requires a force-push.
- **Unpublished branch:** rebase is allowed only with explicit user approval.
- On conflicts, **do not resolve them in bulk**. Work one conflict at a time:
  1. Show the conflicting hunk exactly as it is in the file, both sides.
  2. State which side you propose to keep and why (what breaks if the other side wins).
  3. Wait for the user's approval before editing the file.
  A generated artifact (the Prisma client, lockfiles, build output) is resolved by
  regenerating it, never by hand: say so and show the command.
- Do not commit the merge until every conflict has been approved and the checks pass.
- Never force-push, reset or rewrite history.

After syncing, run the preflight again. Only then start the task.

## 5. Historical audits

An audit of a specific commit or range is still a task on the current branch.
Stop if the branch is behind. Continue only when the user explicitly says the
audit is historical and accepts the stale base; record that in the report.

## 6. Unverifiable freshness

If `git fetch` fails, there is no network, the remote is unavailable or the base
cannot be determined, stop and report that freshness is unverifiable. Do not
assume the branch is current.
