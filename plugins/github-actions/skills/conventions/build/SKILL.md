---
name: build
description: Use when choosing a workflow's runner, where it gets toolchain versions, or how it caches dependencies.
---

# GitHub Actions build

Owns runners, toolchain versions and caching.

## Agreed

- Run jobs on GitHub-hosted `ubuntu-latest` by default. A matrix adds `windows-latest` only for a
  cross-platform product. Source: [TJ Agents `build` contract](https://github.com/tj-agents/github-actions/blob/9c5bd2db704a5790e4fe8642a04b0b9239280442/.agents/github-actions/contract/build/SKILL.md).
- Take toolchain versions from files in the repository, such as `global-json-file`, `node-version-file` or
  `packageManager`, never from a number repeated in the YAML. Pin Terraform's version exactly. Why: a
  version written twice drifts apart. Source: [TJ Agents `build` contract](https://github.com/tj-agents/github-actions/blob/9c5bd2db704a5790e4fe8642a04b0b9239280442/.agents/github-actions/contract/build/SKILL.md).
- Cache dependencies with the setup action's built-in `cache:`. Use `actions/cache` only for what the setup
  actions cannot cache. Source: [TJ Agents `build` contract](https://github.com/tj-agents/github-actions/blob/9c5bd2db704a5790e4fe8642a04b0b9239280442/.agents/github-actions/contract/build/SKILL.md).

## Check

For each job, check its runner, that no version number is repeated from a repository file, and that caching
uses the setup action's own option.
