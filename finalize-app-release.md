# finalize-app-release

Shipping one of my Mac apps (LanGuard, MaccyPlus, VaultBar, Window Organizer, SmartHiddenBar,
MeetAlert, Agents Monitor, agentctl, claude-jam) is twenty small steps across four repos: the
version, the CHANGELOG, the README, the wiki, Ko-fi links, the GitHub release and its zip, the
Homebrew cask, the tap's README, pushing it all, and upgrading the copy you actually run. Each one is
easy; one of them is always forgotten. This plugin is one skill that runs the whole checklist.

## Setup

```
/plugin marketplace add roypadina/padina-claude-code-plugins
/plugin install finalize-app-release@padina
```

**Requires** macOS, `git`, the GitHub CLI `gh` logged in as the repo owner, Homebrew, and the tap
checked out at `~/Code/Padina/homebrew-tap` (override with `TAP_WORK`). It is written for my own repos
and accounts — fork it and change `OWNER` in the script and the account details in `SKILL.md`.

## How it runs

- **You:** `/finalize-app-release [app dir or name] [recheck]` at the end of a session.
- **Claude, on its own:** when work on one of these apps wraps up — "release", "ship it", "push all",
  a version bump, a release build, the session ending — it runs the state check and offers the fixes.

## Step 1 — the state script

`skills/finalize-app-release/scripts/release-state.sh <repo>` prints `OK` / `GAP` / `WARN` / `INFO`
lines in about ten seconds. It only reads (plus `git fetch --tags`).

| Area | Checks |
|---|---|
| Repo | clean tree, branch pushed (compared with the server), repo-local noreply commit email |
| Parallel sessions | when the optional `app-work` registry CLI exists: GAP unless this session leads the app's release (no other session working or leading) |
| Version | finds the source of truth (`package.json`, `*.xcconfig`, package script, `Info.plist`, pbxproj), tag exists, commits since the tag |
| Release | latest GitHub release = source version, its asset names |
| Tap | cask/formula version, cask `url` asset + sha256 = the release asset, tap README row, tap working copy **and** brew's clone = the server |
| Docs | CHANGELOG / `appcast.xml` top entry, README brew install line, mentions of the previous version left in README, docs and wiki |
| Wiki | initialised on GitHub, cloned locally, committed, pushed, changed since the release |
| Ko-fi (public repos) | README badge + `## Support`, `FUNDING.yml`, wiki sidebar/footer/Home, a Ko-fi link in the app source |
| Local install | `/Applications` copy is the source version (a Sparkle app: update it in the app), not quarantined, one copy running from `/Applications` |
| Usage-data settings | apps with the anonymous daily usage report: `GAP` on a settings-snapshot key the relay would reject (it drops the whole report), `INFO` for keys new since the last tag, `WARN` when settings UI arrived but the snapshot did not change; no usage code → `INFO` |
| Support popup | lists the in-app Ko-fi tip popup (`SupportPrompt*`) as INFO, a reminder for the Opus review |
| Screenshots | README, wiki and site images with transparent areas behind content (their text vanishes in GitHub dark mode); writes a dark preview to look at |
| Sparkle | an app whose feed is the latest release's `appcast.xml` has that asset; an app with `SUPublicEDKey` has an EdDSA-signed top `appcast.xml` item |
| Demo | README demo GIF + `docs/demo/render.sh`, app source changed since the demo or the last finalize, site demo video in step with the GIF, orphan media in `docs/` and on the site |

## Step 2 — the checklist

Claude works through what the script flagged, plus what a script can't judge — does the README and
the wiki describe what the app does *now*?

**Release size first.** Claude reads the diff since the last tag and the app's QA history (kept by `padina-qa`).
Commits no QA round covered go through `padina-qa`, which picks the QA level itself. A small patch release (only
fixes, ≤150 source lines in ≤5 files, no data, permission, security, money or concurrency code, no README, media,
popup or Guide change) skips the Opus tip review, the fable review gate (a short self-check instead), the demo
re-render and site prose. CHANGELOG, signed build, release notes, tap, Sparkle feed, site version and the local
install always run. At the end the release, and each shipped bug it fixes, is appended to the QA history.

1. **Code** — build and tests green, committed and pushed (PR + CI on protected repos).
2. **Docs** — CHANGELOG entry (created once from past release notes if missing), README, wiki pages
   and sidebar, other docs; stale version strings fixed; opaque screenshots.
   **Demo** — a new app gets a short rendered demo (README GIF + site video, from the kit in
   `references/demo-kit/`); a release that changes the UI it shows re-renders it; removed or replaced
   media is deleted everywhere.
   **Usage-data settings** — every setting added or changed in the version goes into the usage report's settings
   snapshot (booleans, choices and count ranges only, never free text, names, paths, URLs or ids), onto the relay's
   allow-list, and into the README Privacy text. Small releases keep this step.
   **Support popup** — apps with the in-app Ko-fi tip popup: on every version one Opus reviewer asks
   whether a change would bring in more tips. Any proposed change waits for your OK; `NO CHANGE` lets the
   release continue.
   **Review gate** — before anything public, one fable reviewer checks the whole pass: correctness
   against the code, the look of every new image (light, dark, site), security and privacy, links,
   versions. Only its APPROVE unlocks the pushes.
