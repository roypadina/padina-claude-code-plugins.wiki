# session-management

A long Claude Code session starts things everywhere — background agents, other panes and
workspaces, PRs, tickets, temp files, a promise to reply to someone. Halfway through you lose track
of what is still running and what is waiting on you; at the end you close the window and something
falls through the cracks.

Four slash commands cover the life of a session: a recap in the middle, a pause before a reboot or
sleep, a resume check after the Mac slept or the network/account changed, and a close-out before you
stop that closes the session when you say `close`.

## Setup

```
/plugin marketplace add roypadina/padina-claude-code-plugins
/plugin install session-management@padina
```

**Requires** nothing. Used when present:

- [`jq`](https://jqlang.org) — the close finds its own pane with it.
- [`agentctl`](https://github.com/roypadina/agentctl) — the close marks the session done.
- [cmux](https://cmux.com) — the close closes the pane the session runs in.
- Ghostex — the close closes the Ghostex session it runs in (`ghostex kill`), unpinning it first:
  a closed pinned session stays in its sidebar folder as a dead row (maddada/Ghostex#435).

## What you get

| Command | When | What it does |
|---|---|---|
| `/session-recap [focus]` | Mid-session | Coming back cold: story so far, what is running, next steps, side findings, and every question waiting on you |
| `/session-pause [sleep] [now \| 3m]` | Before a reboot, shutdown or sleep | Brings every background agent, shell, Monitor, cron, loop and Workflow to a safe stop without losing work, records how to restart each, says when it is safe |
| `/resume-all [what happened]` | After sleep, a network change (Wi-Fi ⇄ LAN, VPN) or an account switch | Finds what the disruption stopped and restarts it exactly as it was — no plan changes — then carries on |
| `/finish-session [autorun \| force] [close] [notes]` | Before you stop | Every open, un-done, un-cleaned or owed item, with a proposed action each — then `close` closes the session. `autorun` does it all alone while you are away |

Plain slash commands plus a few scripts, and one hook: a `UserPromptSubmit` hook that, when your
whole reply is a close (`close`, `close it`, `1,3 then close` — not `close the PR`), hands Claude
the close steps again, so `close` works even after `/compact`. For every other prompt it prints
nothing.
The full name works too: `/session-management:session-recap`.

Both are **read-only until you approve** an action, and every rule in your own `CLAUDE.md` and
memory still applies. They check real state (git, `gh`, the task list, harness notifications)
instead of trusting the conversation's memory of it, and they only look at what *this* session
started or touched — never other sessions' work.

## `/session-recap`

A mid-session orientation. It gathers, reports and stops — nothing is stopped, cleaned, pushed,
posted or messaged, and it does not resume work in the same turn, so you can redirect. It never
pings another agent or session for status; those pings would interrupt them.

Its **Running now** section includes every process the session started that is still alive
(`scripts/session-procs.sh`) — port-forwards, servers, background jobs — not just the ones the
conversation remembers.

It is built for coming back cold — typically to a session that ran on autopilot overnight, with
hours of scrollback and parallel subagents. The report runs past → present → future → your move, so
what needs you is the last thing on screen. Empty sections are left out; lists stay at five lines.

```
# Recap — <current topic>
~11h · 3 topics (2 finished, 1 in progress) · 2 jobs running · 3 items need you

## Story so far          finished topics one line each (outcome, PR, version); current topic last
## Current — <topic>     goal + checklist of its parts: ✓ done · ▸ in progress · ? needs you · ○ not started
## Running now (n)       started by this session, not yet handled — and how/where it runs
## Next steps            ordered steps of the current topic, each with what it waits on
## Side topics & later   Found (bugs/risks/gaps noticed, not acted on) · Later · Parked · Not doing
## Needs you (n)         every unanswered question, rewritten to stand alone

Also: unpushed/uncommitted work · disk ≥ 50 MB · passed reminders

→ Next: reply 1A 2A
```

**Needs you** is never truncated. Each item says what it is, why it came up, what it blocks and when
it was asked, with lettered options and a recommended pick — answer with `1A 2B` without scrolling
back. A choice the agent made because nobody answered shows as **Confirm**: what it did, the
alternative, and the cost of undoing it. A short session collapses to a title, a few lines and
`→ Next`.

**Running now** lines say *how* each thing runs, in a fixed vocabulary: `bg agent`, `bg bash`, `Monitor`,
`cron` / `wakeup` / `loop`, `workflow`, a cmux `workspace:N` or `pane surface:N` (with its
report-back file, if it has one), or another `session`. State is one of `running <elapsed>`,
`finished — result not read yet`, `blocked: <why>`, `unknown`.

An optional focus argument narrows Story, Current and Next steps to that topic; the title, Needs you
and Next always appear.

## `/session-pause`

Run it before you reboot, shut down or close the lid. It finds everything the session has running
and stops each item at a safe point:

- **Unnamed background subagents** get a pause message. They read it after their current tool call,
  stop there and reply with what is done, what was in progress and the exact next step.
- **Named agents** (spawned with a name, or agent-team teammates) only read messages — even a
  shutdown request — when their whole run ends. So they are stopped with `TaskStop` between tool
  calls, or inside a call that is safe to cut (a read, test, build, sleep). A call that writes or
  acts outward — push, deploy, publish, migration, API write — always finishes first.
  `scripts/agent-state.sh` shows what each subagent is doing right now.
- **Background shells and Monitors** are stopped (`sleep` keeps background shells running — they
  freeze and continue on wake). **Crons and loops** are deleted, so nothing fires before the reboot.
  **Workflow runs** are stopped; their finished steps stay cached.

It waits at most the grace time (default 5 minutes, `now` = none, or e.g. `3m`), then writes
`~/.claude/session-pause/<session id>.md` — every stopped item with how to restart it, and the resume
command — and tells you when it is safe. A stopped subagent keeps its whole history and resumes with
it. After the reboot: `cd <dir> && claude --resume <session id>`, then `/resume-all after pause`.
`ls ~/.claude/session-pause/` lists every session still paused.

Never press `x` on a subagent in `/tasks` before a reboot: that cancels it for good. `TaskStop`,
which the command uses, keeps it resumable.

## `/finish-session`

The close-out before you stop. It reviews the whole session, checks the real state of everything it
touched — task list, git (status, unpushed commits, stashes, branches and worktrees it created),
PRs, issue-tracker tickets, background shells and agents, monitors and crons, temp files, lessons
not yet saved to memory — and reports on one screen:

```
Done:
- ...
Disk: <total> left by this session
- <size>  <path>  keep|clean (<why>)
Open:
1. <item> → <proposed action>
Run which? (all / 1,3 / none) — or "close" to close the session
```

The `Disk:` block is always there: everything the session leaves on disk (work folder, downloads,
build and package dirs), biggest first, each ≥ 10 MB with its size, ≥ 1 GB marked `⚠`. Notes,
research data and scripts are `keep`. Regenerable data — build outputs, `node_modules` / `.venv`,
caches, re-fetchable downloads, clones whose work is pushed — is `clean` and becomes an open item to
delete; it is never deleted without your pick. Size never pauses work: while working, Claude notes each item ≥ 50 MB in a per-session
ledger (`~/.claude/session-management/big-files/<session-id>.md`), and every ledger entry shows up here. `/session-recap` shows a one-line disk total too.

It also checks every ticket or task the session worked on (Jira, Linear, GitHub, Notion, todo apps —
whatever tool is loaded): is there a comment saying what was done and what is left, and is the state
right (Done / In review / In progress)? Each gap is an open item (`ABC-123: comment + move to In review
→ update`). And it gives every leftover future step exactly one home — an Agent Reminders reminder
that resumes this session, a calendar event, a todo task or a ticket — from the tools that exist,
following your CLAUDE.md routing rules (`later: re-check the deploy (Fri) → agent reminder`). A
leftover with no home yet is marked `!`.

It acts only on the items you pick, then reports each as done / skipped / failed. Message text
(chat, email, comments) is drafted only for the items you pick, and sent only after you approve it.

### Closing: say `close`

Reply `close` (or `1,3 then close`) right after the report and it closes the session. `close the
PR` is an ordinary request, and a bare `close` anywhere else gets a yes/no question first:

1. Re-checks every item from the report with a real check, not memory. Items you didn't pick count
   as skipped — you saw the list. It asks only about items marked `!` in the report — what the
   close would kill or orphan: something still running (background shell or agent, port-forward,
   server, monitor, loop), a lesson not yet saved, an unsent draft, uncommitted work in a worktree
   the session created. Unpushed commits stay on disk, so they don't block.
2. `claudwork done` marks the session done — skipped if `~/.claude/bin/claudwork` is not there.
3. Closes this cmux pane (or the workspace, if this pane is its only one), or this Ghostex session —
   the last thing it does, since it ends the session. Elsewhere it tells you to close the window yourself.

`/finish-session` does what it is sure of without asking: it deletes this session's own leftovers
(temp files, test resources, merged local branches it created; never anything under `~/ClaudWork`,
never what you'd need to resume the session) and saves lessons learned to memory. It asks only about
the rest. It also looks back over the session for routines likely to come up again elsewhere and
proposes up to 3 of them as a new skill or slash command (or a patch to an existing one) — built
only if you pick them. Reply `ignore 2` and that item is never raised again (kept in
`~/.claude/session-management/finish-ignore.md`). `/finish-session close` closes right after the
report, but only if nothing else is open — otherwise it shows the report and waits. `/finish-session force` (or
`-f`) skips the report and every check.

### Nobody watching: `/finish-session autorun`

Use `autorun` when the work is over and you are away: it asks nothing, cleans up, decides, records
its decisions and closes. Use `force` to park a session as it is and resume it later: it closes at
once and cleans nothing.

- **Cleans** only what the session made and nothing needs any more: temp files, regenerable data,
  processes it started, its own obsolete reminders, merged branches (local and remote) and worktrees.
- **Branches and worktrees** go through `scripts/autorun-clean.py`, one at a time. It proves that
  this session made the thing (or handled its PR), that it is merged (squash merges through the
  merged GitHub PR), clean and fully pushed. What it cannot prove, it keeps. No `--force`, no shared
  or protected branches, no forks, nobody else's PR.
- **Unclear items** go to at most one subagent on the model you set; still unsure means keep.
- **Never** merges, publishes, deploys or pushes new work to finish something.
- **Stays open** only when closing would lose work, while a push / deploy / migration does not
  finish, or for an irreversible decision that is yours.

Optional settings in `~/.claude/session-management/autorun.json`:

```json
{ "notify_command": "~/bin/notify-me", "decision_model": "opus" }
```

`notify_command` gets the title as its last argument and the text on stdin, at most once per run and
only when a decision is worth knowing. Without it the decisions are in the final message. Every run
is recorded in `~/.claude/session-management/autorun/<session-id>.md`. Outside cmux and Ghostex it
cannot close the window, says so and ends. It needs `python3`, and a permission mode that does not
prompt.

**It never closes someone else's pane.** It finds its own pane by `$CMUX_SURFACE_ID` and then
confirms it: that pane's tty must sit on the session's own process chain, so an environment
variable leaked from another pane can't aim it elsewhere. It never trusts `$CMUX_WORKSPACE_ID`
(stale once a pane is moved), closes a workspace only when this pane is provably its single
surface, and when anything is uncertain it closes nothing and says so. A pinned workspace is never
unpinned or closed: if the session is its only pane, a fresh shell takes its place. Just before
closing, it tells you exactly what it will close (`surface:N in workspace:M "<title>"`).

In Ghostex it finds its session by `$GHOSTEX_SESSION_ID` and confirms it the same way: that
session's `zmx run` process must sit on the session's own process chain, and the name must select
exactly one listed session. Ghostex can bring a closed session back from its closed sessions.

## Uninstalling

```
/plugin uninstall session-management@padina
```

Left behind, delete it if you like: `~/.claude/session-management/` (ignore list, big-files ledgers,
autorun settings and records).
