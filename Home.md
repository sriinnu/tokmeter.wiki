# Tokmeter

**Every AI coding agent you run, on one ledger.**

Tokmeter reads the session files your AI coding agents already write to disk and
turns them into token and cost totals by project, model, provider, and day —
across Claude Code, Codex, Gemini CLI, Cursor, and 20+ more. No provider API keys, no
telemetry, no account. Your usage data stays on your machine; the only network
calls are an optional public price-catalog fetch (`--light` skips it) and the
macOS app's update check.

```sh
npx -y @sriinnu/tokmeter --today
```

## Start here

- **[Installation](Installation)** — CLI, daemon, MCP server, macOS app
- **[CLI reference](CLI-Reference)** — commands, filters, cleanup
- **[MCP & daemon](MCP-and-Daemon)** — using tokmeter from an agent or over HTTP
- **[Troubleshooting](Troubleshooting)** — daemon, bar updates, "shrinking" history
- **[FAQ](FAQ)**

## Canonical docs (in the repo)

The repository is the source of truth; these pages summarize and link into it.

- [MCP tool reference](https://github.com/sriinnu/tokmeter/blob/main/docs/mcp-tools.md) — all 22 `tokmeter_` tools, all read-only
- [How the numbers work](https://github.com/sriinnu/tokmeter/blob/main/docs/how-the-numbers-work.md) — bucket semantics, where estimates enter
- [Backup, snapshot & restore](https://github.com/sriinnu/tokmeter/blob/main/docs/backup-restore.md) — the confirmation/backup model
- [Consuming tokmeter](https://github.com/sriinnu/tokmeter/blob/main/docs/consuming-tokmeter.md) — integration guidance
- [Architecture](https://github.com/sriinnu/tokmeter/blob/main/docs/architecture.md) — daemon lifecycle, storage, refresh

## Packages

- `@sriinnu/tokmeter` — core API, CLI, and TUI
- `@sriinnu/tokmeter-mcp` — MCP server, daemon, and statusline (was `@sriinnu/drishti` through 1.12.0)

Applications are AGPL-3.0-only; core source is MPL-2.0.
