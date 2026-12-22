# Install runbook (for the coding agent)

You are reading this kit because the user asked you to install it as their global setup. Follow
these steps in order. Talk to the user in Spanish; at the end report what you installed, updated,
skipped or backed up.

The kit contains:

- `skills_propias_globales/` — our process skills (always install).
- `agents/` — OpenCode agent definitions (OpenCode only; see the table for other harnesses).
- `AGENTS.md` — portable global instructions (install or merge; see conflicts below).
- `skills_terceros/` — third-party skills pinned in `skills_terceros/ORIGEN.md` (install them too,
  but verify upstream first). Keep their license files.
- `skills_opcionales/CATALOGO.md` — links only, not installed by this runbook.

Never modify or copy `opencode.json`, `cli.json`, `service.json` or any credentials. Do not modify
the kit contents; if upstream has a newer version, report it.

## 1. Detect the harness and the global directory

| Harness | Global skills | Global agents | Global instructions |
| --- | --- | --- | --- |
| OpenCode | `~/.config/opencode/skills/<name>/SKILL.md` | `~/.config/opencode/agents/<name>.md` | `~/.config/opencode/AGENTS.md` |
| Claude Code | `~/.claude/skills/<name>/SKILL.md` | not supported (skip, tell the user) | `~/.claude/CLAUDE.md` (short reminders only) |
| Codex / AGENTS.md-only | not loaded on demand: convert to compact sections (max ~15 lines each) | not supported | global `AGENTS.md` |
| Cursor | not supported without manual conversion to `.cursor/rules/*.mdc` | not supported | — |

On Windows `~` means `%USERPROFILE%`. `adapters/` has the per-harness notes. If the harness is not
OpenCode, tell the user what is lost before copying: `judgment-day` needs the two judge agents and
a question tool, and without them it does not run. If you cannot tell which harness is in use, ask.

## 2. Install our skills

For every folder in `skills_propias_globales/`, copy the whole folder (including `references/`) to
`<global skills>/<name>/`. Copy folders, never the kit manifests, and do not rename skills.

## 3. Install the agents (OpenCode only)

On OpenCode, copy every `*.md` from `agents/` to `~/.config/opencode/agents/`. On other harnesses
skip this step and say so.

Then check the judge models: `jd-judge-a` and `jd-judge-b` carry `model: opencode-go/...` as an
example. If the target provider does not expose those IDs, change `model:` to one it does expose,
or remove the line to inherit the session model. Do not leave both judges on the same model without
warning the user that corroboration is weaker. Agent permissions assume `~/Desktop/code-audits/`
(audit reports) and `~/Desktop/*-docs/` (decision logs); if the machine has no `~/Desktop`, adjust
those paths.

## 4. Install the third-party skills (verify upstream first)

Install every folder in `skills_terceros/` the same way as step 2, after checking upstream:

1. For each row in `skills_terceros/ORIGEN.md`, run `git ls-remote <repository> HEAD` and compare
   the short SHA with the `Commit` column. If offline or `git` is unavailable, install the pinned
   copy and tell the user the upstream check was skipped.
2. Same commit: install the pinned folder as is.
3. Different commit: fetch the listed path at the new HEAD (sparse clone or GitHub raw/API) and
   compare it with the pinned copy. If the skill files are unchanged, install the pinned copy and
   mention the new commit. If they changed, review the diff, confirm the license and all listed
   files still exist, install the new files and report the new commit so the kit can be updated.
   If the new version is broken or unclear, install the pinned copy and tell the user.
4. The five wondelai skills (`clean-code`, `refactoring-patterns`, `clean-architecture`,
   `software-design-philosophy`, `domain-driven-design`) are one commit and cite each other: install
   them together. Keep `frontend-design/LICENSE.txt`. `web-design-guidelines` never downloads rules
   from the network at runtime; its rules live in `references/command.md`.

## 5. Install `AGENTS.md` and resolve conflicts

Copy `AGENTS.md` from the kit root to the global location in the table (OpenCode:
`~/.config/opencode/AGENTS.md`). It is the portable version of the user's global instructions: the
base branch and the project docs directory are defined by the project profile, not hard-coded.

If any target file or folder already exists, never overwrite it silently: show the difference and
ask the user, or back up the existing file outside the skills directory (for example
`~/.config/opencode/.backups/<name>-<date>`) before replacing it. If the user prefers to keep an
existing `AGENTS.md`, merge only the kit rules that are missing and say which ones you added; do
not delete their rules.

## 6. Finish

- Restart or reload the session so the harness discovers the skills and agents.
- Report to the user, in Spanish: folders/files installed, existing items backed up or skipped,
  upstream check results (unchanged / updated old → new commit / skipped offline), and any model or
  path adjustments still needed.
- Do not commit anything unless the user asks.
