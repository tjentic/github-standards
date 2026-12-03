---
name: testing
description: Use when writing or reviewing the test jobs of a workflow, the artifacts they upload, or the validation of the workflow files themselves.
---

# GitHub Actions testing

Owns validating workflow files, the layout of test jobs and the artifacts they upload.

- Validate every workflow in CI with `actionlint`, for correctness, and `zizmor`, for security. This repository's [reusable workflow](https://github.com/tjentic/github-standards/blob/main/.github/workflows/check-workflows.yml) runs both. After editing a workflow, run the same two checks locally first.
- Split test jobs by layer so a red check names the layer. Unit tests and container-backed integration tests run on the pull request, and end-to-end tests run against a deployed environment.
- Set `if-no-files-found` on every uploaded artifact, `error` for evidence and `warn` for diagnostics, and an explicit `retention-days`.
- Record an exception to a check, with its reason, where the tool reads it: `.github/zizmor.yml` for zizmor and `.github/actionlint.yaml` for actionlint.

```sh
uvx --from actionlint-py==1.7.12.25 actionlint
uvx zizmor==1.33.1 --persona pedantic .
```

## Check

After a workflow edit, check that both commands pass, and that each test job names its layer.
