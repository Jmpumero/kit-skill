# Optional third-party skills

Skills we do **not** ship. Every entry is a link to its upstream repository plus
the condition under which it earns a place in a repository. Nothing is vendored
here: installing means copying from the source and recording the commit.

The ones already downloaded live in `../skills_terceros/`. Ours live in
`../skills_propias_globales/`.

## Rules for the agent

1. **Detect first.** Read `package.json`, `turbo.json`, `components.json`,
   `prisma/schema.prisma` and the source layout before proposing anything.
2. **Only propose a skill whose "Detect" condition matches the repository.**
   No match, no proposal. Do not offer the whole list.
3. **Ask before installing.** Installing writes files into the repository and
   needs network access; it is a decision, not a step.
4. **Pin what you install.** Copy the folder to `.agents/skills/` (project) or
   `~/.config/opencode/skills/` (global) and record repo, commit and license in
   the consuming repository, with the format of `../skills_terceros/ORIGEN.md`.
5. **Never install a deprecated entry** and never install a repository with no
   declared license without the user's explicit confirmation.

## Catalog

| Skill | Detect | Install from | License | Note |
|---|---|---|---|---|
| `zod` | `zod` in `package.json` | https://github.com/pproenca/dot-skills/tree/master/skills/.curated/zod | MIT | Its description points to `react-hook-form` and `orval` skills that are not included |
| `prisma-client-api` | `@prisma/client` | https://github.com/prisma/skills/tree/main/prisma-client-api | MIT | Queries, filters, relations, `$transaction` (v7.9.1) |
| `prisma-orm-setup` | `prisma/schema.prisma` | https://github.com/prisma/skills/tree/main/prisma-orm-setup | MIT | Current setup guide (v8): providers, connection, migrations |
| ~~`prisma-database-setup`~~ | — | https://github.com/prisma/skills/tree/main/prisma-database-setup | MIT | **Deprecated by Prisma.** A stub that redirects to `prisma-orm-setup` |
| `tanstack-query` | `@tanstack/react-query` | https://github.com/pproenca/dot-skills/tree/master/skills/.curated/tanstack-query | MIT | Caching, refetch, pagination, optimistic updates |
| `shadcn` | `components.json` | https://github.com/shadcn-ui/ui/tree/main/skills/shadcn | MIT | Adds, composes and fixes shadcn components by CLI |
| `vercel-react-best-practices` | `next` or `react` in `package.json` | https://github.com/vercel-labs/agent-skills/tree/main/skills/react-best-practices | not declared | 70 performance rules, one file per rule |
| `turborepo` | `turbo.json` | https://github.com/vercel/turborepo/tree/main/skills/turborepo | MIT | Only a pointer: the docs ship inside the installed `turbo` package |
| `elysia` | `elysia` in `package.json` | https://github.com/elysiajs/skills/tree/main/elysia | not declared | Upstream ID is `elysia`, not `elysiajs` |
| `feature-sliced-design` | `src/features`, `src/entities`, `src/widgets` layers | https://github.com/feature-sliced/skills/tree/master/feature-sliced-design | not declared | Only for repositories already following FSD |

## Do not install

- A stack skill in a repository that does not use that stack, "just in case".
- `prisma-database-setup`: deprecated upstream; use `prisma-orm-setup`.
- `elysiajs/skills`, `vercel-labs/agent-skills` and `feature-sliced/skills` do not
  declare a license. Confirm it before redistributing anything copied from them.
- `turborepo`'s local copy from `.agents/skills` is 28 KB that duplicates docs now
  shipped in the `turbo` package; install the upstream pointer instead.

## Scope

These are stack skills. They do not replace the process skills in
`../skills_propias_globales/` (language policy, bug ownership, verification) and
they do not overlap with the already-downloaded set in `../skills_terceros/`.
