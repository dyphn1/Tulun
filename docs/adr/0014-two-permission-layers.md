# ADR-0014: Isolation and rules are two layers

- Status: Proposed
- Date: 2026-12-30

## Context

This was written for Pi Roam. Since [ADR-0032](0032-functions-packages-and-ports.md) Tulun runs on several platforms, and each has its own permissions. Every point about Pi Roam here has to be checked again.

Pi Roam has no built-in sandbox, and its agents don't adjust to the role of the person asking. A Participant can ask an agent to do something that the Participant may not do directly.

[harness-everything](https://github.com/dyphn1/harness-everything) can block an action or ask for confirmation before it runs. It does not isolate files or the network, and most of its hooks let work continue when they fail, so it can't serve as the sandbox alone.

## Proposal

| Layer | Provided by | Controls |
| --- | --- | --- |
| Isolation | A container or VM | Which files and networks an agent can reach |
| Rules | harness-everything | Whether an action should run, and who may ask for it |

## To test first

- harness-everything has no Pi Roam adapter yet. Pi Roam's `beforeTool` hook is a possible place to connect it.
- Whether that hook can decide by the sender's role.
