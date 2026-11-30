---
name: security
description: Use when writing or reviewing a workflow or action for token permissions, action pinning, credentials, untrusted input or cloud sign-in.
---

# GitHub Actions security

Owns token permissions, action pinning, credentials, untrusted input and cloud sign-in.

## Agreed

- Set `permissions: contents: read` at the top of every workflow. A job that needs more restates its full
  list, `contents: read` included, because a job's block replaces the top-level one. An aggregate job sets
  `permissions: {}`. zizmor `excessive-permissions` flags a grant that is too broad; review the exact list
  yourself. Why: a token that can do less does less harm when a step is compromised. Source: [TJ Agents
  `security` contract](https://github.com/tj-agents/github-actions/blob/9c5bd2db704a5790e4fe8642a04b0b9239280442/.agents/github-actions/contract/security/SKILL.md); GitHub Actions secure-use reference.
- Pin every `uses:` of a remote action or reusable workflow to a full commit SHA with a trailing
  `# vX.Y.Z` comment, never a branch or tag. Local `./` actions are exempt. Dependabot's `github-actions` ecosystem moves the pins. Why: a
  moved tag ran attacker code in the tj-actions/changed-files compromise. zizmor `unpinned-uses` flags a
  missing pin; review the version comment yourself. Source: [TJ Agents `security`
  contract](https://github.com/tj-agents/github-actions/blob/9c5bd2db704a5790e4fe8642a04b0b9239280442/.agents/github-actions/contract/security/SKILL.md); GitHub changelog, 2025-08-15 (SHA-pinning policy).
- Set `persist-credentials: false` on every `actions/checkout`. Why: a stored token is readable by every
  later step. zizmor `artipacked` flags it. Source: [TJ Agents `security`
  contract](https://github.com/tj-agents/github-actions/blob/9c5bd2db704a5790e4fe8642a04b0b9239280442/.agents/github-actions/contract/security/SKILL.md).
- Pass an untrusted value (`github.event.*` text, `github.head_ref`, `inputs.*`) through `env:`, never as
  `${{ }}` inside `run:` or `script:`. Why: GitHub pastes the value into the script before it runs, so the
  text can become code. zizmor `template-injection` flags it. Source: [TJ Agents `security`
  contract](https://github.com/tj-agents/github-actions/blob/9c5bd2db704a5790e4fe8642a04b0b9239280442/.agents/github-actions/contract/security/SKILL.md); GitHub Actions secure-use reference.
- Never use `pull_request_target` to check out pull request code. Why: that trigger runs with the base
  repository's secrets, so a pull request could run its own code with them. zizmor `dangerous-triggers` flags
  it. Source: [TJ Agents `security` contract](https://github.com/tj-agents/github-actions/blob/9c5bd2db704a5790e4fe8642a04b0b9239280442/.agents/github-actions/contract/security/SKILL.md); GitHub Actions secure-use
  reference.
- Put a secret in the `env:` of the one step that uses it, never in workflow-level `env:`. An identifier
  that is not a credential, such as a tenant, subscription or client ID, is a `vars` entry, not a secret. Why:
  workflow-level `env:` hands the secret to every step. Source: [TJ Agents `security`
  contract](https://github.com/tj-agents/github-actions/blob/9c5bd2db704a5790e4fe8642a04b0b9239280442/.agents/github-actions/contract/security/SKILL.md).
- Sign in to a cloud with OIDC federation and no stored credential, and grant `id-token: write` only to the
  job that signs in. Why: nothing long-lived is left to leak. Source: [TJ Agents `security`
  contract](https://github.com/tj-agents/github-actions/blob/9c5bd2db704a5790e4fe8642a04b0b9239280442/.agents/github-actions/contract/security/SKILL.md); GitHub Actions OIDC references.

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

For each workflow under `.github/`, check its permissions, every pin and its version comment, each
`checkout`, each `${{ }}` inside a script, and where each secret is set.
