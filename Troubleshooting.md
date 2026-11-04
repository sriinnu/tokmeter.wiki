# Troubleshooting

Full guide: [docs/troubleshooting.md](https://github.com/sriinnu/tokmeter/blob/main/docs/troubleshooting.md).

### Bar: "The update is improperly signed and could not be validated"

The installed app has no (or a mismatched) Sparkle public key — usually a local
dev build rather than the notarized release, so it can't validate any update.
Fix: `brew upgrade --cask tokmeterbar`, or download the notarized zip from
[Releases](https://github.com/sriinnu/tokmeter/releases) and replace the app in
`/Applications`. From 1.14.1 on, a keyless build no longer advertises auto-update,
so it can't produce this error.

### Bar shows "?", "offline", or zeros

The daemon isn't answering: `tokmeter-mcp daemon status`, then
`tokmeter-mcp daemon start` (or `daemon install-agent` for always-on). A bar that
reads "offline" while the daemon is healthy is usually a stale `/tmp` pidfile; it
self-heals in ~10s, or `daemon restart` forces it. If the daemon is running but
not answering (`curl http://127.0.0.1:9877/api/ready` times out),
`tokmeter-mcp daemon restart` restarts it (under the LaunchAgent:
`launchctl kickstart -k gui/$(id -u)/com.tokmeter.daemon`).

### HTTP requests return 401, or a dashboard bookmark returns 403

Since 1.19.2, `/api/ready` is the only anonymous daemon route. Other HTTP
reads and WebSocket connections need the owner's token from
`~/.tokmeter/daemon/daemon.token`; a stale client or a daemon left running from
an older version can give mismatched results. Upgrade the CLI/MCP package and
the bar, then run `tokmeter-mcp daemon restart`. For a custom client, read the
token at request time and send `Authorization: Bearer <token>` without putting
the token in logs or command arguments. Open the web dashboard from the bar's
Settings again; its direct URL is deliberately session-gated.

### "My history is shrinking"

Sealed days are immutable and frozen at the prices of the day they sealed; a
normal scan never re-derives them. A dropped total is almost always a display
issue (daemon drift, or a project fragmented across subfolders) — sum the
aggregate files on disk to confirm the ledger is intact.

### "A day may be missing usage"

Since 1.17.0 the daemon checks each day after it seals and warns when session
files changed that day, carry a real token count, and fed nothing into the
ledger. Run `tokmeter coverage --date YYYY-MM-DD` to list them, and open an
issue with the folder layout (not the files). See
[Troubleshooting in the repo](https://github.com/sriinnu/tokmeter/blob/main/docs/troubleshooting.md).

### A tool's models are missing (OpenCode, Cursor, Zed, …)

Fixed in 1.16.0. OpenCode's SQLite history wasn't read, and under Node the
published package had no SQLite driver, so OpenCode, Kilo CLI, Cursor, Zed,
Codex Desktop and Antigravity came back empty. 1.16.0 uses Node's built-in
`node:sqlite` — **Node 22.13+** (or 23.4+). After upgrading, fill sealed days
once with `tokmeter backfill --opencode --days 40` (adds only that tool; others
untouched).

### Kimi Code usage is missing

Fixed in 1.18.0. Only the old Kimi CLI folder (`~/.kimi`) was read; the Kimi
Code app and its CLI write `~/.kimi-code`, in a different format. After
upgrading, fill sealed days once with `tokmeter backfill --kimi --days 30`
(adds only Kimi; others untouched). `kimi-for-coding` is a plan alias that
doesn't name its model, so it counts tokens but shows unpriced.

### A model shows "Unavailable" vs $0.00

"Unavailable" = no price known; the tokens are real. $0.00 = known free: an
OpenCode `-free` model, a local model (Ollama, LM Studio, llama.cpp, MLX), or a
tool that reported zero. Subscriptions and coding plans are estimated at API
rates, not shown as free.

### The statusline is blank, or shows `~` and an age

Since 1.16.0 the statusline never waits more than ~300 ms on the daemon (Claude
Code cancels slower renders, which left it blank). A late number shows dimmed
with its age (`today ~$138 2m old`); `today — daemon offline` means the daemon
isn't running and is being started. If it stays stale, run
`tokmeter-mcp daemon install-agent` once: older LaunchAgents ran the daemon in
macOS's throttled Background class.

### Claude Code runs a missing `danger-guard.sh` / `network-guard.sh` hook

`tokmeter-mcp install-hooks` and `install-all` in releases up to 1.19.3 added
PreToolUse hooks pointing at `script-helpers/*-guard.sh` files that only
existed on the author's machine. Upgrade `@sriinnu/tokmeter-mcp`, then run
`tokmeter-mcp uninstall-hooks`; it removes those entries and nothing else.
Don't use the old version's `uninstall-hooks`: it deleted every hook in
`~/.claude/settings.json`, including yours.

### High CPU / memory

Don't call a full scan in a loop — read the daemon (`127.0.0.1:9877`) or MCP
server instead. Editing or re-saving old transcripts bumps their modification time
and can make the daemon re-read them. It won't add usage to today, because a file's
newest event time decides that, not its modification time or path date.

### The MCP registry shows an old version

A registry search lists every published version oldest-first; the newest
`active` entry is the latest. Don't read the first row as "current."
