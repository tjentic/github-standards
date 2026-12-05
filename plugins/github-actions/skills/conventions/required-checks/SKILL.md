---
name: required-checks
description: Use when adding, renaming or removing a CI job, choosing which checks a repository's ruleset requires, or skipping a CI job a change doesn't need.
---

# Required checks

Owns the one job the ruleset requires, and which gates a change runs.

- Make one aggregate job, such as `ci-complete`, the only check the ruleset requires, by its `name`, the check's context. It runs `if: always()`, lists every gate in `needs:`, and fails unless each result is `success`, or `skipped` for a gate whose `changes` output is `false`.
- Trigger a workflow with a required check on every pull request to the protected branch, with no workflow-level `paths:` or `paths-ignore:`.
- To skip a gate a change doesn't need, decide in a `changes` job that the gate and the aggregate job both need, with one output named after each skippable gate's job id. In a `pull_request` or `merge_group` run, it lists the files changed against the base, both paths of a rename included, and outputs `false` for a gate only when every listed file is in that gate's skip list. On any other event, with no base or with no files listed, it outputs nothing. The gate runs under `if: needs.changes.outputs.<gate> != 'false'`.
- A gate's skip list holds only files that gate never reads, and nothing under `.github/`, no build or dependency file and no source code.

## Check

Check that the workflow runs on every pull request with no path filter; that the aggregate job needs every gate and any `changes` job, and accepts `skipped` only for a gate whose output is `false`; that each skip list holds only files its gate never reads, and none of `.github/`, build, dependency or source files; and that the `changes` job outputs `false` only in a pull request or merge group run with a base and a non-empty file list that counts both sides of a rename.
