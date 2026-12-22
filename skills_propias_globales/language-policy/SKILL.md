---
name: Language Policy
description: Language and documentation policy for every project: Spanish with the user, English for agents, skills and inter-agent artifacts, and Spanish user documentation outside version control
---

# Language and documentation policy

This policy applies to every agent and skill in every project.

## Rules

1. **Talk to the user in Spanish.** All prose addressed to the user is Spanish.
2. **New agents and skills are written in English.** Their prompt, frontmatter
   and supporting files are English.
3. **Inter-agent artifacts are written in English.** Audit reports, handoffs,
   verification logs, machine-readable status files and notes passed from one
   agent to another are English.
4. **User-facing documentation is written in Spanish and kept outside version
   control.** Guides, explanations, decision logs, summaries and teaching notes
   are Spanish. They live in the directory the project designates:
   - Apex Orders: `~/Desktop/apex-orders-docs/`.
   - Other projects: the local documentation directory defined by the project.
5. **Agents may read user documentation when relevant.** It is an input, not a
   target for translation.
6. **Do not translate existing documents retroactively.** Preserve the language
   a document was created in. If it was written in Spanish for the user, agents
   read it in Spanish.
7. **A document can serve both audiences.** If it is written for user approval
   (a plan, a proposal), write it in Spanish. If it is then passed to another
   agent, that agent produces its own English handoff.
8. **Code conventions win inside source files.** In Apex Orders: identifiers in
   English, comments and user-facing messages in Spanish, commit messages in
   English. This policy does not override the repo's code conventions.
9. **Never translate code, UI copy or fixture data just to satisfy this policy.**
   The product language and the repository conventions decide.

## Audience and language matrix

| Artifact | Language | Typical location |
| --- | --- | --- |
| Chat with the user | Spanish | conversation |
| Agent definitions | English | `.opencode/agents/`, `~/.config/opencode/agents/` |
| Skill definitions | English | `.opencode/skills/`, `~/.config/opencode/skills/` |
| Audit reports and handoffs | English | `~/Desktop/code-audits/<repo>/` |
| Verification logs and machine status | English | next to the audit or in the conversation |
| Plans and proposals for user approval | Spanish | conversation or plan files |
| User guides, explanations and decision logs | Spanish | `~/Desktop/apex-orders-docs/` |
| Code identifiers | English | source files |
| Code comments and UI strings | Spanish | source files (Apex Orders convention) |
| Commit messages | English | git history |

## "Outside version control"

A user document is outside version control when git does not track it. It may
live physically outside the repository (`~/Desktop/apex-orders-docs/`) or in an
ignored directory inside the working tree, if the project chooses that. What
matters is that it is never committed.

## When creating an agent or skill

1. Write the prompt, frontmatter and supporting files in English.
2. Add a description that tells the model when to use it.
3. State in the prompt that the agent talks to the user in Spanish.
4. If the agent writes reports or handoffs, state that they are English.
5. If the agent produces user documentation, state that it is Spanish and where
   it lives.

## Enforcement

- This skill is global. Load it at the start of every session.
- The global `AGENTS.md` repeats the three key rules so they survive even when
  the skill is not loaded.
- If a project needs a different user-documentation path, the project profile
  overrides the path, not the language rules.
