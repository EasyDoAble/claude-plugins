# EasyDoAble for Claude

The official EasyDoAble plugin for Claude. Ask your franchise network questions in plain English and get answers from your own EasyDoAble data — the same numbers you see in the DSR.

| Command | What it does |
|---|---|
| `/easydoable:weekly-recap [period]` | One-screen owner recap: net sales vs last year, top and bottom stores, guest complaints, drive-thru speed, food safety, hiring. Default: last week (Sun–Sat). |
| `/easydoable:store <PC or name> [period]` | One store at a glance: sales and rank, open complaints, drive-thru, food safety, recent applicants. |
| `/easydoable:ask <question>` | Anything else — "are we up vs last year this month?", "slowest drive-thru last 30 days?" |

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

- **Read-only.** No tool can change anything in EasyDoAble.
- **Your org and your stores only.** Every call runs server-side under the token owner's organization and store access, re-checked on every request.
- **No personal data.** SSNs, dates of birth, addresses, phone numbers, emails and pay are never returned.
- Which tools you get follows your EasyDoAble plan: an app your network doesn't license (for example Smart Book) simply isn't offered.
- Revoke a token any time in **Settings → Organization → AI Connections**. Tokens expire after 30, 90 or 365 days.
- 60 tool calls per minute per user.

Privacy policy: https://easydoable.com/privacy-policy · Terms: https://easydoable.com/terms

## Tools exposed

`listStores`, `getSales`, `getSalesByStore`, `compareSales`, `getFoodSafetyCompliance`, `getFoodSafetyFailures`, `getFoodSafetyByStore`, `getHiringPipeline`, `getRecentApplicants`, `getHiringSummary`, `getGuestComplaints`, `getRecentComplaints`, `getDriveThruSpeed`, `getDriveThruByStore`, `findPerson`, `getHeadcount`.

## Support

https://easydoable.com
