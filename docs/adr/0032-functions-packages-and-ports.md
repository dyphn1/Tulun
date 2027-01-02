# ADR-0032: Functions, specialised functions and ports are kept apart

- Status: Accepted. How each part is built is proposed
- Date: 2027-01-02

## Context

[ADR-0007](0007-pi-roam-as-first-shell.md) chose one shell for Tulun, Pi Roam. Later that choice was going to change to bb, and was then put on hold to compare other ways. A shell is a main program itself. Daniel expects AI to kill off main programs, and gives what plugs in a better chance to survive. [2] So the question is no longer which shell to build on, but how Tulun can live on many platforms.

People should also be able to bring their own subscription and workflow. [1] On a platform they already use, both are there.

## Decision

- **One common architecture with three parts that are kept apart:** functions, specialised functions and ports. [3]
- **Tulun isn't tied to one platform.** It is an MCP service or a plugin that works across platforms. [3]

## What belongs where

```mermaid
flowchart TB
  subgraph platforms["Platforms people already use"]
    cc["Claude Code"]
    cx["Codex"]
    more["Other platforms"]
  end
  subgraph ports["Ports"]
    thin["A thin plugin for each platform"] --> mcp["MCP tools"]
    web["Picture in a browser"]
  end
  subgraph functions["Functions, the same everywhere"]
    ask["Clarify and ask"]
    decide["Keep decisions"]
    back["Go back"]
    record[("Record")]
  end
  subgraph special["Specialised functions"]
    book["Package: picture book"]
    soft["Package: software"]
  end
  cc --> thin
  cx --> thin
  more --> thin
  mcp --> functions
  web <--> functions
  functions <--> special
```

Only the thin plugin knows which platform it is on. The three names are Daniel's. [3] What is sorted under each of them here is a proposal, see below.

## What it looks like in use

```mermaid
sequenceDiagram
  actor P as Person
  participant A as Agent on the platform
  participant T as Tulun
  participant W as Picture in a browser
  P->>A: Says something
  A->>T: Hands over the exact words and the changes it suggests
  T->>T: Checks them against the rules and keeps the step
  T->>W: Draws the step
  T-->>A: Gives one question to ask
  A->>P: Asks that question
  alt Person answers
    P->>A: Answers in their own words
  else Person skips
    T->>T: The question stays open, and nothing is decided
  end
  P->>W: Keeps or removes what the agent added
  W->>T: Saved as the person's own choice
```

## What this changes in other records

| Record | Change |
| --- | --- |
| [0006](0006-plug-in-like-usb.md) | Stays. Tools plug into Tulun, and now Tulun itself also plugs into platforms |
| [0007](0007-pi-roam-as-first-shell.md) | Superseded. No platform is the base, so there is no first shell to choose |
| [0011](0011-tulun-owns-decisions.md) | Stays. The record belongs to Tulun and not to the platform |
| [0012](0012-protocol-details.md) | Point 1, using MCP, is accepted. Shell is no longer a class of tool. The other points stay proposed |
| [0018](0018-core-and-packages.md) | The split between core and packages is accepted. That the core knows exactly four things stays proposed |
| [0024](0024-the-picture-fills-the-screen.md) | The picture still fills its page, but in a platform's own browser that page is a pane beside the conversation, not the whole screen. The row for input moves to the platform. Both are proposed here and not decided |
| [0028](0028-packages-carry-tags.md), [0029](0029-everything-shown-is-html5.md) | Stay as they are |

## Consequences

- Tulun never handles a sign-in or a subscription. The platform runs the agent, and the person is already signed in there.
- When a platform disappears, only its thin plugin goes with it. The record, the packages and the picture stay.
- Adding a platform should not change the functions. If it does, the split is wrong.
- **The conversation belongs to the platform.** Tulun can refuse what breaks its rules, but it can't make an agent ask well, or stop it from talking about something else.
- People need a platform that can start a program on their computer. Chat on the web can't. It would need Tulun as a service on a server, and nobody has decided who would run that.
- **Opening the picture is fine for an agent, pressing in it is not.** Tulun can't tell who pressed. An agent that uses the browser could keep or remove things as if it were the person. For now only the plugin's instructions forbid it.

## What a trial showed

On 2027-01-02 one folder with the same functions, packages and page was installed in Claude Code 2.1.358 and Codex 0.180.0. Both programs were real. **The model was a fake one that played a script,** nobody was signed in, and there was no real browser.

- The installed files were identical. Only the manifest that each program reads is different.
- A picture book and a software project, three sentences each, gave the same record in both programs. The functions were the same files for both packages.
- A record started in one program was continued in the other.
- The functions and the software package were taken from the current trial page without changes. New are the part that runs one turn, a simple picture-book package, and three small edits in the page.

The script also made the agent misbehave on purpose:

