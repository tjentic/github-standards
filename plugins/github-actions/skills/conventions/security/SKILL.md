---
name: security
description: Use when writing or reviewing a workflow or action for token permissions, action pinning, credentials, untrusted input or cloud sign-in.
---

# GitHub Actions security

Owns token permissions, action pinning, credentials, untrusted input and cloud sign-in.

- Set `permissions: contents: read` at the top of every workflow. A job that needs more restates its full list, `contents: read` included, because a job's block replaces the top-level one. An aggregate job sets `permissions: {}`. zizmor `excessive-permissions` flags a grant that is too broad; review the exact list yourself.
- Pin every `uses:` of a remote action or reusable workflow to a full commit SHA with a trailing `# vX.Y.Z` comment. Local `./` actions are exempt. Dependabot's `github-actions` ecosystem moves the pins. zizmor `unpinned-uses` flags a missing pin; review the version comment yourself.
- Set `persist-credentials: false` on every `actions/checkout` (zizmor `artipacked`).
- Pass an untrusted value (`github.event.*` text, `github.head_ref`, `inputs.*`) through `env:` and read it as an environment variable inside `run:` or `script:` (zizmor `template-injection`).
- Check out pull request code only from triggers that run without the base repository's secrets, so not `pull_request_target` (zizmor `dangerous-triggers`).
- Put a secret in the `env:` of the one step that uses it, at step level. An identifier that is not a credential, such as a tenant, subscription or client ID, is a `vars` entry.
- Sign in to a cloud with OIDC federation and no stored credential, and grant `id-token: write` only to the job that signs in.

```yaml
permissions:
  contents: read
jobs:
  check:
    name: Run the check
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - name: Check out the repository
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - name: Run the check
        env:
          API_TOKEN: ${{ secrets.API_TOKEN }}
          HEAD_REF: ${{ github.head_ref }}
        run: ./check "$HEAD_REF"
```

## Check

For each workflow under `.github/`, check its permissions, every pin and its version comment, each `checkout`, each `${{ }}` inside a script, and where each secret is set.
