---
name: publishing
description: Use when writing or reviewing a workflow that publishes a package or image, deploys, or releases from a tag.
---

# Publishing from GitHub Actions

Owns what a workflow publishes or deploys, what it releases from, and which credentials and environments
it uses.

## Agreed

- Publish or deploy an immutable artifact that CI built and verified, such as an image digest
  (`repo@sha256:…`) or a versioned package, never a mutable tag. Why: what was verified is what ships.
  Source: [TJ Agents `domain-design` contract](https://github.com/tj-agents/github-actions/blob/9c5bd2db704a5790e4fe8642a04b0b9239280442/.agents/github-actions/contract/domain-design/SKILL.md).
- Release production by pushing a semver tag (`v[0-9]+.[0-9]+.[0-9]+`). The release workflow's first job
  asserts the tag's commit is the latest green `ci.yml` run on `main`. Source: [TJ Agents `domain-design`
  contract](https://github.com/tj-agents/github-actions/blob/9c5bd2db704a5790e4fe8642a04b0b9239280442/.agents/github-actions/contract/domain-design/SKILL.md).
- Give each deploy target its own protected environment, holding that target's `vars`, secrets and
  protection rules. Production environments allow deployments from `v*` tags only. Source: [TJ Agents
  `domain-design` contract](https://github.com/tj-agents/github-actions/blob/9c5bd2db704a5790e4fe8642a04b0b9239280442/.agents/github-actions/contract/domain-design/SKILL.md).
- A job that pushes to a protected default branch takes its credential from an environment limited to that
  branch. Why: a workflow on any other branch cannot read the credential. Source: [TJ Agents merge-policy
  skill](https://github.com/tj-agents/github-actions/blob/9c5bd2db704a5790e4fe8642a04b0b9239280442/.agents/github-actions/utility/merge-policy/SKILL.md) ("a write deploy key whose private key is a secret of an
  environment limited to the default branch").

## Check

For each publish or deploy job, check what it publishes, that the commit passed CI, and which environment
supplies its credential.
