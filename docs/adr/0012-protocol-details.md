# ADR-0012: How the protocol works

- Status: Proposed. Point 1, using MCP, is accepted in [ADR-0032](0032-functions-packages-and-ports.md)
- Date: 2026-12-30

## Context

[ADR-0006](0006-plug-in-like-usb.md) decides that Tulun has a protocol. This record proposes its shape, borrowing from USB, where devices belong to classes and describe themselves when they connect.

## Proposal

1. **Transport:** use MCP, which many of the tools reviewed already support.
2. **Classes:** group tools by function, for example drawing, discussion, code knowledge and isolation.
3. **Description on connect:** a tool reports its class, its capabilities and its version. Where something optional is missing, the agent fills in, or Tulun says that it is unavailable.
4. **Spec and conformance tests for each class:** the spec says what is required and what is optional, and the tests show whether a tool or an adapter passes.
5. **No adapter needed for a tool that follows the spec.** Others connect through an adapter.
6. **Start small:** write one spec first. There is a draft for [diagram tools](../specs/software-diagram-tools.md), which belongs to the software package ([ADR-0018](0018-core-and-packages.md)).

## To test first

- Plug two different diagram tools into the same spec.
- Move a diagram from one to the other and back, and compare what was lost.
- Whether MCP suits classes such as isolation, which are more than a set of tools.

Shell was a class here at first. Since [ADR-0032](0032-functions-packages-and-ports.md) it is the other way round: Tulun plugs into the platform, also through MCP.
