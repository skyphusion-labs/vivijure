# Contributing to vivijure

### Merging

- `main` merges through a GitHub merge queue (squash). When your PR is approved and green,
  use "Merge when ready" (add it to the queue).
- Do not rebase or update an approved PR just to bring it up to date. The queue tests it on
  the latest `main`.
- The required checks (`coverage`) run twice: on the PR, and on the queue's merge
  group. If a merge group fails, it leaves the queue and `main` does not change.
- An approval is required at the PR's head. A push after approval needs a new approval.
