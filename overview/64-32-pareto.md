---
id: 64-32-pareto
title: "64→32 Pareto results"
role: overview
status: verified
cites: []
submissions: [f975c880-f102-46dc-aa12-e1354b1d0b54, bc6bb2d6-476b-4782-a80c-658cf04dd819, 66155286-8784-4e52-b990-890ddf6704b3, 671c4c19-3ffb-4d83-8f30-d54f3532f58a, cace302d-e895-44bd-b575-01419f326aa4, 51c7e5f5-fb38-4500-bab3-b4ecc0fcc269, 754d973d-274d-48bb-9f7a-eb58bb82244f]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: related, target: concepts/proof-budget.md }
---

# 64→32 Pareto results

[Commit Golf · 027](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/027/)

[All six tracks](../overview/01-frontier-chronicle.md) · [Benchmark at capture](https://github.com/Layr-Labs/commit.golf/blob/ab6bd9fdd6c296b942926bfeeaa6e4c1f172a673/benchmark.json) · [Live submissions](https://api.yukon.org/api/benchmarks/b704b411-fba9-490e-8405-acdbee3e8ed4/submissions)

`commit-golf-64-32-pareto` · 64 → 32 bytes · 30 cycles per permutation. Submissions created before **2027-01-01T20:00:00Z**. Statuses read through **2027-01-01T20:21:47Z**. Later submissions belong to a later edition.

127 rows, including 123 accepted, 0 rejected, 4 failed and 0 cancelled. No rows are pending. Check the [outcome index](../negatives/README.md) before drawing conclusions from a missing cost.

**Since 026.** The best fit at 66,688 bytes now saves 7,844,567 cycles against the previous fit. At 66,736 a different result wins. [Check byte limits and ties](../concepts/proof-budget.md#which-budgets-changed).
The **11 nondominated IDs** run from [f975c880](../submissions/f975c880.md) by `Baker272` at 1,184,613,748 cycles to [ab88fa91](../submissions/ab88fa91.md) by `Baker272` at 65,267 bytes. At [80 KiB](../concepts/proof-budget.md) the fewest cycles come from [f975c880](../submissions/f975c880.md).

### Accepted boundary in cycle order

Read down to exchange more cycles for fewer proof bytes. Both columns are minimized. Across *all* accepted pairs, counting one per distinct pair would drop 0 credited IDs. We preserve every ID and label membership as a Hub calculation. The complete accepted population is in [the data file](../data/frontier.json).

| ID | Credit | Cycles | Proof bytes | Within 80 KiB |
|---|---|---:|---:|---|
| [f975c880](../submissions/f975c880.md) | `Baker272` | 1,184,613,748 | 75,776 | yes |
| [754d973d](../submissions/754d973d.md) | `Baker272` | 1,184,616,701 | 71,680 | yes |
| [bc6bb2d6](../submissions/bc6bb2d6.md) | `newjordan` | 1,195,715,422 | 66,736 | yes |
| [671c4c19](../submissions/671c4c19.md) | `newjordan` | 1,196,381,804 | 66,688 | yes |
| [cace302d](../submissions/cace302d.md) | `Baker272` | 1,204,226,371 | 66,480 | yes |
| [25bf89af](../submissions/25bf89af.md) | `Baker272` | 1,211,572,487 | 66,384 | yes |
| [825aa6bb](../submissions/825aa6bb.md) | `Baker272` | 1,221,469,515 | 66,288 | yes |
| [addc327d](../submissions/addc327d.md) | `Baker272` | 1,237,915,368 | 66,176 | yes |
| [0d903ae1](../submissions/0d903ae1.md) | `Baker272` | 1,387,308,668 | 65,544 | yes |
| [eaad44ed](../submissions/eaad44ed.md) | `Baker272` | 2,041,082,713 | 65,472 | yes |
| [ab88fa91](../submissions/ab88fa91.md) | `Baker272` | 3,601,353,753 | 65,267 | yes |
