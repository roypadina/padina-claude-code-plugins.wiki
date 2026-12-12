# Padina Claude Code plugins

A [Claude Code](https://claude.com/claude-code) plugin marketplace. Small plugins for a terminal-heavy Claude Code workflow: cmux and Ghostex integration, session memory, recaps and close-out, the release checklist for my Mac apps, Hebrew/English layout repair, Espanso control, recipe research with parallel subagents, a MaccyPlus clipboard bridge, Obsidian vault structure, native macOS UI/UX design rules, and an agent-run QA loop for apps.

```
/plugin marketplace add roypadina/padina-claude-code-plugins
```

| Plugin | What it does | Needs |
|---|---|---|
| **[cmux-control](cmux-control)** | Notifies the cmux sidebar when a turn or a subagent finishes, with a line about what happened — plus session recovery and a skill that knows the cmux CLI | macOS and the [cmux](https://cmux.com) app |
| **[agentctl-sessions](agentctl-sessions)** | Names, labels, notes, flags, reminders and due dates on your sessions — Claude fills most of it in itself | the [`agentctl`](https://github.com/roypadina/agentctl) CLI |
| **[session-management](session-management)** | `/session-recap` to come back cold (story so far, what's running, every question waiting on you), `/session-pause` before a reboot or sleep (background work stopped safely, resumable), `/finish-session` before you stop — then `close` closes the session | nothing (`jq`, `agentctl`, cmux used when present) |
| **[smart-compact](smart-compact)** | `/smart-compact` — a steered `/compact` with no questions and no paste; hooks back up the whole session before every compaction, re-inject the handoff after it, and give the model a bounded search instead of guessing | Python 3 (`pbcopy` optional) |
| **[finalize-app-release](finalize-app-release)** | One skill that runs the release checklist for my Mac apps — version, CHANGELOG, README, wiki, Ko-fi, GitHub release, Homebrew tap, local install — with a state script that checks the tap and wiki really reached the server | macOS, `gh`, Homebrew |
| **[heeng-keyboard-translator](heeng-keyboard-translator)** | Fixes text typed with the wrong keyboard layout (`akuo` → `שלום`), per word | Python 3 |
| **[espanso-control](espanso-control)** | Teaches Claude the Espanso CLI and match YAML, plus `/espanso-doctor` — a read-only six-check preflight for the ways Espanso fails silently | macOS and [Espanso](https://espanso.org) |
| **[recipe-research](recipe-research)** | Researches a dish with three parallel subagents and synthesizes a restaurant-level recipe into a linked note tree | nothing (Obsidian optional) |
| **[maccyplus-clipboard](maccyplus-clipboard)** | Claude leaves SQL queries and commands in your MaccyPlus clipboard history, labelled by session, with a note on where to run them | MaccyPlus 2.8.0+ |
| **[agents-session-hopper](agents-session-hopper)** | Claude steers AgentsSessionHopper: which account you are on, usage, switch, hold, and resume after a move | AgentsSessionHopper 0.1.8+ |
| **[obsidian-vault-manager](obsidian-vault-manager)** | Keeps an Obsidian vault's structure under control: a structure note with a writers registry, a regenerable index, history-preserving moves, and reference fixes after a move | Python 3 and `grep` (git optional) |
| **[mac-design](mac-design)** | Design, build and review native macOS UI (SwiftUI + AppKit) to Apple quality: 243 rules with IDs and version gates, plus a Review mode that returns one ranked fix list | nothing for the rules (`curl`, `jq`, `rg` for live checks and audits) |
| **[ghostex-control](ghostex-control)** | Teaches Claude the Ghostex CLI — own session, new terminal and agent sessions, send, read, wait, close — safely, and answers Ghostex shortcut questions from the live hotkey list | macOS, [Ghostex](https://ghostex.dev), `jq` |
| **[padina-qa](padina-qa)** | A QA loop for an app: forensics on real logs and reports, a scenario-ID test plan, suites with a strict coverage runner, then run → fix → review → re-test with regression, an independent blind check of bugs and fixes, and an HTML report per round; cheap worker agents, your session as QA lead | git, python3, the app's test toolchain (Swift/XCTest bundled) |

## Installing

```
/plugin install cmux-control@padina
/plugin install agentctl-sessions@padina
/plugin install session-management@padina
/plugin install finalize-app-release@padina
/plugin install heeng-keyboard-translator@padina
/plugin install espanso-control@padina
/plugin install recipe-research@padina
/plugin install maccyplus-clipboard@padina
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

Every plugin here but one uses skills. `agentctl-sessions` and `cmux-control` add commands and hooks
on top; `espanso-control` and `recipe-research` add commands. `session-management` is commands only. `smart-compact` is a command plus hooks around one Python script. `finalize-app-release` is one skill with a bundled script. `padina-qa` is the one that bundles agent definitions (eight); `recipe-research` fans out ordinary
general-purpose subagents at runtime instead.

## Contributing

Each plugin is a self-contained directory with a `.claude-plugin/plugin.json`, a README, and an
entry in `.claude-plugin/marketplace.json`. Issues and pull requests are welcome.

## Support

Free and open source, built in my spare time. If a plugin saves you time, a coffee keeps the next one coming.

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/roypadina)

MIT © Roy Padina
