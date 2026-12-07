# EasyDoAble for Claude

The official EasyDoAble plugin for Claude. Ask your franchise network questions in plain English and get answers from your own EasyDoAble data — the same numbers you see in the DSR.

| Command | What it does |
|---|---|
| `/easydoable:weekly-recap [period]` | One-screen owner recap: net sales vs last year, top and bottom stores with each store's change vs last year, guest complaints, drive-thru speed, food safety, hiring. Default: last week (Sun–Sat). |
| `/easydoable:store <PC or name> [period]` | One store at a glance: sales vs last year and rank, 8-week trend, open complaints, drive-thru, food safety, today's Smart Book checklist, recent applicants. |
| `/easydoable:ask <question>` | Anything else — "are we up vs last year this month?", "when are we busiest on Saturdays?", "what happened on the 14th?" |

Claude can also use the skills on its own when you ask a question about your EasyDoAble data.

## What you need

1. An EasyDoAble account at **franchisee level or above**.
2. The **MCP Access** add-on for your network. Contact EasyDoAble for pricing.
3. A personal access token: in EasyDoAble go to **Settings → Organization → AI Connections → New token**. Copy it — it is shown once.

## Install (Claude Code)

```
/plugin marketplace add EasyDoAble/claude-plugins
/plugin install easydoable@easydoable-plugins
```

Claude asks for your access token during install and keeps it in your system's secure credential store. Restart Claude Code, then try `/easydoable:weekly-recap`.

## Privacy and safety

- **Read-only.** The plugin connects with a personal access token, and those can never change anything in EasyDoAble.
- **Your org and your stores only.** Every call runs server-side under the token owner's organization and store access, re-checked on every request.
- **No personal data.** SSNs, dates of birth, addresses, phone numbers, emails and pay are never returned.
- Which tools you get follows your EasyDoAble plan: an app your network doesn't license (for example Smart Book) simply isn't offered.
- Revoke a token any time in **Settings → Organization → AI Connections**. Tokens expire after 30, 90 or 365 days.
- 60 tool calls per minute per user.

Privacy policy: https://easydoable.com/privacy-policy · Terms: https://easydoable.com/terms

## Tools exposed

All read-only. Which ones you see follows your plan and role.

- **Sales:** `listStores`, `getSales`, `getSalesByStore`, `compareSales`, `getSalesTrend`, `getHourlySales`
- **Across apps:** `getStoreScorecard`, `getDailyMetrics`
- **Drive-thru:** `getDriveThruSpeed`, `getDriveThruByStore`, `getDriveThruTrend`, `getDaypartAnalysis`
- **Food safety (Smart Book):** `getFoodSafetyCompliance`, `getFoodSafetyFailures`, `getFoodSafetyByStore`, `getRedBookDay`, `getRedBookAiChanges`
- **Guests:** `getGuestComplaints`, `getRecentComplaints`
- **Hiring:** `getHiringPipeline`, `getRecentApplicants`, `getHiringSummary`
- **People:** `findPerson`, `getHeadcount`

## Changes

- **1.0.1** — Store scorecards with per-store change vs last year, sales and drive-thru trends, busiest hours, dayparts, day-by-day across apps, and today's Smart Book checklist. `/easydoable:store` now shows the store's change vs last year, an 8-week trend and today's checklist.
- **1.0.0** — First release: weekly recap, store check, ask.

## Support

https://easydoable.com
