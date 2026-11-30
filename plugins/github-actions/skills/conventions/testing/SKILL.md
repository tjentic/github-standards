---
name: testing
description: Use when writing or reviewing the test jobs of a workflow, the artifacts they upload, or the validation of the workflow files themselves.
---

# GitHub Actions testing

Owns validating workflow files, the layout of test jobs and the artifacts they upload.

## Agreed

- Validate every workflow in CI with `actionlint`, for correctness, and `zizmor`, for security. This
  repository's [reusable workflow](https://github.com/tjentic/github-standards/blob/main/.github/workflows/check-workflows.yml) runs both. After
  editing a workflow, run the same two checks locally first. Why: a broken workflow only shows its error
  once it runs. Source: [TJ Agents `testing` contract](https://github.com/tj-agents/github-actions/blob/9c5bd2db704a5790e4fe8642a04b0b9239280442/.agents/github-actions/contract/testing/SKILL.md); actionlint; zizmor.
- Split test jobs by layer so a red check names the layer. Unit tests and container-backed integration tests
  run on the pull request, and end-to-end tests run against a deployed environment. Source: [TJ Agents
  `testing` contract](https://github.com/tj-agents/github-actions/blob/9c5bd2db704a5790e4fe8642a04b0b9239280442/.agents/github-actions/contract/testing/SKILL.md).
- Set `if-no-files-found` on every uploaded artifact, `error` for evidence and `warn` for diagnostics, and an
  explicit `retention-days`. Why: a missing file otherwise passes silently, and artifacts count against
  storage until they expire. Source: [TJ Agents `testing` contract](https://github.com/tj-agents/github-actions/blob/9c5bd2db704a5790e4fe8642a04b0b9239280442/.agents/github-actions/contract/testing/SKILL.md).
- Record an exception to a check where the tool reads it, with its reason: `.github/zizmor.yml` for
  zizmor and `.github/actionlint.yaml` for actionlint. Source: [TJ Agents `testing`
  contract](https://github.com/tj-agents/github-actions/blob/9c5bd2db704a5790e4fe8642a04b0b9239280442/.agents/github-actions/contract/testing/SKILL.md) ("exact baselines with reasons").

```sh
uvx --from actionlint-py==1.7.12.25 actionlint
uvx zizmor==1.33.1 --persona pedantic .
```

## Check

After a workflow edit, check that both commands pass, and that each test job names its layer.
