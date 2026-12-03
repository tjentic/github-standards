---
name: style
description: Use when naming workflows, jobs, steps, inputs or variables, or when writing a run block or a comment in a workflow.
---

# GitHub Actions style

Owns naming, formatting and comments in workflow files.

- Give a workflow a short Title Case `name:`, such as `PR`, `CI` or `Release (Production)`. Write job ids in kebab-case, and give every job a sentence-case `name:` that says what it proves or does. Name each step, except a bare setup `uses:` or a self-evident one-line `run:`.
- Write the inputs and outputs of actions, reusable workflows and `workflow_dispatch` in kebab-case, and secrets and environment variables in SCREAMING_SNAKE_CASE.
- Start every multi-line bash `run:` block with `set -euo pipefail`.
- Write a YAML comment only for a reason the line cannot show, such as an ordering constraint or a platform limit.

```yaml
name: CI
jobs:
  unit-tests:
    name: Run unit tests
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - name: Run checks
        run: |
          set -euo pipefail
          npm run lint
          npm test
```

## Check

For each workflow, check the workflow, job and step names, the case of every input, output and variable, and the first line of each multi-line `run:`.