| The agent tried to | What happened |
| --- | --- |
| Turn its own idea into a decision | Refused |
| Turn a "maybe" into a decision | Refused |
| Agree on behalf of the person | Refused when it goes through the tools. Not stopped in the picture itself: a script pressed "keep" there, and it was recorded as the person |
| Treat "skip" as an answer | Refused. The trial page still lets this through |
| Ask four questions at once, or ask one again | At most three are kept, and only one is handed over to ask |
| Pass off words that nobody said | Refused where the platform tells Tulun what the person typed. Elsewhere it goes through, and the history says that the agent put it in |

"Skip" is recognised from a list of phrases. Others, such as "I haven't thought about that yet", still get through.

Not shown: whether a real agent copies the words exactly, asks only the one question and stops, or notices decisions well. That needs a real account.

## Proposed, not decided

- **What belongs to each part.** Functions: clarify and ask, keep decisions, go back, keep the record. Specialised functions: the packages. Ports: MCP tools, a thin plugin per platform, and the picture in a browser.
- **The first two platforms are Claude Code and Codex.**
- **Three tools are enough to start:** look at the record, hand over what the person said, and go back.
- **The person talks on the platform and looks at the picture in a browser.** The input row in the picture is off there.
- **The platform's own browser comes first.** Where the platform has one, the picture opens there, beside the conversation. Otherwise it opens in the browser the person already uses. This is the answer to Daniel's question [4], and he hasn't confirmed it.
- **One question at a time is handed to the agent.** Up to three may be kept open, as in [ADR-0022](0022-agent-asks-like-a-second-person.md).
- **One plugin folder.** It follows the open [Agent Plugins](https://agent-plugins.org/specification) format, which Codex reads, plus the manifest that Claude Code needs.

## Which browser shows the picture

Daniel asked whether most agents already have a browser, or whether an MCP for a local browser is needed. [4] This comes from each product's documentation, read on 2027-01-03. None of it has been tried.

| Where the person talks | Its own browser | What the documentation says |
| --- | --- | --- |
| Claude Code in the desktop app | Yes | A [Browser pane](https://code.claude.com/docs/en/desktop) next to the conversation, which also opens pages from this computer |
| Codex in the ChatGPT desktop app | Yes | A [built-in browser](https://learn.chatgpt.com/docs/browser) in split or full view, which also opens local pages |
| VS Code | Yes | An [integrated browser](https://code.visualstudio.com/docs/debugtest/integrated-browser). Links to this computer open there, from the chat and the terminal |
| Codex in the terminal or in an editor extension | No | Its documentation says so |
| Claude Code in the terminal | None found | The person's own browser |

The picture is an ordinary page at an address on this computer, so nothing in Tulun changes between these.

**A separate browser MCP isn't needed.** Servers such as [Playwright MCP](https://playwright.dev/mcp/introduction) let an agent operate pages. Tulun only needs a place where a person looks. It would be one more thing to install, and it would give the agent hands in a picture where only the person should press.

## To test first

- A real agent on both platforms, with the same few sentences.
- A third platform, to see whether the functions really stay the same.
- The picture in each platform's own browser: whether it opens, whether it follows along, and whether a pane is wide enough.
- Whether people accept talking beside the picture instead of in it, and in the terminal even in another window. Many of the people Tulun is first for don't use Claude Code or Codex ([ADR-0021](0021-start-with-people-who-cannot-describe-it.md)).

## Original words

Times are Asia/Taipei. The English is a translation.

**[1] Daniel, 2027-01-02 12:54,** with links to DeerFlow and T3 Code

> 幫我找找類似的  
> 我想利用這些 ADE 作為外框架構  
> 這樣使用者就可以整合他們自己的訂閱跟工作流  

Help me find similar ones. I want to use these ADEs as the outer shell. That way users can bring in their own subscriptions and workflows.

**[2] Daniel, 2027-01-02 23:48,** after the agent listed the pros and cons of Tulun as its own main program

> 我認為未來的主要軟體都會被 ai 打死  
> 做成插件化才更有機會活下來  

I think the main programs of the future will all be killed off by AI. Making it pluggable gives it a better chance to survive.

**[3] Daniel, 2027-01-02 23:51,** when the agent suggested that the core becomes a plugin that isn't tied to one host

> 可以採用共同架構  
> 將功能, 專業功能, 街口拆開  
> 這樣就不會綁死在一個平台上  
> 而是橫跨多平台的 MCP service or Plugin  

We can use a common architecture that separates functions, specialised functions and ports. Then it isn't tied to one platform, but is an MCP service or plugin across several platforms. (街口 is a typing slip for 接口, port.)

**[4] Daniel, 2027-01-03 00:05,** after the first version of this draft, which spoke only of "the browser"

> 大多 agent 不適都有自帶 browser??  
> 還是接一個 for local browser 的 MCP??  

Don't most agents come with their own browser? Or do we connect an MCP for a local browser? (不適 is a typing slip for 不是.)
