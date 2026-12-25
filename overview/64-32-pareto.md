---
id: 64-32-pareto
title: "64→32 Pareto results"
role: overview
status: verified
cites: []
submissions: [cf889e24-2279-4bc8-9744-ae52b37f49f5, f2dc142f-0307-48a6-90ad-218790efd1d0, 86566658-c4a7-4b2f-b384-20070c0b5d46, efaba658-f5e1-4dcd-9485-eb97f3062fa5, eaad44ed-50ba-4efb-ab08-ec28db7093a7, 97fc9f3f-2041-42b7-afcc-b6b102ed566f]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: related, target: concepts/proof-budget.md }
---

# 64→32 Pareto results

[Commit Golf · 002](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/002/)

[All six tracks](../overview/01-frontier-chronicle.md) · [Benchmark at capture](https://github.com/Layr-Labs/commit.golf/blob/ab6bd9fdd6c296b942926bfeeaa6e4c1f172a673/benchmark.json) · [Live submissions](https://api.yukon.org/api/benchmarks/b704b411-fba9-490e-8405-acdbee3e8ed4/submissions)

`commit-golf-64-32-pareto` · 64 → 32 bytes · 30 cycles per permutation. Submissions created before **2026-12-25T17:00:00Z**. Statuses read through **2026-12-25T17:12:21Z**. Later submissions belong to a later edition.

68 rows, including 67 accepted, 0 rejected, 1 failed and 0 cancelled. No rows are pending. Check the [outcome index](../negatives/README.md) before drawing conclusions from a missing cost.

**Change from 001.** [Three choices changed](../concepts/proof-budget.md#which-budgets-changed). At limits of 65,273 to 65,471 bytes, Baker272’s 86566658 replaces sean-regents’ f2dc142f. At 65,472 to 65,543 bytes, Baker272’s eaad44ed replaces 0xplemonade’s efaba658. At 75,776 bytes or above, Baker272’s cf889e24 beats sean-regents’ 97fc9f3f. All three earlier records remain accepted.

The **7 nondominated IDs** run from [cf889e24](../submissions/cf889e24.md) by `Baker272` at 1,184,658,798 cycles to [86566658](../submissions/86566658.md) by `Baker272` at 65,273 bytes. At [80 KiB](../concepts/proof-budget.md) the fewest cycles come from [cf889e24](../submissions/cf889e24.md).

### Accepted boundary in cycle order

Read down to exchange more cycles for fewer proof bytes. Both columns are minimized. Across *all* accepted pairs, counting one per distinct pair would drop 0 credited IDs. We preserve every ID and label membership as a Hub calculation. The complete accepted population is in [the data file](../data/frontier.json).

| ID | Credit | Cycles | Proof bytes | Within 80 KiB |
|---|---|---:|---:|---|
| [cf889e24](../submissions/cf889e24.md) | `Baker272` | 1,184,658,798 | 75,776 | yes |
| [97fc9f3f](../submissions/97fc9f3f.md) | `sean-regents` | 1,196,096,831 | 66,736 | yes |
| [725b67d6](https://api.yukon.org/api/submissions/725b67d6-b880-48ab-94a5-ab69ef9b45a4) | `Baker272` | 1,213,012,053 | 66,624 | yes |
| [dd7420b9](https://api.yukon.org/api/submissions/dd7420b9-ce4b-4934-9bde-b5354da5ee81) | `Baker272` | 1,213,786,584 | 66,560 | yes |
| [3ce6328a](https://api.yukon.org/api/submissions/3ce6328a-4c24-4d34-b859-885ddf5a3a6a) | `0xplemonade` | 1,489,729,152 | 65,544 | yes |
| [eaad44ed](../submissions/eaad44ed.md) | `Baker272` | 2,041,082,713 | 65,472 | yes |
| [86566658](../submissions/86566658.md) | `Baker272` | 4,614,492,773 | 65,273 | yes |
