---
name: dependency-selection
description: Use when choosing which action or reusable workflow a workflow should depend on.
---

# Choosing actions

Owns which actions and reusable workflows a workflow depends on.

- Prefer a first-party `actions/*` action, then the vendor's own action, such as `azure/*`, `docker/*` or `hashicorp/*`. A community action needs a stated reason.
- Prefer a short script over an action that does one small thing. Use `actions/github-script` for GitHub API calls.

## Check

For each `uses:` that isn't first-party or the vendor's, check that a reason is recorded and that no short script would do.
