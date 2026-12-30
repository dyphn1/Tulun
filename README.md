# Tulun

**Tulun helps people and AI agents agree on the intent before the work starts.**

Agents are good at doing the work. What goes wrong is often the intent: it was never clear, or each side understood it differently. Tulun makes that intent visible, lets people and agents adjust it together, and keeps the decisions that come out of it.

Diagrams are the most basic way to show it, because a picture is where people and agents misread each other the least.

> **Status:** documents only, no code yet. The architecture will be added step by step.

## What it solves

When the intent is unclear, the gap often shows up only after the result comes back wrong. Tulun, an open-source platform, moves that conversation to the start:

1. People state the goal and the resources they have.
2. An agent sorts these out and shows how it understands them.
3. People and the agent discuss and correct that shared view, until the needs and the split of work are clear.

The first use case is taking over an old system that has no documents. The team can operate it but doesn't know how it works inside, so it is hard to say what should change.

## What it keeps

Clear intent turns into decisions, and decisions have to stay usable. Without care, people keep running into the same three problems:

- **Memory bloat:** the record only grows.
- **Confusion:** nobody can tell what was decided from what was only discussed.
- **Conflict:** new decisions contradict old ones.

Tulun is meant to collect decisions, keep them in order, and put them to use in later work.

## How it is shown

Diagrams come first, and other forms can follow. That people and agents misread each other least on a picture is a design belief, not a proven result, and it is something to test.

## How tools plug in

Tulun works like a USB port with its own protocol. Any tool that offers a similar function can plug in, and agents write the adapters that handle the differences. Tools can be swapped, and the decisions stay.

## First version

The first version covers the three steps above, using diagrams: **discuss and adjust them until the intent is clear**.

Later:

- Record decisions and manage them
- Turn them into requirement documents, design documents and ADRs
- Build a prototype so the people who asked can confirm it quickly

It starts with five kinds of diagram. Each should make sense to someone who doesn't write code.

| Diagram | Question it answers |
| --- | --- |
| Architecture | What are the parts, and which depends on which? |
| Flow | What happens first, what comes next, and who does it? |
| Composition | What information and tools make up this stage or part? |
| Sequence | Who acts first, and who is waiting for whom? |
| Fishbone | What factors are behind this goal or problem? |

## Documents

- [Decisions](docs/adr/README.md): what is settled and what is only proposed
- [Architecture](docs/architecture.md): draft for the first version
- [Discussion summary](docs/discussions/2026-12-30.md): conclusions and reasons
- [Projects reviewed](docs/research/README.md): licences, last updates and features
- [Candidate devices](docs/research/devices.md): existing projects that could plug in, and what is missing

## Open questions

- How can we tell that intent is clear enough to start?
- Should the first version already record decisions in a minimal form?
- How are decision states, replacements and conflicts handled? ([ADR-0013](docs/adr/0013-decision-lifecycle.md))
- What does the protocol look like, and what must a diagram tool do to pass? ([ADR-0012](docs/adr/0012-protocol-details.md))
- How are isolation and permissions split? ([ADR-0014](docs/adr/0014-two-permission-layers.md))
- Do users bring their own agent, or does the platform include one?
- The name has not been checked for trademarks.

## Name

Tulun comes from 圖論 (*túlùn*), graph theory. The two characters also read as "diagram" and "discussion".

## Licence

[MIT](LICENSE)
