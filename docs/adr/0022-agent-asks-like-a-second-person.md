# ADR-0022: The agent asks like a second person in the discussion

- Status: Accepted
- Date: 2026-12-30

## Context

[ADR-0015](0015-people-do-the-thinking.md) keeps the agent from leading. An early trial page went too far with it: the agent only collected words and drew them. That is not how two people work out a structure together.

## Decision

After drawing, the agent asks a few more questions, as the other person in a discussion would. [1]

## What it looks like in use

```mermaid
sequenceDiagram
  actor P as Person
  participant T as Tulun
  participant D as Picture
  P->>T: Says something
  T->>D: Draws what was said
  D-->>P: Looks at it
  T->>P: Asks one to three short questions
  alt Person answers
    P->>T: Answers, in any order
    T->>D: Changes the picture
  else Person moves on
    T->>T: Keeps the question open
  end
```

## Consequences

- Questions are about what the picture leaves open. They don't bring in ideas of the agent's own.
- The trial page asks at most three short questions a turn. People may leave them unanswered, and the agent doesn't ask the same one again. The number is a starting point, not a decision.
- The work goes picture by picture. For Tulun's own design the order is the top-level structure, then the screen, then artwork and overall style. [1]

## Original words

Times are Asia/Taipei. The English is a translation.

**[1] Daniel, 2026-12-30 15:13**

> 不太對, 如果是我跟另一位兩人對談  
> 討論結構  
> 應該還會多問幾句  
> 第一層架構我會畫上類別圖  
>
> 人 > tulun > 圖形輸出 > 文件  
>
> 第二章劃出 tulun 版本大概怎麼樣  
> 第三章來決定美術跟整體產品風格 ui/ ux  

Not quite. If I were talking a structure through with another person, there would be a few more questions. For the first layer I would draw a class diagram: person > Tulun > picture output > documents. The second picture shows roughly what Tulun's screen looks like. The third settles the artwork and the overall product style, UI/UX.
