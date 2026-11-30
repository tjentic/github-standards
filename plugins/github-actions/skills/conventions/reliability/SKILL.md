---
name: reliability
description: Use when writing or reviewing a workflow for concurrency, cancellation, timeouts or how a job reports failure.
---

# GitHub Actions reliability

Owns concurrency, cancellation, timeouts and how a failure is reported.

## Agreed

- Every workflow sets `concurrency:`. A verification workflow groups on
  `${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}` with
  `cancel-in-progress: true`, so a newer push cancels the superseded run. A deploy, apply or teardown uses
  one fixed group per environment with `cancel-in-progress: false`, and a teardown shares its preview's
  group. Why: cancelling a run that is changing infrastructure leaves it half done. Source: [TJ Agents
  `errors` contract](https://github.com/tj-agents/github-actions/blob/9c5bd2db704a5790e4fe8642a04b0b9239280442/.agents/github-actions/contract/errors/SKILL.md).
- A workflow that can cancel runs holding infrastructure state has an `if: cancelled()` job that releases
  the lock they leave behind. Source: [TJ Agents `errors` contract](https://github.com/tj-agents/github-actions/blob/9c5bd2db704a5790e4fe8642a04b0b9239280442/.agents/github-actions/contract/errors/SKILL.md).
- Every job that runs steps sets `timeout-minutes`. A job that calls a reusable workflow sets it inside the
  called workflow, because GitHub doesn't accept that key on the calling job. Why: a stuck job otherwise
  runs for the six-hour default. Source: [TJ Agents `errors` contract](https://github.com/tj-agents/github-actions/blob/9c5bd2db704a5790e4fe8642a04b0b9239280442/.agents/github-actions/contract/errors/SKILL.md).
- A job that depends on a deploy runs under
  `if: ${{ !cancelled() && needs.<job>.result == 'success' }}`. Source: [TJ Agents `errors`
  contract](https://github.com/tj-agents/github-actions/blob/9c5bd2db704a5790e4fe8642a04b0b9239280442/.agents/github-actions/contract/errors/SKILL.md).
- Report a failure with an `::error file=…::` annotation so it points at its cause. Source: [TJ Agents
  `errors` contract](https://github.com/tj-agents/github-actions/blob/9c5bd2db704a5790e4fe8642a04b0b9239280442/.agents/github-actions/contract/errors/SKILL.md).

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true
```

## Check

For each workflow, check its `concurrency:` group and whether it cancels, and that every job with steps has
`timeout-minutes`.
