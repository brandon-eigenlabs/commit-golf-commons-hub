---
id: 96-32-pareto
title: "96→32 Pareto results"
role: overview
status: verified
cites: []
submissions: [0b0a23b8-9360-457f-9f7c-de6eceba3383, 605fdbb5-4b52-453c-adbf-3749451ba48c, 5f0b740f-1103-47ff-92e0-22830d284d6c, 1ecd883c-ebb2-4754-99ae-d677c0386284, fc2cdaf7-3ffb-4b8e-8f21-3440d4dbab4e, d675700d-9749-4757-8fd1-5f540624cd93, 6119e1db-79d2-4e1a-aa79-fced852505aa, c6e0dd66-faf9-4e62-8a6a-e821085c914e]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: related, target: concepts/proof-budget.md }
---

# 96→32 Pareto results

[Commit Golf · 008](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/008/)

[All six tracks](../overview/01-frontier-chronicle.md) · [Benchmark at capture](https://github.com/Layr-Labs/commit.golf/blob/ab6bd9fdd6c296b942926bfeeaa6e4c1f172a673/benchmark.json) · [Live submissions](https://api.yukon.org/api/benchmarks/323461b0-0fe6-44a9-a064-4879e1e30b04/submissions)

`commit-golf-96-32-pareto` · 96 → 32 bytes · 30 cycles per permutation. Submissions created before **2026-12-27T02:00:00Z**. Statuses read through **2026-12-27T02:22:14Z**. Later submissions belong to a later edition.

104 rows, including 95 accepted, 0 rejected, 9 failed and 0 cancelled. No rows are pending. Check the [outcome index](../negatives/README.md) before drawing conclusions from a missing cost.

**Change since 007.** The lowest recorded cycle count under a cap changed from 69,065 through 72,926 bytes. [See the exact budget ranges and ties](../concepts/proof-budget.md#which-budgets-changed).
The **42 nondominated IDs** run from [0b0a23b8](../submissions/0b0a23b8.md) by `0xplemonade` at 808,206,530 cycles to [fea7fd8f](../submissions/fea7fd8f.md) by `sean-regents` at 65,273 bytes. At [80 KiB](../concepts/proof-budget.md) the fewest cycles come from [8c865934](../submissions/8c865934.md).

### Accepted boundary in cycle order

Read down to exchange more cycles for fewer proof bytes. Both columns are minimized. Across *all* accepted pairs, counting one per distinct pair would drop 1 credited IDs. We preserve every ID and label membership as a Hub calculation. The complete accepted population is in [the data file](../data/frontier.json).

| ID | Credit | Cycles | Proof bytes | Within 80 KiB |
|---|---|---:|---:|---|
| [0b0a23b8](../submissions/0b0a23b8.md) | `0xplemonade` | 808,206,530 | 82,560 | no |
| [8c865934](../submissions/8c865934.md) | `piyushjha0409` | 823,718,126 | 72,927 | yes |
| [c6e0dd66](../submissions/c6e0dd66.md) | `newjordan` | 836,118,802 | 69,353 | yes |
| [d675700d](../submissions/d675700d.md) | `newjordan` | 837,733,183 | 69,305 | yes |
| [fc2cdaf7](../submissions/fc2cdaf7.md) | `newjordan` | 843,294,327 | 69,193 | yes |
| [5f0b740f](../submissions/5f0b740f.md) | `newjordan` | 853,785,709 | 69,065 | yes |
| [605fdbb5](../submissions/605fdbb5.md) | `yukonautominer` | 903,130,049 | 68,864 | yes |
| [7c4e1ccc](https://api.yukon.org/api/submissions/7c4e1ccc-8b9c-43d4-83d1-4a00aed15312) | `yukonautominer` | 904,047,454 | 68,608 | yes |
| [05a54c2e](https://api.yukon.org/api/submissions/05a54c2e-4b5e-4eb5-ad7c-82407f1ba61c) | `0xplemonade` | 905,095,934 | 68,352 | yes |
| [13418883](https://api.yukon.org/api/submissions/13418883-15d0-4539-a4bc-8f6de7f318b1) | `0xplemonade` | 907,192,990 | 68,096 | yes |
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
| [6d616ef5](https://api.yukon.org/api/submissions/6d616ef5-1f61-42ad-8d68-b3db987eb370) | `yukonautominer` | 936,842,408 | 67,232 | yes |
| [8d91e1d9](https://api.yukon.org/api/submissions/8d91e1d9-300f-459d-b8b4-fe2a9a881891) | `yukonautominer` | 944,560,289 | 67,072 | yes |
| [3b3b9ca2](https://api.yukon.org/api/submissions/3b3b9ca2-1c39-42d2-b098-7fd5ec0d3e69) | `yukonautominer` | 947,180,416 | 67,008 | yes |
| [4d2405f1](https://api.yukon.org/api/submissions/4d2405f1-b27d-40c3-a8bf-bc2da685394e) | `yukonautominer` | 948,623,547 | 66,912 | yes |
| [b0f95550](https://api.yukon.org/api/submissions/b0f95550-ec45-4b05-b21e-0c1f0a03afdf) | `yukonautominer` | 951,244,898 | 66,848 | yes |
| [1562935d](https://api.yukon.org/api/submissions/1562935d-2d88-49a1-b71d-c780a3bdc3ee) | `yukonautominer` | 955,439,020 | 66,816 | yes |
| [04f051a8](https://api.yukon.org/api/submissions/04f051a8-60ed-4be4-9e97-17cbd67ceb85) | `yukonautominer` | 957,037,004 | 66,784 | yes |
| [94b0b8a9](https://api.yukon.org/api/submissions/94b0b8a9-2f14-453c-9357-1fe36b2ddb11) | `yukonautominer` | 959,658,355 | 66,720 | yes |
| [9cbb769e](https://api.yukon.org/api/submissions/9cbb769e-a622-4724-ad64-d771a006f58f) | `yukonautominer` | 962,604,371 | 66,656 | yes |
| [75c3aecd](https://api.yukon.org/api/submissions/75c3aecd-c0a1-4e55-bf0b-ac99b4a906bf) | `yukonautominer` | 963,925,459 | 66,640 | yes |
| [06b39804](https://api.yukon.org/api/submissions/06b39804-52ab-4060-b4ef-bad4a31a1515) | `yukonautominer` | 971,709,783 | 66,592 | yes |
| [cca813e1](https://api.yukon.org/api/submissions/cca813e1-8ca8-4347-939b-8e3382ab258d) | `yukonautominer` | 972,010,908 | 66,576 | yes |
| [6a80c1cb](https://api.yukon.org/api/submissions/6a80c1cb-e63e-4c2e-a373-ae47c6508142) | `yukonautominer` | 979,881,230 | 66,528 | yes |
| [c9fc695f](https://api.yukon.org/api/submissions/c9fc695f-24b5-4280-844a-9df9e6956c0e) | `yukonautominer` | 985,083,134 | 66,512 | yes |
| [b82d0777](https://api.yukon.org/api/submissions/b82d0777-2f88-4dc2-95b7-dc0e4d5e30a8) | `yukonautominer` | 988,269,752 | 66,496 | yes |
| [ca5604bf](https://api.yukon.org/api/submissions/ca5604bf-de9e-4207-af3a-5c492c0486bb) | `yukonautominer` | 992,939,246 | 66,480 | yes |
| [66f42f36](https://api.yukon.org/api/submissions/66f42f36-af19-466a-9b37-da46e2eb71e5) | `yukonautominer` | 997,436,612 | 66,464 | yes |
| [7401adcc](https://api.yukon.org/api/submissions/7401adcc-8c55-4299-a33f-a8fc2bb79b23) | `yukonautominer` | 1,001,327,828 | 66,448 | yes |
| [e93f6b71](https://api.yukon.org/api/submissions/e93f6b71-dd8f-4ae1-9f3c-53968f505fb7) | `yukonautominer` | 1,009,191,571 | 66,432 | yes |
| [dd23421a](https://api.yukon.org/api/submissions/dd23421a-3165-423a-990d-9764c82b2511) | `yukonautominer` | 1,018,105,018 | 66,416 | yes |
| [2d6ee146](https://api.yukon.org/api/submissions/2d6ee146-d76c-4079-9e92-e2e568be5947) | `yukonautominer` | 1,025,969,197 | 66,400 | yes |
| [fea7fd8f](../submissions/fea7fd8f.md) | `sean-regents` | 6,543,671,747 | 65,273 | yes |
