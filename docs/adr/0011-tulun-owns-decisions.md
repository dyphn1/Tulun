# ADR-0011: Tulun stores the decisions itself

- Status: Accepted
- Date: 2026-12-30

## Context

[ADR-0002](0002-decisions-are-what-lasts.md) says that decisions are what lasts, and [ADR-0006](0006-plug-in-like-usb.md) makes every tool replaceable. Decisions that live inside a tool would leave with it.

## Decision

Tulun stores each decision itself: its text, its state and who decided. Adapters and agents never rewrite these when they translate between tools.

## Consequences

- Swapping a tool can't change or lose a decision.
- Tools can show decisions, but Tulun's copy is the one that counts.
- How states, replacements and conflicts work is proposed in [ADR-0013](0013-decision-lifecycle.md).
