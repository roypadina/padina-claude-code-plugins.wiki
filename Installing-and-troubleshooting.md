# Installing and troubleshooting

## Installing

```
/plugin marketplace add roypadina/padina-claude-code-plugins
/plugin install agentctl-sessions@padina
/plugin install heeng-keyboard-translator@padina
```

`padina` is the **marketplace** name (from `.claude-plugin/marketplace.json`), not the repo name.
Plugins are always addressed as `<plugin>@<marketplace>`.

### Installing by hand

Adding a marketplace writes to your `settings.json`:

```jsonc
{
  "extraKnownMarketplaces": {
    "padina": {
      "source": { "source": "github", "repo": "roypadina/padina-claude-code-plugins" },
      "autoUpdate": true
    }
  },
  "enabledPlugins": {
    "agentctl-sessions@padina": true
  }
}
```

Claude Code clones the marketplace into `~/.claude/plugins/marketplaces/padina/` on the next session
start and loads the enabled plugins from there.

### Several Claude profiles

If you run more than one account via `CLAUDE_CONFIG_DIR` (`~/.claude`, `~/.claude2`, …), each has
its **own** `settings.json` and its own clone of the marketplace. Installing in one does not install
in the others — repeat it per profile.

## Troubleshooting

**The plugin does not appear after installing.**
Marketplaces are cloned at session start. Start a new session; `ls ~/.claude/plugins/marketplaces/`
should show `padina`. If you have several profiles, check the one you are actually running under —
`echo $CLAUDE_CONFIG_DIR`.

**The slash commands are missing but the skill works (or vice versa).**
They load from different subdirectories of the plugin. Confirm the clone is complete:
`find ~/.claude/plugins/marketplaces/padina/<plugin> -type f`.

**`agentctl: command not found` when a command runs.**
The `agentctl-sessions` plugin drives a separate CLI. Install it:
`brew install --cask roypadina/tap/agentctl`. The plugin's skill offers to do this for you.

**`agentctl` commands say "not running inside a Claude session".**
The no-argument form resolves the current session by walking the parent-process chain to the live
Claude process. If you run it from a detached shell — a different terminal, a login shell, a cron
job — there is no chain to walk. Pass `-s <id-or-prefix>` explicitly; `agentctl ls` lists ids.

**Labels or due dates are rejected.**
Those need `agentctl` **0.5.0 or newer**. Check with `agentctl --version` and
`brew upgrade --cask agentctl`.

**macOS moved Agentctl.app to the Trash on install.**
The app is ad-hoc signed rather than notarized, and recent macOS trashes unnotarized quarantined
apps instead of just blocking them. Reinstall and clear the quarantine flag:

```bash
brew reinstall --cask agentctl
xattr -dr com.apple.quarantine "/Applications/Agentctl.app"
```

**A hook seems to do nothing.**
`SessionStart` hooks are non-blocking on every exit code, so a broken one fails quietly by design.
Run the command yourself to see the real error:
`echo '{"session_id":"test","cwd":"'$PWD'"}' | agentctl hook session-start`.

## Uninstalling

```
/plugin uninstall <plugin>@padina
/plugin marketplace remove padina
```

Neither touches your data. `agentctl` annotations live in `~/.config/agentctl` and are removed only
by `brew uninstall --zap --cask agentctl`.
