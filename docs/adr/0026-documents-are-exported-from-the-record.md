# ADR-0026: Documents are exported from the record and cite each decision

- Status: Accepted
- Date: 2026-12-30

## Context

[ADR-0019](0019-remember-needs-step-by-step.md) says that needs become documents. This record says where the documents come from and how they show who decided what.

## Decision

- **Documents come from the conversation.** Tulun collects it, analyses it and adds the pictures. Professional templates then produce what each reader needs, such as an ADR, slides or plain Markdown. [1]
- **They are exported from the record in a fixed format, as often as wanted.** Recording and organising go on all the time while people clarify. When the discussion changes, the document is updated. [3]
- **Decisions are marked with whose they are.** What matters is the intent, not the person's role: when someone is making a decision, it is recorded as theirs. The document is polished, and a mark such as [1] leads back to the original words. [3]

## What it looks like in use

```mermaid
sequenceDiagram
  actor P as Person
  participant T as Tulun
  participant R as Record
  participant D as Document
  loop While people clarify
    P->>T: Says something
    alt It is a decision
      T->>R: Saves the step, marked as this person's decision
    else It is not a decision
      T->>R: Saves the step
    end
    T->>R: Keeps organising
  end
  P->>T: Asks for a document
  T->>D: Exports through a template, with [1] beside each decision
  D-->>P: [1] leads back to the original words
  P->>T: Changes something later
  T->>R: Saves the step
  T->>D: Exports again
```

## Consequences

- The same person may discuss one day and confirm or decide on another, so nobody gets a fixed role. [2]
- Each step has to keep the exact words, who said them, when, and whether it was a decision.
- Export belongs to the second version ([ADR-0004](0004-first-version-scope.md)). Until then documents are written by hand in the same form. This record is one of them.

## Original words

Times are Asia/Taipei. The English is a translation.

**[1] Daniel, 2026-12-30 15:18**

> 1. 從收集對話, 並進行分析後加上圖形, 並透過專業的模板產出 FOR 不同需求的人  
> ADR, PPT,  power point 等等, 也有可能是單存的 MD  

1. Collect the conversation, analyse it, add pictures, and produce output through professional templates for people with different needs: ADR, PowerPoint and so on, or possibly plain Markdown.

**[2] Daniel, 2026-12-30 15:18**

> 2. 我認為用說的, 先不要動手直接改 (或者可以提供改文字?)  
> 3. 不一定一種, 假設今天有專案功能, 上次我們可能討論到一半, 這次是來進行確認  
> 人可能變成進行決定  

2. I think by talking, no direct editing for now (or could editing the text be offered?). 3. Not necessarily one kind. Say there are projects: last time we may have stopped halfway, and this time we come to confirm. The person may turn into the one deciding.

**[3] Daniel, 2026-12-30 16:10**

> 1. 這不用理會, 身分不是重點, 意圖才是  
> 當我們發現她在進行決定的時候, 應該將某某某的決定標註上去  
> 文件則是潤飾後, 在原文對照中標記 [1] 某某的決定這類  
> 2. 更新, 你可以想像 git 在後面紀錄的所有步驟, 然後用固定格式結構匯出  
> 所以紀錄跟整理會在釐清的階段不斷做, 然後可以匯出很多次  

1. Never mind that. Identity isn't the point, intent is. When we notice that someone is making a decision, it should be marked as that person's decision. The document is polished, and in the comparison with the original it is marked like "[1] so-and-so's decision". 2. Update it. Imagine git recording every step behind the scenes, then exporting in a fixed format. So recording and organising go on throughout the clarifying stage, and it can be exported many times.
