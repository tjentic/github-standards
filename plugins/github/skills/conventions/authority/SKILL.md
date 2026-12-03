---
name: authority
description: Use when running gh to read or change issues, pull requests, reviews or comments, to decide what you may write.
---

# GitHub authority

Owns what the agent may write on GitHub.

- Reading needs no authority. A comment, review, label, close or any other write needs the current conversation's authority for that target and that effect. A request to review does not authorize posting the review.
- Edit or delete an existing comment only when asked to.

## Check

Before a write with `gh`, check that the conversation authorizes this target and this effect.
