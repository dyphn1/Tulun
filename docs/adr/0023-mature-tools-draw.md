# ADR-0023: Mature tools draw, the agent clarifies

- Status: Accepted
- Date: 2026-12-30

## Context

In the trials the agent drew the pictures itself. They were slow and looked rough, and the result looked like what any agent would draw.

## Decision

The agent's real job is to help people clarify. Drawing goes to mature, more specialised tools. [1] Many of them are open source and free to use. [2]

## What it looks like in use

```mermaid
flowchart LR
  person["Person"] -->|"talks"| agent["Agent: clarifies and asks"]
  agent --> record["Record: words and decisions"]
  record --> port(["Tulun's port"])
  port --> a["Tool for slides"]
  port --> b["Tool for picture books"]
  port --> c["Tool for engineering diagrams"]
  a --> picture["Picture"]
  b --> picture
  c --> picture
  picture -->|"looks and adds"| person
```

## Consequences

- Drawing tools plug in through the port ([ADR-0006](0006-plug-in-like-usb.md)), so different pictures can use different tools.
- People should be able to choose a style, and speed has to be balanced with how accurate the style is. [3]
- [open-slide](https://github.com/open-slide/open-slide) is the first candidate to try, for the third picture. It has not been chosen. Tried on 2026-12-31, it gave layout and colours but no illustrations, so the agent still drew the shapes ([ADR-0030](0030-tool-style-and-function-bar.md)).
- The trial page still draws simple boxes itself until a tool is connected.

## Original words

Times are Asia/Taipei. The English is a translation.

**[1] Daniel, 2026-12-30 15:03**

> 所以我說需要一些成熟的工具阿  
> 不一定要用 agent 自己畫阿  
> 我們真的需要的 agent 幫忙釐清  
> 畫圖甚麼地交給更專案的工具  

That is why I said we need mature tools. The agent doesn't have to draw it itself. What we really need the agent for is helping to clarify. Drawing goes to more specialised tools.

**[2] Daniel, 2026-12-30 15:04**

> 現在超多開源專案, 很多不用錢就能畫出來的  
> 例如 open-slide  

There are so many open-source projects now, and many can draw it for free. For example open-slide.

**[3] Daniel, 2026-12-30 14:14**

> 1. 沒有風格可以選擇, 今天是你硬畫出來. 沒有使用其他成熟工具 or skill  
> 導致比較粗糙  
> 2. 時間有點久, 要怎麼平衡速度與準確樣式  

1. There is no style to choose. You forced the drawing out yourself, without other mature tools or skills, so it is rough. 2. It takes a while. How do we balance speed and accurate style?
