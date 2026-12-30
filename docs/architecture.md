# Architecture (draft)

Tulun exists to [clarify intent before work starts](adr/0001-clarify-intent-first.md). This draft covers the first version, where people and an agent do that by discussing and adjusting diagrams. **Nothing here has been run yet.** It is based on reading each project's code and documentation.

Tulun sits in the middle. Other tools plug in through its protocol, directly or with an adapter.

```mermaid
flowchart LR
  people["People"] --> shell["Shell: Pi Roam first"]
  shell <--> adapters
  diagram["Diagram tools"] <--> adapters
  discussion["Discussion tools"] <--> adapters
  code["Code knowledge: Docuvia"] <--> adapters
  isolation["Isolation"] <--> adapters
  subgraph tulun["Tulun"]
    adapters["Adapter layer"] <--> protocol["Protocol"]
    protocol <--> decisions["Decision store"]
  end
  agent["Agent"] -.->|"writes and repairs"| adapters
```

| Part | What it does | Status |
| --- | --- | --- |
| Protocol | Says what a tool must do to plug in | [Accepted](adr/0006-plug-in-like-usb.md). Its details are [proposed](adr/0012-protocol-details.md) |
| Adapter layer | Handles tools that don't match the protocol | [Accepted](adr/0010-agents-write-adapters.md) |
| Decision store | Keeps each decision's text, state and who decided | [Accepted](adr/0011-tulun-owns-decisions.md). Its rules are [proposed](adr/0013-decision-lifecycle.md) |
| Shell | Conversations, members, plugins | [Accepted](adr/0007-pi-roam-as-first-shell.md): Pi Roam first |
| Diagram tools | Show and change diagrams | First one not chosen. System Map, Drawhaus and Next AI Draw.io are candidates |
| Discussion tools | Comments tied to a part of a diagram | First one not chosen |
| Code knowledge | Finds the parts of an existing system and what uses what | Docuvia expected, not tried |
| Isolation | Limits what an agent can reach | [Proposed](adr/0014-two-permission-layers.md) |

## What probably has to be written

1. **Opening questions** that draw out the goal and the resources.
2. **Protocol:** the diagram class spec and its conformance tests come first.
3. **Decision store:** states, replacements and conflicts.
4. **Comments that follow a box**, even after the diagram tool is swapped.
5. **Role checks:** decide what an agent may do from the role of the person asking, connected to harness-everything.
6. **Composition and fishbone diagrams**, which need their own layouts.

## What only a trial can show

- Whether a person and an agent really read the same diagram the same way.
- Whether an agent can write an adapter that passes the tests without help.
- What is lost when a diagram moves between tools and back.
- Whether role checks work in every conversation.
- Whether the Pi Roam plugins work together. Pi Roam and its plugins are still new.
- Whether Docuvia can be used from inside a VM. MCP servers that Pi Roam starts locally run outside it.

Pi Roam's security notes do not cover opening it directly to the internet, so the first version is for a team that knows each other.
