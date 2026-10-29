# mac-design

Claude writes SwiftUI fluently, but left alone it writes iOS-flavoured Mac apps: 44 pt buttons, a gear
icon in the toolbar, glass on every card, a menu bar with half the commands missing. Apple's
conventions are scattered across the HIG, WWDC sessions and release notes, and shift every release.

This plugin gives Claude the Mac rulebook as one skill, with a version gate on every API newer than
your deployment target, and a review mode that audits an existing app and returns a ranked fix list.

## Setup

```
/plugin marketplace add roypadina/padina-claude-code-plugins
/plugin install mac-design@padina
```

**Requires** nothing for the rules themselves. The live checks use `curl`, `jq` (ships with macOS 15+),
`python3` and `zsh`, and the review sweep uses `rg` (ripgrep). It covers apps targeting macOS 14
through 27, in SwiftUI and AppKit. It is not for web, iOS/iPadOS-only, Windows or general graphic design.

## What you get

| Feature | Mechanism |
|---|---|
| Design, Build and Review modes | skill `mac-design` (also invoked as `/mac-design`) |
| 243 checkable rules, each with an ID, severity and source | `references/rules.md` |
| Topic references with SwiftUI/AppKit code | `references/*.md`, loaded only for the surface at hand |
| Apple's current HIG page on a topic, as plain text | `scripts/hig.sh` |
| API availability and deprecation lookup | Context7, or a one-line `curl \| jq` function in the skill |

No hooks, no agents, no MCP server. Nothing runs unless the skill is triggered by Mac UI work
("review my macOS UI", "make it feel like a real Mac app", "fix the menu bar app").

## The three modes

| Mode | When | What Claude does |
|---|---|---|
| **Design** | A new app, a new screen, "how should this work" | Writes a short design plan before any view code, then moves to Build |
| **Build** | Code for a window, toolbar, menu, Settings, status item, panel or flow | Loads the topic reference for that surface, follows the rules, gates new APIs, then checks the surface against the rule IDs |
| **Review** | A critique or audit of existing code or screenshots | Returns one ranked fix list and offers to apply it |

Asked to change existing UI, Claude does Build, preceded by a short Review of that surface.

### Design plan

Eight short lines: archetype, information architecture, entry points, command map, states (empty,
loading, error, offline, partial), permissions plan, deployment floor, and "the one feeling". If the
repo already has a design doc the plan goes there; otherwise it is shown in chat and Claude waits for
a yes. Archetypes it picks from: sidebar window, single-window or document app, menu bar extra (menu
or panel style), quick-capture panel, utility or HUD panel.

### Review

Claude detects the stack, deployment target and archetype, runs a bounded `rg` sweep for known smells,
reviews screenshots in light and dark, walks the rules for that archetype, and returns the list, P1 first
and cheapest fix first. It does not edit code during the review. With code only, the
screenshot rules stay unchecked, and the output says so.

Severities: **P1** broken (inaccessible, data loss, wrong platform behaviour, crash, compile error,
dead end), **P2** clearly non-native or confusing, **P3** polish.

## Deployment target and version gates

Every mode starts by finding the oldest macOS the app supports (Xcode project, `xcconfig`,
`project.yml` or `Package.swift`). If none is found Claude asks, and assumes macOS 14 if you do not know.

Liquid Glass APIs are macOS 26+, so each one is wrapped in `if #available(macOS 26, *)` with a material
fallback, through one helper rather than scattered checks. macOS 15 window APIs get a gate on a 14
target. The skill also notes that an app built with Xcode 27 always gets the new design, so there is
no Liquid Glass opt-out to plan for.

## What the rules cover

- **Design language:** Liquid Glass and materials, semantic color, dark mode and contrast, text styles,
  spacing and concentric shapes, SF Symbols.
- **Windows and chrome:** window scenes and sizing, toolbars per column, sidebars, split views,
  inspectors, search placement, sheets, alerts, popovers, panels.
- **Menus and keyboard:** menu bar order, `Commands`, context menus, the Dock menu, standard
  shortcuts, focus, global hotkeys.
- **Settings and menu-bar apps:** the Settings window (tabs, rows, controls, sizing); menu vs panel,
  `MenuBarExtra` vs `NSStatusItem`, activation policy, launch at login, status icon states.
- **UX flows:** onboarding, permissions with System Settings deep links, empty/loading/error states,
  progress, notifications, undo, drag and drop, writing.
- **Accessibility and icons:** VoiceOver, keyboard access, Reduce Motion/Transparency, Increase
  Contrast; Icon Composer `.icon` files, document icons, menu-bar template images, custom symbols.
- **SwiftUI vs AppKit and native feel:** version gates, small house helpers, AppKit interop, panels,
  tables, previews; what best-in-class Mac apps do, and the web, Electron and iOS anti-patterns.

## Keeping the rules current

The rules go stale as Apple ships, so the skill checks facts instead of trusting memory:

- **API availability:** Context7 first when it is available; otherwise Apple's documentation JSON.
- **HIG text:** `hig.sh <topic> --mac` prints Apple's current page without the other platforms
  (`hig.sh --list` shows topic names such as `toolbars`, `the-menu-bar`, `sheets`). Pages are cached
  for 7 days in `~/Library/Caches/mac-design/hig/` and never written into a repo.
- **Beta-era claims** about macOS 27 are marked `(27, verify)` in the references. Check them on a
  shipping build before relying on them.

## Safety

The skill asks before it launches or drives your app or desktop, and prefers Xcode previews, snapshot
tests or screenshots you provide. Capturing windows needs your OK for that run and Screen Recording
permission for the terminal. It never changes system settings, privacy grants or login items; it shows
the steps instead.

## Credits

Built on the BAMA design skills (MIT-licensed), extended with new research and corrected where
Apple's docs disagree. `scripts/hig.sh` comes from BAMA with a renamed cache path; the licence is in
`THIRD_PARTY_NOTICES.md` inside the plugin.

## Uninstalling

```
/plugin uninstall mac-design@padina
```

The plugin changes nothing in your projects; Claude edits code only when you ask it to build or apply
fixes. The only thing it leaves on disk is the HIG page cache above, which is safe to delete.
