# ADR-0004: The first version draws, saves each step and can go back

- Status: Accepted
- Date: 2026-12-30

## Context

The full flow has three parts: a person says what they want and changes what gets drawn, the back end remembers each step, and the needs become documents ([ADR-0017](0017-say-it-and-see-it-drawn.md), [ADR-0019](0019-remember-needs-step-by-step.md)).

This record first covered only discussing and adjusting diagrams. Saving steps was added because steps that aren't saved from the start can't be recovered later.

## Decision

- **First version:** say it, see it drawn, and change it, one step at a time. Every step is saved, and people can go back to an earlier one.
- **Both packages:** the first version covers a picture book and a software project. Doing both is what fits the theme.
- **Second version:** turn the needs into documents.

## Consequences

- The requirements for the first version are frozen. It is built one step at a time, and Tulun then draws its own structure with it.
- It covers the core of [ADR-0001](0001-clarify-intent-first.md): reaching a shared, clear intent.
- It is the fastest way to learn whether people understand the pictures and want to talk on them.
- Until the second version, documents are written by hand.
- Managing decisions, with replacements and conflicts, and building a prototype come later. No version has been set for them.
