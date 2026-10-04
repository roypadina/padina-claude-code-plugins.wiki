# session-management

A long Claude Code session starts things everywhere — background agents, other panes and
workspaces, PRs, tickets, temp files, a promise to reply to someone. Halfway through you lose track
of what is still running and what is waiting on you; at the end you close the window and something
falls through the cracks.

Three slash commands cover the life of a session: a recap in the middle, a close-out before you
stop, and a final close.

## Setup

```
/plugin marketplace add roypadina/padina-claude-code-plugins
/plugin install session-management@padina
```

**Requires** nothing. Used when present:

- [`jq`](https://jqlang.org) — `/session-recap` reads the real context size from the session
  transcript. Without it the size is an estimate, and labelled as one.
- [`agentctl`](https://github.com/roypadina/agentctl) — `/close-session` marks the session done.
- [cmux](https://cmux.com) — `/close-session` closes the pane the session runs in.

## What you get

| Command | When | What it does |
|---|---|---|
| `/session-recap [focus]` | Mid-session | Where are we, what is in flight and where, what you owe, and whether to `/compact` |
| `/finish-session [notes]` | Before you stop | Every open, un-done, un-cleaned or owed item, with a proposed action each |
| `/close-session [force \| -f]` | Last | Checks the close-out items are handled, then closes the session |

Plain slash commands — no hooks, no skills, no agents, no scripts. Nothing runs unless you type one.
The full name works too: `/session-management:session-recap`.

All three are **read-only until you approve** an action, and every rule in your own `CLAUDE.md` and
memory still applies. They check real state (git, `gh`, the task list, harness notifications)
instead of trusting the conversation's memory of it, and they only look at what *this* session
started or touched — never other sessions' work.

## `/session-recap`

A mid-session orientation. It gathers, reports and stops — nothing is stopped, cleaned, pushed,
posted or messaged, and it does not resume work in the same turn, so you can redirect. It never
pings another agent or session for status; those pings would interrupt them.

It opens with three lines, then six groups (empty groups are left out, at most five lines each):

```
Done: <1–3 lines>
Now: <the step in progress, or "idle — waiting on you">
Then: <what comes after>

Running (n):    started by this session, not yet handled — and how/where it runs
Open (n):       agreed or asked for, not running, not done
Missing:        needed for the goal, but nobody has asked yet
Not planned:    descoped, deferred or rejected — things you might assume are happening
Waiting on:     blocked on something outside both of you, and since when
You:            only what you alone can do, verb first

Context: 132k / 200k (66%) → now
/compact Keep: …; Drop: …

→ Next: <one concrete action>
```

Each item lands in exactly one group. A blocker that is *you* goes under **You**, not **Waiting on**.

**Running** lines say *how* each thing runs, in a fixed vocabulary: `bg agent`, `bg bash`, `Monitor`,
`cron` / `wakeup` / `loop`, `workflow`, a cmux `workspace:N` or `pane surface:N` (with its
report-back file, if it has one), or another `session`. State is one of `running`,
`finished — result not handled`, `blocked: <why>`, `unknown`.

An optional focus argument narrows the middle groups; the header and the context verdict always
appear.

### The `/compact` verdict

The recap measures the context instead of guessing it: the input and cache tokens of the last real
main-thread assistant turn in the session transcript. The window is 1M when the settings model ends
in `[1m]` (or the measured size is already past 200k), otherwise 200k.

| Context used | Verdict |
|---|---|
| under 50% | `no` |
| 50–75% | `soon — at next break` |
| 75% and over | `now` |
| 200k or more, any window | at least `soon` |
| 400k or more, any window | `now` |

Recall degrades long before a 1M window fills, hence the absolute caps. The verdict moves up a level
when most of the context is stale bulk (file dumps, logs, finished sub-tasks), and it never says
"compact" in the middle of a step that still needs details only the context holds —
that becomes `now — right after <step>`.

Claude cannot run `/compact`; only you can. So for `soon` and `now` the recap hands you one
paste-ready line whose focus instructions keep everything in Running, Open, Waiting on and You —
the goal, current step, decisions, paths, ids and PRs — and drop finished sub-tasks, file contents,
logs and tool output.

## `/finish-session`

The close-out before you stop. It reviews the whole session, checks the real state of everything it
touched — task list, git (status, unpushed commits, stashes, branches and worktrees it created),
PRs, issue-tracker tickets, background shells and agents, monitors and crons, temp files, lessons
not yet saved to memory — and reports on one screen:

```
Done:
- ...
Open:
1. <item> → <proposed action>
Run which? (all / 1,3 / none)
```

It acts only on the items you pick, then reports each as done / skipped / failed. Message text
(chat, email, comments) is drafted only for the items you pick, and sent only after you approve it.

## `/close-session`

The final close. It refuses to run until `/finish-session` has, then checks every item from that
report is **done** (verified by a real check, not memory) or **skipped** by you. Anything still open
is listed for you to do now, skip, or pick from. Then:

1. `agentctl done` — skipped if `agentctl` is not installed.
2. Closes this cmux pane (or the workspace, if it is the only pane) — the last thing it does, since
   it ends the session. Outside cmux it tells you to close the window yourself.

`/close-session force` (or `-f`) skips both checks and closes straight away.

## Uninstalling

```
/plugin uninstall session-management@padina
```

Nothing to clean up — the commands keep no state of their own.
