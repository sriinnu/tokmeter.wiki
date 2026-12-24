# Installation

Requires **Node.js 22+**. Two sources need a little more:

- OpenCode, Kilo CLI, Cursor, Zed, Codex Desktop and Antigravity keep history in
  SQLite and need **22.13+** (or 23.4+) for `node:sqlite`. On older Node those
  sources stay empty.
- DeepSeek Harness compresses its logs with zstd and needs **22.15+**. On older
  Node its compressed sessions are skipped, with a warning naming how many.

Tokmeter collects **zero telemetry, zero analytics, and zero crash reports**, and
sends no provider credentials for reading or pricing usage. Pricing downloads public
catalogs, and `--light` skips that for one command. The daemon refreshes them on its
own about daily whatever `--light` says. See
[Security and privacy](https://github.com/sriinnu/tokmeter/blob/main/docs/security.md).

## Try it without installing

```sh
npx -y @sriinnu/tokmeter --today
```

## CLI + TUI

```sh
npm install -g @sriinnu/tokmeter
tokmeter --today
tokmeter-tui
```

## Daemon, MCP server, statusline

These live in `@sriinnu/tokmeter-mcp`:

```sh
npm install -g @sriinnu/tokmeter-mcp
tokmeter-mcp daemon start      # warm aggregation daemon (HTTP 9877, WS 9876)
tokmeter-mcp serve             # MCP server over stdio
tokmeter-mcp statusline        # one statusline tick
```

MCP client config (stdio):

```json
{ "command": "npx", "args": ["-y", "@sriinnu/tokmeter-mcp", "serve"] }
```

For Claude Code, register it with its CLI instead of editing a file:

```bash
claude mcp add tokmeter --scope user -- npx -y @sriinnu/tokmeter-mcp serve
```

Since 1.15.0, `tokmeter-mcp install-mcp` runs `claude mcp add` for you. Older
versions wrote the entry to `~/.claude/settings.json`, which Claude Code doesn't
load MCP servers from; if you set it up that way, delete that entry.

`tokmeter-mcp install-all` sets up the statusline and the MCP server for every
supported editor (`tokmeter-mcp editors` lists them). Releases up to 1.19.3
also added Claude Code PreToolUse "guard" hooks that pointed at scripts which
don't exist on your machine; nothing installs them any more, and
`tokmeter-mcp install-hooks` is now a no-op. If you ran `install-hooks` or
`install-all` on one of those releases, upgrade first, then run
`tokmeter-mcp uninstall-hooks`: it removes only those guard entries and leaves
your own hooks alone.

The default command launches a terminal UI, so the MCP entry point is the
`serve` subcommand. On macOS, `tokmeter-mcp daemon install-agent` installs a
launchd LaunchAgent so the daemon auto-starts at login and respawns on crash.

After every upgrade, restart the daemon so the new version replaces the running
process:

```sh
tokmeter-mcp daemon restart
tokmeter-mcp daemon status
```

The token is created under `~/.tokmeter/daemon/`; keep that directory private.
Existing Tokmeter settings and caches are tightened to owner-only permissions
as the new version uses them.

## macOS menubar app

Apple silicon, macOS 14+.

```sh
brew install --cask sriinnu/homebrew-tap/tokmeterbar
```

Or download `TokmeterBar-<version>.zip` from
[GitHub Releases](https://github.com/sriinnu/tokmeter/releases) and move it to
`/Applications`. The app auto-updates via Sparkle from a signed appcast. It needs
Node.js 22+ with npx for the local daemon.

### Read a day in the Hub

Open the menu bar popover and press **⌘H** to open the Hub. In **Overview**,
find **365-day activity**. Switch between **Tokens** and **Estimated API cost**,
and use **All projects** or **All agents** to narrow the view. Select a day
to see its totals and breakdowns by **Projects**, **Agents**, and **Models**.

Some older saved days have totals without enough detail to combine filters.
The Hub shows when that detail isn't available. If the heatmap can't load
after upgrading the app, update and restart the daemon using the steps above.

### Themes, Sealed Ledger, Hub Agents, and `--demo` *(1.30.0+, tray mark unified in 1.30.1)*

Themes are curated into eight flagship choices in four pairs: Pro Dark (**Terminal**,
**Carbon**), Editorial Light (**Paper**, **Index**), Instruments (**Deck**, **Rams**),
and Celestial (**Surya**, **Soma**, with optional sunrise/sunset Auto Day/Night).
Previously saved retired themes migrate automatically to the closest flagship theme.
From **1.30.1**, TokmeterBar unifies the macOS menu bar tray icon (dual `@1x`/`@2x`
pixel-snapped template mark with live center dot when connected, hollow when offline,
and appearance-aware health-band tinting), popover headers, and Hub sidebars on the
Sealed Ledger mark (`logo.svg`).
The Hub adds an **Agents** tab showing strictly attested parent/subagent attribution
trees, cache efficiency, and cost per response. Running `TokmeterBar --demo` opens
an isolated offline preview using synthetic fixtures with zero daemon or saved
preference access.
