# Architecture decision records

Each record covers one decision. **Accepted** means the maintainer has decided it. **Proposed** means it is not confirmed and may change.

| No. | Decision | Status |
| --- | --- | --- |
| [0001](0001-clarify-intent-first.md) | Clarify intent first | Accepted |
| [0002](0002-decisions-are-what-lasts.md) | Decisions are what lasts | Accepted |
| [0003](0003-diagrams-as-the-basic-form.md) | Diagrams are the basic form | Accepted, partly superseded by 0017 |
| [0004](0004-first-version-scope.md) | The first version draws, saves each step and can go back | Accepted |
| [0005](0005-integrate-existing-projects.md) | Integrate existing projects first | Accepted |
| [0006](0006-plug-in-like-usb.md) | Tulun is a USB-like port with its own protocol | Accepted |
| [0007](0007-pi-roam-as-first-shell.md) | Pi Roam is the first shell | Superseded by 0032 |
| [0008](0008-name-tulun.md) | The name is Tulun | Accepted |
| [0009](0009-mit-licence.md) | Tulun uses the MIT licence | Accepted |
| [0010](0010-agents-write-adapters.md) | Agents write adapters, and adapters do the daily work | Accepted |
| [0011](0011-tulun-owns-decisions.md) | Tulun stores the decisions itself | Accepted |
| [0012](0012-protocol-details.md) | How the protocol works | Proposed, partly accepted by 0032 |
| [0013](0013-decision-lifecycle.md) | Decisions have states and belong to a part | Proposed |
| [0014](0014-two-permission-layers.md) | Isolation and rules are two layers | Proposed |
| [0015](0015-people-do-the-thinking.md) | People do the thinking | Accepted |
| [0016](0016-rules-that-keep-people-thinking.md) | Rules that keep people thinking | Proposed |
| [0017](0017-say-it-and-see-it-drawn.md) | Say it, and Tulun draws it step by step | Accepted |
| [0018](0018-core-and-packages.md) | The core knows four things, and packages bring the rest | Proposed, the split is accepted by 0032 |
| [0019](0019-remember-needs-step-by-step.md) | Behind the pictures, Tulun remembers the needs step by step | Accepted |
| [0020](0020-the-record-is-the-source.md) | The record of needs is the source | Proposed, partly accepted by 0026 and 0029 |
| [0021](0021-start-with-people-who-cannot-describe-it.md) | Start with people who can't describe what they need | Accepted |
| [0022](0022-agent-asks-like-a-second-person.md) | The agent asks like a second person in the discussion | Accepted |
| [0023](0023-mature-tools-draw.md) | Mature tools draw, the agent clarifies | Accepted |
| [0024](0024-the-picture-fills-the-screen.md) | The picture fills the screen | Accepted |
| [0025](0025-history-recalls-decisions.md) | History recalls decisions, and stays closed until it is needed | Accepted |
| [0026](0026-documents-are-exported-from-the-record.md) | Documents are exported from the record and cite each decision | Accepted |
| [0027](0027-the-opening-guides-and-tags.md) | The opening guides and tags | Accepted, one part proposed |
| [0028](0028-packages-carry-tags.md) | Packages carry tags, and the agent filters by intent | Accepted, details proposed |
| [0029](0029-everything-shown-is-html5.md) | Everything shown is HTML5, and the record is kept apart | Accepted |
| [0030](0030-tool-style-and-function-bar.md) | A professional-tool style, and a function bar that folds away | Accepted, the schema comes later |
| [0032](0032-functions-packages-and-ports.md) | Functions, specialised functions and ports are kept apart | Accepted, details proposed |

Records that describe behaviour also show it as a diagram, because a picture says far more than text. (Daniel, 2026-12-30 16:25: "因為圖形的表達遠高於文字")

From 0021 on, each record marks its decisions with numbers such as [1]. They lead to the original words at the end of the record: who said it, when, and a translation.

There is no 0031 here. It is a draft on a branch that was put on hold.

Start with [0017](0017-say-it-and-see-it-drawn.md), the product definition, and [0019](0019-remember-needs-step-by-step.md), what happens behind it. How the parts fit together is in [0032](0032-functions-packages-and-ports.md). The reasons behind it are in [0001](0001-clarify-intent-first.md), [0002](0002-decisions-are-what-lasts.md) and [0015](0015-people-do-the-thinking.md).
