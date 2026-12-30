# ADR-0019: Behind the pictures, Tulun remembers the needs step by step

- Status: Accepted
- Date: 2026-12-30

## Context

In front, a person talks and sees pictures ([ADR-0017](0017-say-it-and-see-it-drawn.md)). A picture is what people grasp most easily, and an agent can use different packages to show different kinds of picture. But the pictures are only what people see. Something behind them has to hold what the person needs.

## Decision

Tulun is for clarifying needs. Its back end does three things:

1. **Remembers the needs step by step.**
2. **Can go back to an earlier step,** through git or something similar.
3. **Normalises the needs into documents** of different kinds.

Git is the first candidate, not a fixed choice.

```mermaid
flowchart LR
  s1["Step 1"] --> s2["Step 2"] --> s3["Step 3"] --> s4["Step 4: back to step 2"] --> s5["Step 5"]
  s2 -.->|"restored"| s4
  s5 --> docs["Documents"]
```

## Consequences

- Every step has to be saved in a form that Tulun can return to.
- Which documents come out depends on what is being made. A software project may need requirements, design documents and ADRs. A picture book needs something else.
- The first version saves the steps and can go back. Documents come in the second ([ADR-0004](0004-first-version-scope.md)).
- How the record, going back and the documents work together is proposed in [ADR-0020](0020-the-record-is-the-source.md).