3. **Ko-fi** — README, `FUNDING.yml`, wiki, in-app About window and menu items (built from a reference
   for a new app; only verified for existing ones).
4. **Release** — zip from the repo's own script, asset named like the cask URL, tag, `gh release`,
   downloaded sha256 checked. Apps with **Sparkle in-app updates** also upload `appcast.xml` (or sign
   their appcast item); the skill's § Sparkle updates holds the shared signing key rules and the recipe
   for adding Sparkle to another app (cask gets `auto_updates true`).
5. **Tap** — cask bumped, tap README row current, `brew style` clean, pushed over SSH and verified on
   the server.
6. **Local install** — a Sparkle app updates itself: you click Check for Updates → Install Update, or
   Claude runs the update with your OK (it quits and relaunches the app). Other apps are upgraded from
   the tap (or the app's own dev build where its permissions need that), quarantine cleared, relaunched
   from `/Applications`. Version checked either way. A Mac running a local pending build of the app
   (`pending-release`, build number `<last build>.<N>`) gets the release the same way; afterwards the local
   `pending-release` branch is reset, and rebuilt when main already moved on.
7. **Wrap-up** — memory note, temp-file cleanup (asks first), stamp, a report table.

Public steps — push, tag, release, wiki, tap — run only when you asked for a release in that session.
Anything net-new (making a repo public, a first cask, rewriting history) always asks first.

## Guide + What's New (GuideKit)

Each Mac app ships a short in-app **Guide** (a paged tour for new users) and **What's New** pages for upgraders, from
one vendored kit in `references/guide-kit` (two Swift files, identical in every app, plus the app's own
`GuideContent.swift`). Every page carries version stamps: an upgrade from version F to T shows each page stamped
after F up to T, once, oldest first. Unreleased pages are stamped `NEXT` and get the version at the bump.

- **State script**: GAPs on a leftover `NEXT`, a stamp above the version, a page changed since the last tag whose stamp
  is not this version, and a CHANGELOG `Added`/`Changed` section with no page (unless `reviewedFor` names the
  version), and a CHANGELOG `Fixed` section whose fixes are not on the rolling `fixes` What's New page stamped
  with the version (unless `fixesReviewedFor` names it); WARNs when an app's kit files differ from the canonical copy.
- **`/finalize-app-release:guide-page`** drafts pages from the CHANGELOG (new page, update page, tour edit or no
  page, your pick), always lists the version's user-facing fixes on the "Fixes in this update" page, and
  adopts the kit in an app that has none.
- The review gate also checks the guide copy, every label in the pages, and the light and dark renders.

## "Already done"

After a clean run, `release-state.sh <repo> --stamp` records the version and the repo, wiki and tap
commits in `~/.local/state/finalize-app-release/`. The next run prints `STAMP MATCH` while none of
them changed, and Claude reports "already finalized" instead of reviewing again. Say `recheck` to
force a full pass.

## Plugin marketplace

Run on this marketplace repo (anything with `.claude-plugin/marketplace.json`), the state script
checks plugins instead of an app. One line per plugin:

| Check | GAP when |
|---|---|
| Version bump | a commit changed the plugin after its last `plugin.json` bump (its `README.md` excepted) |
| CHANGELOG | no `- <plugin> X.Y.Z:` line for the current version |
| READMEs | no plugin `README.md`, no At a glance row or section in the root `README.md` |
| Wiki | no `<plugin>.md` page, `Home.md` row or `_Sidebar.md` link; the wiki not pushed |
| Installed | any Claude config dir (`FAR_CLAUDE_DIRS`) holds an older version |

It also prints the site card's tagline and pitch, so Claude can check they still name the plugins.
The checklist then covers the push and CI, `claude-plugin-all` update on every profile, and the
setup inventory. No tag, release or tap: plugins ship by `git push`.

## New public app

`references/new-public-app.md` covers the first publish: privacy triple check (denylist grep over
tree, history, wiki and binary; gitleaks; the fable review gate over the full tree; PNG metadata), history squash,
community files, CI and branch protection, repo metadata, icons, the About window with Ko-fi, the wiki
(the first page has to be created in the web UI), and the first cask with its tap README row.
