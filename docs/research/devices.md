# Candidate devices

Existing projects that could plug into Tulun, and what each one still lacks. The approach follows [ADR-0005](../adr/0005-integrate-existing-projects.md) and [ADR-0006](../adr/0006-plug-in-like-usb.md).

Compiled on 2026-12-30 from code and documentation. **Nothing was installed or run.** These are candidates, not choices.

Several of them are Pi Roam plugins. Since [ADR-0031](../adr/0031-bb-as-first-shell.md) the first shell is bb, and those don't run there. They need an adapter or a replacement.

| Function | Candidate | Licence | Last commit | What it offers | What is missing |
| --- | --- | --- | --- | --- | --- |
| Isolate the agent | [Gondolin plugin](https://github.com/badlogic/pi-roam-gondolin) | MIT | 2026-12-25 | Pi Roam plugin. The agent works in a small VM and reaches only the folders and sites it is given | Agent tools need Pi Roam 1.13. The code reviewed was 1.12.0 |
| Control by who is asking | [Marginalia](https://github.com/gefersonhess/marginalia) | MIT | 2026-12-29 | Pi Roam plugin. When someone without permission asks an agent to act in a document, it asks an approver first | Diagrams and ordinary conversations |
| Stop risky actions | [Guard](https://github.com/PedroKlein/pi-roam-plugins/tree/main/plugins/guard) | MIT | 2026-12-30 | Pi Roam plugin. Asks before risky commands and shows who requested them | A connection to harness-everything |
| Shared diagram | [System Map](https://github.com/rcarmo/pi-roam-plugins/tree/main/plugins/systemmap) | MIT | 2026-12-30 | Pi Roam plugin. People and agents change one diagram, and links know which boxes they join | Comments and editing by dragging |
| Shared diagram with comments | [Drawhaus](https://github.com/rodacato/drawhaus) | MIT | 2026-12-29 | Agents read and answer comments over MCP | No Pi Roam plugin found |
| draw.io editor | [Draw.io plugin](https://github.com/rcarmo/pi-roam-plugins/tree/main/plugins/drawio) | MIT | 2026-12-30 | Pi Roam plugin with an offline editor | Editing by several people at once |
| Convert between diagram formats | [Inkboard](https://github.com/VictorLetirand/inkboard) | MIT or Apache 2.0 | 2026-12-21 | Command-line conversion between draw.io, Excalidraw and Mermaid. Could help an agent write adapters | Conversion to Tulun's own ids |
| Turn discussion into decisions | [Marginalia](https://github.com/gefersonhess/marginalia) | MIT | 2026-12-29 | Closed discussions get a summary that can be saved to a repository | States, conflicts and ADR format |
| Requirement and design documents | [OpenSpec](https://github.com/Fission-AI/OpenSpec) | MIT | 2026-12-29 | Writes specs. A [plugin](https://github.com/T3-Venture-Labs-Limited/pi-roam-plugins/tree/main/openspec-view) shows progress in Pi Roam | Carrying decisions into a proposal |
| Team sign-in | [OIDC plugin](https://github.com/PedroKlein/pi-roam-plugins/tree/main/plugins/oidc) | MIT | 2026-12-30 | Pi Roam plugin. Gives roles by group | Nothing found so far |

## Decision management

This is [what Tulun has to keep in order](../adr/0002-decisions-are-what-lasts.md). Only one first search has been done.

| Project | Licence | Last commit | What it does |
| --- | --- | --- | --- |
| [projectmem](https://github.com/riponcm/projectmem) | MIT | 2026-12-24 | A new decision can replace an old one without deleting it. Warns about records that may be out of date. Has MCP |
| [memory-conflict-gate](https://github.com/vertciti/memory-conflict-gate) | MIT | 2026-12-11 | Freezes memories that contradict each other or expire, until a named person resolves them |
| [Docuvia](https://github.com/dyphn1/Docuvia) | MIT | 2026-12-30 | Ties decisions to code, and checks whether that code still exists |

None of the three was found to cover the step where several people discuss a diagram and the result becomes a decision with a state.
