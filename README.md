# KAF enterprise plugins for Claude

Five free Claude plugins for the hard parts of large deals and large rollouts: whether to bid, what a discount really costs, a pilot that ends in a decision, a business case finance can check, and a CRM that people use.

Made by [KAF World Digital Ltd](https://www.kafworlddigital.com), a London studio that builds AI for sales teams, on Salesforce and Claude.

| | Plugin | What it does |
| --- | --- | --- |
| <img src="plugins/crm-rollout-planner/.claude-plugin/icon.png" width="56" alt=""> | [crm-rollout-planner](plugins/crm-rollout-planner) | Plans the rollout of a CRM to hundreds or thousands of users at a large company: the buying-group map, a phased wave plan, a champion and training plan, an adoption scorecard, the top risks with mitigations, and a one-page sponsor update. Salesforce first, but works for any CRM. |
| <img src="plugins/deal-desk-check/.claude-plugin/icon.png" width="56" alt=""> | [deal-desk-check](plugins/deal-desk-check) | Checks a discount request before it goes for approval at a large company: the true discount once free months are counted, the cost of longer payment terms, margin, what to ask for in return, who needs to approve, and a one-page approval note. |
| <img src="plugins/bid-or-walk/.claude-plugin/icon.png" width="56" alt=""> | [bid-or-walk](plugins/bid-or-walk) | Helps a bid team decide whether to answer a request for proposal: must-have checks, signs the buyer already has a favourite, an evidence-based score, the questions to ask first, and a polite no-bid letter or a five-day start plan. |
| <img src="plugins/pilot-to-contract/.claude-plugin/icon.png" width="56" alt=""> | [pilot-to-contract](plugins/pilot-to-contract) | Plans a software pilot at a large company so that it ends in a decision: one question to answer, success measures with a starting point and an owner, the price and next step agreed up front, procurement run alongside, weekly checks and a decision-day page. |
| <img src="plugins/finance-ready-case/.claude-plugin/icon.png" width="56" alt=""> | [finance-ready-case](plugins/finance-ready-case) | Turns a rough business case into one a finance team can check: costs and benefits from your own figures, cash savings kept apart from time saved, payback, net present value, how much can go wrong before it fails, and the questions finance will ask. |

## Install in Claude Code

```
claude plugin marketplace add kafworlddigital/kaf-enterprise-plugins
claude plugin install deal-desk-check@kaf-enterprise-plugins
```

Swap in the name of the plugin you want.

## How they work

Each plugin is a set of written instructions for Claude. There are no scripts, no servers and no connections to other systems. They work from what you type, paste or attach. See [PRIVACY.md](PRIVACY.md).

Looking for our other plugins? See [kaf-claude-plugins](https://github.com/kafworlddigital/kaf-claude-plugins).

## Licence

MIT. See [LICENSE](LICENSE). Copyright 2026 KAF World Digital Ltd.
