# Skill invocation

Choose whether the agent can select the skill during another task or the user
must call it by name. Use the same setting in Claude Code and Codex.

| Invocation | `SKILL.md` front matter | `agents/openai.yaml` |
| --- | --- | --- |
| Automatic | Omit `disable-model-invocation` | Set `policy.allow_implicit_invocation` to `true` |
| Manual | Set `disable-model-invocation` to `true` | Set `policy.allow_implicit_invocation` to `false` |

For every skill, set `interface.display_name` and `interface.short_description`
in `agents/openai.yaml`. Use a short name and a one-line summary for the skill
picker.

## Automatic skills

Start the description with the action or condition that calls for the skill.
Include each distinct case, even when the action is part of a larger task.
For example, creation and amendment of a Git commit both require
[`$commit`](../skills/commit/SKILL.md).

Automatic selection is optional. If a workflow requires a skill, tell the
agent when to load and follow it in the workflow instructions. For example,
[`$ship`](../skills/ship/SKILL.md) calls `$commit` before it pushes the branch.

## Manual skills

Use manual invocation when the user must choose when to start the workflow.
Write a one-line description for the user. Name the actions that the user
authorizes, including what the skill publishes and where.

Keep manual skills as entry points. If another workflow needs part of a
manual skill, put the shared steps in an automatic skill or a reference file.
