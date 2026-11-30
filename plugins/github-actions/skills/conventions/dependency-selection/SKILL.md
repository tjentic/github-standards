---
name: dependency-selection
description: Use when choosing which action or reusable workflow a workflow should depend on.
---

# Choosing actions

Owns which actions and reusable workflows a workflow depends on.

## Agreed

- Prefer a first-party `actions/*` action, then the vendor's own action, such as `azure/*`, `docker/*` or
  `hashicorp/*`. A community action needs a stated reason. Why: each action runs with the job's permissions,
  so each one added is code to trust. Source: [TJ Agents `libraries`
  contract](https://github.com/tj-agents/github-actions/blob/9c5bd2db704a5790e4fe8642a04b0b9239280442/.agents/github-actions/contract/libraries/SKILL.md).
- Prefer a short script over an action that does one small thing. Use `actions/github-script` for GitHub API
  calls. Source: [TJ Agents `libraries` contract](https://github.com/tj-agents/github-actions/blob/9c5bd2db704a5790e4fe8642a04b0b9239280442/.agents/github-actions/contract/libraries/SKILL.md).

## Check

For each `uses:` that isn't first-party or the vendor's, check that a reason is recorded and that no short
script would do.
