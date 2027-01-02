# Projects reviewed

Compiled on 2026-12-30. Licences come from each project's licence file, and dates are the last commit on the default branch. Features come from documentation and code. **Nothing was installed or run,** except bb.

Projects that could plug in for a specific function are in [devices.md](devices.md).

This review was made for software projects. Tools for other packages, such as a picture book, have not been researched yet.

## Shells

| Project | Licence | Last commit | Commercial use | Notes |
| --- | --- | --- | --- | --- |
| [Pi Roam](https://github.com/earendil-works/pi) | MIT | 2026-12-30 | Yes | The first choice until [ADR-0032](../adr/0032-functions-packages-and-ports.md). Good for several people. Signs in to the Claude plan itself |
| [QM](https://github.com/yc-software/qm) | MIT | 2026-12-30 | Yes | Alternative. Strong on Slack and approvals. Interface changes mostly need a fork |
| [AgentTeams](https://github.com/agentscope-ai/AgentTeams) | Apache 2.0 | 2026-12-29 | Yes | Has a task board. Worth another look when work assignment is added |
| [AgenticOS](https://github.com/vstorm-co/agenticos) | Apache 2.0 | 2026-12-29 | After replacing a part | Its PDF component, PyMuPDF, is AGPL |
| [OpenBot](https://github.com/CopilotKit/openbot) | MIT, plus an Intelligence licence | 2026-12-29 | Production needs a paid licence | Does not meet the shell requirement |
| [Multica](https://github.com/multica-ai/multica) | Apache 2.0 with conditions | 2026-12-30 | Hosting for other organisations needs a commercial licence | Does not meet the shell requirement |

Added on 2027-01-02, when people's own subscriptions became a requirement. Since [ADR-0032](../adr/0032-functions-packages-and-ports.md) these are platforms Tulun could plug into, not a base:

| Project | Licence | Last commit | Whose agent runs | Notes |
| --- | --- | --- | --- | --- |
| [bb](https://github.com/get-bb/bb) | MIT | 2027-01-01 | The person's own Claude Code, Codex and others | Tried without a real browser or agent. A plugin can have a whole page |
| [Paseo](https://github.com/getpaseo/paseo) | Apache 2.0 | 2027-01-02 | The person's own Claude Code, Codex and others | HTML has to go into an isolated frame |
| [T3 Code](https://github.com/pingdotgg/t3code) | MIT, except its name and icons | 2027-01-01 | The person's own Claude Code, Codex and others | No plugins for the interface |
| [DeerFlow](https://github.com/bytedance/deer-flow) | MIT | 2027-01-02 | Its own | Uses the sign-in data of Claude Code directly |

## Diagram tools

| Project | Licence | Last commit | Several editors at once | Comments on a part | MCP | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| [System Map](https://github.com/rcarmo/pi-roam-plugins/tree/main/plugins/systemmap) | MIT | 2026-12-30 | Yes | No | Agent tools inside Pi Roam | Pi Roam plugin. Up to 64 boxes and 100 links per diagram |
| [Drawhaus](https://github.com/rodacato/drawhaus) | MIT | 2026-12-29 | Yes | Yes, and agents can read and reply | Yes | Mainly one maintainer. No built-in AI chat |
| [Next AI Draw.io](https://github.com/DayuanJiang/next-ai-draw-io) | Apache 2.0 | 2026-12-27 | Not found | Not found | Yes | Built-in AI chat. Diagrams are stored in each user's browser |
| [Slatebox](https://github.com/slatebox/slatebox) | MIT, except `enterprise/` | 2026-12-29 | Yes | Yes | Yes | Public since late November 2026. Mainly one maintainer |
| [CollabMD](https://github.com/andes90/collabmd) | MIT | 2026-12-29 | Yes | Excalidraw files only | Yes | Diagrams and documents are files in Git |
| [OpenDiagram](https://github.com/Itz-Agasta/OpenDiagram) | AGPL 3.0 | 2026-11-22 | On its roadmap | Not checked | On its roadmap | Licence differs from Tulun's MIT |

## May be useful later

| Need | Project | Licence | Last commit |
| --- | --- | --- | --- |
| Architecture diagrams from code | [CodeBoarding](https://github.com/CodeBoarding/CodeBoarding) | MIT | 2026-12-25 |
| Understand an old project | [Understand Anything](https://github.com/KnowifyLab/Understand-Anything) | MIT | 2026-12-27 |
| Understand an old project | [graphify](https://github.com/Graphify-Labs/graphify) | Apache 2.0 | 2026-12-30 |
| Several diagrams from one model | [LikeC4](https://github.com/likec4/likec4) | MIT | 2026-12-28 |
| Architecture, requirements and decisions together | [radical.tools](https://github.com/radicaltools/radical.tools) | MIT | 2026-12-29 |
| Requirements into specs and tasks | [Spec Kit](https://github.com/github/spec-kit) | MIT | 2026-12-22 |
| Fishbone diagrams | [Mermaid](https://github.com/mermaid-js/mermaid) | MIT | 2026-12-28 |

## Licences that don't fit

These are useful references, but their code won't be merged here.

- **[tldraw](https://github.com/tldraw/tldraw):** production use needs a licence key.
- **[GitNexus](https://github.com/abhigyanpatwari/GitNexus):** non-commercial use only.
- **[dAIgram](https://github.com/joshuakosasih/dAIgram), [draw.io MCP](https://github.com/jgraph/drawio-mcp), [Doop](https://github.com/doop-design/doop):** AGPL.
- **[drawio-collab](https://github.com/sque/drawio-collab):** no licence file found.

## Similar products

- **[Eraser](https://docs.eraser.io/what-is-eraser):** the closest. It draws from a repository and has comments and version history, and agents can read and write diagrams. Its documentation doesn't mention diagrams for non-engineers or decision records.
- **[Archify](https://github.com/tt-a1i/archify):** open source. Turns ideas or code into interactive diagrams. Its page doesn't mention group discussion.
- **[mcp_excalidraw](https://github.com/yctimlin/mcp_excalidraw):** open source. An agent draws live on a canvas. Its page doesn't mention comments.
