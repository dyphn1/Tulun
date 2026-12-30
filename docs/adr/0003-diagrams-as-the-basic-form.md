# ADR-0003: Diagrams are the basic form

- Status: Accepted
- Date: 2026-12-30

## Context

To clarify intent, people and agents need to look at the same thing. The same sentence can mean one thing to a person and another to an agent.

Tulun starts from a belief: a diagram is where a person's understanding and an agent's understanding differ least. This is a design belief, not a proven fact.

## Decision

Use diagrams as the most basic way to show intent. They are a form of presentation, not the purpose of the product.

Start with five kinds, each simplified until anyone can read it, including people who don't write code: architecture, flow, composition, sequence and fishbone.

- The **flow** diagram shows only the order of steps and who does each one.
- The **composition** diagram, also called the object diagram, shows what a stage or part is made of: the information it needs and the tools it uses. An early demo drew it as data moving around, and it could not be told apart from the flow diagram.

## Consequences

- Other forms can be added later. A prototype is already planned.
- A diagram tool may not support all five kinds. The composition diagram in particular needs its own layout.
- The belief should be tested: show the same diagram to a person and an agent, and compare what each says it means.
