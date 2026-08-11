# Pulse - Slike AI — Claude Code plugin

[**pulse.sli.ke**](https://pulse.sli.ke/) · Ask your data. Watch it answer.

This repository is the Claude Code **plugin marketplace** for Pulse - Slike AI.
It contains only the plugin manifest — no application code. Installing it points
Claude at the hosted Pulse MCP server and signs you in with your existing
`accounts.sli.ke` account.

## Already using Claude on web or desktop?

You don't need this. Pulse is available there as a **connector** — on Team and
Enterprise plans your admin enables it once and it shows up under
Settings → Connectors for everyone, with no install step.

This plugin is for **Claude Code**, which doesn't read claude.ai connectors and
so needs its own connection.

## Install (Claude Code)

```
/plugin marketplace add https://github.com/SlikeTech/pulse-ai.git
/plugin install pulse-ai@pulse-ai
```

On first use Claude opens a browser to `accounts.sli.ke`. After you sign in, the
connection completes automatically and tokens refresh silently.

See [`plugin/README.md`](plugin/README.md) for the full dataset list, the tools
the plugin exposes, and example questions.

## What you get

Read-only, plain-language access to seven analytics datasets — Slike player
sessions, realtime traffic, YouTube channel analytics, Google Ad Manager
revenue / ad requests / hourly delivery, and the published-content catalog.
Claude picks the dataset, metrics, breakdowns, and time range for you.

## Layout

```
.claude-plugin/marketplace.json   # marketplace catalog
plugin/
├── .claude-plugin/plugin.json    # plugin manifest
├── .mcp.json                     # points at https://mcp.sli.ke/mcp
└── README.md                     # plugin documentation
```

## Access

The MCP endpoint is OAuth-protected. Identity is verified against
`accounts.sli.ke`, and every result is scoped to the channels and products your
account can see. Installing this plugin grants no data access on its own —
you need a Pulse account. Access is strictly read-only.

Server source and issues are tracked internally; for access or a demo, contact
[anil.meena@timesinternet.in](mailto:anil.meena@timesinternet.in).
