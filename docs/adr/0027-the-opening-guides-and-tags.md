# ADR-0027: The opening guides and tags

- Status: Accepted. That packages come in without asking first is proposed
- Date: 2026-12-31

## Context

[ADR-0021](0021-start-with-people-who-cannot-describe-it.md) says that any first sentence is fine. The idea for the first screen was that people pick their identity or the intent of their project, and that this sets which basic functions they get. [1] The two had to fit together: a choice at the start must not stop people who just want to talk.

## Decision

- **Any start works, in any order.** People can say whatever comes to mind, continue a project, or pick an identity or an intent. Picking can be skipped. [2]
- **The opening guides, and tags along the way.** It is not a form to fill in first. [2]
- **The tags decide which packages and functions come in.** [2]

## What it looks like in use

```mermaid
flowchart TD
  talk["Say whatever comes to mind"] --> guide["Tulun guides, and tags along the way"]
  resume["Continue a project"] --> guide
  pick["Pick an identity or an intent, or skip it"] --> guide
  guide --> tags["The tags show what the intent is"]
  tags --> match["The packages and functions that fit come in"]
  match --> draw["Tulun draws"]
  draw -->|"people say more"| guide
```

## Consequences

- Nothing has to be answered before the first picture. [ADR-0021](0021-start-with-people-who-cannot-describe-it.md) still holds.
- A picked identity is only a clue to the intent. Identity isn't the point, as [3] in [ADR-0026](0026-documents-are-exported-from-the-record.md) says.
- Tagging goes on while people talk, so a tag can change when the intent does.
- How tags on the intent meet tags on packages is decided in [ADR-0028](0028-packages-carry-tags.md).

## Proposed, not decided

Packages come in without asking first. If the wrong one comes in, saying so is enough to change it. The reason is not to interrupt people while they talk. This was suggested and has not been confirmed.

## Original words

Times are Asia/Taipei. The English is a translation.

**[1] Daniel, 2026-12-30 16:32**

> 如果是我, 第一次會讓使用者選他的身分或專案意圖  
> 利用那些資訊做選做基本功能的範圍  

If it were me, the first time I would let users pick their identity or the intent of their project, and use that to choose the range of basic functions.

**[2] Daniel, 2026-12-31 17:11**

> OK, 可以跳過  
> 本來人的行為就是亂序的  
> 也有可能是接續某個專案繼續  
>
> 應該說一開始應該是偏向引導順便進行標記  
> 來決定等等要配上那些套件或功能  

OK, it can be skipped. What people do is out of order anyway. They may also be continuing an existing project. Put it this way: the start should lean towards guiding, and tag along the way, to decide which packages or functions to bring in next.
