# Agent kinds, modes, and model routing

This reference defines the names used across aixplain: the three app modes, the Athena model router, and each kind of agent.

## Modes

aixplain has three modes, shown with the same names across the mode switch, tour, command palette, and documentation:

- **Chat** — Everyday work: documents, numbers, messages, agents, and scheduled tasks.
- **Code** — Software projects in a folder on your computer or remote host.
- **Design** — Turning an idea into clickable screens, decks, and animations.

## Model routing vs. permission mode

- **Athena** is aixplain's model router. It selects the best model for each step (and supports custom tier presets in **Settings › Models & providers › Athena**).
- **Auto** is a permission mode in the composer that decides routine approvals automatically while still holding back destructive or external actions.

## Agent kinds

**One** is your built-in assistant across Chat, Code, and Design (running on this computer). Every other agent row, card, and page header shows the agent's kind and where it runs (**On this computer** or **On the cloud · `<workspace>`**), matching the in-app **Kinds of agents** glossary:

| Kind                          | Where it runs                                | API                               | Who can use it                |
| ----------------------------- | -------------------------------------------- | --------------------------------- | ----------------------------- |
| **Workspace agent**           | On the cloud in your workspace               | Yes — API, triggers, and channels | You or your workspace         |
| **Local agent**               | On this computer                             | No                                | Only on this computer         |
| **Pre-built agent**           | On the cloud (aixplain)                      | Yes — managed by aixplain         | Any workspace with access     |
| **Coding agents One runs**    | On this computer (your CLI sign-in)          | No                                | Only you on this computer     |
| **Apps & agents calling One** | External apps calling this computer over MCP | Yes — local MCP server            | Paired apps and coding agents |
