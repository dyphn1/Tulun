# Architecture (draft)

In Tulun you say what you have in mind, and it [draws the structure step by step](adr/0017-say-it-and-see-it-drawn.md). [People do the thinking](adr/0015-people-do-the-thinking.md). The agent draws, organises and brings facts. Behind the pictures, Tulun [remembers the needs step by step](adr/0019-remember-needs-step-by-step.md). This draft covers the first version.

**Nothing here has been run yet.** It is based on reading each project's code and documentation.

```mermaid
flowchart LR
  person["Person"] <--> shell["Shell: Pi Roam first"]
  shell <--> core
  subgraph tulun["Tulun"]
    core["Core: parts, relations, order, decisions"] <--> protocol["Protocol"]
    core <--> record["Record of steps: git or something similar"]
    record --> documents["Documents"]
    protocol <--> adapters["Adapter layer"]
  end
  book["Package: picture book"] <--> protocol
  software["Package: software project"] <--> protocol
  adapters <--> tools["Tools: drawing, discussion, code knowledge, isolation"]
  agent["Agent"] <--> core
  agent -.->|"writes and repairs"| adapters
```

| Part | What it does | Status |
| --- | --- | --- |
| Core | Holds what the person described and what was decided | [Accepted](adr/0011-tulun-owns-decisions.md) for decisions. The four things it knows are [proposed](adr/0018-core-and-packages.md) |
| Record of steps | Remembers the needs step by step, and can go back | [Accepted](adr/0019-remember-needs-step-by-step.md). Git is the first candidate. How it works is [proposed](adr/0020-the-record-is-the-source.md) |
| Documents | Put the needs into a fixed form, such as requirements or ADRs | [Accepted](adr/0019-remember-needs-step-by-step.md). [Second version](adr/0004-first-version-scope.md) |
| Packages | Decide what the structure looks like | [Accepted](adr/0017-say-it-and-see-it-drawn.md). What exactly a package brings is [proposed](adr/0018-core-and-packages.md) |
| Protocol | Says what something must do to plug in | [Accepted](adr/0006-plug-in-like-usb.md). Its details are [proposed](adr/0012-protocol-details.md) |
| Adapter layer | Handles tools that don't match the protocol | [Accepted](adr/0010-agents-write-adapters.md) |
| Shell | Conversations, members, plugins | [Accepted](adr/0007-pi-roam-as-first-shell.md): Pi Roam first |
| Isolation and rules | Limit what an agent can reach and do | [Proposed](adr/0014-two-permission-layers.md) |

For the software package, System Map, Drawhaus and Next AI Draw.io are candidate drawing tools, and Docuvia is expected to supply code knowledge. None has been chosen or tried. Drawing tools for a picture book have not been researched yet.

## What probably has to be written

1. **The flow:** listen, draw one step, take the reaction, ask what comes next. The agent asks. It does not answer for the person.
2. **The core data and the record of steps,** including going back. States, replacements and conflicts between decisions follow.
3. **The protocol and its checks,** with a [draft for diagram tools](specs/software-diagram-tools.md) in the software package.
4. **A first package,** to find out what a package really needs.
5. **Role checks:** decide what an agent may do from the role of the person asking, connected to harness-everything.

## What only a trial can show

- Whether the same core carries both a picture book and a software project.
- What going back does to later steps that depend on the one being undone.
- Whether a person and an agent really read the same picture the same way.
- Whether an agent can write an adapter that passes the checks without help.
- What is lost when a structure moves between tools and back.
- Whether role checks work in every conversation.
- Whether the Pi Roam plugins work together. Pi Roam and its plugins are still new.
- Whether Docuvia can be used from inside a VM. MCP servers that Pi Roam starts locally run outside it.

Pi Roam's security notes do not cover opening it directly to the internet, so the first version is for people who know each other.
