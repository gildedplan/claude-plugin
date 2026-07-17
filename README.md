# Gilded Claude Plugin

Bring [Gilded](https://gildedfinancial.com) — Canadian financial planning — into Claude. This plugin connects Claude to the Gilded MCP server (your real financial data, behind OAuth) and adds skills for the workflows people actually use Gilded for.

## What you get

**Gilded MCP server** (`https://app.gildedfinancial.com/api/mcp`)

- ~49 tools covering assets, liabilities, incomes, expenses, balances, settings, cash-allocation and withdrawal priorities, financial plans (what-if scenarios), long-term projections with Canadian tax detail (CPP, OAS, EI, RRSP/RRIF, TFSA, LIRA), and plan comparison.
- Remote HTTP (Streamable HTTP) with OAuth sign-in — Claude will prompt you to authorize with your Gilded account on first use.
- Requires a **Gilded Premium** subscription.

**Skills**

| Skill | What it does |
| --- | --- |
| `financial-checkup` | Guided periodic balance update: review accounts, record new values in one batch, summarize net-worth change. |
| `retirement-outlook` | Runs your full projection and explains retirement readiness — will money last, income sources by phase, taxes, and the levers to pull. |
| `what-if-scenarios` | Models "what if I…?" questions as Gilded plans and compares outcomes side by side without touching your baseline. |

## Install

From Claude Code:

```
/plugin marketplace add gildedplan/claude-plugin
/plugin install gilded@gilded
```

Then ask something like:

- "Let's do my monthly financial check-up"
- "Can I retire at 55?"
- "What if we bought a $700k house in 2028?"

## Notes

- All amounts are integer Canadian dollars; rates are percentages.
- Projections are scenario math on your own assumptions. Gilded and this plugin do not provide investment advice.
- Privacy policy: https://www.gildedfinancial.com/privacyPolicy

## License

MIT — see [LICENSE](./LICENSE). (The license covers this plugin definition; the Gilded service itself is a commercial product.)
