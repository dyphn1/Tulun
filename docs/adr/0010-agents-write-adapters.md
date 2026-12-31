# ADR-0010: Agents write adapters, and adapters do the daily work

- Status: Accepted
- Date: 2026-12-30

## Context

An agent is well suited to working out how two tools differ. But a model that translates every read and write may give a different result each time, and what was drawn could slowly lose data.

## Decision

An agent writes the adapter when a tool is added, and repairs it when the tool changes. Everyday reads and writes go through that tested adapter, not through a model.

```mermaid
sequenceDiagram
  participant T as Tulun
  participant A as Adapter
  participant X as Tool
  participant G as Agent
  G->>A: Writes the adapter and tests it
  loop Every day
    T->>A: Read or write
    A->>X: In the tool's own format
    X-->>A: Result
    A-->>T: Result
  end
  X->>A: The tool changes and the adapter fails
  G->>A: Repairs it, and the tests run again
```

## Consequences

- An adapter needs tests before it is used.
- Since [ADR-0028](0028-packages-carry-tags.md), the agent also puts tags on when it writes the adapter, and tests both together.
- When a tool changes and its adapter fails, the agent repairs it and the tests run again.
- Whether an agent can do this without help still has to be tried.
