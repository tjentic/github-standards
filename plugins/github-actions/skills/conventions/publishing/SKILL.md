---
name: publishing
description: Use when writing or reviewing a workflow that publishes a package or image, deploys, or releases from a tag.
---

# Publishing from GitHub Actions

Owns what a workflow publishes or deploys, what it releases from, and which credentials and environments it uses.

- Publish or deploy an immutable artifact that CI built and verified, such as an image digest (`repo@sha256:…`) or a versioned package; a mutable tag is only a label for it.
- Release production by pushing a semver tag (`v[0-9]+.[0-9]+.[0-9]+`). The release workflow's first job asserts the tag's commit is the latest green `ci.yml` run on `main`.
- Give each deploy target its own protected environment, holding that target's `vars`, secrets and protection rules. Production environments allow deployments from `v*` tags only.
- A job that pushes to a protected default branch takes its credential from an environment limited to that branch.

## Check

For each publish or deploy job, check what it publishes, that the commit passed CI, and which environment supplies its credential.
