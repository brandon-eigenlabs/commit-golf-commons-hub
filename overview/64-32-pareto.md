---
id: 64-32-pareto
title: "64→32 Pareto results"
role: overview
status: verified
cites: []
submissions: [cf889e24-2279-4bc8-9744-ae52b37f49f5, 725b67d6-b880-48ab-94a5-ab69ef9b45a4, 97fc9f3f-2041-42b7-afcc-b6b102ed566f, a43cf634-ae4e-46e2-b79e-9f4f0b10571b, 5d48bd82-d867-4219-907b-75817c355528, 06d4ac36-9317-46e0-8477-48588cac9b31, eaad44ed-50ba-4efb-ab08-ec28db7093a7]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: related, target: concepts/proof-budget.md }
---

# 64→32 Pareto results

[Commit Golf · 004](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/004/)

[All six tracks](../overview/01-frontier-chronicle.md) · [Benchmark at capture](https://github.com/Layr-Labs/commit.golf/blob/ab6bd9fdd6c296b942926bfeeaa6e4c1f172a673/benchmark.json) · [Live submissions](https://api.yukon.org/api/benchmarks/b704b411-fba9-490e-8405-acdbee3e8ed4/submissions)

`commit-golf-64-32-pareto` · 64 → 32 bytes · 30 cycles per permutation. Submissions created before **2026-12-26T02:42:00Z**. Statuses read through **2026-12-26T02:56:16Z**. Later submissions belong to a later edition.

72 rows, including 71 accepted, 0 rejected, 1 failed and 0 cancelled. No rows are pending. Check the [outcome index](../negatives/README.md) before drawing conclusions from a missing cost.

**Smallest proof.** Baker272’s [5d48bd82](../submissions/5d48bd82.md) replaces the same solver’s 06d4ac36 over 65,273–65,471 bytes. It saves 56,623,102 cycles at the same proof size.

**Change from 003.** The number of nondominated IDs held, but newjordan’s [a43cf634](../submissions/a43cf634.md) replaced `sean-regents`’s [97fc9f3f](../submissions/97fc9f3f.md) at 66,736–75,775 bytes. [Test the limits](../concepts/proof-budget.md#which-budgets-changed).

The **8 nondominated IDs** run from [cf889e24](../submissions/cf889e24.md) by `Baker272` at 1,184,658,798 cycles to [5d48bd82](../submissions/5d48bd82.md) by `Baker272` at 65,273 bytes. At [80 KiB](../concepts/proof-budget.md) the fewest cycles come from [cf889e24](../submissions/cf889e24.md).

### Accepted boundary in cycle order

Read down to exchange more cycles for fewer proof bytes. Both columns are minimized. Across *all* accepted pairs, counting one per distinct pair would drop 0 credited IDs. We preserve every ID and label membership as a Hub calculation. The complete accepted population is in [the data file](../data/frontier.json).

| ID | Credit | Cycles | Proof bytes | Within 80 KiB |
|---|---|---:|---:|---|
| [cf889e24](../submissions/cf889e24.md) | `Baker272` | 1,184,658,798 | 75,776 | yes |
| [a43cf634](../submissions/a43cf634.md) | `newjordan` | 1,195,964,735 | 66,736 | yes |
| [725b67d6](../submissions/725b67d6.md) | `Baker272` | 1,213,012,053 | 66,624 | yes |
| [dd7420b9](../submissions/dd7420b9.md) | `Baker272` | 1,213,786,584 | 66,560 | yes |
| [bed51ca1](../submissions/bed51ca1.md) | `Baker272` | 1,237,918,568 | 66,176 | yes |
| [3ce6328a](../submissions/3ce6328a.md) | `0xplemonade` | 1,489,729,152 | 65,544 | yes |
| [eaad44ed](../submissions/eaad44ed.md) | `Baker272` | 2,041,082,713 | 65,472 | yes |
| [5d48bd82](../submissions/5d48bd82.md) | `Baker272` | 4,121,662,057 | 65,273 | yes |
