# ADR-0001: Clarify intent first

- Status: Accepted
- Date: 2026-12-30

## Context

Work often starts before the intent is clear. People haven't agreed on what they want, and an agent that isn't sure may guess and carry on. A team that takes over an old system without documents has it harder still, because nobody can say exactly what is there today.

## Decision

Tulun is an open-source platform for clarifying intent, and intent comes first. Before work starts, people state the goal and the resources they have. An agent shows how it understands them. People and the agent keep correcting that shared view until the needs and the split of work are clear.

Everything else in Tulun serves this purpose.

## Consequences

- A feature is judged by whether it helps people and agents reach the same understanding.
- Clarified intent has to be kept, or it gets lost again. See [ADR-0002](0002-decisions-are-what-lasts.md).
- How the shared view is shown can change. Diagrams come first. See [ADR-0003](0003-diagrams-as-the-basic-form.md).
