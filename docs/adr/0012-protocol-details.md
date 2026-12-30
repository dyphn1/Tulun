# ADR-0012: How the protocol works

- Status: Proposed
- Date: 2026-12-30

## Context

[ADR-0006](0006-plug-in-like-usb.md) decides that Tulun has a protocol. This record proposes its shape, borrowing from USB, where devices belong to classes and describe themselves when they connect.

## Proposal

1. **Transport:** use MCP, which many of the tools reviewed already support.
2. **Classes:** group tools by function, for example shell, drawing, discussion, code knowledge and isolation.
3. **Description on connect:** a tool reports its class, its capabilities and its version. Where something optional is missing, the agent fills in, or Tulun says that it is unavailable.
4. **Spec and conformance tests for each class:** the spec says what is required and what is optional, and the tests show whether a tool or an adapter passes.
5. **No adapter needed for a tool that follows the spec.** Others connect through an adapter.
6. **Start small:** write one spec first. There is a draft for [diagram tools](../specs/software-diagram-tools.md), which belongs to the software package ([ADR-0018](0018-core-and-packages.md)).

## To test first

- Plug two different diagram tools into the same spec.
- Move a diagram from one to the other and back, and compare what was lost.
- Whether MCP suits classes such as shell and isolation, which are more than a set of tools.
