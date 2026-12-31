---
id: 64-32-pareto
title: "64→32 Pareto results"
role: overview
status: verified
cites: []
submissions: [f975c880-f102-46dc-aa12-e1354b1d0b54, 66f1706d-cd22-4378-9c9c-cef5a1fcc8c9, 45d50668-d7be-42c9-bf8b-3b0c54802430, b6069c09-e5b7-405c-9f30-0150f55ca768, 945c5541-88af-453c-8f5d-925b003ad85c, cace302d-e895-44bd-b575-01419f326aa4, 754d973d-274d-48bb-9f7a-eb58bb82244f]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: related, target: concepts/proof-budget.md }
---

# 64→32 Pareto results

[Commit Golf · 020](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/020/)

[All six tracks](../overview/01-frontier-chronicle.md) · [Benchmark at capture](https://github.com/Layr-Labs/commit.golf/blob/ab6bd9fdd6c296b942926bfeeaa6e4c1f172a673/benchmark.json) · [Live submissions](https://api.yukon.org/api/benchmarks/b704b411-fba9-490e-8405-acdbee3e8ed4/submissions)

`commit-golf-64-32-pareto` · 64 → 32 bytes · 30 cycles per permutation. Submissions created before **2026-12-31T02:15:00Z**. Statuses read through **2026-12-31T02:34:34Z**. Later submissions belong to a later edition.

105 rows, including 103 accepted, 0 rejected, 2 failed and 0 cancelled. No rows are pending. Check the [outcome index](../negatives/README.md) before drawing conclusions from a missing cost.

**Since 019.** At limits from 66,736 through 71,679 bytes the new fastest fit costs 1,241 fewer cycles. At 66,735 bytes it still does not fit. [Check byte limits and ties](../concepts/proof-budget.md#which-budgets-changed).
The **10 nondominated IDs** run from [f975c880](../submissions/f975c880.md) by `Baker272` at 1,184,613,748 cycles to [ab88fa91](../submissions/ab88fa91.md) by `Baker272` at 65,267 bytes. At [80 KiB](../concepts/proof-budget.md) the fewest cycles come from [f975c880](../submissions/f975c880.md).

### Accepted boundary in cycle order

Read down to exchange more cycles for fewer proof bytes. Both columns are minimized. Across *all* accepted pairs, counting one per distinct pair would drop 0 credited IDs. We preserve every ID and label membership as a Hub calculation. The complete accepted population is in [the data file](../data/frontier.json).

| ID | Credit | Cycles | Proof bytes | Within 80 KiB |
|---|---|---:|---:|---|
| [f975c880](../submissions/f975c880.md) | `Baker272` | 1,184,613,748 | 75,776 | yes |
| [754d973d](../submissions/754d973d.md) | `Baker272` | 1,184,616,701 | 71,680 | yes |
| [945c5541](../submissions/945c5541.md) | `GumbiiDigital` | 1,195,726,071 | 66,736 | yes |
| [cace302d](../submissions/cace302d.md) | `Baker272` | 1,204,226,371 | 66,480 | yes |
| [25bf89af](../submissions/25bf89af.md) | `Baker272` | 1,211,572,487 | 66,384 | yes |
| [825aa6bb](../submissions/825aa6bb.md) | `Baker272` | 1,221,469,515 | 66,288 | yes |
| [addc327d](../submissions/addc327d.md) | `Baker272` | 1,237,915,368 | 66,176 | yes |
| [0d903ae1](../submissions/0d903ae1.md) | `Baker272` | 1,387,308,668 | 65,544 | yes |
| [eaad44ed](../submissions/eaad44ed.md) | `Baker272` | 2,041,082,713 | 65,472 | yes |
| [ab88fa91](../submissions/ab88fa91.md) | `Baker272` | 3,601,353,753 | 65,267 | yes |
