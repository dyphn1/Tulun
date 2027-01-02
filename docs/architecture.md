# Architecture (draft)

In Tulun you say what you have in mind, and it [draws the structure step by step](adr/0017-say-it-and-see-it-drawn.md). [People do the thinking](adr/0015-people-do-the-thinking.md). The agent draws, organises and brings facts. Behind the pictures, Tulun [remembers the needs step by step](adr/0019-remember-needs-step-by-step.md). This draft covers the first version.

## The top level

```mermaid
classDiagram
  direction LR
  class Person {
    says the intent
    makes decisions
  }
  class Tulun {
    collects and asks
    keeps organising
    records every step
  }
  class PictureOutput["Picture output"] {
    concept picture
    picture book
    engineering diagram
  }
  class Documents {
    ADR, slides, Markdown
    marks whose decision it is
  }
  Person --> Tulun : talks
  Tulun --> PictureOutput : draws through tools
  PictureOutput --> Person : looks and adds
  Tulun --> Documents : exports, as often as wanted
  PictureOutput --> Documents : adds pictures
```

The four boxes and their order are [accepted](adr/0022-agent-asks-like-a-second-person.md), and so is [how documents come out](adr/0026-documents-are-exported-from-the-record.md). The arrow back to the person and the three kinds of picture output put earlier decisions into this picture.

## What has been tried

The trial code is not in this repository yet.

- **One core, two packages.** One core carried a picture book and a software project without changes. [ReqSeq](https://github.com/ThomasBirkmaier/ReqSeq) kept the steps and [mcp_excalidraw](https://github.com/yctimlin/mcp_excalidraw) drew them. The steps were scripted, and so were the hand edits.
- **What that trial could not do.** It found only conflicts between exact values. ReqSeq did not stop an agent from approving its own entry. The drawing tool could overwrite hand edits, so the adapter has to guard them.
- **A page that draws while you talk.** It saves every step, can return to any of them, asks questions and marks decisions. A real agent has answered one sentence there. The follow-up questions and the marking of decisions have only been tested with prepared answers. Its record is kept in the page and not in git.
- **Four styles of one picture.** [open-slide](https://github.com/open-slide/open-slide) gave layout and colours but no illustrations, so the agent still drew the shapes. The page now has the professional-tool style and a function bar on the left. Daniel has tried the bar. Touch has only been simulated.
- **The page inside bb.** It ran as a plugin without changes, kept its record and drew from prepared answers. The picture didn't fill the whole screen. There was no real browser and no real agent. See [ADR-0031](adr/0031-bb-as-first-shell.md).

Everything else here comes from reading each project's code and documentation.

## The parts

```mermaid
flowchart LR
  person["Person"] <--> shell["Shell: bb first"]
  shell <--> core
  shell --> opening
  subgraph tulun["Tulun"]
    opening["Opening: guides, and tags the intent"] --> core
    core["Core: parts, relations, order, decisions"] <--> protocol["Protocol"]
    core <--> record["Record of steps: git or something similar"]
    record --> documents["Documents"]
    protocol <--> adapters["Adapter layer"]
  end
  book["Package with tags: picture book"] <--> protocol
  software["Package with tags: software project"] <--> protocol
  agent -.->|"filters packages by intent"| protocol
  adapters <--> tools["Tools: drawing, discussion, code knowledge, isolation"]
  agent["Agent"] <--> core
  agent -.->|"writes and repairs"| adapters
```

| Part | What it does | Status |
| --- | --- | --- |
| Opening | Takes any start, guides, and tags the intent | [Accepted](adr/0027-the-opening-guides-and-tags.md) |
| Core | Holds what the person described and what was decided | [Accepted](adr/0011-tulun-owns-decisions.md) for decisions. The four things it knows are [proposed](adr/0018-core-and-packages.md) |
| Record of steps | Remembers the needs step by step, and can go back | [Accepted](adr/0019-remember-needs-step-by-step.md). Git is the first candidate. How it works is [proposed](adr/0020-the-record-is-the-source.md) |
| Screen | The picture fills it. A folded bar on the left holds the history and the pictures | [Accepted](adr/0024-the-picture-fills-the-screen.md), with [history](adr/0025-history-recalls-decisions.md), and [style and bar](adr/0030-tool-style-and-function-bar.md) |
| What is shown | HTML5, kept apart from the record | [Accepted](adr/0029-everything-shown-is-html5.md) |
| Documents | Exported from the record in a fixed form, with the original words behind each decision | [Accepted](adr/0026-documents-are-exported-from-the-record.md). [Second version](adr/0004-first-version-scope.md) |
| Packages | Decide what the structure looks like | [Accepted](adr/0017-say-it-and-see-it-drawn.md). What exactly a package brings is [proposed](adr/0018-core-and-packages.md) |
| Tags | Say what a package is good for, so that the agent can filter by intent | [Accepted](adr/0028-packages-carry-tags.md). The kinds of tag and the way of choosing are proposed there |
| Protocol | Says what something must do to plug in | [Accepted](adr/0006-plug-in-like-usb.md). Its details are [proposed](adr/0012-protocol-details.md) |
| Adapter layer | Handles tools that don't match the protocol | [Accepted](adr/0010-agents-write-adapters.md) |
| Shell | Conversations, members, plugins. Runs the person's own agent | [Accepted](adr/0031-bb-as-first-shell.md): bb first. The install script is proposed there |
| Isolation and rules | Limit what an agent can reach and do | [Proposed](adr/0014-two-permission-layers.md) |

[Mature tools draw](adr/0023-mature-tools-draw.md), and the agent clarifies. For the software package, System Map, Drawhaus and Next AI Draw.io are candidates, and Docuvia is expected to supply code knowledge. For the look, open-slide was tried first. None has been chosen.

## What probably has to be written

1. **The flow:** listen, tag the intent, draw one step, take the reaction, ask what comes next. The agent asks. It does not answer for the person.
2. **The core data and the record of steps,** including going back. States, replacements and conflicts between decisions follow.
3. **The protocol and its checks,** with a [draft for diagram tools](specs/software-diagram-tools.md) in the software package.
4. **A first package,** to find out what a package really needs.
5. **Role checks:** decide what an agent may do from the role of the person asking, connected to harness-everything.

## What only a trial can show

- Whether the core still holds when people talk freely, not from a script.
- Whether tags bring in the package that fits, and what happens when the intent changes halfway.
- Whether the agent marks decisions correctly, and asks questions that help.
- What going back does to later steps that depend on the one being undone.
- Whether a person and an agent really read the same picture the same way.
- Whether an agent can write an adapter that passes the checks without help.
- What is lost when a structure moves between tools and back.
- Whether role checks work in every conversation.
- Whether Tulun works in bb with a real Claude Code or Codex, in a real browser, and on Windows.
- How much of bb's interface has to change before the picture fills the screen.
- Whether one script can install everything on a computer that has none of it.
- Whether Docuvia can be used from inside a VM.

Anyone who can reach bb's local server can run commands on that computer, so it must not be opened to the internet. The first version is for people who know each other.
