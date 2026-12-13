---
id: 01a26e72-587d-7493-8b4b-03dcf2f1c10d
source: Local
kind: Task
lane: Reviewer
---

# Review the diff

> The reviewer reads the diff against the brief and returns findings, each with a file, a line and a severity, strengths named first; where the task touched a model, it also reads every entity it touched against its schema's writing rules.

## Leads to

| Step | When |
| --- | --- |
| Decide on the findings | |

## Data

| Data object | Access |
| --- | --- |
| Task briefs | reads |
| Change | reads |
| Findings | writes |
