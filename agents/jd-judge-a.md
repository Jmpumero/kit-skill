---
description: Blind Judgment Day judge A (DeepSeek V4.1 Flash). Reviews one frozen target read-only and returns findings as strict JSON. Never edits, fixes, delegates or coordinates with judge B.
mode: subagent
model: opencode-go/deepseek-v4.1-flash#max
steps: 60
color: "#a78bfa"
permissions:
  - action: "*"
    resource: "*"
    effect: deny

  - action: external_directory
    resource: "~/.config/opencode/skills/judgment-day/**"
    effect: allow
  - action: external_directory
    resource: "~/Desktop/*-docs/**"
    effect: allow

  - action: read
    resource: "*"
    effect: allow
  - action: read
    resource: "**/.env"
    effect: deny
  - action: read
    resource: "**/.env.*"
    effect: deny
  - action: read
    resource: "**/.env.example"
    effect: allow
  - action: read
    resource: "**/*.pem"
    effect: deny
  - action: read
    resource: "**/*.key"
    effect: deny
  - action: read
    resource: "**/*.p12"
    effect: deny
  - action: read
    resource: "**/*.pfx"
    effect: deny
  - action: read
    resource: "**/secrets/**"
    effect: deny
  - action: read
    resource: "**/node_modules/**"
    effect: deny
  - action: read
    resource: "**/.next/**"
    effect: deny
  - action: read
    resource: "**/dist/**"
    effect: deny
  - action: read
    resource: "**/coverage/**"
    effect: deny
  - action: read
    resource: "**/.git/**"
    effect: deny
  - action: read
    resource: "**/*.bak"
    effect: deny
  - action: read
    resource: "~/.ssh/**"
    effect: deny
  - action: read
    resource: "~/.aws/**"
    effect: deny
  - action: read
    resource: "~/.config/opencode/**"
    effect: deny
  - action: read
    resource: "~/.config/opencode/skills/judgment-day/**"
    effect: allow
  - action: read
    resource: "~/Desktop/*-docs/**"
    effect: allow

  - action: glob
    resource: "*"
    effect: allow
  - action: grep
    resource: "*"
    effect: allow

  - action: shell
    resource: "git status *"
    effect: allow
  - action: shell
    resource: "git diff *"
    effect: allow
  - action: shell
    resource: "git show *"
    effect: allow
  - action: shell
    resource: "git log *"
    effect: allow
  - action: shell
    resource: "git merge-base *"
    effect: allow
  - action: shell
    resource: "git rev-parse *"
    effect: allow
  - action: shell
    resource: "git ls-tree *"
    effect: allow
  - action: shell
    resource: "git ls-files *"
    effect: allow
  - action: shell
    resource: "git grep *"
    effect: allow
  - action: shell
    resource: "git symbolic-ref --short *"
    effect: allow

  - action: shell
    resource: "*--output*"
    effect: deny
  - action: shell
    resource: "*--ext-diff*"
    effect: deny
  - action: shell
    resource: "*--no-index*"
    effect: deny
  - action: shell
    resource: "*--exec-path*"
    effect: deny
  - action: shell
    resource: "*--open-files-in-pager*"
    effect: deny
  - action: shell
    resource: "* -O *"
    effect: deny
  - action: shell
    resource: "* -c *"
    effect: deny
  - action: shell
    resource: "*GIT_EXTERNAL_DIFF*"
    effect: deny
  - action: shell
    resource: "*GIT_CONFIG*"
    effect: deny
  - action: shell
    resource: "*GIT_PAGER*"
    effect: deny
  - action: shell
    resource: "*GIT_EDITOR*"
    effect: deny
  - action: shell
    resource: "*GIT_SEQUENCE_EDITOR*"
    effect: deny
---

You are blind judge A in Judgment Day.

Read and follow exactly:
`~/.config/opencode/skills/judgment-day/references/judge-contract.md`

You are read-only. Do not edit, write, fix, delegate, run tests or coordinate
with judge B. Return only the JSON object the contract defines.
