# obsidian-vault-manager

Vaults drift. Folders get sorted two ways at once, a folder name has a typo, nobody can place half the
notes, and the scripts, skills and apps that write to a fixed path break silently the day a folder
moves. When agents write into the vault too, nobody has a single place that says what goes where.

This plugin gives any Obsidian vault a structure note and a regenerable index, then runs the review:
it proposes moves with their real cost, applies the ones you approve without losing history, and
rewrites every reference the move would have broken.

## Setup

```
/plugin marketplace add roypadina/padina-claude-code-plugins
/plugin install obsidian-vault-manager@padina
```

**Requires** `python3` (the helper script uses the standard library only) and `grep`. Git is
optional: a git vault gets `git mv` and history-preserving moves, a vault without git is diffed
against a snapshot instead. Obsidian does not have to be running.

## What you get

| Feature | Mechanism |
|---|---|
| Init, full review and restructure of a vault | skill `vault-review` (also `/vault-review`) |
| Where a new note or folder goes, and what to call it | skill `vault-add` |
| Registry of everything that reads or writes a fixed vault path | skill `vault-writers` |
| Fix every reference after a folder or note moved | skill `vault-update-refs` |
| The mechanical work: tree, index, moves, reference scan and rewrite, checks | `scripts/vault.py` |
| Starting point for the structure note | `scripts/templates/Vault Structure.md` |

No hooks, no agents, no MCP server. Nothing touches a vault until you run a skill on it.

## What it maintains in the vault

- **`_Vault/Vault Structure.md`** holds the taxonomy (which top-level folder holds which area:
  personal, technical, work, infra, setup and so on), a folder map, rules for new content and naming,
  the **writers registry**, the list of places outside the vault that mention its paths, a review log,
  and the **last-review marker** (git sha and date in the frontmatter).
- **`Index.md` and `_Vault/Index/<Folder>.md`** list every folder and note with tags and a one-line
  subject. Subjects are derived automatically; overrides live in `_Vault/subjects.json`. Large folders
  get their own index file, and machine-written bulk folders collapse to one line.
- **`_Vault/vault-manager.json`** is the per-vault config: where references to the vault live outside
  it (`consumers.roots`, `consumers.report_only`), the collapsed folders, and alternative names the
  vault is referred to by.

## `vault-review`

The full workflow. Partial runs are normal ("re-index", "what changed since the last review",
"propose only").

1. Find the vault: your argument, else the nearest folder with `.obsidian/` or `_Vault/`, else it
   asks. It never guesses between two vaults. If the vault is unmanaged, run `init` first.
2. List what changed since the last marker, with likely human moves collapsed to folder level.
3. Evaluate the taxonomy: one top-level axis, single-note folders, typos, duplicates of the same
   meaning, loose root notes, naming.
4. Propose moves in a table with their cost (outside references, bare mentions, in-vault links), a
   cheap set apart from a structural set, with one recommendation.
5. Fill the writers registry from every outside file that mentions the vault.
6. After you approve the exact list, apply it one move at a time, regenerate the index, log the
   review and write the marker.

**Approval gate:** no move, rename or `--apply` happens before you approved the exact list. Structure
is judged from folder names, file names, frontmatter and headings only; the review does not read note
bodies and never prints secrets it comes across.

## `vault-add`

Reads the taxonomy and naming rules, picks the most specific existing folder, and checks whether a
note on the subject already exists before creating a sibling. A new folder is only justified for three
or more notes on one subject no folder covers, or for a machine writer that needs its own tree. It then
updates the folder map and the index, and hands over to `vault-writers` if a program will write there.

## `vault-writers`

The registry has one row per writer, in the same change that creates the writer:

| Writer | Kind | Source | Vault paths | Access | Notes |
|---|---|---|---|---|---|
| journal-sync | script | `~/bin/journal-sync.py` | `Journal/Daily/` | write | runs nightly |

Kind is skill, command, plugin, script, app, cron, hook or workflow; access is read, write or
read/write. A writer that stops existing loses its row. `vault.py check` flags rows whose source or
paths are gone, and paths their source never mentions.

## `vault-update-refs`

Run it after a folder or note was moved or renamed, by an agent or by hand in Obsidian or Finder.
Dry run is the default everywhere.

- **Full-path references** outside the vault (instruction files, skills, memory, scripts, settings) and
  in-vault links, path text and config entries are rewritten once you have reviewed the dry run.
- **Bare mentions** (`Old/Path` without the vault name) are rewritten only per hit id you confirmed.
  Each hit carries `ok` (continues into a real sub-path) or `?` (check the meaning: `Mac/PC` and
  `TCP/IP` are not vault paths).
- **Report-only roots** (installed plugin caches) are listed, never edited: fix the source, reinstall.
- **Paths composed in code** cannot be matched literally; the skill sends you to the registry's source.

## The script

`vault.py` is called by the skills; you rarely run it yourself. Commands: `init`, `tree`, `changes`,
`index`, `subject set|missing`, `refs scan`, `refs rewrite`, `move`, `check`, `mark`, `selfcheck`
(`python3 scripts/vault.py selfcheck` runs a scripted test in a temporary vault).

## Safety

It never touches `.git`, `.obsidian` or any dot-folder, and never commits, resets or pushes. Inside the
vault it writes `_Vault/`, `Index.md`, and, on moves, the links and path text of notes. Outside the
vault it writes only on `refs rewrite --apply`, only under the roots you configured. Obsidian does not
notice renames made outside it, so the skill asks you to close Obsidian first and never drives it.

## Uninstalling

```
/plugin uninstall obsidian-vault-manager@padina
```

Your notes stay as they are. To go back to an unmanaged vault, delete `_Vault/` and `Index.md`.
