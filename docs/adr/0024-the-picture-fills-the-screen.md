# ADR-0024: The picture fills the screen

- Status: Accepted. [ADR-0030](0030-tool-style-and-function-bar.md) settles the look and what is on the left
- Date: 2026-12-30

## Context

The first layout showed what the person said, the picture and a list of decisions side by side. It had too much text, and it didn't show what the product is for.

## Decision

- **The picture fills the screen.** Controls sit on the left, on the right and at the bottom. [1]
- **Choices come one at a time on the right.** Once a style is picked, that choice folds away and the next one appears. Each can be skipped, so that young children can use it quickly. [1]
- **One row for input.** People speak or type into the same place. [2][3]
- **Several people can take part.** The screen shows who is there. A decision isn't necessarily one person's. [3]

## What it looks like in use

Choices on the right, one at a time:

```mermaid
stateDiagram-v2
  state "One choice is open, for example the style" as open
  state "Folded, showing what was picked" as picked
  state "Folded, marked as not chosen yet" as skipped
  state "The next choice opens" as following
  [*] --> open
  open --> picked: pick
  open --> skipped: skip
  picked --> following
  skipped --> following
  picked --> open: change it later
  skipped --> open: come back to it
```

When several people take part:

```mermaid
flowchart LR
  a["Person A wants a box"] --> same{"Do they agree?"}
  b["Person B wants a robot"] --> same
  same -->|"yes"| decided["Recorded as a decision"]
  same -->|"no"| both["Both stay, marked as undecided"]
  both -->|"they talk it over"| same
```

## Consequences

- Skipping a choice doesn't count as agreeing to what the agent picked.
- When two people disagree, both versions stay and are marked as undecided.
- The look itself is settled later, with dedicated UI/UX tools or skills. [3] The base style is chosen in [ADR-0030](0030-tool-style-and-function-bar.md).
- What sits on the left is settled there too: a function bar that stays folded, with the history, the pictures and the next picture.
- [ADR-0032](0032-functions-packages-and-ports.md) proposes that on a platform people talk to their agent there, and the input row in the picture is off. In a platform's own browser the picture is a pane beside the conversation, so it fills that pane and not the screen.
- Who decided what is not shown here. See [ADR-0025](0025-history-recalls-decisions.md).

## Not decided

Changes are made by talking for now. Whether people may also edit the text in a picture directly was raised as a question and is still open. See [2] in [ADR-0026](0026-documents-are-exported-from-the-record.md).

## Original words

Times are Asia/Taipei. The English is a translation.

**[1] Daniel, 2026-12-30 14:24**

> 正確來說  
> 應該是主要畫面佔滿版面, 左右下是控制面板  
> 畫面的右側, 第一頁選擇了風格然後縮合起來, 讓使用者選下一項  
> 可以跳過  
> 這樣小朋友才能快速使用  

More precisely, the main picture should fill the layout, with control panels left, right and at the bottom. On the right, the first page picks a style and then folds away, and the user picks the next item. It can be skipped. That way children can use it quickly.

**[2] Daniel, 2026-12-30 14:24**

> yes, 還可以加上一個麥克風, 我認為未來應該都是用說的  

Yes, and a microphone can be added. I think in future everything will be spoken.

**[3] Daniel, 2026-12-30 14:36**

> 大致像這樣  
> 剩下的要找專門的 UI/ UX 工具或 SKILL 調整了  
> 不過功能確實如此  
> 我認為麥克風那行應該也可以輸入是一段輸入框, 可以用語音或手打  
> 某個位置可能要有目前餐與者資訊等等  
> 支援多人  
> 決定未必是一人  

Roughly like this. The rest needs dedicated UI/UX tools or skills, but the functions are right. I think the microphone row should also be a text box, for voice or typing. Somewhere there should be information about who is taking part. Support several people. A decision isn't necessarily made by one person.
