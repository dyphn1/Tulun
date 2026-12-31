# ADR-0025: History recalls decisions, and stays closed until it is needed

- Status: Accepted
- Date: 2026-12-30

## Context

The first wish for the screen was to see the history, who decided, an input box and version information. Talking it through showed that most of this is only needed when something goes wrong.

## Decision

- **History stays closed until someone opens it,** like the revision history of a document. Names appear there and not on the picture. [1]
- **There is no separate version number.** For most people, looking back means recalling which decision was made on which date. Behind it, that is one step in the record, such as one git commit. [2]
- **Any step can be rolled back.** [3]

## What it looks like in use

```mermaid
flowchart TD
  picture["Only the picture is on screen"] -->|"something seems wrong"| open["Person opens the history"]
  open --> date["Decisions, grouped by date"]
  date --> one["One decision: the picture as it was, the words, who and when"]
  one -->|"just looking"| close["Close it"]
  close --> picture
  one --> back["Return to that step"]
  one --> only["Take back only that step"]
  back --> step["Saved as a new step"]
  only --> step
  step --> picture
```

## Consequences

- Since [ADR-0030](0030-tool-style-and-function-bar.md), people open the history from the function bar on the left. The bar is folded too, so nothing about the history shows until someone wants it.
- Opened, the history is grouped by date and shows decisions first. Opening one shows the picture as it was, the original words, who said them and when.
- People never see git terms.
- Rolling back offers two choices in the trial page: return to a step, or take back only that step. A rollback is itself a step, so it can be undone.
- [Docuvia](https://github.com/dyphn1/Docuvia) works on the same idea for code. It ties decisions to commits, while Tulun ties them to steps of a discussion.

## Original words

Times are Asia/Taipei. The English is a translation.

**[1] Daniel, 2026-12-30 16:12**

> 點了才看, 像是 window doc 的歷史紀錄也是開了才看得見修改紀錄  
> 沒事大家不再議紀錄是誰  
> 出問題才需要追究  

Only when you click, like the history of a Word document: you see the changes only when you open it. Normally nobody cares who it was. It only needs to be traced when something goes wrong.

**[2] Daniel, 2026-12-30 16:14**

> 對, 不一定是版本, 你也可以是 git 紀錄對應那一步  
> 那一個日期做得決定  
> 對大多數人來說就是回憶那一步做的決策  
> (docuvia 在做的)  

Right, it doesn't have to be a version. It can be the git record that matches that step, the decision made on that date. For most people it is recalling the decision made at that step. (What Docuvia is doing.)

**[3] Daniel, 2026-12-30 14:36**

> 還有回滾, 應該是可以回滾任何一部  

And rollback: it should be possible to roll back any step.
