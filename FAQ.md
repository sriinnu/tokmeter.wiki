# FAQ

**Does any data leave my machine?**
Your usage data doesn't. Tokmeter reads session files your agents already wrote, and
sends no credentials and no telemetry. There's no account.

It does make requests. It downloads public price catalogs, and the daemon refreshes
them on its own about daily. `--light` skips pricing for one command and doesn't affect
the daemon. The macOS app also checks GitHub for app updates (Sparkle).
[Security and privacy](https://github.com/sriinnu/tokmeter/blob/main/docs/security.md)
lists the hosts.

A separately installed kosha MCP server or CLI can use your API keys and write to the
same price file. Tokmeter doesn't control that, and it never sends those keys itself.

**Can another local account read the daemon's usage data?**
Since 1.19.2, private HTTP routes and live WebSocket connections require the
owner's token from `~/.tokmeter/daemon/daemon.token`. `/api/ready` reveals only
health. Upgrade and restart the daemon; an older daemon process keeps its old
behavior until it exits. This is a local access control, not a system sandbox.

**Is the cost a bill?**
It's an estimate. Where a tool reports its own cost, that's used; otherwise cost
is derived from token counts and a public price catalog. Long-context tiers,
negotiated rates, and subscription plans aren't modeled.

**Should I add subagent usage to the total?**
No. A project with 100,000 tokens and 30,000 attributed to subagents used
100,000 tokens in all. From 1.29.0, Tokmeter shows that subset by project and
model. It uses cost for the share when prices are available. If some calls
lack a price and token counts are available, it uses tokens. In that case
the example shows 30%.

**When does the menu bar pick up new activity?**
Starting in 1.29.1, the daemon scans for changes at the configured interval
while the menu bar or another live client is subscribed. You can leave the
menu closed. A new Codex entry counts toward the day in your local time zone.

In 1.29.2, Tokmeter checks up to 64 modification times at once for each list
of session files. Separate lists can run in parallel. This helps the daemon
answer menu bar requests during scans. The refresh interval stays the same.

If the numbers stop moving, run `tokmeter-mcp daemon status` to check the
daemon, then compare `tokmeter daily` with the menu bar.

**Why doesn't updating prices change yesterday's cost?**
Sealed days are a ledger, frozen at the prices of the day they sealed. Only today
reprices when the catalog updates (since 1.15.0, also when your
`pricing-overrides.json` changes). Lifetime totals mix pricing eras — prefer
`today`/`week`/`month` for a number shown to a human.

**If I delete or archive a thread, do I lose its usage?**
Not since 1.17.1. The day it ran in keeps it: the daemon remembers the last
usage of a session that disappears (including a session deleted inside
OpenCode's, Zed's or Cursor's database) and counts it until the day seals,
even across a restart. Archiving isn't counted twice. Since 1.18.0 a
transcript pruned in place keeps what it lost too (Claude Code, Codex, Kimi,
Copilot CLI, Muse). Sealed days were already safe, since they're stored by
tokmeter, not read from your agents' files.

**Why does the same model show up as `model@provider`?**
OpenCode, Kilo and Kilo CLI route one model through many providers, and the
price differs by route (DeepSeek V4.1 Flash costs about twice as much on
Alibaba as on Ollama Cloud). Since 1.18.0 their models carry the provider that
served them, and a call the tool didn't price is billed at that provider's
rate. Which upstream OpenRouter used isn't on disk, so OpenRouter is priced at
its list rate.

**Which agents are supported?**
24 agents and editors have a built-in parser, including Claude Code, Codex, Gemini
CLI, Cursor, OpenCode, Amp, Muse, Cline, Augment, Copilot CLI, Kimi CLI and Kimi
Code, Qwen, Roo, Kilo, Droid, Zed and DeepSeek Harness. That counts Codex CLI and
Desktop separately, and Kilo Code and Kilo CLI separately.
An agent with no built-in parser can register a path and emit a usage line via
`customSources`; Ribhu and Chitragupta are tracked this way.

**Can I delete old session data safely?**
Yes — `tokmeter cleanup` always backs up first, and an empty filter, which
would match everything, is refused. An agent can only preview a cleanup over
MCP; the deleting is yours to run.
Scope it to `--until` yesterday or older: sealed days survive in the relay ledger,
but today isn't sealed until midnight rollover. See
[CLI reference](CLI-Reference) and
[Backup & restore](https://github.com/sriinnu/tokmeter/blob/main/docs/backup-restore.md).

**What's the difference between the two npm packages?**
`@sriinnu/tokmeter` is the core API + CLI + TUI. `@sriinnu/tokmeter-mcp` is the
MCP server, daemon, and statusline (it was `@sriinnu/drishti` through 1.12.0).

**Do free models show up?**
Yes. A model whose id ends in `-free` or `:free`, like OpenCode's `beam-free`, counts
its tokens at $0. The menu bar labels it `free`. Any other $0 reads as unknown, because
a missing price isn't the same as free.

**Is it free / open source?**
Applications are AGPL-3.0-only; core source is MPL-2.0.
