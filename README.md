# 6sense + Marketo Routing Rules

A working set of routing rules and orchestration patterns for teams running 6sense alongside Marketo and Salesforce. Built for marketing operations leads and ABM program managers who need to translate account-level signals (buying stage, intent topics, predictive fit) into person-level actions that sales will actually run.

This is not the 6sense documentation. The 6sense documentation tells you what the platform can do. This repo tells you what to *do with it* once it's plugged in — and what to avoid.

## What's in here

| File | What it does |
|---|---|
| [`01-account-buying-stage-mapping.md`](./01-account-buying-stage-mapping.md) | How to map the 6sense buying stages (Target / Awareness / Consideration / Decision / Purchase) to concrete actions in Marketo and Salesforce. Not what they mean — what to do when an account enters each stage. |
| [`02-intent-signal-handling.md`](./02-intent-signal-handling.md) | Intent topics, surge signals, scoring decay, and the difference between an account-level signal and a person-level signal. Plus: how to keep intent from corrupting your existing scoring model. |
| [`03-routing-logic.md`](./03-routing-logic.md) | The actual routing matrix. Who gets what when, by buying stage and persona, with named-account override and tier rules. |
| [`04-orchestration-pitfalls.md`](./04-orchestration-pitfalls.md) | Patterns I have seen kill 6sense + Marketo orchestration after a strong first quarter. The places teams quietly stop trusting the system. |
| [`templates/routing-rules-matrix.md`](./templates/routing-rules-matrix.md) | A fillable matrix template for documenting your team's routing decisions, signed off by sales and marketing leadership. |

## How to use this

6sense + Marketo orchestrations fail more often at the *operating layer* than at the configuration layer. The vendor will help you configure. They cannot help you decide what to do.

Recommended sequence:

1. **Before any configuration changes**: fill in `templates/routing-rules-matrix.md` with marketing, sales, and ABM leadership in one session. Agree the matrix in writing.
2. **Read `01` and `02` together**: alignment on what the signals mean (and what they don't mean) is more important than alignment on the actions. The actions follow from the meaning.
3. **Apply `03`** to configure the routing in Marketo and Salesforce. The matrix from step 1 is the source of truth; the configuration is just an implementation of it.
4. **Quarterly**: audit against `04`. The orchestration drifts faster than scoring — surge signals come and go, sales coverage changes, and the matrix has to keep up.

## Why this exists

Most companies that buy 6sense use somewhere between 20% and 40% of what they paid for. The gap is rarely about features they cannot figure out. It is about decisions they have not made — which accounts are in the program, who works which stage, how a surge signal becomes a meeting.

This repo is the set of decisions I work through with teams before declaring an orchestration "live." Most of them are not 6sense decisions. They are GTM decisions that happen to surface inside a 6sense conversation.

Companion repos:
- [marketo-audit-checklist](https://github.com/vadim-koenen/marketo-audit-checklist) — surfaces ABM and routing problems during an audit.
- [scoring-model-design-patterns](https://github.com/vadim-koenen/scoring-model-design-patterns) — keeps account-level intent from corrupting your person-level scoring.

Field notes on ABM operations:
[vadimkoenen.com/6sense-marketo-integration](https://vadimkoenen.com/6sense-marketo-integration/)

## License

MIT. Fork it, adapt the matrices to your motion, PR back routing rules that have survived two quarters in a real instance.

## About

Maintained by **Vadim Koenen** — marketing automation, RevOps, and GTM systems consultant.

- Website: https://vadimkoenen.com
- LinkedIn: https://www.linkedin.com/in/vadim-koenen-mba/
- Field notes & case studies: https://vadimkoenen.com/case-studies/6sense-marketo-mitel/
