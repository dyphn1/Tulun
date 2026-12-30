# ADR-0015: People do the thinking

- Status: Accepted
- Date: 2026-12-30

## Context

A tool that clarifies intent could easily do it backwards: the agent says what it thinks people want, and people only approve. That is comfortable at first. Over time the agent leads the thinking, and people outsource their brains to it.

## Decision

Tulun must not let the agent lead the thinking. People and agents validate a workable concept together, and each has a different part in it.

| People | Agent |
| --- | --- |
| Describe their own needs and goals clearly | Draws and organises |
| Ask to see the goals stage by stage | Shows each stage in simple diagrams or pictures |
| Judge what works and decide | Offers suggestions, with facts that support or contradict them |

## Consequences

- Intent is ready when both sides have validated a workable concept, not when the agent says that it understands.
- Features that make people think less about their own goals don't belong in Tulun, even when they save time.
- An agent that only agrees is not doing its part. It has to bring facts that speak against an idea too.
- Rules that would protect this are proposed in [ADR-0016](0016-rules-that-keep-people-thinking.md).
