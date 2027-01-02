# ADR-0018: The core knows four things, and packages bring the rest

- Status: Proposed. The split between core and packages is accepted in [ADR-0032](0032-functions-packages-and-ports.md)
- Date: 2026-12-30

## Context

[ADR-0017](0017-say-it-and-see-it-drawn.md) says that the same flow should work for a picture book and for a software project, and that the look depends on the packages. The core therefore can't assume boxes and lines.

## Proposal

The core knows only four things:

- **Parts:** the things that make up what the person describes
- **Relations:** how the parts belong together
- **Order:** what comes before what
- **Decisions:** what has been settled, and by whom

A package brings the kinds of parts and how to draw them.

| | Core | Package |
| --- | --- | --- |
| Does | Listens, draws one step at a time, remembers decisions | Says which kinds of parts exist and how they look |
| Picture book | The same | Characters, scenes, pages |
| Software project | The same | Modules, flows, and engineering diagrams such as architecture and fishbone |

A package can use tools that plug in through the protocol ([ADR-0006](0006-plug-in-like-usb.md)). The first draft spec, for [diagram tools](../specs/software-diagram-tools.md), belongs to the software package.

Two points are settled since: packages carry tags, and the agent filters them by intent ([ADR-0028](0028-packages-carry-tags.md)). People can start talking before any package is chosen ([ADR-0027](0027-the-opening-guides-and-tags.md)). Whether that works in practice still has to be tried.

The trial for [ADR-0032](0032-functions-packages-and-ports.md) took one picture book and one software project through the same core without changing it. Its sentences and answers were scripted. That core holds more than four things: it also keeps rules, open questions and what people said. So the number four needs another look.

## To test first

- Take one picture book and one software project through the same flow. If the core has to change for either one, the split is wrong.
- Whether four things are enough, for example for a mood or a style that covers the whole book.
- Whether a person can start talking before choosing a package.
