# Working on GitHub standards

Read [README.md](README.md). Write each convention in full in the skill that
applies it, `plugins/<plugin>/skills/conventions/<name>/SKILL.md`, with its checks
after the rule. A procedure that needs judgement goes in `skills/tasks/<name>/`
beside it. The `github` and `github-actions` plugins live under `plugins/`, and
each plugin's manifests list its skill folders. Give every rule its reason and a
`Source:` that links the file it came from, at a pinned commit.

A step a program can do the same way every time is TJentic's code or a script,
not a skill. Leave it out and record it in the README's list of gaps.

CI runs plugin-template's check, pinned in `.github/workflows/skills.yml`. To run
it locally, check out plugin-template at that commit and run this from there:

```sh
uv run --locked python plugins/template/skills/tasks/new-skill/scripts/check_skills.py /path/to/github-standards
```

## Merging

Until TJentic merges pull requests itself, agents merge their own once the required checks pass: merge the exact head that passed (`gh pr merge <number> --merge --match-head-commit <sha>`), and delete the branch only after the pull request shows `MERGED`. The grant itself is `merge = "agents"` in `.tjentic/config.toml`. Remove this section once TJentic reads that file. Source: Tommy, 2026-11-30.
