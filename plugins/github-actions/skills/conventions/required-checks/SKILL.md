---
name: required-checks
description: Use when adding, renaming or removing a CI job, or choosing which checks a repository's ruleset requires.
---

# Required checks

Owns the one job the ruleset requires, and which checks run on every pull request.

## Agreed

- Add one aggregate job, such as `ci-complete`, as the only check the ruleset requires. It runs
  `if: always()`, lists every gate in `needs:`, and fails unless each result is `success`. The ruleset requires that job's `name`, which is the check's
  context. Why: a job can be
  added or removed without editing the ruleset, and a skipped gate must not count as a pass. Source: [TJ
  Agents `testing` contract](https://github.com/tj-agents/github-actions/blob/9c5bd2db704a5790e4fe8642a04b0b9239280442/.agents/github-actions/contract/testing/SKILL.md).
- Run every required check on every pull request, with no path filters. Why: a required check that doesn't
  run leaves the pull request waiting forever, and it can never merge. Source: [TJ Agents merge-policy
  skill](https://github.com/tj-agents/github-actions/blob/9c5bd2db704a5790e4fe8642a04b0b9239280442/.agents/github-actions/utility/merge-policy/SKILL.md) ("Every check it requires must run on every PR, without path
  filters").

```yaml
  ci-complete:
    name: All checks passed
    if: always()
    needs: [skills, workflows]
    runs-on: ubuntu-latest
    timeout-minutes: 5
    permissions: {}
    steps:
      - name: Fail unless every check succeeded
        env:
          RESULTS: ${{ join(needs.*.result, ' ') }}
        run: |
          set -euo pipefail
          for result in $RESULTS; do
            [ "$result" = success ] || exit 1
          done
```

## Check

Check that the aggregate job lists every gate in `needs:`, and that no required check sits behind a path
filter or a condition that can skip it.
