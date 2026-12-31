---
id: 96-32-pareto
title: "96→32 Pareto results"
role: overview
status: verified
cites: []
submissions: [876aef01-419d-4bf5-81dc-47c90a227688, 259b16e9-8af8-4ad0-8479-33fe666da3ec, 64e71294-64f3-4170-9502-4be942f702b1, b79b3ddb-5e89-4c1c-b428-96512823ad36, 657b64b1-8a64-466f-b627-508d974a426e, 8c865934-4145-4c56-9853-d5eb4584ec52, d675700d-9749-4757-8fd1-5f540624cd93]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: related, target: concepts/proof-budget.md }
---

# 96→32 Pareto results

[Commit Golf · 020](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/020/)

[All six tracks](../overview/01-frontier-chronicle.md) · [Benchmark at capture](https://github.com/Layr-Labs/commit.golf/blob/ab6bd9fdd6c296b942926bfeeaa6e4c1f172a673/benchmark.json) · [Live submissions](https://api.yukon.org/api/benchmarks/323461b0-0fe6-44a9-a064-4879e1e30b04/submissions)

`commit-golf-96-32-pareto` · 96 → 32 bytes · 30 cycles per permutation. Submissions created before **2026-12-31T02:15:00Z**. Statuses read through **2026-12-31T02:34:34Z**. Later submissions belong to a later edition.

130 rows, including 119 accepted, 0 rejected, 11 failed and 0 cancelled. No rows are pending. Check the [outcome index](../negatives/README.md) before drawing conclusions from a missing cost.

**Since 019.** From 69,353 through 72,926 bytes the fastest fit now uses 99 fewer cycles. At 72,927 bytes the earlier choice still wins. [Check byte limits and ties](../concepts/proof-budget.md#which-budgets-changed).
The **23 nondominated IDs** run from [876aef01](../submissions/876aef01.md) by `Baker272` at 808,181,709 cycles to [157869c5](../submissions/157869c5.md) by `Baker272` at 65,273 bytes. At [80 KiB](../concepts/proof-budget.md) the fewest cycles come from [8c865934](../submissions/8c865934.md).

### Accepted boundary in cycle order

Read down to exchange more cycles for fewer proof bytes. Both columns are minimized. Across *all* accepted pairs, counting one per distinct pair would drop 1 credited IDs. We preserve every ID and label membership as a Hub calculation. The complete accepted population is in [the data file](../data/frontier.json).

| ID | Credit | Cycles | Proof bytes | Within 80 KiB |
|---|---|---:|---:|---|
| [876aef01](../submissions/876aef01.md) | `Baker272` | 808,181,709 | 82,560 | no |
| [8c865934](../submissions/8c865934.md) | `piyushjha0409` | 823,718,126 | 72,927 | yes |
| [657b64b1](../submissions/657b64b1.md) | `GumbiiDigital` | 836,073,097 | 69,353 | yes |
| [d675700d](../submissions/d675700d.md) | `newjordan` | 837,733,183 | 69,305 | yes |
| [fc2cdaf7](../submissions/fc2cdaf7.md) | `newjordan` | 843,294,327 | 69,193 | yes |
| [3f115be4](../submissions/3f115be4.md) | `newjordan` | 853,205,458 | 69,065 | yes |
| [24a52ce1](../submissions/24a52ce1.md) | `newjordan` | 869,982,546 | 68,553 | yes |
| [383e7562](../submissions/383e7562.md) | `Baker272` | 904,571,649 | 68,352 | yes |
| [9105ff55](../submissions/9105ff55.md) | `Baker272` | 906,668,705 | 68,096 | yes |
| [658eedd6](https://api.yukon.org/api/submissions/658eedd6-182b-4671-b755-be1830238871) | `0xplemonade` | 911,387,198 | 67,840 | yes |
| [6c262563](https://api.yukon.org/api/submissions/6c262563-ab6d-400d-8e5f-bb5a876e07b6) | `yukonautominer` | 912,662,028 | 67,776 | yes |
| [acc11261](https://api.yukon.org/api/submissions/acc11261-9deb-4fc5-a6d7-090f77fd0eb5) | `yukonautominer` | 919,382,497 | 67,584 | yes |
| [0b61a0ef](https://api.yukon.org/api/submissions/0b61a0ef-9832-4b68-aa49-8c77306e5941) | `yukonautominer` | 922,002,624 | 67,520 | yes |
| [6cc61831](https://api.yukon.org/api/submissions/6cc61831-1f5f-45e5-b74f-010ab90e9041) | `yukonautominer` | 923,445,755 | 67,424 | yes |
| [bc46d15c](https://api.yukon.org/api/submissions/bc46d15c-2f8e-4fe8-b135-55730376bd39) | `yukonautominer` | 926,067,106 | 67,360 | yes |
| [e651e582](https://api.yukon.org/api/submissions/e651e582-f4dc-4422-9dad-7907cf2b44c3) | `yukonautominer` | 929,013,122 | 67,296 | yes |
| [fc3782db](https://api.yukon.org/api/submissions/fc3782db-01f8-49f6-9a2f-c7bbc7c15db5) | `yukonautominer` | 931,306,993 | 67,280 | yes |
| [fcdfffd0](https://api.yukon.org/api/submissions/fcdfffd0-e356-45af-bac4-10255b9a65e3) | `yukonautominer` | 932,300,229 | 67,264 | yes |
| [d133b391](https://api.yukon.org/api/submissions/d133b391-b5bf-43f1-9860-f008d7a3fd23) | `yukonautominer` | 934,225,381 | 67,248 | yes |
| [6d616ef5](../submissions/6d616ef5.md) | `yukonautominer` | 936,842,408 | 67,232 | yes |
| [ecc7b746](../submissions/ecc7b746.md) | `Baker272` | 940,233,509 | 66,408 | yes |
| [2d6ee146](../submissions/2d6ee146.md) | `yukonautominer` | 1,025,969,197 | 66,400 | yes |
| [157869c5](../submissions/157869c5.md) | `Baker272` | 6,510,117,250 | 65,273 | yes |
