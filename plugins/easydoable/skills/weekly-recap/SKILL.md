---
name: weekly-recap
description: Owner-ready recap of an EasyDoAble franchise network for a week (or another period) — sales vs last year, best and worst stores, guest complaints, drive-thru speed, food safety and hiring. Use when the user asks for a weekly recap, a weekly summary, "how did we do last week", or a network roll-up from EasyDoAble.
argument-hint: "[period: last_week | wtd | mtd | last_month | ytd | YYYY-MM-DD..YYYY-MM-DD]"
allowed-tools: mcp__plugin_easydoable_easydoable__*
---

# EasyDoAble weekly recap

Build a one-screen recap of the user's EasyDoAble network from the **EasyDoAble MCP tools**. Every number must come from a tool result. Never estimate, round up, or fill a gap with a guess.

## Period

Arguments: `$ARGUMENTS`

- Empty → `last_week` (Sunday–Saturday, the DSR's week).
- One of `today, yesterday, wtd, last_week, mtd, last_month, ytd, last_7, last_14, last_30, last_90` → pass it as `period`.
- `YYYY-MM-DD..YYYY-MM-DD` (or two dates in words) → `period: "custom"` with `start_date` and `end_date`.

Each tool result states its exact start and end dates. Put those dates in the recap heading, not the word you were given.

## Calls

Make these calls (in parallel where you can). A tool that is missing from your tool list means that app is not on the user's EasyDoAble plan or role: skip that section and list it once under "Not included" at the end. Do not treat a missing tool as an error.

| Section | Tools |
|---|---|
| Sales | `compareSales` (vs `last_year`), `getStoreScorecard` (vs `last_year`) |
| Guests | `getGuestComplaints`, `getRecentComplaints` with `status: "open"`, `limit: 5` |
| Drive-thru | `getDriveThruSpeed`, `getDriveThruByStore` |
| Food safety | `getFoodSafetyCompliance`, `getFoodSafetyByStore` |
| Hiring | `getHiringPipeline` |

If `compareSales` returns `comparison_available: false`, say "no records for the same week last year" instead of a % change.

`getStoreScorecard` returns one row per store, highest net sales first, with each store's own change vs last year (`vs.net_sales_pct`). Use it for the Stores section. A store whose `vs` value is null has no records for last year's window: show its sales without a %.

## Output

Write for an owner reading on a phone. Plain words, no jargon, no tables wider than four columns.

```
## <Org> — week of <start> to <end>

**Net sales $X (±Y% vs last year)** · guests N (±%) · avg check $X.XX (±%)

### Stores
Top 3: <name> $X (±N% vs LY, labor N%) · …
Bottom 3: <name> $X (±N% vs LY, labor N%) · …
Biggest drop vs last year: <name> −N% · Biggest gain: <name> +N%

### Guests
N complaints (N open, N high-priority). Open ones: <store> — <one-line issue> …

### Drive-thru
Avg total time m:ss · N% of cars under 2:30. Slowest: <store> m:ss. Fastest: <store> m:ss.

### Food safety
Pass rate N% (N failures). Worst store: <store> N%.

### Hiring
N waiting for review · N in onboarding · N I-9 overdue.

### Watch list
- 2–4 bullets: the things that need the owner's attention this week, each tied to a number above.

Not included: <apps the user's plan doesn't cover>.
```

Rules:
- Net sales are DSR net sales (delivery markup excluded). Call them "net sales".
- Money: `$12,345` (no cents) for totals, `$X.XX` for average check.
- Show a % change only when the tool returned both sides.
- The watch list may only point at numbers already in the recap. No advice that the data does not support, and no guessing at causes.
- The tools never return SSNs, dates of birth, contact details or pay. Do not ask for them.
