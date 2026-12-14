# agents-session-hopper

[AgentsSessionHopper](https://github.com/roypadina/AgentsSessionHopper) keeps your own Claude accounts
side by side, one Claude Code profile each, and continues the same conversation on another account
near a usage limit. This plugin is the skill that lets Claude take part: it knows whether the session is
supervised, which profile it runs on, how to switch or hold, and how to pick the work back up after a
move.

## Setup

```
/plugin marketplace add roypadina/padina-claude-code-plugins
/plugin install agents-session-hopper@padina
```

Install it in **every profile**: each Claude account folder has its own plugins. AgentsSessionHopper's
setup can do it for you. By hand, per extra profile:

```bash
CLAUDE_CONFIG_DIR=~/.claude-work claude plugin marketplace add roypadina/padina-claude-code-plugins
CLAUDE_CONFIG_DIR=~/.claude-work claude plugin install agents-session-hopper@padina
```

**Requires** macOS and AgentsSessionHopper **0.1.8+** (`brew install --cask roypadina/tap/agents-session-hopper`).

## What Claude does with it

| You say | Claude runs |
|---|---|
| "which account am I on?", "how much is left?" | `sessionhopper status` |
| "switch account", "move to work" | `sessionhopper switch [work]`, then ends its turn so the move lands |
| "move right now" | `sessionhopper switch --now` (only on an explicit ask) |
| "cancel the move" | `sessionhopper switch --cancel` (drops the pending move; `hold on` keeps the engine from queuing it again) |
| "sessionhopper uses a lot of memory", a "High memory use" alert | `sessionhopper doctor` (its memory line lists the sessions whose `sessionhopper` process holds too much, each with its resume command; restart those sessions. AgentsSessionHopper 1.31+) |
| "why is this account never picked" | `sessionhopper status` (an account on weekly hold reads "Held: weekly 92% ≥ 90% · resets …") |
| "can sessions on other accounts message each other" | `sessionhopper doctor` (cross-account messaging line); `sessionhopper profiles share <profile>` turns it on |
| "stay on this account" | `sessionhopper hold on` (and says that past 100% this can bill paid usage) |
| "why did my 5-hour window start early?" | `sessionhopper warmup status` (warm-up plan and last sends; it never turns warm-up on or off unasked) |
| "make a cloud warm-up job for <account>" | `sessionhopper warmup cloud create <profile> [time HH:MM]` (only when you ask; `warmup cloud list` to check, `warmup cloud off` to stop it) |
| "show the switch log" | `sessionhopper log -n 20` |

When a moved session resumes with a `[sessionhopper]` message, Claude redoes the interrupted step,
restarts the subagents and background jobs that were running, re-creates missing scheduled tasks, and
carries on with one status line.

It never changes thresholds or settings unasked, never enables paid usage unasked, and never touches
login or credential files.

Not affiliated with Anthropic.
