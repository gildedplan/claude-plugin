---
name: financial-checkup
description: Run a periodic net-worth check-in with Gilded — review account balances, record updated values, and summarize how net worth has changed. Use when the user wants to update their balances, do a monthly or quarterly money check-in, or asks how their net worth is trending.
---

# Financial Check-up

A guided balance-update session against the user's Gilded account, using the Gilded MCP server (all money values are integer CAD dollars; liability balances are positive).

## Workflow

1. **Fetch current state.** Call `get_balances` to list every asset and liability with its most recent recorded balance and date.
2. **Present a checklist.** Show the accounts grouped as assets and liabilities, each with its last balance and how stale that reading is. Ask the user for today's values — they may give all of them or only the ones that changed.
3. **Record in one call.** Use `update_balances` to write every new value in a single batch (recording the same day twice overwrites that day's entry, so re-running is safe). Only include accounts the user actually gave new values for.
4. **Summarize the trend.** Call `get_net_worth_history` and report:
   - Current net worth and the change since the previous check-in (dollars and percent).
   - Which accounts moved the most, up and down.
   - Anything notable: a liability that grew, an account not updated in a long time, a milestone crossed (e.g. first time above a round number).

## Guidance

- Don't invent balances. If the user skips an account, leave it untouched and note it was skipped.
- If the user mentions a brand-new account, create it with `create_asset` or `create_liability` first (asset/liability `startYear` accepts `'now'` or a calendar year), then include it in the batch update.
- Keep the summary short and concrete — this is a recurring ritual, not a report.
