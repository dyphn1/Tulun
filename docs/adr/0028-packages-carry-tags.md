# ADR-0028: Packages carry tags, and the agent filters by intent

- Status: Accepted. The kinds of tag and the way of choosing are proposed
- Date: 2026-12-31

## Context

[ADR-0027](0027-the-opening-guides-and-tags.md) says that tags decide which packages and functions come in. For that, Tulun has to know what each package is good for. It should not need to understand picture books or architecture diagrams itself.

## Decision

- **Packages and skills under Tulun carry tags in advance.** Each can have several. [1]
- **The agent filters by intent,** and so finds the parts that can be used. [1]
- **The agent puts the tags on when it writes the adapter.** They are tested together with the adapter, and count only after that. [2]

## What it looks like in use

```mermaid
sequenceDiagram
  actor P as Person
  participant T as Tulun
  participant G as Agent
  participant K as Package or skill
  Note over G,K: In advance
  G->>K: Writes the adapter and puts on several tags
  G->>K: Tests the adapter and the tags together
  Note over P,K: While people talk
  P->>T: Says something
  T->>T: Tags the intent along the way
  T->>G: What can be used for this intent?
  G->>K: Filters by the tags
  K-->>T: The parts that fit come in
```

## Consequences

- Tulun only has to understand tags, not every subject.
- Adding a package means writing its adapter ([ADR-0010](0010-agents-write-adapters.md)) and its tags in one go.
- When a tool changes and its adapter is repaired, its tags are tested again too.

## Proposed, not decided

These were suggested with the question about who tags, and have not been confirmed.

**Three kinds of tag,** shown here on two tools that have been tried:

| Kind | open-slide | [mcp_excalidraw](https://github.com/yctimlin/mcp_excalidraw) |
| --- | --- | --- |
| Intent | Tell a story, give a talk | Clarify a structure, discuss |
| Output | Slides, page by page | Boxes and arrows |
| Conditions | Needs an agent login | Edits by hand can be overwritten |

**Two steps to choose.** Tags narrow the list first, and then the agent chooses by the intent in the conversation. If nothing fits, it says so and doesn't force one. Matching keywords alone is not enough, because people put the same intent in many ways.

```mermaid
flowchart LR
  all["All packages and skills"] --> narrow["Tags narrow the list"]
  narrow --> any{"Does anything fit the intent?"}
  any -->|"yes"| choose["The agent chooses from the conversation"]
  any -->|"no"| tell["The agent says that nothing fits"]
```

Not settled either: how something that plugs in without an adapter ([ADR-0012](0012-protocol-details.md)) gets its tags.

## Original words

Times are Asia/Taipei. The English is a translation.

**[1] Daniel, 2026-12-31 17:13**

> 對, 所以如果把 tulun 看做一個平台或套件  
> 那麼可以事先給於簽套在底下套件 or skill  
> 多重標籤  
> 讓 agent 根據意圖  
> 來篩選可以用的部分  

Right, so if Tulun is seen as a platform or a package, the packages or skills under it can be given tags in advance. Several tags each. Let the agent filter, by intent, the parts that can be used.

**[2] Daniel, 2026-12-31 17:14,** when the agent suggested that it puts the tags on while writing the adapter, and that they count only once tested together

> 可以，agent 貼  

Fine, the agent puts them on.
