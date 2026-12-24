---
name: wrap-up
description: Finish grilling by pushing agreed ADRs to the default branch and publishing the spec and its child tickets.
disable-model-invocation: true
---

# Wrap Up

Use `$wrap-up` as the reply to the final grilling question. An optional issue key or URL selects an existing parent, e.g. `$wrap-up PAY-123`. Plain “shared” confirms understanding only.

Explicit invocation approves the ADR push, spec, test seams, ticket breakdown, and publication in one pass. Choose routine details from project precedent. Ask only about unresolved decisions. Stop after publication, before implementation.

## Resolve the plan

1. Reconstruct the agreed scope, decisions, and exclusions from the conversation. Check the code, glossary, and existing ADRs. If a consequential decision is still open, ask only about that decision and wait. Never infer agreement from a recommendation alone.
2. Read the repository's tracker instructions and inspect comparable work. Resolve the project, parent and child types, triage labels, and dependency conventions. Read any supplied parent and its comments. Otherwise reuse a matching spec or plan to create one as the parent. Resolve ambiguous matches before writing.

## Publish in order

1. **ADRs.** Review the session's ADR changes and record any missing architectural decisions that warrant an ADR under project conventions. Include pending ADR commits from a previous attempt. Skip this step if no ADR changes or commits remain to publish. Verify the checked-out branch is the remote's actual default and inspect every outgoing commit. Stop if a push would include unrelated commits or target another branch. Use `$commit --push` scoped to the session's ADR changes, preserving unrelated staged and unstaged work. Verify the commits reached the default branch before publishing the spec. Stop on failure.
2. **Spec.** Publish the problem and solution from the user's perspective, numbered user stories, implementation decisions, testing decisions, exclusions, and relevant notes. Link the ADRs. Prefer the fewest high-level test seams that exercise observable behavior, citing existing tests as precedent. Preserve existing parent content when adding the spec. Capture the resulting parent reference.
3. **Tickets.** Split the spec into independently verifiable vertical slices small enough for one agent session each. For a broad mechanical migration, sequence expansion, migration batches, and cleanup. Give each ticket an outcome, checkable acceptance criteria, and only genuine blockers. Check that every in-scope story is covered and dependencies are acyclic.
4. **Hierarchy.** Publish blockers first. Use native children of the spec under the repository's convention, such as Jira Task → Sub-task, Jira Epic → Story, or GitHub issue → sub-issue. Set blocking links separately from parentage. Use the project's equivalent of `ready-for-agent`. If a required relationship is unsupported and no fallback is documented, ask how to represent it before creating loose issues. For a local tracker, write one file per ticket under `.scratch/<feature-slug>/issues/`, numbered from `01`, with the spec reference and blockers in each file.

## Verify and stop

Read back the parent, children, and blocking links. On a retry, match existing work by scope and parent, then complete only missing steps. Report the ADR commit hashes and push result, spec link, and child references with blockers. Identify any partial failure and leave the parent open.
