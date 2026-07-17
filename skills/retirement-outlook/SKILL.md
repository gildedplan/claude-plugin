---
name: retirement-outlook
description: Analyze the user's long-term financial projection with Gilded — retirement readiness, whether money lasts for life, tax and contribution breakdowns. Use when the user asks "can I retire", "when can I retire", "will my money last", or wants their retirement outlook explained.
---

# Retirement Outlook

Interpret the user's Gilded projection and explain their retirement picture in plain language. Gilded models Canadian retirement specifically: CPP, OAS, EI, RRSP/RRIF, TFSA, LIRA, and provincial + federal tax.

## Workflow

1. **Get context.** Call `get_settings` (current age, retirement age, life expectancy, growth/inflation assumptions) and `get_balances` for the starting position.
2. **Run the projection.** Call `get_future_projection` with `detail: 'full'` for tax and contribution breakdowns. Use `startYear`/`endYear` to scope it (keywords `'now'`, `'retirement'`, `'death'`, or a 4-digit year).
3. **Answer the actual question.** Lead with the verdict:
   - Does net worth stay positive through life expectancy, or in what year does money run out?
   - How does the retirement-year picture look: income sources (CPP, OAS, pensions, withdrawals) vs. spending?
   - Where withdrawals come from each phase (taxable vs. TFSA vs. RRSP/RRIF) and the tax consequences — the full detail includes per-year tax.
4. **Surface levers, not just verdicts.** If the picture is tight, point at the levers Gilded can model: retirement age, spending level, savings rate, withdrawal order (`get_priorities` / `set_withdrawal_priorities`), or custom CPP/OAS start ages in settings. Offer to test one as a what-if plan (see the `what-if-scenarios` skill).

## Guidance

- All rates are percentages (pass `5` for 5%, never `0.05`); all money is integer CAD dollars.
- Projections are scenario math on the user's own assumptions, not advice. Present results as "under these assumptions" and never recommend specific investment products or personalized investment advice.
- Watch for modeling gaps that skew results: incomes/expenses that end too early (they are NOT open-ended by default — lifelong amounts need `endYear: 'ongoing'` or `'death'`), or missing CPP/OAS. If the projection looks wrong, check those first and tell the user what looks misconfigured.
