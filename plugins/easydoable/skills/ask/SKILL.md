---
name: ask
description: Answer a free-form question about an EasyDoAble franchise network (sales, comps, trends, busiest hours, dayparts, store scorecards, guest complaints, drive-thru speed, food safety, hiring, headcount) using the EasyDoAble MCP tools and EasyDoAble's own reporting rules. Use whenever the user asks a business question about their EasyDoAble data.
argument-hint: "<your question>"
allowed-tools: mcp__plugin_easydoable_easydoable__*
---

# Ask EasyDoAble

Question: `$ARGUMENTS`

Answer it from the **EasyDoAble MCP tools** only. If the question is empty, ask what they want to know and give three example questions that fit the tools you have.

## How EasyDoAble counts

These rules match the DSR (EasyDoAble's daily sales report), so your answer matches what the user sees in the app:

- **Net sales** = DSR net sales, delivery-app markup excluded. Don't add DoorDash/Uber Eats/Grubhub markup back.
- **Weeks run Sunday–Saturday.** Months, MTD and YTD follow the network's "Monthly dates" setting (fiscal calendar by default). Always quote the exact start and end dates the tool returned.
- **Comps / YoY** → `compareSales` with `vs: "last_year"` (weekday-aligned). "vs last week/month" → `vs: "prior_period"`. If `comparison_available` is false, say the records don't cover that window.
- **Periods**: `today, yesterday, wtd, last_week, mtd, last_month, ytd, last_7, last_14, last_30, last_90, all`, or `custom` with `start_date`/`end_date` (YYYY-MM-DD).
- **Stores** are identified by PC number + name (`listStores`).
- **Drive-thru** times are m:ss; the target is under 2:30.

## Which tool

- Totals, rankings, comps → `getSales`, `getSalesByStore`, `compareSales`.
- Every store side by side, with each store's change vs last year (or prior period) across sales, labor, drive-thru, food safety and complaints → `getStoreScorecard`. Use it for per-store comps.
- Trends, seasonality, week-by-week or month-by-month history → `getSalesTrend` (sales, from 2024) or `getDriveThruTrend` (drive-thru, from April 2026).
- Busiest hours, sales per labor hour, forecast accuracy → `getHourlySales`. Drive-thru speed and sales by daypart → `getDaypartAnalysis`. Both cover at most the latest 120 days of a window.
- "What happened on the 14th?", day-by-day across apps → `getDailyMetrics` (up to 120 days).
- A store's Smart Book checklist for a day → `getRedBookDay`. What a connected AI app recorded in Smart Book → `getRedBookAiChanges`.

## Rules

1. Pick the fewest tools that answer the question; call them in parallel when they are independent.
2. Every number in the answer comes from a tool result. If no tool covers it (for example P&L lines, inventory, schedules), say plainly that EasyDoAble's AI connection doesn't expose that yet and point to the app page that does.
3. A tool missing from your tool list means that app is not on the user's plan or role. Say so once; don't retry.
4. This connection is read-only. If the user asks you to change something (record a reading, approve an applicant, close a complaint, edit a schedule), say it has to be done in the EasyDoAble app.
5. Personal data (SSN, date of birth, address, phone, email, pay) is never available. Don't ask for it or try to infer it.
6. Lead with the answer in one sentence, then the supporting numbers. Keep it short. State what the numbers show; do not guess at causes.
7. When you put two measures side by side (`getDailyMetrics`, `getDaypartAnalysis`, `getStoreScorecard`), you may say they move together, with the numbers — call it a pattern, never a proven cause.
