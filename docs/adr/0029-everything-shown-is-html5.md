# ADR-0029: Everything shown is HTML5, and the record is kept apart

- Status: Accepted
- Date: 2026-12-31

## Context

[ADR-0023](0023-mature-tools-draw.md) leaves drawing to different tools, and each has its own output. Without a common format, Tulun would need a different way to show each one. Slides, UML, moving interfaces and three.js scenes already run in a browser. [1]

## Decision

- **Everything shown on screen is HTML5.** [1][2]
- **The record is kept separately,** in Tulun's own format. [2]

## What it looks like in use

```mermaid
flowchart LR
  record[("Record, in Tulun's own format")] --> slides["Slides"]
  record --> uml["UML"]
  record --> ui["Moving interface"]
  record --> three["3D scene in three.js"]
  blender["Blender model"] -->|"exported as glTF"| three
  slides --> screen["HTML5 on screen"]
  uml --> screen
  ui --> screen
  three --> screen
  screen --> person["Person looks"]
  person -->|"says more"| record
```

## Consequences

- The port gets simpler. However a package is made, it has to hand over something that opens in a browser.
- Blender is a desktop program. Its models are exported as glTF and shown through three.js.
- The record can be rolled back and compared, which HTML would make hard.
- The style can change without redoing the record.
- HTML5 is also an easy way to make a prototype. [1] Building prototypes still comes later ([ADR-0004](0004-first-version-scope.md)).
- This is about the screen. Exported documents keep the format their readers need ([ADR-0026](0026-documents-are-exported-from-the-record.md)).
- What the record's own format looks like is not decided here. See [ADR-0020](0020-the-record-is-the-source.md).

## Original words

Times are Asia/Taipei. The English is a translation.

**[1] Daniel, 2026-12-31 17:17**

> 我在想一個格式問題  
> 我們要不要限定在 HTML5 這一類  
> 現在流行的 three.js blender  
> 等等  
> 還有一些動態的 UI  
> 或是投影片  
> UML  
>
> 這些都很適合用 HTML5 來進行  
> 作為 prototype 也很簡易  

I'm thinking about a format question. Should we limit it to HTML5 and the like? There is what's popular now, three.js, Blender and so on, and also moving UI, slides, UML. All of these suit HTML5 well, and it is easy as a prototype too.

**[2] Daniel, 2026-12-31 17:18,** when the agent asked whether to settle it as "everything shown is HTML5, and the record is kept separately"

> 就這樣定  

Settled like that.
