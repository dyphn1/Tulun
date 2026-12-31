# ADR-0030: A professional-tool style, and a function bar that folds away

- Status: Accepted. The replaceable schema comes later
- Date: 2026-12-31

## Context

[ADR-0024](0024-the-picture-fills-the-screen.md) settled the layout and left the look for later. The same picture, Tulun's own top-level structure, was then made in four styles: picture book, conversation, professional tool and poster. On the trial page the button for the next picture also got in the way of the input box.

## Decision

- **The professional-tool style is the base.** [1]
- **Later, the style becomes a schema that can be replaced.** Not now. [1]
- **A function bar holds what people pick from:** the history, every picture, and the next picture. It stays folded, and opens when the pointer moves over it. That keeps the screen simple, and is easier for children and people who aren't engineers. [2]
- **It sits on the left.** Without a mouse, a tap opens it. [2][3]

## What it looks like in use

```mermaid
stateDiagram-v2
  state "Folded: a narrow strip with icons" as folded
  state "Open, on top of the picture" as opened
  state "History is open beside the bar" as history
  state "The chosen picture fills the screen" as chosen
  state "An empty page asks what comes next" as following
  [*] --> folded
  folded --> opened: move over it, or tap it
  opened --> folded: move away, or tap outside
  opened --> history: History
  opened --> chosen: one of the pictures
  opened --> following: next picture
  history --> folded: close it
  chosen --> folded
  following --> folded
```

## Consequences

- The picture doesn't move when the bar opens. The bar lies on top of it.
- Only the row for input, with the agent's questions, is left at the bottom. Choices still come one at a time on the right, as [ADR-0024](0024-the-picture-fills-the-screen.md) says.
- History is opened from the bar. What it shows doesn't change ([ADR-0025](0025-history-recalls-decisions.md)).
- When the agent showed the four styles, it noted that this one shows relations most clearly. It also noted that it may feel distant to people who don't write code, and many of the people Tulun is first for don't ([ADR-0021](0021-start-with-people-who-cannot-describe-it.md)).
- On the trial page, colours, fonts and lines are kept in one place, but the shapes are still part of the drawing code. A schema has to cover both.
- The left side, the tap and the way the bar closes were the agent's choices. Daniel tried the bar and accepted it. [3]

## Original words

Times are Asia/Taipei. The English is a translation.

**[1] Daniel, 2026-12-31 17:23,** choosing from four styles, where 3 is the professional tool

> 我個人喜歡 3, 先以 3 作為基礎  
> 以後把這種打造成 schema 可以替換  

Personally I like 3. Take 3 as the base for now. Later, build this kind of thing into a schema that can be replaced.

**[2] Daniel, 2026-12-31 17:30**

> 我覺得挑選下一頁跟歷史那些  
> 我們可以在左邊或右邊有個功能列  
> 平時縮起來  
> 滑過去就可以點選這樣  
> 版面會更簡潔  
> 對於小朋友或非工程專業者也比較方便  

For picking the next page, the history and so on, I think we can have a function bar on the left or the right. Normally it is folded, and you move over it to pick. The layout gets simpler, and it is also easier for children or people without an engineering background.

**[3] Daniel, 2026-12-31 17:35,** when the agent asked whether opening and folding the bar on the left feels right

> 順手，就這樣  

It feels right. Keep it like this.
