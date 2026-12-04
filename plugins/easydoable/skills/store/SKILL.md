---
name: store
description: One EasyDoAble store at a glance — its sales and rank in the network, open guest complaints, drive-thru speed, food-safety pass rate and recent applicants. Use when the user asks about a single store by PC number or name ("how is Glendora doing", "store 301234", "check on Main St").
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

The tools return network-wide or per-store lists; pick out the chosen store's row yourself. A tool missing from your tool list means that app is not on the user's plan: skip it and say so once at the end.

| What | Tool | How to use it |
|---|---|---|
| Sales + rank | `getSalesByStore` (`limit: 100`) | This store's net sales, guests, avg check, labor %, and its rank out of N stores. |
| Network context | `getSales` | Network average per store = total ÷ store count, to say whether this store is above or below. |
| Complaints | `getRecentComplaints` (`status: "open"`, `limit: 50`) | Keep only this store's rows. |
| Drive-thru | `getDriveThruByStore` (`limit: 100`) | This store's time, % under 2:30, cars, and rank. |
| Food safety | `getFoodSafetyByStore` | This store's pass rate and failures. Then `getFoodSafetyFailures` and keep this store's rows (max 5). |
| Hiring | `getRecentApplicants` (`days: 30`, `limit: 50`) | Keep this store's applicants. |

Limits of the tools — say them in one short "About this data" line at the end when they matter, never present around them:
- Year-over-year comps exist only for the whole network (`compareSales`), not for one store. Do not present a network comp as this store's.
- `getRecentComplaints` has no date filter: it shows complaints open **now**, whatever period was asked for.
- `getRecentApplicants` counts back from **today** (`days`), not from the chosen period.
- `getFoodSafetyFailures` returns at most 25 rows for the whole network, so this store's detail list can be shorter than its failure count. Use the count from `getFoodSafetyByStore`.
- Stores without drive-thru data are left out of `getDriveThruByStore`; give the rank out of the stores that have data.

## Output

```
## <PC> <Store name> — <start> to <end>

Net sales $X · rank N of M · guests N · avg check $X.XX · labor N%
(vs network average per store: $X — above/below by N%)

Drive-thru m:ss (rank N of M, N% under 2:30)
Food safety N% pass · N failures — latest: <date> <equipment> <reading>
Open complaints: N — <date> <category>: <one-line summary> …
Applicants (30 days): N — <name>, <position>, <status> …

**Needs attention:** 1–3 bullets tied to the numbers above, or "Nothing stands out."
```

If the store has no rows in a section, say "none in this period", not zero-filled numbers.

State what the numbers show. Do not guess at causes ("probably because…") or link two numbers unless a tool result links them.
