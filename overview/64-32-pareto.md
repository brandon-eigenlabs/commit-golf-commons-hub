---
id: 64-32-pareto
title: "64→32 Pareto results"
role: overview
status: verified
cites: []
submissions: [f975c880-f102-46dc-aa12-e1354b1d0b54, 86885787-f808-48d8-82d7-011e21a6c2a1, 8915e1fe-0826-447c-886b-9787109a8d8a, a11a3771-d080-4db9-8834-3034b8dc046d, f86a6fd4-ccf3-4ff7-b8ad-8a3236fbba7e, 754d973d-274d-48bb-9f7a-eb58bb82244f, cace302d-e895-44bd-b575-01419f326aa4]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: related, target: concepts/proof-budget.md }
---

# 64→32 Pareto results

[Commit Golf · 017](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/017/)

[All six tracks](../overview/01-frontier-chronicle.md) · [Benchmark at capture](https://github.com/Layr-Labs/commit.golf/blob/ab6bd9fdd6c296b942926bfeeaa6e4c1f172a673/benchmark.json) · [Live submissions](https://api.yukon.org/api/benchmarks/b704b411-fba9-490e-8405-acdbee3e8ed4/submissions)

`commit-golf-64-32-pareto` · 64 → 32 bytes · 30 cycles per permutation. Submissions created before **2026-12-30T01:56:40Z**. Statuses read through **2026-12-30T02:26:18Z**. Later submissions belong to a later edition.

101 rows, including 99 accepted, 0 rejected, 2 failed and 0 cancelled. No rows are pending. Check the [outcome index](../negatives/README.md) before drawing conclusions from a missing cost.

**Since 016.** From 66,736 through 71,679 bytes the new minimum saves 509 cycles. At 71,680, the choice in 016 still wins. [Check byte limits and ties](../concepts/proof-budget.md#which-budgets-changed).
The **10 nondominated IDs** run from [f975c880](../submissions/f975c880.md) by `Baker272` at 1,184,613,748 cycles to [ab88fa91](../submissions/ab88fa91.md) by `Baker272` at 65,267 bytes. At [80 KiB](../concepts/proof-budget.md) the fewest cycles come from [f975c880](../submissions/f975c880.md).

### Accepted boundary in cycle order

Read down to exchange more cycles for fewer proof bytes. Both columns are minimized. Across *all* accepted pairs, counting one per distinct pair would drop 0 credited IDs. We preserve every ID and label membership as a Hub calculation. The complete accepted population is in [the data file](../data/frontier.json).

| ID | Credit | Cycles | Proof bytes | Within 80 KiB |
|---|---|---:|---:|---|
| [f975c880](../submissions/f975c880.md) | `Baker272` | 1,184,613,748 | 75,776 | yes |
| [754d973d](../submissions/754d973d.md) | `Baker272` | 1,184,616,701 | 71,680 | yes |
| [a11a3771](../submissions/a11a3771.md) | `GumbiiDigital` | 1,195,727,824 | 66,736 | yes |
| [cace302d](../submissions/cace302d.md) | `Baker272` | 1,204,226,371 | 66,480 | yes |
| [25bf89af](../submissions/25bf89af.md) | `Baker272` | 1,211,572,487 | 66,384 | yes |
| [825aa6bb](../submissions/825aa6bb.md) | `Baker272` | 1,221,469,515 | 66,288 | yes |
| [addc327d](../submissions/addc327d.md) | `Baker272` | 1,237,915,368 | 66,176 | yes |
| [0d903ae1](../submissions/0d903ae1.md) | `Baker272` | 1,387,308,668 | 65,544 | yes |
| [eaad44ed](../submissions/eaad44ed.md) | `Baker272` | 2,041,082,713 | 65,472 | yes |
| [ab88fa91](../submissions/ab88fa91.md) | `Baker272` | 3,601,353,753 | 65,267 | yes |
