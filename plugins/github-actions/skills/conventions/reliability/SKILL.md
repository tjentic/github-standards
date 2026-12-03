---
name: reliability
description: Use when writing or reviewing a workflow for concurrency, cancellation, timeouts or how a job reports failure.
---

# GitHub Actions reliability

Owns concurrency, cancellation, timeouts and how a failure is reported.

- Every workflow sets `concurrency:`. A verification workflow groups on `${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}` with `cancel-in-progress: true`. A deploy, apply or teardown uses one fixed group per environment with `cancel-in-progress: false`, and a teardown shares its preview's group.
- A workflow that can cancel runs holding infrastructure state has an `if: cancelled()` job that releases the lock they leave behind.
- Every job that runs steps sets `timeout-minutes`. A job that calls a reusable workflow sets it inside the called workflow, because GitHub doesn't accept that key on the calling job.
- A job that depends on a deploy runs under `if: ${{ !cancelled() && needs.<job>.result == 'success' }}`.
- Report a failure with an `::error file=…::` annotation so it points at its cause.

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true
```

## Check

For each workflow, check its `concurrency:` group and whether it cancels, and that every job with steps has `timeout-minutes`.
