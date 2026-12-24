---
name: commit
description: Always use this skill before you create or amend a Git commit, including during another task. Group changes into atomic commits and use Conventional Commits with emoji. Push only on explicit request.
---

# Commit

## Workflow

1. **Inspect.** Check `git status`, the staged and unstaged diffs, and untracked files. Read untracked files before staging them. Determine the requested scope and account for every change in it.
2. **Select.** Honor any paths or scope the user specified. Otherwise, if changes are already staged, commit the staged contents and leave unstaged and untracked changes alone. If nothing is staged, include all modified, deleted, and untracked files. If the selected scope is empty, report that there is nothing to commit and proceed to the push step only if requested.
3. **Group.** Split independent changes into atomic commits that each represent a coherent purpose. Keep dependent source, tests, and documentation together when they belong to the same change. Preserve the exact selected contents of partially staged files; use patch staging or another safe method when splitting them. If a safe split is impractical, keep the selected changes together.
4. **Commit.** Isolate each group in the index, inspect its staged diff, and commit it using the format below. Preserve staged and unstaged changes outside the group, including partially staged contents; use a temporary index or another safe method when needed. If a commit or hook fails, report the failure and leave the remaining changes available for inspection.
5. **Push.** If the user includes `--push` or otherwise explicitly requests a push, run `git push` after all selected changes have been committed (or when there is nothing to commit). Use the configured upstream unless the user specifies a destination. If there is no upstream or the push fails, report the error and leave the commits local. Never force-push unless explicitly requested. Skip this step if a commit fails.
6. **Report.** Check the final status and report the commit hashes, subjects, any selected changes left uncommitted, and the push result when requested.

## Message format

Use `type(scope)!: emoji description`, with a subject under 72 characters. Write the description in the imperative and explain the purpose when possible. Use a lowercase, hyphenated scope where meaningful; omit it for a global change. For a breaking change, add `!` and a `BREAKING CHANGE:` footer describing the impact.

| Type | Default emoji | Use |
|------|---------------|-----|
| `feat` | ✨ | New feature |
| `fix` | 🐛 | Bug fix |
| `docs` | 📝 | Documentation |
| `style` | 💄 | Formatting or code style |
| `refactor` | ♻️ | Restructuring without a feature or fix |
| `perf` | ⚡️ | Performance improvement |
| `test` | ✅ | Tests |
| `chore` | 🔧 | Tooling or maintenance |
| `ci` | 🚀 | CI/CD |
| `revert` | ⏪️ | Revert |

Use the default emoji or choose a more specific one from the [extended emoji reference](references/emoji.md).

Example: `fix(parser): 🐛 prevent memory leaks during rendering`
