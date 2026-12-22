# FAQ

**Does any data leave my machine?**
Your usage data doesn't. Tokmeter reads session files your agents already wrote,
collects **zero telemetry, zero analytics, and zero crash reports**, sends no
credentials for reading or pricing usage, and requires no account.

Four narrow, non-usage requests exist:

- **Public price catalogs (automatic, keyless):** the daemon refreshes them on its own
  about daily. `--light` skips pricing for one command and doesn't affect the daemon.
- **macOS app updates & bootstrap:** release builds check GitHub through Sparkle
  (`SUSendProfileInfo` disabled, so no hardware or OS profile is sent), and
  `TokmeterBar` invokes `npx` against `registry.npmjs.org` only when the matching
  `@sriinnu/tokmeter-mcp` version isn't cached locally.
- **Cursor billing export (opt-in):** `tokmeter cursor sync` runs only when you invoke
  it and sends your existing Cursor session cookie to `cursor.com` only.
- **Celestial sunrise/sunset location (opt-in, RAM only):** clicking **Use My
  Location** for `Surya`/`Soma` asks macOS Core Location once, rounds coordinates to
  `0.01°` (~1.1 km), keeps them in memory for the current session only, and never
  persists or transmits them.

[Security and privacy](https://github.com/sriinnu/tokmeter/blob/main/docs/security.md)
lists the hosts and how to verify.

A separately installed kosha MCP server or CLI can use your API keys and write to the
same price file. Tokmeter doesn't control that, and it never sends those keys itself.

**Can another local account read the daemon's usage data?**
Since 1.19.2, private HTTP routes and live WebSocket connections require the
owner's token from `~/.tokmeter/daemon/daemon.token`. `/api/ready` reveals only
health. Upgrade and restart the daemon; an older daemon process keeps its old
behavior until it exits. This is a local access control, not a system sandbox.

**Is the cost a bill?**
Tokmeter uses reported costs where available. Otherwise it estimates API cost
from token counts and public prices. A subscription, negotiated rate or
service tier can change what you pay.

**How do long requests affect cost?**
From 1.29.3, when Kosha lists context tiers, Tokmeter picks a price for each
request using uncached input, cache reads and cache writes. One-hour writes
already count toward total writes. Output and reasoning do not affect the tier.

For a rate that applies above 272,000 tokens, a single 300,000-token input
qualifies. Two 150,000-token inputs both stay at the base rate. A rebuild
uses the saved tiers for that day. Older flat-rate days keep their prices.

**Why can the model advisor show a different price from the menu bar?**
`tokmeter routes --project <name>` uses today's requests for one project. The
menu bar compares today's requests across projects. Both apply context tiers
when the full set of requests is available. The MCP tool
`tokmeter_model_advisor` reads period totals, which omit request sizes and the
split between short and one-hour cache writes. It labels its projection as a
base-rate estimate. These comparisons use peak rates.

**Should I add subagent usage to the total?**
No. A project with 100,000 tokens and 30,000 attributed to subagents used
100,000 tokens in all. From 1.29.0, Tokmeter shows that subset by project and
model. It uses cost for the share when prices are available. If some calls
lack a price and token counts are available, it uses tokens. In that case
the example shows 30%.

**How does Hub Agents / subagent attribution work?** *(coming in the next release, `CACHE_VERSION 40`)*
Tokmeter builds parent/subagent attribution trees only from fields directly attested
in local session files and sidecar metadata. Each API response is counted once with
root precedence, and missing team, swarm, or role labels stay blank rather than being
fabricated. Attested coverage includes Claude Code (including flat `spawnDepth: 2`
`.meta.json` `parentAgentId` and nested `subagents/` up to depth 9), Codex
(`source.subagent.other` fallback), Antigravity, OpenCode/Kilo (`session`,
`session_v2`, and legacy `storage/session` `parent_id`, ignoring message-level
`parentID`), DeepSeek Harness (`parentSession`, `delegationDepth`, and
`agentPreset`), Ribhu/Sabha/CustomSource (skipping dot-directories like `.receipts/`
and mapping canonical group fields), Cursor (`composerData.subagentInfo`), and Kimi
Code (`state.agents`).

**When does the menu bar pick up new activity?**
Starting in 1.29.1, the daemon scans for changes at the configured interval
while the menu bar or another live client is subscribed. You can leave the
menu closed. A new Codex entry counts toward the day in your local time zone.

In 1.29.2, Tokmeter checks up to 64 modification times at once for each list
of session files. Separate lists can run in parallel. This helps the daemon
answer menu bar requests during scans. The refresh interval stays the same.

In 1.29.3, the daemon can answer requests between batches of SQLite rows.
For OpenCode and Kilo CLI, it can reuse the previous read while the database
and its write-ahead log stay unchanged.

*(Coming in the next release)* On the packaged Node daemon, Antigravity SQLite
conversation reads run in a worker, and unfiltered `GET /api/daily` (plus warmed
`GET /api/summary`) can serve the last completed snapshot for the current local day
while a refresh runs, tagged with `X-Tokmeter-Computed-At`, `X-Tokmeter-Refreshing`,
and `X-Tokmeter-Refresh-Failed`. Unfiltered `tokmeter daily` passes `?fresh=true` so
CLI output still waits for the latest refresh.

If the numbers stop moving, run `tokmeter-mcp daemon status` to check the
daemon, then compare `tokmeter daily` with the menu bar.

**Can two calls count if they have the same timestamp and token usage?**
Yes. From 1.29.3, Tokmeter counts OpenCode and Kilo CLI messages with different
IDs separately. Reading the same message again still counts it once. Older
records without IDs keep the previous matching rules.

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
25 agents and editors have a built-in parser, including Claude Code, Codex, Gemini
CLI, Cursor, OpenCode, Amp, Muse, Cline, Augment, Copilot CLI, Kimi CLI and Kimi
Code, Qwen, Roo, Kilo, Droid, Zed, DeepSeek Harness and Ribhu *(zero-config built-in
coming in the next release)*. That counts Codex CLI and Desktop separately, and Kilo
Code and Kilo CLI separately.
An agent with no built-in parser can register a path and emit a usage line via
`customSources`; Chitragupta and Grok are tracked this way (legacy `ribhu`
`customSources` entries are still read once without double-counting).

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
