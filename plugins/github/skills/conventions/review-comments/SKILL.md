---
name: review-comments
description: Use when posting inline review findings on a pull request, or replying to a review thread.
---

# Review comments

Owns how inline findings and replies are posted on a pull request. What a finding says and how severe it
is belongs to review.

## Agreed

- Post related inline findings as one review, not one comment each. A single finding uses the same call
  with one comment. Why: the author gets one review to read and answer. Source: [TJ Agents GitHub
  collaboration skill](https://github.com/tj-agents/github/blob/8bf21b71ec4ef942c3a6c9ad40e46f1e81f23927/.agents/github/utility/collaboration/SKILL.md) ("Use one review request for
  related inline findings").
- Anchor the review to the head commit you reviewed, and check that the pull request's head is still that
  commit just before posting. If it moved, review the new head first. Why: a later push can move or remove
  the lines the findings point at. Source: [TJ Agents GitHub collaboration
  skill](https://github.com/tj-agents/github/blob/8bf21b71ec4ef942c3a6c9ad40e46f1e81f23927/.agents/github/utility/collaboration/SKILL.md) ("a concurrent push can still move the PR") and
  [its test of a stale head](https://github.com/tj-agents/github/blob/8bf21b71ec4ef942c3a6c9ad40e46f1e81f23927/.agents/tests/test_github_collaboration.py).
- Put each inline comment on a line inside a diff hunk of that head. A range of lines stays inside one
  hunk. Why: GitHub rejects a comment on a line the diff doesn't show. Source: [TJ Agents GitHub
  collaboration skill](https://github.com/tj-agents/github/blob/8bf21b71ec4ef942c3a6c9ad40e46f1e81f23927/.agents/github/utility/collaboration/SKILL.md) and [its test that ranges cannot
  cross hunks](https://github.com/tj-agents/github/blob/8bf21b71ec4ef942c3a6c9ad40e46f1e81f23927/.agents/tests/test_github_collaboration.py).
- Reply to a review thread on the thread's top-level comment, using that comment's ID. A reply to a reply,
  or an ID from a conversation comment, is refused. Source: [TJ Agents GitHub collaboration
  skill](https://github.com/tj-agents/github/blob/8bf21b71ec4ef942c3a6c9ad40e46f1e81f23927/.agents/github/utility/collaboration/SKILL.md) ("the numeric ID of the top-level inline
  comment").

```sh
gh api repos/tjentic/github-standards/pulls/3/reviews --method POST --input review.json
gh api repos/tjentic/github-standards/pulls/3/comments/123/replies --method POST --field body=@reply.md
```

`review.json` holds `commit_id` (the reviewed head), `event`, `body` and a `comments` list of `path`, `line`,
`side` and `body`.

## Check

Before posting, check that the head still equals the one reviewed, that each anchor is inside a hunk, and
that a reply targets a top-level comment.
