---
name: authority
description: Use when running gh to read or change issues, pull requests, reviews or comments, to decide what you may write.
---

# GitHub authority

Owns what the agent may write on GitHub.

## Agreed

- Reading needs no authority. A comment, review, label, close or any other write needs the current
  conversation's authority for that target and that effect. Being asked to review does not authorize posting
  the review. Why: a write is visible to other people and goes out under the developer's name. Source: [TJ
  Agents GitHub collaboration skill](https://github.com/tj-agents/github/blob/8bf21b71ec4ef942c3a6c9ad40e46f1e81f23927/.agents/github/utility/collaboration/SKILL.md) ("A review request alone does not authorize posting").
- Never edit or delete an existing comment unless asked to. Why: other people may have read or answered it.
  Source: [TJ Agents GitHub collaboration skill](https://github.com/tj-agents/github/blob/8bf21b71ec4ef942c3a6c9ad40e46f1e81f23927/.agents/github/utility/collaboration/SKILL.md) ("The utility never edits or deletes existing
  comments").

## Check

Before a write with `gh`, check that the conversation authorizes this target and this effect.
