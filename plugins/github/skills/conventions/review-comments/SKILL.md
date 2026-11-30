---
name: review-comments
description: Use when posting inline review findings on a pull request.
---

# Review comments

Owns how findings are grouped when they are posted on a pull request. What a finding says and how severe it
is belongs to review.

## Agreed

- Post related inline findings as one review, not one comment each. A single finding uses the same call
  with one comment. Why: the author gets one review to read and answer. Source: [TJ Agents GitHub
  collaboration skill](https://github.com/tj-agents/github/blob/8bf21b71ec4ef942c3a6c9ad40e46f1e81f23927/.agents/github/utility/collaboration/SKILL.md) ("Use one review request for related inline findings").

## Check

Before posting, check that findings about the same change are in one review.
