---
name: required-checks
description: Use when adding, renaming or removing a CI job, or choosing which checks a repository's ruleset requires.
---

# Required checks

Owns the one job the ruleset requires, and which checks run on every pull request.

- Make one aggregate job, such as `ci-complete`, the only check the ruleset requires, by its `name`, the check's context. It runs `if: always()`, lists every gate in `needs:`, and fails unless each result is `success`.
- Run every required check on every pull request, unfiltered by path.

## Check

Check that the aggregate job lists every gate in `needs:`, and that every required check runs on every pull request, past any path filter or condition.
