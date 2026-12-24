# Agent skills

## Install with the Skills CLI

List the available skills without installing them.

```sh
skills add idjoo/skills --list
```

Install all skills for your user account.

```sh
skills add idjoo/skills --global --skill '*'
```

To install only the commit skill for the current project, run this command.

```sh
skills add idjoo/skills --project --skill commit
```

## Automatic skills

The agent can select these skills during a task. You can also call them by name.

- [`$commit`](skills/commit/SKILL.md) creates or amends Git commits. It groups related changes and uses Conventional Commits with emoji. It pushes only on request.
- [`$memory`](skills/memory/SKILL.md) checks saved notes when they can affect a task. It changes notes only on request. It uses the `qmd` skill to search `~/.agents/memories/`.

## Manual skills

Call these skills by name to authorize publication.

- [`$ship`](skills/ship/SKILL.md) commits changes, pushes the branch, and creates or updates a pull request. It leaves the pull request open.
- [`$wrap-up`](skills/wrap-up/SKILL.md) ends a planning session. It pushes agreed architecture decision records to the default branch and publishes the specification and child tickets.
