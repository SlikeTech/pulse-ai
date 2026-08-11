# Pulse - Slike AI — Claude Code plugin

[**pulse.sli.ke**](https://pulse.sli.ke/) · Ask your data. Watch it answer.

Gives Claude read-only access to your video, ad, and content analytics across
seven datasets. Ask in plain language — Claude picks the dataset, metrics,
breakdowns, and time range for you. Sign-in is handled by your
**accounts.sli.ke** account — no tokens to copy or manage.

## Datasets

| Dataset | What it covers |
|---------|----------------|
| Slike player | Video player events — views, ad funnels (calls → plays → finished/skipped/unfilled), unique users, play time, load failures |
| Realtime | Today's live traffic — views, unique users, sessions, play time as they happen |
| YouTube | Channel analytics — views, engaged views, watch time, subscribers, estimated revenue, RPM/CPM, per-video performance |
| Google Ad Manager — revenue | Ad impressions, revenue (INR), eCPM, viewability by ad unit, bidder, and demand channel |
| Google Ad Manager — requests | Ad requests, fill rate, and unfilled inventory |
| Google Ad Manager — hourly | Today's delivery by hour — impressions, clicks, CTR, code served, render rate |
| Content catalog | Published videos, durations, asset types, and production metrics |

Claude routes automatically: YouTube questions go to the YouTube dataset,
revenue/monetization questions (outside a YouTube context) go to Google Ad
Manager, "what's happening now" goes to Realtime, "how many videos did we
publish" goes to the content catalog, and everything else goes to the Slike
player dataset.

## Which one do I need?

| Where you work | How you connect |
|----------------|-----------------|
| **Claude on web or desktop** | Nothing to install — Pulse is available as a **connector**. On Team and Enterprise plans your admin enables it once and it appears under Settings → Connectors for everyone. |
| **Claude Code** (CLI or IDE) | Install this plugin. Claude Code doesn't read claude.ai connectors, so it needs its own connection. |

Both talk to the same server, honour the same sign-in, and return the same
numbers — pick whichever matches where you're working.

## Install (Claude Code)

```
/plugin marketplace add https://github.com/SlikeTech/pulse-ai.git
/plugin install pulse-ai@pulse-ai
```

Inside the org you can use the shorthand `/plugin marketplace add SlikeTech/pulse-ai`
— note it clones over SSH by default, so use the full HTTPS URL above if you
don't have a GitHub SSH key loaded. (Or point at a local checkout:
`/plugin marketplace add /path/to/pulse-ai`.)

On first use Claude opens a browser to `accounts.sli.ke`. After you sign in,
the connection completes automatically and tokens refresh silently.

> **Upgrading from `slike-analytics`?** The plugin was renamed to
> Pulse - Slike AI. Remove the old one first —
> `/plugin uninstall slike-analytics@slike-analytics` and
> `/plugin marketplace remove slike-analytics` — then install as above. The MCP
> server also appears under `Pulse - Slike AI` instead of `Slike`.

## Tools

| Tool | Purpose |
|------|---------|
| `list_capabilities` | Lists a dataset's available metrics, breakdown dimensions, and time ranges |
| `query_analytics` | Returns metrics from a dataset — optionally broken down, filtered, and time-bound |

## Example asks

- "Video views by channel for the last 7 days"
- "Ad impressions and unique users this month, top 10 channels"
- "Yesterday's views for the news channel on mobile"
- "What's trending right now, by views" (realtime)
- "YouTube watch time and estimated revenue by channel this month"
- "Net subscriber change for our top YouTube channels last week"
- "GAM revenue and eCPM by demand channel for the last 30 days"
- "Fill rate by ad unit last week" (ad requests)
- "GAM impressions by hour today" (hourly)
- "How many videos did we publish last month, by asset type" (content catalog)
- "Views that crossed 30 seconds, split by platform" (parameterized metrics)

## What it connects to

Remote MCP server at `https://mcp.sli.ke/mcp` (Streamable HTTP). The endpoint is
OAuth-protected; identity is verified against `accounts.sli.ke`, and results are
scoped to the channels and products your account can access. Access is strictly
read-only.

More about the product, capabilities, and security model at
[pulse.sli.ke](https://pulse.sli.ke/).
