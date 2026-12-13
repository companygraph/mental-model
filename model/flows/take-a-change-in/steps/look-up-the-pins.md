---
id: 01a26e3b-0463-795a-9e32-e24faf5730bf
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
| Delete the branch | no |

## Data

| Data object | Access |
| --- | --- |
| Merge commit | reads |
