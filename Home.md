# Tokmeter

**Every AI coding agent you run, on one ledger.**

Tokmeter reads the session files your AI coding agents already write to disk and
turns them into token and cost totals by project, model, provider, and day —
across 25 agents and editors, including Claude Code, Codex, Antigravity, Gemini CLI, Cursor, OpenCode, and
Ribhu. It
collects **zero telemetry, zero analytics, and zero crash reports**, and there's no
account. Your usage data stays on your machine. The one command that sends a
credential is the opt-in `tokmeter cursor sync`, which passes the session the Cursor
app already holds to cursor.com to download your own usage export. It downloads
public price catalogs automatically about daily through the daemon (`--light` skips
that for one command). The macOS app checks GitHub via Sparkle (no system profile
sent), runs `npx` against `registry.npmjs.org` only when the matching
`@sriinnu/tokmeter-mcp` version isn't cached, and offers optional single-shot Core
Location for `Surya`/`Soma` sunrise/sunset (rounded to `0.01°` in RAM only). See
[Security and privacy](https://github.com/sriinnu/tokmeter/blob/main/docs/security.md).

```sh
npx -y @sriinnu/tokmeter --today
```

## Start here

- **[Installation](Installation)** — CLI, daemon, MCP server, macOS app
- **[CLI reference](CLI-Reference)** — commands, filters, cleanup
- **[MCP & daemon](MCP-and-Daemon)** — using tokmeter from an agent or over HTTP
- **[Troubleshooting](Troubleshooting)** — daemon, bar updates, "shrinking" history
- **[FAQ](FAQ)**

## Recent releases

- [1.30.2](https://github.com/sriinnu/tokmeter/releases/tag/v1.30.2) resolves `gemini-4-helium` pricing through Kosha's `gemini-4-helium-eap` row (and normalizes `helium` Antigravity orchestrator ids), counts Claude Code `2.1.355+` background `precompact.json` compaction usage (`CACHE_VERSION` 41), removes false coverage warnings for `.receipts/` and quiet OpenCode/Kilo metadata writes, and publishes the refreshed README and Retina screenshots to npm.
- [1.30.1](https://github.com/sriinnu/tokmeter/releases/tag/v1.30.1) unifies TokmeterBar's menu bar tray icon, popover headers, and Hub sidebars on the Sealed Ledger mark.
- [1.30.0](https://github.com/sriinnu/tokmeter/releases/tag/v1.30.0) curates TokmeterBar to eight flagship themes in four pairs (including `Surya`/`Soma` with optional sunrise/sunset switching), adds Hub **Agents** Mission Control with attested subagent/Sabha attribution (`CACHE_VERSION` 40), promotes **Ribhu** to a zero-config built-in parser with its Tsugite mark, moves Antigravity SQLite scans to a worker, cuts idle/Hub CPU and statusline overhead, and fixes the statusline orphan `ctx-*.json` leak.
- [1.29.3](https://github.com/sriinnu/tokmeter/releases/tag/v1.29.3) applies [context pricing](FAQ) per request, keeps the menu responsive during SQLite reads and counts simultaneous OpenCode and Kilo CLI messages separately when their IDs differ.
- [1.29.2](https://github.com/sriinnu/tokmeter/releases/tag/v1.29.2) limits concurrent file checks to reduce menu bar delays during large scans. [How refresh works](FAQ)
- [1.29.1](https://github.com/sriinnu/tokmeter/releases/tag/v1.29.1) keeps the menu bar up to date while it’s connected. Dashboard and status line reads reuse recent cost calculations. See [how refresh works](FAQ).
- [1.29.0](https://github.com/sriinnu/tokmeter/releases/tag/v1.29.0) shows the [subagent share](FAQ) of a project or model’s usage. Antigravity effort variants now appear under the same model.
- [1.28.0](https://github.com/sriinnu/tokmeter/releases/tag/v1.28.0) adds a [365-day activity heatmap and day breakdown](Installation#read-a-day-in-the-hub) to the macOS Hub.
- [1.27.0](https://github.com/sriinnu/tokmeter/releases/tag/v1.27.0) shows which models contributed to each project's usage in the menu bar, Hub, and local web dashboard.
- [1.26.0](https://github.com/sriinnu/tokmeter/releases/tag/v1.26.0) adds shareable receipts, branch and PR usage estimates, and an ambient terminal status feed.
- [1.25.0](https://github.com/sriinnu/tokmeter/releases/tag/v1.25.0) adds customizable Claude Code statusline skins and layouts.

## Canonical docs (in the repo)

The repository is the source of truth; these pages summarize and link into it.

- [MCP tool reference](https://github.com/sriinnu/tokmeter/blob/main/docs/mcp-tools.md) — the read-only `tokmeter_` tools
- [How the numbers work](https://github.com/sriinnu/tokmeter/blob/main/docs/how-the-numbers-work.md) — bucket semantics, where estimates enter
- [Backup, snapshot & restore](https://github.com/sriinnu/tokmeter/blob/main/docs/backup-restore.md) — the confirmation/backup model
- [Consuming tokmeter](https://github.com/sriinnu/tokmeter/blob/main/docs/consuming-tokmeter.md) — integration guidance
- [Architecture](https://github.com/sriinnu/tokmeter/blob/main/docs/architecture.md) — daemon lifecycle, storage, refresh
- [Security and privacy](https://github.com/sriinnu/tokmeter/blob/main/docs/security.md) — what is read, what leaves the machine, how releases are signed

## Packages

- `@sriinnu/tokmeter` — core API, CLI, and TUI
- `@sriinnu/tokmeter-mcp` — MCP server, daemon, and statusline (was `@sriinnu/drishti` through 1.12.0)

Applications are AGPL-3.0-only; core source is MPL-2.0.
