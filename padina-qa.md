# padina-qa

"Write tests and fix the bugs" handed to one agent gives tests that encode today's behaviour, fixes nobody
reviewed, and a run that is gone when the session restarts. A QA run that finds real bugs needs evidence
first, a plan with IDs, tests that stay honest about open bugs, a review gate on every fix, and its state on
disk.

This plugin runs that loop. Your session is the **QA lead**: it keeps the context and a ledger on disk and
decides. Seven agents do the work: haiku and sonnet workers, opus for forensics, planning and review.

Built for Roy's setup (his Mac apps, ClaudWork folders, AgentsSessionHopper). Everything specific to it is in
one file, `skills/padina-qa/references/area-padina.md`; edit that for yours.

## Setup

```
/plugin marketplace add roypadina/padina-claude-code-plugins
/plugin install padina-qa@padina
```

Needs git, bash/sed/awk and the app's test toolchain. The bundled stack is Swift/XCTest (`swift test`).

## What you get

| Feature | Mechanism |
|---|---|
| `/padina-qa:padina-qa <app> [resume\|status]`, or "QA <app>" | the lead's skill: phases, rules, resume, amend |
| 7 agents | `qa-forensics`, `qa-architect`, `qa-implementer`, `qa-runner`, `qa-rnd-lead`, `qa-fixer`, `qa-reviewer` |
| A runner for the app, `Scripts/qa.sh fast\|full` | template copied into the app repo |
| `QACase` with `knownBug(id) { }` | XCTest helper copied into the test targets |
| A plan register, `docs/qa/test-plan.md` | format in `references/plan-format.md` |

No hooks, no MCP server.

## The loop

1. **Setup + baseline.** A worktree on a local `qa/<topic>` branch; the existing tests run first, so new
   failures are told apart from old ones.
2. **Forensics** (opus, read-only). Logs, crash reports, in-app bug reports, the changelog and git history,
   grouped into bug classes with counts, examples and file:line.
3. **Test plan** (opus; fable within the area's grant). One header line per scenario:
   `#### Q-02 | P0 | it | XFAIL-C | <title>`, with labels GUARD / XFAIL-C (confirmed bug) / XFAIL-S (suspected) /
   DECISION (asserts a recommended product default) / CONTRACT / DEFERRED, a product-decision table, and
   batches.
4. **Tests** (sonnet, one batch per run, one local commit each). Open bugs go inside `knownBug`.
5. **Full run + triage** (haiku runs, the lead triages).
6. **Fix loop.** The R&D lead (opus) plans a few bug groups; one batched approval; the fixer (sonnet) fixes
   one group per run with a full regression run; the reviewer (opus) reviews each commit while the next fix
   is written.
7. **Stabilise** (10× fast, a load run, 1× full) and **report**: counts, bugs found/fixed/open, the PD table,
   spend, and the decisions left to you (push/PR of the branch). Nothing is pushed by the plugin.

## Honest tests: `knownBug` and the runner

`knownBug("Q-02", "issue #12") { XCTAssert… }` is a strict expected failure. While the bug lives the test is
XFAIL and the run stays green. The day the bug is fixed it is XPASS and the run fails, so the wrapper must be
removed and the plan label flipped. Nobody edits an assertion to match a label.

`Scripts/qa.sh` removes the agent session's variables from the environment, gives the tests a temp sandbox and prints one line per
result kind:

```
QA fast: 52 scenario tests in 1m12s (test command exit 0)
  PASS      31
  XFAIL     12 Q-02 Q-03 J-01 …  (open bugs: still failing as expected)
  XPASS      0   (fixed: remove the knownBug wrapper, flip the plan label)
  FAIL       0
  SKIP       5 …
  coverage: 52/53 plan IDs have a test; missing: none; orphans: none; deferred: Q-09
```

It exits 1 on any FAIL or XPASS, a test ID that is not in the plan, or a plan ID with no test (unless it is
DEFERRED), a test that produced no result, a plan label that no longer matches the result, or (in `full`) any SKIP.

## Staying cheap and surviving restarts

- `model` is passed on every dispatch: haiku runs, sonnet writes, opus plans and reviews. Fable only where the
  area profile allows it (here: the first plan per app and batched fix approval, one agent at a time), with an
  opus planner when its limit is hit.
- Plan once per app; later rounds amend it.
- Every agent writes its output file as it goes. The ledger's "Next step" is always true, and a lead turn never
  ends with an undispatched step. After a restart or account move, `/padina-qa:padina-qa <app> resume` picks up
  from the ledger and the worktree.

## Twin

A Reeco twin is planned in the Reeco plugin marketplace. It will swap the area file and add its own stack folder;
changes to one are checked against the other.

## Uninstalling

```
/plugin uninstall padina-qa@padina
```

QA branches, plans and run folders stay where they are.
