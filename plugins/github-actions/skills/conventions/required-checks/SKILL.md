---
name: required-checks
description: Use when adding, renaming or removing a CI job, choosing which checks a repository's ruleset requires, or skipping a CI job a change doesn't need.
---

# Required checks

Owns the one job the ruleset requires, and which gates a change runs.

- Make one aggregate job, such as `ci-complete`, the only check the ruleset requires, by its `name`, the check's context. It runs `if: always()`, lists every gate in `needs:`, and fails on any result other than `success` or `skipped`.
- Trigger a workflow with a required check on every pull request, with no workflow-level `paths:` or `paths-ignore:`.
- To skip a gate a change doesn't need, decide in a `changes` job that the gate and the aggregate job both need. It reads only the files the run changes against its base, and outputs `false` for a gate only when every changed file is in that gate's skip list. The gate runs under `if: needs.changes.outputs.<gate> != 'false'`.
- Keep `.github/`, build and dependency files and source code out of every skip list. Output nothing when there is no base to compare, so every gate runs.

## Check

Check that the aggregate job needs every gate and any `changes` job and accepts only `success` and `skipped`, that no workflow with a required check filters by path, and that each skipped gate's condition reads only a `changes` output compared with `'false'`.
