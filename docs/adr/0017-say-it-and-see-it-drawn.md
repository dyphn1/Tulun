# ADR-0017: Say it, and Tulun draws it step by step

- Status: Accepted
- Date: 2026-12-30

## Context

Earlier records described Tulun through software projects and five kinds of engineering diagram. That is too narrow. Asking how a five-year-old would use Tulun to draw the picture book in their mind led to a simpler definition.

## Decision

You describe your product by talking, and Tulun draws the resulting structure step by step.

The structure doesn't have to be a project. It can be a children's picture book. What it looks like depends on the packages that are plugged in.

The basic flow, using the picture book as the example:

1. **The person starts.** "The dinosaur is going to the moon!"
2. **The agent draws one page,** quick and rough.
3. **The person reacts to the picture.** "No! It's purple, and it's afraid of the dark."
4. **The agent asks what comes next.** "If it's afraid of the dark, how does it get to the moon?" It doesn't make up the answer.
5. **The book grows page by page,** until the person can leaf through it and tell the story.

The same flow as a picture:

```mermaid
flowchart LR
  say["Person says something"] --> draw["Agent draws one step"]
  draw --> look["Person reacts to the picture"]
  look -->|"not like that"| draw
  look -->|"yes"| ask["Agent asks what comes next"]
  ask --> say
  look -->|"nothing left to add"| done["Person can tell the whole story from it"]
```

## Consequences

- Architecture, fishbone and the other engineering diagrams are not part of the core. This supersedes the list of five kinds in [ADR-0003](0003-diagrams-as-the-basic-form.md). A package can still bring them.
- The purpose stays the same: intent comes first ([ADR-0001](0001-clarify-intent-first.md)), and decisions are what lasts ([ADR-0002](0002-decisions-are-what-lasts.md)).
- What happens behind the pictures is decided in [ADR-0019](0019-remember-needs-step-by-step.md).
- What the core knows and what a package brings is proposed in [ADR-0018](0018-core-and-packages.md).
- The detailed rules behind the flow are proposed in [ADR-0016](0016-rules-that-keep-people-thinking.md).
