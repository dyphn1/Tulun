# ADR-0002: Decisions are what lasts

- Status: Accepted
- Date: 2026-12-30

## Context

Clarifying intent ([ADR-0001](0001-clarify-intent-first.md)) produces decisions. If they are only left in chat logs or an agent's memory, people run into the same three problems again and again: memory bloat, confusion and conflicting decisions.

## Decision

Tulun's lasting value is in how decisions are collected, managed and used afterwards. The tools used to reach them can be replaced.

## Consequences

- No tool may become the only place where decisions live.
- Tulun stores decisions itself ([ADR-0011](0011-tulun-owns-decisions.md)). How it manages them is still proposed ([ADR-0013](0013-decision-lifecycle.md)).
- Discussions are kept from the first day, so that requirement documents, design documents and ADRs can be written from them later.
- Needs are remembered step by step ([ADR-0019](0019-remember-needs-step-by-step.md)). The first version already saves every step ([ADR-0004](0004-first-version-scope.md)).
