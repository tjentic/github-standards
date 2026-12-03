---
name: required-checks
description: Use when adding, renaming or removing a CI job, or choosing which checks a repository's ruleset requires.
---

# Required checks

Owns the one job the ruleset requires, and which checks run on every pull request.

- Add one aggregate job, such as `ci-complete`, as the only check the ruleset requires, by its `name`, which is the check's context. It runs `if: always()`, lists every gate in `needs:`, and fails unless each result is `success`.
- Run every required check on every pull request, with no path filters.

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

Check that the aggregate job lists every gate in `needs:`, and that no required check sits behind a path filter or a condition that can skip it.
