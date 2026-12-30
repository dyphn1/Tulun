# ADR-0013: Decisions have states and belong to a part

- Status: Proposed
- Date: 2026-12-30

## Context

[ADR-0011](0011-tulun-owns-decisions.md) decides that Tulun stores decisions with a state. This record proposes how that addresses bloat, confusion and conflict.

## Proposal

| Rule | Problem it addresses |
| --- | --- |
| Discussions and decisions are stored separately | Confusion |
| Each decision is attached to a part of the structure | Confusion |
| A decision is proposed, decided or superseded | Confusion |
| Superseded decisions are kept, but no longer given to agents | Bloat |
| A new decision is compared with the active ones on the same part, and a person chooses when they conflict | Conflict |

A decision comes from a step in the record ([ADR-0019](0019-remember-needs-step-by-step.md)). When someone goes back to an earlier step, the decisions made after it are no longer in force, but they stay in the history.

Git can't do the comparison in the last rule. It finds edits to the same text, not two statements that contradict each other, so Tulun has to check the decisions itself.

Two points are settled since: a decision is recorded with the person who made it ([ADR-0026](0026-documents-are-exported-from-the-record.md)), and when two people disagree both versions stay, marked as undecided ([ADR-0024](0024-the-picture-fills-the-screen.md)).

## To test first

- Where a decision goes when its part is merged, split or deleted.
- How to attach a decision that affects several parts.
- Whether the comparison finds real conflicts without too many false alarms.
- Which decisions need a person. Docuvia's [GRPH-007](https://github.com/dyphn1/Docuvia/blob/main/docs/gitbook/adr/graph/GRPH-007-git-blame-l3-validity.md) concluded that approving every record can't keep up with how fast agents produce them.
