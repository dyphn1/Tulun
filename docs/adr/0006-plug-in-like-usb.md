# ADR-0006: Tulun is a USB-like port with its own protocol

- Status: Accepted
- Date: 2026-12-30

## Context

Every tool reviewed is strong in some places and weak in others, and any of them may change or stop. Choosing one as the base would tie Tulun to it.

## Decision

Tulun acts like a USB port. Any tool that offers a similar function can plug in. This applies to drawing tools and to the shell around them. There is no fixed base.

As with USB, a protocol sits behind the port. Tulun defines the protocol, and an adapter layer handles whatever doesn't match it. When tools are swapped, an agent handles the differences between them.

## Consequences

- Since [ADR-0032](0032-functions-packages-and-ports.md), Tulun itself also plugs into the platforms people already use. There is no shell around it to choose first.
- Packages plug in too, and decide what the structure looks like. See [ADR-0017](0017-say-it-and-see-it-drawn.md).
- The question changes from "which tool do we build on" to "what must a tool do to plug in".
- Drawhaus, Next AI Draw.io, System Map and the Pi Roam board are all possible devices.
- How agents and adapters share the work is decided in [ADR-0010](0010-agents-write-adapters.md).
- The details of the protocol are proposed in [ADR-0012](0012-protocol-details.md).
