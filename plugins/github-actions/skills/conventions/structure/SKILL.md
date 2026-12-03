---
name: structure
description: Use when deciding which workflow files a repository has, or whether to share steps as a composite action or a reusable workflow.
---

# Workflow structure

Owns which workflow files a repository has and how shared steps are reused.

- A library, tool or plugin has `ci.yml` and, if it publishes, `release.yml`.
- Share a step sequence that repeats across jobs as a composite action at `.github/actions/<kebab-name>/action.yml`. Share a whole job that several callers reuse as a reusable workflow (`on: workflow_call`), named `<verb>-<object>.yml`.
- Use a composite action where the caller's job name must stay the check's name, because a job that calls a reusable workflow reports its check as `<caller> / <called>`.

## Check

For a repeated step sequence or job, check that it is shared in the form that keeps the check names the ruleset requires.
