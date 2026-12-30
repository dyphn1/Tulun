# Diagram tools for the software package (draft)

- Status: Proposed
- Date: 2026-12-30

What a diagram tool must do to plug into Tulun's software package. Other packages, such as a picture book, need different tools and their own spec. The core and packages are described in [ADR-0018](../adr/0018-core-and-packages.md), and the protocol in [ADR-0012](../adr/0012-protocol-details.md). The comparison below comes from reading code. **No tool has been connected yet.**

## What MCP already covers

- **Connection:** protocol version, the list of actions with their inputs and outputs, and sign-in.
- **Description:** the [2026-07-28 version of MCP](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning) lets a server declare extensions. Tulun would put the class, its version, the optional features and the limits there.
- **Checks on the connection itself:** MCP has [conformance tests](https://github.com/modelcontextprotocol/conformance). Tulun only adds tests for diagram tools.

## Data

Use the field names of [JSON Canvas](https://github.com/obsidianmd/jsoncanvas) (MIT) for boxes and links, with two changes:

- **Position and size are optional.** JSON Canvas requires them.
- **Group membership is a field.** JSON Canvas has groups, but which box is in which group can only be worked out from positions.

```json
{
  "nodes": [
    { "id": "orders", "type": "group", "label": "Orders" },
    { "id": "form", "type": "text", "text": "Order form", "group": "orders" },
    { "id": "check", "type": "text", "text": "Stock check", "group": "orders" }
  ],
  "edges": [
    { "id": "e1", "fromNode": "form", "toNode": "check", "label": "sends the order" }
  ]
}
```

`group` is the added field. Because of these changes, a Tulun diagram is not always a valid JSON Canvas file.

Two other formats were considered. [OCIF](https://github.com/ocwg/ocif-spec) fits well but had no commits after 2026-04-10. [CALM](https://github.com/finos/architecture-as-code) is made for software architecture and requires a description for every part.

## Required

| A tool must | Check |
| --- | --- |
| Create a diagram and give people a way to open it | Create 5 boxes, 4 links and 1 group with non-English labels. Close and reopen, and all of it is still there |
| Return all boxes, links and groups | Read twice with no changes in between. Both results are the same |
| Change one part: add, rename or delete | Add a box. The text, links and positions of the others don't change |
| Keep ids stable, and know which two boxes a link joins | Rename and move a box. Ids and links don't change |
| Apply a set of changes completely or not at all | Include one invalid change. Nothing in the set is written |
| Let people edit by hand, and let the agent read the result | A person renames a box. The next read shows the new name |
| Not overwrite someone else's recent change | Read, let someone else change the diagram, then write. The write is refused, or both changes are kept |
| State its limits | Go over a limit. The tool refuses clearly and doesn't write half of it |

## Optional

A tool reports which of these it supports. Tulun shows what is missing, for example "one person can edit at a time".

- Several people editing at once
- Comments on a box
- Notice when someone changes the diagram
- Restore an earlier version
- Groups inside groups
- Export as an image

## Three tools compared on paper

| | System Map | Drawhaus | Next AI Draw.io |
| --- | --- | --- | --- |
| Connection | Pi Roam plugin. No way found to reach its diagrams from outside | MCP, also remote | MCP, started locally |
| Create | Yes | Yes, with automatic layout | Yes, but positions must be given |
| Read everything | Yes, as data | MCP returns a text description. Full data needs its REST API | Yes, as draw.io XML |
| Change one part | Yes, but moving a box to another group means rewriting the diagram | Yes, but it can't change groups or add one | Yes |
| Stable ids | Yes. Link ids are optional | Yes for boxes. It assigns link ids itself | Yes |
| All or nothing | Yes | Yes | Yes |
| Edit by hand | Yes, by editing JSON | Yes, by dragging | Yes. The preview must be open to read the latest version |
| Protect others' changes | Yes, refuses an old version | Yes, changes only the named boxes | Yes, refuses if the diagram has changed |
| Limits | 64 boxes and 100 links | 300 boxes and 500 links in one draw | No box limit found. Keeps the latest 50 diagram files |
| *Several editors at once* | Yes | Yes | No |
| *Comments on a box* | No | Yes | No |

None of the three can plug in directly. The adapters would need to:

- **Drawhaus:** read through REST, match link ids, check regularly for edits made by hand, and handle moves between groups.
- **Next AI Draw.io:** work out a layout and convert between XML and this format.
- **System Map:** run as a Pi Roam plugin and put every box in a zone.

## Adapters

Each adapter records the tool version it was tested with. When the tool is updated, the checks run again. Until they pass, the adapter can read but not write.

## To test first

- Whether an agent can write an adapter that passes these checks. The whole approach depends on it.
- Whether boxes, links and groups are enough for sequence and fishbone diagrams.
- What is lost when a diagram moves between tools. Positions and styles would stay behind, so the new tool has to lay it out again.
