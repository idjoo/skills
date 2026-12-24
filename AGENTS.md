# Maintain this repository

Keep each skill in `skills/<name>/`. Use the directory name as the `name` in
`SKILL.md`. Keep references and other resources with the skill that uses them.

When you add a skill or change how an agent selects it, follow the
[invocation guide](.agents/invocation.md). Update the skill instructions and
Codex settings together.

When you add, rename, remove, or change a skill, update the
[skill list](README.md). List each skill once under the correct invocation
type. Link its name to its `SKILL.md` and describe what it does.

Edit the repository files. Leave installation and updates to the Skills CLI.

## Verify changes

1. Run `skills add . --list` from the repository root. Check that each skill
   appears once and that its description matches its instructions.
2. Check each README link and compare the invocation type with both skill
   configuration files.
3. Run `git diff --check` and correct any whitespace errors.
