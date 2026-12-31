# ADR-0021: Start with people who can't describe what they need

- Status: Accepted
- Date: 2026-12-30

## Context

[ADR-0001](0001-clarify-intent-first.md) says that Tulun clarifies intent first. This record says for whom. Many people want to build something with AI but don't know engineering, and nobody has told them how to describe what they need.

## Decision

Tulun is first for people who want to build a product with AI and don't know how to describe it in detail. They talk, the agent draws a concept picture, and they enrich and clarify their needs step by step. [1]

- **Any first sentence is fine.** People ramble at first. Tulun collects what they say and puts it in order gradually. [2]
- **Intent comes before the kind of picture.** A picture book or an engineering diagram is already a fairly clear intent. Kinds of flow are sorted out over time, and the agent combines them. [3]

## What it looks like in use

```mermaid
flowchart TD
  say["Person says whatever comes to mind"] --> collect["Tulun collects it and places it loose"]
  collect --> enough{"Do their words show what belongs together?"}
  enough -->|"not yet"| more["Person looks and says more"]
  more --> collect
  enough -->|"yes"| order["Tulun puts it in order"]
  order --> intent["The intent becomes clear"]
  intent --> book["Picture book"]
  intent --> eng["Engineering diagram"]
  intent --> other["Something else"]
```

## Consequences

- Nobody has to choose a diagram type before starting.
- Tulun doesn't open with a question or a form. Since [ADR-0027](0027-the-opening-guides-and-tags.md), people may pick an identity or an intent at the start, and can skip it.
- Things appear loose at first. When the agent arranges them itself, that is marked as the agent's.
- The positioning is narrow on purpose. It doesn't list everything Tulun can do.

## Original words

Times are Asia/Taipei. The English is a translation.

**[1] Daniel, 2026-12-30 14:42**

> 第一步產品定位  
> "意圖先決", 當你想透過 ai 建立產品的時候, 你知道怎麼去詳細描述嗎?  
> 不懂工程學的你, 要怎麼來釐清需求呢  
>
> 現在只要你說, ai agent 就能畫出概念圖給你  
> 讓你一步步豐富你並釐清你的需求  

Step one, positioning: "intent first". When you want to build a product with AI, do you know how to describe it in detail? If you don't know engineering, how do you clarify what you need? Now you only have to say it, and the AI agent draws a concept picture for you, so you can enrich and clarify your needs step by step.

**[2] Daniel, 2026-12-30 14:45**

> 對, 你要想像很多不動電腦, 不懂自己動手的人, 怎麼知道第一步該說甚麼  
> 當然是隨便說說  
> 然後不斷收集後慢慢整理先後  

Right, imagine the many people who don't know computers or how to do it themselves. How would they know what to say first? Of course they just say whatever comes to mind. Then keep collecting, and slowly sort out what comes first.

**[3] Daniel, 2026-12-30 14:44**

> 刻意先收載, 後面應該會慢慢分類出不同行為流程的類別  
> 讓 agent 自行組合  
> 意圖 > 圖像呈現  
>
> 繪本, 工程圖, 都是比較明確的意圖  

Narrowed on purpose for now. Later, kinds of behaviour flow should be sorted out gradually, and the agent combines them itself. Intent > picture. Picture books and engineering diagrams are both fairly clear intents.
