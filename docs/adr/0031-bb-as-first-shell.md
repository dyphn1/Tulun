# ADR-0031: bb is the first shell

- Status: Accepted. What the install script does is proposed
- Date: 2027-01-02

## Context

[ADR-0007](0007-pi-roam-as-first-shell.md) chose Pi Roam as the first shell. Since then there is a new requirement: people should be able to bring their own subscription and their own workflow. [1]

That changes what matters in a shell. Anthropic [doesn't let other products](https://code.claude.com/docs/en/legal-and-compliance) offer claude.ai sign-in or send requests through a person's plan. It does let people sign in to the unmodified Claude Code with their own plan. Pi Roam signs in to the Claude plan itself. [bb](https://github.com/get-bb/bb) (MIT) runs the Claude Code or Codex that is installed on the person's computer.

## Decision

- **bb is the first shell.** It replaces Pi Roam. Following [ADR-0006](0006-plug-in-like-usb.md), it is still only the first shell to plug in, not a permanent base. [2]
- **People use their own subscription.** That lowers the barrier. [1][2]
- **A script packages the installation,** so that people don't set up each part by hand. [2]
- **If bb's interface gets in the way, Tulun changes it.** That is the fallback. [2]

## What it looks like in use

```mermaid
flowchart TD
  run["Person runs the install script"] --> parts["bb, the agent and the Tulun plugin are installed"]
  parts --> signed{"Signed in to Claude Code or Codex?"}
  signed -->|"no"| signin["Person signs in on the agent maker's own page"]
  signin --> open
  signed -->|"yes"| open["Tulun opens inside bb"]
  open --> say["Person says something"]
  say --> agent["bb passes it to the person's own agent"]
  agent --> draw["Tulun draws it and saves the step"]
  draw --> say
```

## Consequences

What a trial showed. It ran bb 0.52.1 on Linux on 2027-01-02, without a real browser or a real agent, and with prepared answers:

- The current Tulun page runs inside bb as a plugin, and the page itself didn't have to change.
- A sentence went through bb to a stand-in agent and came back as a picture. The record was still there after a restart, and a second window showed the change.

What needs work:

- **The picture doesn't fill the screen yet,** as [ADR-0024](0024-the-picture-fills-the-screen.md) asks. At 1440 × 810 it gets 73% with bb's sidebar open and 91% with it folded. bb's title bar stays, and its folded sidebar sits next to Tulun's own bar. Hiding both gives 100%, but no supported way to do that was found, so a bb update may break it.
- **Changes to bb's interface have to be carried over** to each new version of bb.
- **bb's interface is in English,** and no translations were found in it.
- **Every person needs a plan that covers the agent.** The free Claude plan doesn't include Claude Code.
- **Platforms:** the desktop app is for Macs with Apple chips. The Windows and Linux versions are marked alpha.
- **Several people:** sharing with roles is an experiment in bb. Pi Roam is further along here.
- **Pi Roam plugins don't run in bb.** That affects several [candidate devices](../research/devices.md), among them System Map and the plugins for isolation and permissions. [ADR-0014](0014-two-permission-layers.md) has to be checked again.
- **Security:** bb plugins are not sandboxed. Anyone who can reach bb's local server can run commands on that computer, so it must not be opened to the internet.

Not tried yet: a real Claude Code or Codex, a real browser, the desktop apps, Windows, and several people with roles.

Anthropic's page doesn't name bb. That bb fits its rules is a reading of that page, not legal advice.

## Proposed, not decided

What the install script does:

1. Gets bb and the agent from their makers' official sources. Tulun doesn't carry copies of them.
2. Installs the Tulun plugin.
3. Skips bb's four setup pages and opens Tulun directly.

Signing in stays with the person, on the agent maker's own page. The script never asks for a password or a key.

Reasons and limits:

- Codex is Apache 2.0, and bb is MIT. Claude Code is not open source. Anthropic lets products come with it under conditions: accept its Commercial Terms, don't modify it, and let each person sign in with their own account. Downloading it from Anthropic keeps it unmodified and up to date. Whether those conditions also cover a script like this has to be checked before a release.
- Skipping the setup pages and adding the plugin by command both worked in the trial. Installing the agent by script has not been tried.

## Original words

Times are Asia/Taipei. The English is a translation.

**[1] Daniel, 2027-01-02 12:54,** with links to DeerFlow and T3 Code

> 幫我找找類似的  
> 我想利用這些 ADE 作為外框架構  
> 這樣使用者就可以整合他們自己的訂閱跟工作流  

Help me find similar ones. I want to use these ADEs as the outer shell. That way users can bring in their own subscriptions and workflows.

**[2] Daniel, 2027-01-02 13:47,** when the agent asked whether to write a draft that changes the first shell from Pi Roam to bb, after telling him that the picture doesn't fill the screen and that there are too many steps to install

> 我覺得 ok  
> 最差的情況就是去改他介面  
> 使用訂閱可以降低使用者門檻  
> 你說的安裝問題  
> 可以藉由腳本一起打包安裝  

I think that's OK. In the worst case we go and change its interface. Using subscriptions can lower the barrier for users. As for the installation problem you mentioned, a script can package it all and install it together.
