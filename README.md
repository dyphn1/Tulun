# Tulun

**Say what you have in mind. Tulun draws it step by step, and you change it until it is what you meant.**

It can be a software project or a children's picture book. What it looks like depends on the packages you plug in.

> **Status:** documents only. A first page has been tried, but its code is not here yet. See [what has been tried](docs/architecture.md#what-has-been-tried).

**You don't need to know engineering, or what to say first.** Say whatever comes to mind, continue a project, or pick what you want to make. Tulun collects it, asks a few questions, and helps you put it in order.

## How it goes

A child wants to make a picture book:

1. **You start.** "The dinosaur is going to the moon!"
2. **The agent draws one page,** quick and rough.
3. **You react to the picture.** "No! It's purple, and it's afraid of the dark."
4. **The agent asks what comes next.** "If it's afraid of the dark, how does it get to the moon?" It doesn't make up the answer.
5. **The book grows page by page,** until you can leaf through it and tell the story yourself.

```mermaid
flowchart LR
  say["You say something"] --> guide["Tulun guides, tags the intent, and finds packages that fit"]
  guide --> draw["Tulun draws it"]
  draw --> look["You look at it"]
  look -->|"change it or add to it"| say
  draw -.->|"asks a few questions"| say
  look --> save["Every step and decision is kept"]
  save --> docs["Documents for different readers"]
```

A team that takes over an old system without documents can go through the same steps. They say what they want from it, see the structure drawn piece by piece, and correct it as they go.

## Why

Tulun helps people and AI agents agree on the intent before the work starts.

Agents are good at doing the work. What goes wrong is often the intent: it was never clear, or each side understood it differently. Tulun makes that intent visible, lets people and agents adjust it together, and keeps the decisions that come out of it.

Pictures are the most basic way to show it. We believe a picture is where people and agents misread each other the least. That is a design belief, not a proven result.

**People do the thinking.** The agent draws, organises, and offers suggestions with facts that support or contradict them. If the agent led the thinking, people would slowly outsource their brains to it. Tulun is built to avoid that.

## What it keeps

The pictures are what you see. Behind them, Tulun:

- **remembers what you need, step by step**
- **can go back** to any step, through git or something similar
- **recalls decisions** by date, with the picture and the words behind each one
- **turns the needs into documents,** of the kind that fits what you are making

What you settle along the way are decisions, and they have to stay usable. Without care, people keep running into the same three problems:

- **Memory bloat:** the record only grows.
- **Confusion:** nobody can tell what was decided from what was only discussed.
- **Conflict:** new decisions contradict old ones. The dinosaur was purple, and on page eight it is green.

Tulun is meant to collect decisions, keep them in order, and put them to use in later work.

## How things plug in

Tulun works like a USB port with its own protocol. It has three parts that are kept apart: functions that are the same everywhere, packages for special subjects, and ports to the platforms you already use.

- **Packages** decide what the structure looks like. A picture book package knows characters, scenes and pages. A software package knows modules and flows.
- **Tags** say what each package is good for. The agent uses them to find the ones that fit your intent.
- **Tools** that offer a similar function can plug in and be swapped. Mature drawing tools do the drawing, and the agent helps you clarify. Agents write the adapters that handle the differences.
- **Platforms** such as Claude Code or Codex are where you talk, with your own agent and subscription. Tulun plugs in there and isn't tied to one of them.
- **Everything you see is HTML5,** so a drawing tool only has to deliver something that opens in a browser.

The decisions stay with Tulun, whatever is plugged in.

## First version

The first version covers **saying it, seeing it drawn, and changing it**, one step at a time. Every step is saved, and you can go back to an earlier one.

It covers both a picture book and a software project.

The second version exports documents from the record, such as ADRs, slides or plain Markdown. Each decision in them leads back to the original words.

Later:

- Manage decisions, including replacements and conflicts
- Build a prototype so the people who asked can confirm it quickly

## Documents

- [Decisions](docs/adr/README.md): what is settled and what is only proposed
- [Architecture](docs/architecture.md): draft for the first version
- Discussion summaries: conclusions and reasons, [2026-12-30](docs/discussions/2026-12-30.md), [2026-12-31](docs/discussions/2026-12-31.md) and [2027-01-02](docs/discussions/2027-01-02.md)
- [Diagram tools for the software package](docs/specs/software-diagram-tools.md): draft of what a tool must do to plug in
- [Projects reviewed](docs/research/README.md): licences, last updates and features
- [Candidate devices](docs/research/devices.md): existing projects that could plug in, and what is missing

## Open questions

- Are parts, relations, order and decisions enough for the core? ([ADR-0018](docs/adr/0018-core-and-packages.md))
- Which kinds of tag do packages need, and how does the agent choose? ([ADR-0028](docs/adr/0028-packages-carry-tags.md))
- Which rules keep people thinking for themselves? ([ADR-0016](docs/adr/0016-rules-that-keep-people-thinking.md))
- How do the record, going back and the documents work together? ([ADR-0020](docs/adr/0020-the-record-is-the-source.md))
- Is git the right base for the record, or something else? ([ADR-0019](docs/adr/0019-remember-needs-step-by-step.md))
- How are decision states, replacements and conflicts handled? ([ADR-0013](docs/adr/0013-decision-lifecycle.md))
- Does the protocol work in practice? ([ADR-0012](docs/adr/0012-protocol-details.md))
- How are isolation and permissions split? ([ADR-0014](docs/adr/0014-two-permission-layers.md))
- Does the asking still work when the platform holds the conversation? ([ADR-0032](docs/adr/0032-functions-packages-and-ports.md))
- The name has not been checked for trademarks.

## Name

Tulun comes from 圖論 (*túlùn*), graph theory. The two characters also read as "diagram" and "discussion".

## Licence

[MIT](LICENSE)
