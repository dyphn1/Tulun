# ADR-0020: The record of needs is the source

- Status: Proposed. That documents are exported from the record is accepted in [ADR-0026](0026-documents-are-exported-from-the-record.md), and that the record is kept apart from what is shown in [ADR-0029](0029-everything-shown-is-html5.md)
- Date: 2026-12-30

## Context

[ADR-0019](0019-remember-needs-step-by-step.md) decides that the back end remembers needs step by step, can go back, and produces documents. If pictures, documents and the record could each be changed on their own, they would soon disagree.

## Proposal

1. **The record is the source.** Pictures and documents are generated from it. A change made on a picture goes into the record first.
2. **Going back adds a step.** It restores an earlier state as a new step, and the history in between is kept.
3. **Documents carry only the decisions in force.** Superseded ones stay in the record.
4. **People see "go back a page", never git.** How history is shown is accepted in [ADR-0025](0025-history-recalls-decisions.md). Commits and branches stay behind the scenes.
5. **Tulun checks for contradictions itself.** Git notices when two people edit the same text. It doesn't notice two statements in different places that contradict each other, such as a purple dinosaur on one page and a green one on another.

## To test first

- Going back when later steps depend on the one being undone.
- Whether a picture generated again from the same record is close enough to the one the person approved.
- Whether git suits many very small steps, or whether something else fits better.
- Existing projects that already keep records like this on top of git.
