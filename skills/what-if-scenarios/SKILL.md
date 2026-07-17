---
name: what-if-scenarios
description: Model financial what-if scenarios in Gilded — retire earlier, buy a home, change spending, pay off debt faster — and compare outcomes side by side. Use when the user asks "what if I...", wants to compare financial options, or wants to stress-test a decision against their plan.
---

# What-if Scenarios

Turn a "what if I…?" question into a Gilded plan and compare it against the baseline. Plans are what-if scenarios: a plan inherits every baseline record unless explicitly excluded, and can add plan-scoped records and setting overrides. Most tools accept an optional `planId`; omitting it targets the baseline (the user's real situation — never mutate it to test a scenario).

## Workflow

1. **Clarify the scenario.** Pin down what changes and when (e.g. "retire at 55 instead of 60", "buy a $700k home in 2028 with 20% down", "spend $10k/yr more on travel until 75").
2. **Create the scenario plan.** Check `get_plans` for an existing plan to reuse; otherwise `create_plan` (or `duplicate_plan` to branch from an existing scenario).
3. **Model the changes inside the plan**, passing its `planId`:
   - Setting overrides (retirement age, growth, spending mode): `update_plan`.
   - New scenario-only records: `create_income` / `create_expense` with the `planId`, or `create_plan_asset` / `create_plan_liability`.
   - Remove baseline records from the scenario: `exclude_asset_from_plan`, `exclude_expense_from_plan`, `exclude_income_from_plan`, `exclude_liability_from_plan` (reversible with the matching `include_*` tools).
4. **Compare.** Call `compare_plans` (baseline vs. the scenario, or scenario vs. scenario) and report the differences that matter: final net worth, year money runs out (if ever), retirement-year cash flow, and lifetime tax paid.
5. **Iterate.** Adjust the plan from feedback and re-compare. Offer `duplicate_plan` when the user wants to fork variants ("55 vs. 57").

## Conventions that prevent silent modeling errors

- Money is integer CAD dollars; liability balances are positive; rates are percentages (`5` = 5%).
- Timing uses keywords: `startYear`/`endYear` accept `'now'`, `'retirement'`, `'death'`, or a 4-digit year.
- Incomes and expenses are NOT open-ended by default — lifelong amounts need `endYear: 'ongoing'` (or `'death'`); income that stops at retirement uses `'retirement'`. A one-year item sets `endYear` equal to `startYear`.
- Assets/liabilities persist indefinitely unless ended; their `startYear` accepts only `'now'` or a calendar year.
- Clean up throwaway scenarios with `delete_plan` when the user is done, but ask before deleting anything.
