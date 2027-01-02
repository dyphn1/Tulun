# ADR-0007: Pi Roam is the first shell

- Status: Superseded by [ADR-0032](0032-functions-packages-and-ports.md)
- Date: 2026-12-30

## Context

The shell holds the assistant, the members and the plugins. Its licence must allow commercial use.

## Decision

Use [Pi Roam](https://github.com/earendil-works/pi) (MIT) as the shell. Following [ADR-0006](0006-plug-in-like-usb.md), it is the first shell to plug in, not a permanent base.

## Consequences

What it brings:

- Most of its features are plugins, including a shared board and an MCP plugin.
- Members have roles (Viewer, Participant, Editor, Admin) for a place or a single item, and plugins can use them.

What needs work:

- Its documentation calls it experimental, so large changes are possible.
- It has no built-in sandbox. Agents run with the permissions of the user who started them.
- An agent can see who sent a message but does not adjust to that person's role. See [ADR-0014](0014-two-permission-layers.md).

[QM](https://github.com/yc-software/qm) (MIT) is the alternative. All of this comes from reading code and documentation. Nothing has been run yet.
