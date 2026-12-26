---
id: 64-32-pareto
title: "64→32 Pareto results"
role: overview
status: verified
cites: []
submissions: [cf889e24-2279-4bc8-9744-ae52b37f49f5, 5d48bd82-d867-4219-907b-75817c355528, 1f35a173-e493-4b7e-8959-87dc00270080, a43cf634-ae4e-46e2-b79e-9f4f0b10571b, aaf413a0-9486-4f7d-a6c2-89fda1830423, fe0f40bb-85aa-42c4-8f63-c9ac78b48308]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: related, target: concepts/proof-budget.md }
---

# 64→32 Pareto results

[Commit Golf · 007](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/007/)

[All six tracks](../overview/01-frontier-chronicle.md) · [Benchmark at capture](https://github.com/Layr-Labs/commit.golf/blob/ab6bd9fdd6c296b942926bfeeaa6e4c1f172a673/benchmark.json) · [Live submissions](https://api.yukon.org/api/benchmarks/b704b411-fba9-490e-8405-acdbee3e8ed4/submissions)

`commit-golf-64-32-pareto` · 64 → 32 bytes · 30 cycles per permutation. Submissions created before **2026-12-26T20:00:00Z**. Statuses read through **2026-12-26T20:20:58Z**. Later submissions belong to a later edition.

77 rows, including 76 accepted, 0 rejected, 1 failed and 0 cancelled. No rows are pending. Check the [outcome index](../negatives/README.md) before drawing conclusions from a missing cost.

**Change since 006.** Three ranges changed. At 71,680 bytes a new intermediate choice displaces the 66,736-byte fit. At 75,776 the earlier result still wins. [See the exact budget ranges](../concepts/proof-budget.md#which-budgets-changed).
The **9 nondominated IDs** run from [cf889e24](../submissions/cf889e24.md) by `Baker272` at 1,184,658,798 cycles to [1f35a173](../submissions/1f35a173.md) by `Baker272` at 65,273 bytes. At [80 KiB](../concepts/proof-budget.md) the fewest cycles come from [cf889e24](../submissions/cf889e24.md).

### Accepted boundary in cycle order

Read down to exchange more cycles for fewer proof bytes. Both columns are minimized. Across *all* accepted pairs, counting one per distinct pair would drop 0 credited IDs. We preserve every ID and label membership as a Hub calculation. The complete accepted population is in [the data file](../data/frontier.json).

| ID | Credit | Cycles | Proof bytes | Within 80 KiB |
|---|---|---:|---:|---|
| [cf889e24](../submissions/cf889e24.md) | `Baker272` | 1,184,658,798 | 75,776 | yes |
| [fe0f40bb](../submissions/fe0f40bb.md) | `Baker272` | 1,184,661,751 | 71,680 | yes |
| [aaf413a0](../submissions/aaf413a0.md) | `newjordan` | 1,195,831,219 | 66,736 | yes |
| [725b67d6](../submissions/725b67d6.md) | `Baker272` | 1,213,012,053 | 66,624 | yes |
| [dd7420b9](../submissions/dd7420b9.md) | `Baker272` | 1,213,786,584 | 66,560 | yes |
| [bed51ca1](../submissions/bed51ca1.md) | `Baker272` | 1,237,918,568 | 66,176 | yes |
| [0d903ae1](../submissions/0d903ae1.md) | `Baker272` | 1,387,308,668 | 65,544 | yes |
| [eaad44ed](../submissions/eaad44ed.md) | `Baker272` | 2,041,082,713 | 65,472 | yes |
| [1f35a173](../submissions/1f35a173.md) | `Baker272` | 3,601,371,760 | 65,273 | yes |
