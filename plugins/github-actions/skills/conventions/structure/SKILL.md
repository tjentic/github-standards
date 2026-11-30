---
name: structure
description: Use when deciding which workflow files a repository has, or whether to share steps as a composite action or a reusable workflow.
---

# Workflow structure

Owns which workflow files a repository has and how shared steps are reused.

## Agreed

- A library, tool or plugin has `ci.yml` and, if it publishes, `release.yml`. Source: [TJ Agents
  `structure` contract](https://github.com/tj-agents/github-actions/blob/9c5bd2db704a5790e4fe8642a04b0b9239280442/.agents/github-actions/contract/structure/SKILL.md).
- Share a step sequence that repeats across jobs as a composite action at
  `.github/actions/<kebab-name>/action.yml`. Share a whole job that several callers reuse as a reusable
  workflow (`on: workflow_call`), named `<verb>-<object>.yml`. Use a composite action where the caller's job
  name must stay the check's name. Why: a job that calls a reusable workflow reports its check as
  `<caller> / <called>`. Source: [TJ Agents `structure` contract](https://github.com/tj-agents/github-actions/blob/9c5bd2db704a5790e4fe8642a04b0b9239280442/.agents/github-actions/contract/structure/SKILL.md).

## Check

For a repeated step sequence or job, check that it is shared in the form that keeps the check names the
ruleset requires.
