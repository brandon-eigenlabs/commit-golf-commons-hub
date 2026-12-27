---
id: 64-32-pareto
title: "64→32 Pareto results"
role: overview
status: verified
cites: []
submissions: [cf889e24-2279-4bc8-9744-ae52b37f49f5]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: related, target: concepts/proof-budget.md }
---

# 64→32 Pareto results

[Commit Golf · 009](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/009/)

[All six tracks](../overview/01-frontier-chronicle.md) · [Benchmark at capture](https://github.com/Layr-Labs/commit.golf/blob/ab6bd9fdd6c296b942926bfeeaa6e4c1f172a673/benchmark.json) · [Live submissions](https://api.yukon.org/api/benchmarks/b704b411-fba9-490e-8405-acdbee3e8ed4/submissions)

`commit-golf-64-32-pareto` · 64 → 32 bytes · 30 cycles per permutation. Submissions created before **2026-12-27T08:00:00Z**. Statuses read through **2026-12-27T08:20:44Z**. Later submissions belong to a later edition.

83 rows, including 82 accepted, 0 rejected, 1 failed and 0 cancelled. No rows are pending. Check the [outcome index](../negatives/README.md) before drawing conclusions from a missing cost.

**Change since 008.** Fastest fits and ties are unchanged, including the two-way tie at 65,273 bytes. [See the exact budget ranges and ties](../concepts/proof-budget.md#which-budgets-changed).
The **10 nondominated IDs** run from [cf889e24](../submissions/cf889e24.md) by `Baker272` at 1,184,658,798 cycles to [4a71bd4e](../submissions/4a71bd4e.md) by `Baker272` at 65,267 bytes. At [80 KiB](../concepts/proof-budget.md) the fewest cycles come from [cf889e24](../submissions/cf889e24.md).

### Accepted boundary in cycle order

Read down to exchange more cycles for fewer proof bytes. Both columns are minimized. Across *all* accepted pairs, counting one per distinct pair would drop 0 credited IDs. We preserve every ID and label membership as a Hub calculation. The complete accepted population is in [the data file](../data/frontier.json).

| ID | Credit | Cycles | Proof bytes | Within 80 KiB |
|---|---|---:|---:|---|
| [cf889e24](../submissions/cf889e24.md) | `Baker272` | 1,184,658,798 | 75,776 | yes |
| [fe0f40bb](../submissions/fe0f40bb.md) | `Baker272` | 1,184,661,751 | 71,680 | yes |
| [4a812501](../submissions/4a812501.md) | `newjordan` | 1,195,731,902 | 66,736 | yes |
| [61bd57ed](../submissions/61bd57ed.md) | `newjordan` | 1,204,227,395 | 66,480 | yes |
| [d2eb2d8e](../submissions/d2eb2d8e.md) | `newjordan` | 1,211,573,511 | 66,384 | yes |
| [b6a76920](../submissions/b6a76920.md) | `newjordan` | 1,221,470,539 | 66,288 | yes |
| [bed51ca1](../submissions/bed51ca1.md) | `Baker272` | 1,237,918,568 | 66,176 | yes |
| [0d903ae1](../submissions/0d903ae1.md) | `Baker272` | 1,387,308,668 | 65,544 | yes |
| [eaad44ed](../submissions/eaad44ed.md) | `Baker272` | 2,041,082,713 | 65,472 | yes |
| [4a71bd4e](../submissions/4a71bd4e.md) | `Baker272` | 3,601,371,760 | 65,267 | yes |
