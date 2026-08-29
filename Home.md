# Padina Claude Code plugins

Two [Claude Code](https://claude.com/claude-code) plugins: one that gives your sessions a memory of
themselves, one that repairs Hebrew/English layout typos.

```
/plugin marketplace add roypadina/padina-claude-code-plugins
```

| Plugin | What it does | Needs |
|---|---|---|
| **[agentctl-sessions](agentctl-sessions)** | Names, labels, notes, flags, reminders and due dates on your sessions — Claude fills most of it in itself | the [`agentctl`](https://github.com/roypadina/agentctl) CLI |
| **[heeng-keyboard-translator](heeng-keyboard-translator)** | Fixes text typed with the wrong keyboard layout (`akuo` → `שלום`), per word | Python 3 |

## Installing

```
/plugin install agentctl-sessions@padina
/plugin install heeng-keyboard-translator@padina
```

`padina` is the marketplace name — it comes from `.claude-plugin/marketplace.json` in the repo, and
is deliberately shorter than the repo name so the install line reads well.

See **[Installing and troubleshooting](Installing-and-troubleshooting)** if a plugin does not appear.

## What a "plugin" is here

A Claude Code plugin is a directory that can bundle any of:

- **commands/** — markdown files that become `/slash-commands`
- **skills/** — instructions Claude loads when a task matches the skill's description
- **hooks/** — scripts fired on session lifecycle events (`SessionStart`, `Stop`, `PreToolUse`, …)
- **agents/** — specialised subagents

Both plugins here use skills. `agentctl-sessions` adds commands and a hook on top.

## Contributing

Each plugin is a self-contained directory with a `.claude-plugin/plugin.json`, a README, and an
entry in `.claude-plugin/marketplace.json`. Issues and pull requests are welcome.

MIT © Roy Padina
