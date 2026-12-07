---
name: store
description: One EasyDoAble store at a glance — its sales vs last year and rank in the network, recent sales trend, open guest complaints, drive-thru speed, food-safety pass rate, today's Smart Book checklist and recent applicants. Use when the user asks about a single store by PC number or name ("how is Glendora doing", "store 301234", "check on Main St").
argument-hint: "<PC number or store name> [period]"
allowed-tools: mcp__plugin_easydoable_easydoable__*
---

# EasyDoAble store check

Report on **one store** from the **EasyDoAble MCP tools**. Every number must come from a tool result.

## Find the store

Arguments: `$ARGUMENTS`

1. Call `listStores`.
2. Match the argument against the PC number first (exact), then the store name (case-insensitive, partial).
3. No match → list the closest 5 stores (PC + name) and ask which one. One match → go on. Several → ask, showing PC + name for each.
4. Anything after the store in the arguments is the period (same words as `/easydoable:weekly-recap`). Default `last_week`.

## Calls

A tool missing from your tool list means that app is not on the user's plan: skip it and say so once at the end.

| What | Tool | How to use it |
|---|---|---|
| Scorecard | `getStoreScorecard` (period, `vs: "last_year"`) | One row per store, highest net sales first. Take this store's row: net sales, guests, avg check, labor %, change vs last year (`vs`), drive-thru, food safety, complaint count. Rank = its position in the list, out of the number of rows. Network average per store = total net sales of all rows ÷ number of rows. |
| Trend | `getSalesTrend` (`store: <PC>`, `group_by: "week"`, `period: "custom"`, the 8 weeks ending on the scorecard's `end` date) | Weekly net sales, to say whether the store is rising, flat or falling. |
| Complaints | `getRecentComplaints` (`status: "open"`, `limit: 50`) | Keep only this store's rows. |
| Food safety detail | `getFoodSafetyFailures` | Keep this store's rows (max 5). |
| Today's checklist | `getRedBookDay` (`store: <PC>`, `date: "today"`) | Completion %, missing and failed counts. Only the summary, not the task list. |
| Hiring | `getRecentApplicants` (`days: 30`, `limit: 50`) | Keep this store's applicants. |

Limits of the tools — say them in one short "About this data" line at the end when they matter, never present around them:
- `getRecentComplaints` has no date filter: it shows complaints open **now**, whatever period was asked for.
- `getRecentApplicants` counts back from **today** (`days`), not from the chosen period.
- `getRedBookDay` is about **today**, not the chosen period.
- `getFoodSafetyFailures` returns at most 25 rows for the whole network, so this store's detail list can be shorter than its failure count. Use the count from the scorecard.
- A null `vs` value or `change_seconds` means there are no records for last year's window: give the number without a change.

## Output

```
## <PC> <Store name> — <start> to <end>

Net sales $X (±N% vs last year) · rank N of M · guests N · avg check $X.XX · labor N%
(vs network average per store: $X — above/below by N%)
Last 8 weeks: $X → $X → … (rising / flat / falling)

Drive-thru m:ss · N% under 2:30 · N cars
Food safety N% pass · N failures — latest: <date> <equipment> <reading>
Smart Book today: N% done · N missing · N failed
Open complaints: N — <date> <category>: <one-line summary> …
Applicants (30 days): N — <name>, <position>, <status> …

**Needs attention:** 1–3 bullets tied to the numbers above, or "Nothing stands out."
```

If the store has no rows in a section, say "none in this period", not zero-filled numbers.

State what the numbers show. Do not guess at causes ("probably because…") or link two numbers unless a tool result links them.
