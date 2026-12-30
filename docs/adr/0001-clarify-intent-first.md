# ADR-0001: Clarify intent first

- Status: Accepted
- Date: 2026-12-30

## Context

Work often starts before the intent is clear. People haven't agreed on what they want, and an agent that isn't sure may guess and carry on. It is harder still when people can't describe what they mean, like a child with a story in mind, or a team that takes over an old system without documents.

## Decision

Tulun is an open-source platform for clarifying intent, and intent comes first. Before work starts, people describe what they want. An agent draws, organises and brings facts. Together they validate a workable concept. [ADR-0017](0017-say-it-and-see-it-drawn.md) describes the flow, and [ADR-0015](0015-people-do-the-thinking.md) says who does what, and why the agent must not lead.

Everything else in Tulun serves this purpose.

## Consequences

- A feature is judged by whether it helps people and agents reach the same understanding.
- Clarified intent has to be kept, or it gets lost again. See [ADR-0002](0002-decisions-are-what-lasts.md).
- How the intent is shown can change. Pictures come first. See [ADR-0003](0003-diagrams-as-the-basic-form.md).
