---
id: pareto
title: "Base Pareto results"
role: overview
status: verified
cites: []
submissions: [6484af4b-e228-4644-aa7f-08fc70e648c2, 2ea797fe-58df-4074-aeb7-db9b24de5702, 808e69eb-41bc-4dc5-8645-33c41e3a2a2d, c7f8991d-e4d9-4ae9-a025-afc5c6476809, 0bd01f9a-e0c4-4c37-b37d-7f3512f9d865, 3dcb2e50-7873-4a72-964a-505cbf7d1ea2, 636a99d5-fea2-43bd-aba8-be04f96ffd1e, 980a684d-4747-4ead-84ce-6d9b5e00cc92, 02ef31db-fd1c-43bd-aa90-4e372ecc1134, 538580d0-2640-49c6-a771-866357a23312, 86f3faa5-83a5-4c2d-a863-1de466a23f6c, 9e9704ee-8bb8-4344-b0ca-6dfe1be5c382, c11398f2-7943-46ae-b57d-76b98c0983f9, da46883c-9e0c-474e-b44b-8adbb8abf657]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: related, target: concepts/proof-budget.md }
---

# Base Pareto results

[Commit Golf · 012](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/012/)

[All six tracks](../overview/01-frontier-chronicle.md) · [Benchmark at capture](https://github.com/Layr-Labs/commit.golf/blob/0585bfb7ab74cad0be5d213dcdb20b433dffebb2/benchmark.json) · [Live submissions](https://api.yukon.org/api/benchmarks/64c0960b-a466-4bde-99d1-d084728fb2da/submissions)

`pareto` · 64 → 32 bytes · 8 cycles per permutation. Submissions created before **2026-12-28T21:05:19Z**. Statuses read through **2026-12-28T21:11:34Z**. Later submissions belong to a later edition.

472 rows, including 445 accepted, 0 rejected, 23 failed and 4 cancelled. No rows are pending. Check the [outcome index](../negatives/README.md) before drawing conclusions from a missing cost.

**Since 011.** The smallest proof now fits at 65,207 bytes. This changes both sides of the former 65,273-byte tie. [Check byte limits and ties](../concepts/proof-budget.md#which-budgets-changed).
The **34 nondominated IDs** run from [6484af4b](../submissions/6484af4b.md) by `Baker272` at 464,736,907 cycles to [c7f8991d](../submissions/c7f8991d.md) by `lucasan123` at 65,207 bytes. At [80 KiB](../concepts/proof-budget.md) the fewest cycles come from [c11398f2](../submissions/c11398f2.md).

### Accepted boundary in cycle order

Read down to exchange more cycles for fewer proof bytes. Both columns are minimized. Across *all* accepted pairs, counting one per distinct pair would drop 6 credited IDs. We preserve every ID and label membership as a Hub calculation. The complete accepted population is in [the data file](../data/frontier.json).

| ID | Credit | Cycles | Proof bytes | Within 80 KiB |
|---|---|---:|---:|---|
| [6484af4b](../submissions/6484af4b.md) | `Baker272` | 464,736,907 | 152,288 | no |
| [d6adfabf](https://api.yukon.org/api/submissions/d6adfabf-f3bb-4c09-8eb2-1c13cb6f5b21) | `yukonautominer` | 469,782,286 | 89,216 | no |
| [c11398f2](../submissions/c11398f2.md) | `yukonautominer` | 492,436,919 | 81,408 | yes |
| [26f4e5a0](../submissions/26f4e5a0.md) | `yukonautominer` | 498,462,471 | 76,800 | yes |
| [86f3faa5](../submissions/86f3faa5.md) | `newjordan` | 503,034,869 | 72,159 | yes |
| [538580d0](../submissions/538580d0.md) | `newjordan` | 505,151,677 | 71,903 | yes |
| [2ea797fe](../submissions/2ea797fe.md) | `Baker272` | 598,074,524 | 71,424 | yes |
| [02ef31db](../submissions/02ef31db.md) | `yukonautominer` | 598,089,928 | 70,400 | yes |
| [808e69eb](../submissions/808e69eb.md) | `Baker272` | 598,123,330 | 69,888 | yes |
| [61ec1432](https://api.yukon.org/api/submissions/61ec1432-f75e-49a4-9e85-bbd9a2142ffc) | `yukonautominer` | 598,158,480 | 69,632 | yes |
| [1dfbd9cb](https://api.yukon.org/api/submissions/1dfbd9cb-a3d6-4840-b0c3-134f9de7c438) | `yukonautominer` | 598,355,164 | 69,120 | yes |
| [5f2a5f55](https://api.yukon.org/api/submissions/5f2a5f55-984f-404f-8b9a-3f5bef347c25) | `yukonautominer` | 598,552,881 | 68,864 | yes |
| [02ee8d20](https://api.yukon.org/api/submissions/02ee8d20-bfa6-4fa4-80dc-d18d85b8af35) | `yukonautominer` | 598,811,017 | 68,608 | yes |
| [a65c2b61](https://api.yukon.org/api/submissions/a65c2b61-b57a-4068-b5eb-607b69a56806) | `yukonautominer` | 599,339,273 | 68,352 | yes |
| [780c2b52](https://api.yukon.org/api/submissions/780c2b52-2045-4774-9fd0-00c0a051fa85) | `yukonautominer` | 600,382,797 | 68,096 | yes |
| [600b89ec](https://api.yukon.org/api/submissions/600b89ec-7eca-48a3-8f7e-909b65dd5efa) | `yukonautominer` | 602,485,281 | 67,840 | yes |
| [f085c165](https://api.yukon.org/api/submissions/f085c165-661c-4285-b24f-5865b4658dc8) | `yukonautominer` | 606,678,969 | 67,584 | yes |
| [73031190](https://api.yukon.org/api/submissions/73031190-b2a4-4ec1-97f8-7d76e82c8593) | `yukonautominer` | 614,998,130 | 67,360 | yes |
| [35ba56a2](https://api.yukon.org/api/submissions/35ba56a2-aceb-4367-8bea-acd1d1a48860) | `yukonautominer` | 615,067,830 | 67,328 | yes |
| [17870ce8](https://api.yukon.org/api/submissions/17870ce8-c86c-4f78-b92b-b9ddb60ae2c9) | `yukonautominer` | 615,192,286 | 67,296 | yes |
| [a5b7f1f5](https://api.yukon.org/api/submissions/a5b7f1f5-3dfa-457f-8bf3-c2f25fe90873) | `yukonautominer` | 615,463,138 | 67,264 | yes |
| [151485c2](https://api.yukon.org/api/submissions/151485c2-dbb2-4540-8950-04dcf127f9db) | `yukonautominer` | 615,990,170 | 67,232 | yes |
| [44ddbde0](https://api.yukon.org/api/submissions/44ddbde0-4569-4813-a4da-c18f5a928ac2) | `yukonautominer` | 617,039,638 | 67,200 | yes |
| [23854e2c](https://api.yukon.org/api/submissions/23854e2c-b575-40d2-8db7-b8b88f048503) | `yukonautominer` | 619,134,490 | 67,168 | yes |
| [9a06a472](https://api.yukon.org/api/submissions/9a06a472-74f3-47fc-8fcf-9a825b910394) | `yukonautominer` | 623,332,986 | 67,136 | yes |
| [23369224](https://api.yukon.org/api/submissions/23369224-4d81-4adb-83bd-95a09500ec0c) | `yukonautominer` | 631,722,768 | 67,104 | yes |
| [e4e54202](https://api.yukon.org/api/submissions/e4e54202-05b6-4a66-a1a0-df1dd66ffa49) | `yukonautominer` | 633,949,384 | 67,072 | yes |
| [8ce018dc](https://api.yukon.org/api/submissions/8ce018dc-6f05-4df5-97b2-ff9a1f6e7cff) | `yukonautominer` | 636,049,756 | 67,040 | yes |
| [88c9191c](https://api.yukon.org/api/submissions/88c9191c-ff39-44d4-b957-01e26cf93701) | `yukonautominer` | 640,242,684 | 67,008 | yes |
| [c7c66e69](https://api.yukon.org/api/submissions/c7c66e69-f32f-4522-971d-edd1d45f0ad6) | `yukonautominer` | 648,640,150 | 66,976 | yes |
| [a20f5e85](https://api.yukon.org/api/submissions/a20f5e85-f903-4f0d-bf34-6358c1cb03a9) | `yukonautominer` | 665,407,945 | 66,944 | yes |
| [098f2d4e](../submissions/098f2d4e.md) | `yukonautominer` | 720,447,443 | 65,544 | yes |
| [da46883c](../submissions/da46883c.md) | `Baker272` | 1,269,329,753 | 65,472 | yes |
| [c7f8991d](../submissions/c7f8991d.md) | `lucasan123` | 3,557,402,847 | 65,207 | yes |
