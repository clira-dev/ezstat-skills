# EzStat skills for AI agents

[EzStat](https://ezstat.dev/?ref=agent-skill) is a simple metrics API. One HTTPS POST records a count or a
value, stats create themselves, and charts render automatically. Setup takes minutes.
Existing StatHat code works by changing the base URL, and StatsD-style counters and
values work over plain HTTP.

This package lets your AI agent record and read metrics and manage alerts.

## What's inside

- **Skill `ezstat-metrics`:** teaches the agent when and how to record counters and
  values, read stats, set alerts, and instrument code safely (curl or MCP).
- **EzStat MCP server** (works on every plan, within plan limits) with seven tools:

| Tool | What it does |
| --- | --- |
| `track_metric` | Record a counter increment or a value |
| `list_stats` | List the account's stats and their type |
| `read_stat` | Latest value, recent series and a summary for one stat |
| `ask_ezstat` | Ask a plain-English question; the answer comes from your real data |
| `create_alert` | Webhook alert: above, below, % change, heartbeat, missing data, sustained |
| `list_alerts` | List alerts |
| `delete_alert` | Delete an alert |

## Install

**Any agent that supports Agent Skills** (Claude Code, Cursor, Codex, Gemini CLI,
GitHub Copilot, Kiro, Goose and others) through the open `skills` CLI:

```bash
npx skills add clira-dev/ezstat-skills
```

Or copy `skills/ezstat-metrics/` into your agent's skills folder, for example
`~/.claude/skills/`, `~/.cursor/skills/` or `.agents/skills/`.

Then set your key:

```bash
export EZSTAT_API_KEY=...   # your EzStat API key
```

For live tools as well, connect the EzStat MCP server (works on every plan, within plan limits): hosted at `https://mcp.ezstat.dev`
(send `Authorization: Bearer <key>`) or local with `npx -y ezstat-mcp-server`.

You need an EzStat API key: create one at https://ezstat.dev/?ref=agent-skill (the Free plan needs no card). MCP works on every plan, within plan limits.
Keep the key out of git; every option below reads it from your settings or environment.

## Plans

Free $0 (no card, 10 stats, 300,000 datapoints/month, 30-day retention). Indie $19, Pro $49, Scale $99 per month (USD). Threshold alerts by webhook or Slack from Indie up; Smart Alerts on Pro. MCP works on every plan, within plan limits. Email alerts are coming soon. See https://ezstat.dev/pricing?ref=agent-skill.

## Links

- Docs: https://ezstat.dev/docs?ref=agent-skill
- MCP server: https://ezstat.dev/mcp?ref=agent-skill Â· source https://github.com/clira-dev/ezstat-mcp-server (MIT)
- Agent-readable summary: https://ezstat.dev/llms.txt?ref=agent-skill

## License

MIT











































