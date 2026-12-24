# MCP & daemon

## MCP server (for agents)

Published as `io.github.sriinnu/tokmeter` in the MCP registry, shipped in
`@sriinnu/tokmeter-mcp`. The entry point is the `serve` subcommand:

```json
{ "command": "npx", "args": ["-y", "@sriinnu/tokmeter-mcp", "serve"] }
```

Claude Code: `claude mcp add tokmeter --scope user -- npx -y @sriinnu/tokmeter-mcp serve`.

All tools are prefixed `tokmeter_`. Start with `tokmeter_pulse` — it answers most
"what am I spending" questions in one call. Full list grouped by purpose:
[MCP tool reference](https://github.com/sriinnu/tokmeter/blob/main/docs/mcp-tools.md).

**Every MCP tool is read-only.** All 24 tools in 1.30.0 declare `readOnlyHint: true`. An agent
can preview a cleanup with `tokmeter_cleanup_preview` and list backups with
`tokmeter_backups`, but deleting and restoring are not available over MCP or the
daemon: the user runs `tokmeter cleanup` or `tokmeter restore` in a terminal, or
uses the TUI. Releases before 1.21.0 had token-gated daemon routes for them, which
nothing in the repository called. Releases up to 1.19.3 had owner-gated `tokmeter_cleanup_execute` and
`tokmeter_restore` tools behind `TOKMETER_ENABLE_DESTRUCTIVE_MCP=1`; both, and
the variable, are gone. See
[Backup & restore](https://github.com/sriinnu/tokmeter/blob/main/docs/backup-restore.md#confirmation-and-backup-where-the-gate-lives).

## Daemon HTTP

`tokmeter-mcp daemon start` runs a warm core so repeated reads never re-scan the
corpus. HTTP listens on `127.0.0.1:9877`; WebSocket `9876` accepts live session
registration. Since 1.19.2, both private HTTP reads and WebSocket upgrades
require the owner's bearer token from `~/.tokmeter/daemon/daemon.token` (directory
mode 0700, file mode 0600 on macOS/Linux). `/api/ready` is the only public
health check. Localhost binding alone does not isolate one OS account from
another. The CLI, statusline and menubar read the token at use time; custom
clients must do the same and must not log it.

| Endpoint | Returns |
| --- | --- |
| `/api/ready` | Whether the warm core finished loading |
| `/api/quick` | Lifetime totals + live signals — cheapest poll |
| `/api/today` | Today's totals and per-project split |
| `/api/summary` | The full `TokmeterSummary` (serves warmed snapshot while refreshing, with `X-Tokmeter-Refreshing`) |
| `/api/bar-snapshot` | Combined snapshot for the macOS bar and Hub, including `agents` and refresh status (1.30.0+) |
| `/api/agents` | Strictly attested parent/subagent attribution tree (`?scope=today\|recent`, 1.30.0+) |
| `/api/live` | Current bounded live aggregate |
| `/api/stats`, `/api/daily`, `/api/models`, `/api/providers`, `/api/projects`, `/api/sessions` | Scoped aggregates (`GET /api/daily` supports `?fresh=true` and emits `X-Tokmeter-Computed-At`, `X-Tokmeter-Refreshing`, and `X-Tokmeter-Refresh-Failed` since 1.30.0) |
| `/api/statbar-signals` | Burn rate, cache hit, pace, billing window |
| `/api/quota` | Plan windows per agent (Codex weekly, Claude Code 5h and 7d, Grok Bot weekly): used %, reset time, and whether the current pace runs out first |
| `/api/coverage` | The last week's coverage reports: session files that changed on a sealed day and fed no usage (1.17.0+) |
| `/api/rates` | Per-model $/M rates (input, output, cache read/write) with the price source and any price warning; `?scope=all` for every model with usage |
| `/api/today-models` | Today's per-model split |
| `/api/health` | Pricing health, including today's models with no price |
| `/api/pricing-status`, `/api/anomalies`, `/api/cron-status` | Age of the price catalog, recent price moves over 25%, and the daily price job |
| `/api/cross-tool` | Today's tokens projected on your top models |
| `/api/session-ledger` | Cumulative totals for one transcript (`?transcript=<path>`) |
| `/api/backups`, `/api/themes` | Backup list and theme list |
| `/api/antigravity-live` | Latest saved Antigravity credit snapshot |

These change something, so they're POST only and need the token too:

| Endpoint | Does |
| --- | --- |
| `/api/rescan` | Rescan session files (keeps `X-Tokmeter-Refreshing: true` until the follow-up core refresh finishes since 1.30.0) |
| `/api/session-push` | HTTP-first live session push from `statusline` (64 KiB cap, `204`, 1.30.0+; falls back to WS on `404`) |
| `/api/update-pricing` | Refresh the price catalogs |
| `/api/antigravity-live/fetch` | Read Antigravity's status once, whatever `daemon.antigravityLivePolling` says |

The daemon has no route that deletes or restores anything.

> **Never run a full scan in a loop.** A full corpus scan is memory-heavy;
> anything polling more than once a minute should read the daemon or the MCP
> server, which hold warm state.
