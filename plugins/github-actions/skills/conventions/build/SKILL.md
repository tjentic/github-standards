---
name: build
description: Use when choosing a workflow's runner, where it gets toolchain versions, or how it caches dependencies.
---

# GitHub Actions build

Owns runners, toolchain versions and caching.

- Run jobs on GitHub-hosted `ubuntu-latest` by default. A matrix adds `windows-latest` only for a cross-platform product.
- Take toolchain versions from files in the repository, such as `global-json-file`, `node-version-file` or `packageManager`, from the file itself, so the YAML repeats no number. Pin Terraform's version exactly.
- Cache dependencies with the setup action's built-in `cache:`. Use `actions/cache` only for what the setup actions cannot cache.

## Check

For each job, check its runner, that no version number is repeated from a repository file, and that caching uses the setup action's own option.
