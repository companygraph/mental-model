---
id: 01a26e74-ec92-7c9c-9ebb-62a94be56fb2
source: Local
kind: Task
lane: Owner
question: Something vendored moved?
---

# Look up the pins

> The Owner looks up the pins that name the repository, to find whether the change touches what another repository vendors or builds from.

## Leads to

| Step | When |
| --- | --- |
| Tag a release | yes |
| Delete the branch and its worktree | no |

## Data

| Data object | Access |
| --- | --- |
| Merged change | reads |
