---
name: ship
description: Commit changes, push the branch, and open a PR with a Conventional Commit and Gitmoji title for later squash merging.
disable-model-invocation: true
---

# Ship

`$ship` authorizes committing, pushing, and opening a PR. Leave the PR open for the user to merge.

1. **Resolve the branches.** Identify the target repository, push remote, and base branch. Use the requested base, then an existing PR's base, then the repository default. If HEAD is detached or on the base or default branch, create a descriptive topic branch at HEAD before committing. If the destination is ambiguous, ask before publishing.
2. **Commit.** Follow `$commit` without `--push`, preserving the user's scope and staged selection. Stop on commit failure. A clean tree can still have commits to publish.
3. **Review the branch.** Fetch the base and inspect `git log <base>..HEAD` and `git diff <base>...HEAD` against the fetched ref. If the diff is empty, report that and stop. Run relevant checks and record results. Flag any results affected by uncommitted changes.
4. **Write the PR.** Summarize the whole diff in one imperative title using the `$commit` message format and emoji reference. Reuse a single commit's subject if it fits. For multiple commits, choose the type, scope, and Gitmoji for the main outcome. Follow the repository's PR template, otherwise use `$pr` if available or summarize the change, rationale, and verification. Include the `BREAKING CHANGE:` footer for breaking changes.
5. **Publish.** Push the topic branch to the intended head repository, setting its upstream on first push. Never force-push. Stop on failure. Verify the remote head matches local HEAD. Look up an open PR for that exact head repository, branch, and base. Create one if missing. Otherwise reuse it, preserving reviewer context and user edits when refreshing the title and body.
6. **Report.** Return the PR URL and title, base and head branches, commit hashes and subjects, push and check results, and any changes left uncommitted.

Example title — `fix(auth): 🐛 preserve the return URL after sign-in`
