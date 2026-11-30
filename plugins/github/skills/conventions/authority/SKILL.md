---
name: authority
description: Use when running gh to read or change issues, pull requests, reviews or comments, to decide which account to use and what you may write.
---

# GitHub authority

Owns which account the agent uses on GitHub and what it may write with it.

## Agreed

- Use the developer's own signed-in `gh`. Never read, export or replace a token, and never switch accounts
  or widen a token's scope to get past a permission error. Report the error instead. Why: the error marks a
  limit the developer set, and going around it spends access nobody granted. Source: [TJ Agents GitHub
  collaboration skill](https://github.com/tj-agents/github/blob/8bf21b71ec4ef942c3a6c9ad40e46f1e81f23927/.agents/github/utility/collaboration/SKILL.md) ("Use native gh authentication
  without exporting, reading or replacing tokens").
- Don't retry a permission, validation or rate-limit error automatically. Why: the same request gets the
  same answer, and only the developer can change a permission or choose to wait. Source: [TJ Agents GitHub
  collaboration skill](https://github.com/tj-agents/github/blob/8bf21b71ec4ef942c3a6c9ad40e46f1e81f23927/.agents/github/utility/collaboration/SKILL.md) ("Permission, validation and
  rate-limit errors stop without automatic retry, account switching or scope expansion").
- Reading needs no authority. A comment, review, label, close or any other write needs the current
  conversation's authority for that target and that effect. Being asked to review does not authorize posting
  the review, and approving or requesting changes each need authority for that event. Why: a write is
  visible to other people and goes out under the developer's name. Source: [TJ Agents GitHub collaboration
  skill](https://github.com/tj-agents/github/blob/8bf21b71ec4ef942c3a6c9ad40e46f1e81f23927/.agents/github/utility/collaboration/SKILL.md) ("A review request alone does not authorize
  posting").
- Never edit or delete an existing comment unless asked to. Why: other people may have read or answered it.
  Source: [TJ Agents GitHub collaboration skill](https://github.com/tj-agents/github/blob/8bf21b71ec4ef942c3a6c9ad40e46f1e81f23927/.agents/github/utility/collaboration/SKILL.md) ("The
  utility never edits or deletes existing comments").

## Check

Before a write with `gh`, check that the conversation authorizes this target and this effect, and that `gh`
runs as the developer.
