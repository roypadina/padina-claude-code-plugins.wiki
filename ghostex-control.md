# ghostex-control

[Ghostex](https://ghostex.dev) runs every coding agent in its own persistent terminal session and
exposes it all through a large `ghostex` / `gx` CLI — well over a hundred verbs. Its own agent
skills are help-first, and all but the coordinator playbook are marked `disable-model-invocation`,
so Claude never loads them on its own. Left to the help text alone, Claude reaches for the obvious
verbs and hits the traps:

- `ghostex terminal` looks like "open a terminal" but creates a session that is **not started** —
  every `send-text` / `read-text` against it fails — and for an unknown folder it **adds a sidebar
  project**.
- `send-message` run from an agent session **appends a multi-line sender block**, which a plain
  shell then tries to run; a first argument that matches no session is silently taken as an
  **agent id**.
- Titles match by case-insensitive substring and numeric aliases come from whichever session last
  printed `gx sessions`, so `gx kill 4` can close somebody else's session.
- `kill`, `sleep` and `wake` accept `all`.

This plugin gives Claude the verified recipes, the safety rules, and the traps written down.

## Setup

```
/plugin marketplace add roypadina/padina-claude-code-plugins
/plugin install ghostex-control@padina
```

**Requires** macOS and Ghostex (`brew install --cask ghostex`), which puts `ghostex` and `gx` on
`PATH`, and `jq` for the recipes that read the CLI's JSON.

## What you get

| Feature | Mechanism |
|---|---|
| Find yourself: environment, `agents whoami`, global refs | skill |
| Start a shell that runs a command, with no `.zshrc` race | skill recipe (`create-session --input … --start`) |
| Start an agent session, message it, read and wait on it | skill recipe |
| Type into, read, wait on, rename, sleep, close and restore sessions | skill |
| Answer keyboard-shortcut questions from the live hotkey list | skill (`ghostex settings hotkeys list`) |
| Every CLI command with a risk class (read / state / UI / destructive / network) | `references/cli-reference.md`, loaded on demand |
| Routing to the skills Ghostex bundles in the app | skill |

No hooks, no scripts, no commands: the plugin is knowledge only.

## Safety rules the skill enforces

- Read before acting.
- Change only sessions Claude created (by global ref) or the one you name exactly; never `all`.
- Never focus, open, attach or switch projects unless asked — your window stays where it is.
- Never type into a session a person or another agent is using; agents get `agents send`.
- Leave Ghostex's hooks, status line wrapper and settings files alone.
- Never restart the app or gxserver to fix a delivery problem.

## Why `create-session --input`, not "wait for the prompt, then type"

The main recipe hands the command to Ghostex instead of typing it. In zsh, Ghostex `eval`s that text
once from the login shell's first `precmd` — after `.zshrc`, instant prompts and framework update
questions are done — so nothing swallows the first characters, aliases work, and
`claude "$(< prompt.md)"` passes a long prompt with no quoting trouble. Typing into a fresh shell is
still documented, with a prompt wait, for when it is the only option.

## Keyboard shortcuts

Ask "what's the shortcut for splitting a pane?" and Claude runs
`ghostex settings hotkeys list split` (add `--terminal` for the keys that apply while a terminal
has focus) and answers from that, plus `ghostex guide hotkeys` for what each action does. The list
is live, so it includes any key you rebound and never goes stale after a Ghostex update.

## Works with Ghostex's own skills

Ghostex bundles skills in `/Applications/Ghostex.app/Contents/Resources/CLI/skills/`
(`ghostex-cli`, `ghostex-agents`, `ghostex-orchestrator`, `ghostex-help`, browser and computer use,
the board, visuals and more). This plugin does not copy them: its skill is the one Claude loads
automatically, and it tells Claude which bundled skill file to read when a task goes deeper
(multi-agent runs, coordinators, settings, browsers).

## Verified vs unverified

Checked against Ghostex 10.40.0: the CLI help, the bundled skills, read-only commands on a live
install, and the gxserver source. Behaviour not yet exercised live is marked **[unverified]** in
the skill.

## Uninstalling

```
/plugin uninstall ghostex-control@padina
```

Ghostex and its settings are untouched — this plugin never writes to them.
