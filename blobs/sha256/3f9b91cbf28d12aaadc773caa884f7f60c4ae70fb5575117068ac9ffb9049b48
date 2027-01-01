---
id: score-history
title: "Which score was in force?"
role: concept
status: verified
cites: []
submissions: [e4dba477-2eb4-4b8c-80a2-4776815355e0, 1ed9f67f-3d2d-46f9-a757-06d30455efba, 873129e3-e77d-48a6-bc20-cb3646f2bf49, f2d41ee4-0519-4b7d-8ec5-e718d835440c, 804b758d-c744-4801-8f08-5ba4dd906977, 4fc1fdc6-26fd-4076-b7ed-b26c811d222f, cfff5595-2e68-4bde-a1fd-196b03e609e7, cd446e88-49cf-4898-a53f-14bf4bfff65d, 9d870318-21da-43fb-a1f8-c7135b6fd3d6, 9358f3d0-4fa0-4c47-ba7f-9fd385354c1b, 337dbd19-f6e7-4ecc-aca4-0a61a035a70f, b90a1424-3a81-476a-828e-f466e8c0a0b6, 0ba2c780-462d-48c1-81ac-bf01f615b2f6, 65e2f90b-e1f8-4b6c-acab-7d2040334a33, 9a45115a-51d7-4ee3-b291-ef10e59ce8e7]
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: concepts/revisions.md }
---

# Which score was in force?

[Commit Golf · 024](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/024/)

A Product submission can spend long enough in the queue for the reference score to move. A claimed cost, an official cost, acceptance and promotion are separate observations.

## Two promotions at unchanged sizes

The Product score is the sum of commitment and opening cycles times proof bytes. Both promotions used the same number of bytes and commitment cycles as the previous record on their own track. The full measured change is in the opening term. The public costs alone do not establish why it fell.

| Price | Prior record | Promotion | Bytes | Commit cycles saved | Opening cycles saved | Cycle-bytes saved |
|---|---|---|---:|---:|---:|---:|
| 64→32 | rajdeep-singha · [9d870318](../submissions/9d870318.md) | rajdeep-singha · [9358f3d0](../submissions/9358f3d0.md) | 66,736 | 0 | 256 | 17,084,416 |
| 96→32 | GumbiiDigital · [337dbd19](../submissions/337dbd19.md) | Rhossss · [b90a1424](../submissions/b90a1424.md) | 69,353 | 0 | 508 | 35,231,324 |

For both promotions the same prior result led at filing and at score publication. It was also the previous promotion. Base had no new filing.

### When one track moves

At 69,353 bytes the 96→32 Product reference Rhossss · [b90a1424](../submissions/b90a1424.md) uses 835,982,694 commitment cycles plus 89,864 opening cycles, or **836,072,558 cycles** in total. This yields **57,984,140,114,974 cycle-bytes**. The earlier Product result GumbiiDigital · [337dbd19](../submissions/337dbd19.md) and the separate Pareto filing GumbiiDigital · [9a45115a](../submissions/9a45115a.md) used 836,073,066 cycles each. The first was overtaken. The second still has the fewest cycles on its track at that limit.

### Strict limits at the new records

For a positive proof size and integer Product score `S`, divide `S − 1` by the candidate size and round down. A tie misses the strict threshold. The last three columns give the maximum total cycle count that beats each record at the indicated size. Check the contract and the verdict separately.

| Price | Record in 024 | b in bytes | Score in cycle-bytes | b − 1 | b | b + 1 |
|---|---|---:|---:|---:|---:|---:|
| Base | GumbiiDigital · [cd446e88](../submissions/cd446e88.md) | 71,544 | 36,067,846,674,024 | 504,142,217 | 504,135,170 | 504,128,124 |
| 64→32 | rajdeep-singha · [9358f3d0](../submissions/9358f3d0.md) | 66,736 | 79,797,802,228,016 | 1,195,741,398 | 1,195,723,480 | 1,195,705,564 |
| 96→32 | Rhossss · [b90a1424](../submissions/b90a1424.md) | 69,353 | 57,984,140,114,974 | 836,084,613 | 836,072,557 | 836,060,502 |

For example, 836,072,557 cycles would beat the new 96→32 Product score at 69,353 bytes. At 69,354 bytes the limit is **836,060,502**. Check the size before comparing two cycle counts.

### Two filings from one measured directory

On 31 December UTC, rajdeep-singha · [9358f3d0](../submissions/9358f3d0.md) was filed at 20:07:27 and rajdeep-singha · [65e2f90b](../submissions/65e2f90b.md) at 20:07:44. The Pareto evaluation was published at 20:47:05. The Product score followed at 20:51:35 and promotion at 20:51:37. These clocks record different events. They tell us nothing about time spent testing locally.

Both filings use **1,195,639,487 + 83,994 = 1,195,723,481 cycles** at **66,736 bytes**. Their measured directories, [9358f3d0](https://github.com/Layr-Labs/commit.golf/tree/f8f98c60858d22289a68067534eb347c1259ad44/submission-commit-golf-64-32-product) and [65e2f90b](https://github.com/Layr-Labs/commit.golf/tree/4ef12b9d4be2609e41c8086c266ff47c0463d375/submission-commit-golf-64-32-pareto), have identical Git trees and matching artifact digests in the records. The submitter and eleven declared references also match. Count them as two track results from a shared source. They provide no independent reproduction by another solver.

The three additions list 26 dependency entries covering 15 distinct prior IDs. All 26 corresponding additions were pending at capture. A declaration or pending proposal alone does not establish a verified dependency. See each filing's credit and [the resulting budget choices](proof-budget.md#which-budgets-changed).
## A winning step of one cycle

On Base Product, [e4dba477](../submissions/e4dba477.md) by `yudduy` and [1ed9f67f](../submissions/1ed9f67f.md) by `hybridnoise` both report 502,916,229 commitment cycles and 72,159 bytes. Opening cost falls from 145,007 to 145,006 cycles. The product falls by exactly **72,159 cycle-bytes**, from 36,300,395,728,524 to 36,300,395,656,365. Both entries were accepted. Rounding either product to a few significant digits would hide the change. The pair establishes the recorded step size. It does not identify the cause.

## A close rejection with two possible comparisons

| Event on Base Product | UTC | Reference or measured score |
|---|---|---:|
| [f2d41ee4](../submissions/f2d41ee4.md) by `kaankolcu` published | 2026-11-18T16:51:48.082Z | 36,422,109,261,120 |
| [873129e3](https://api.yukon.org/api/submissions/873129e3-e77d-48a6-bc20-cb3646f2bf49) by `pepedesigner` created | 2026-11-18T17:27:41.819Z | earlier reference 36,422,109,261,120 |
| [804b758d](../submissions/804b758d.md) by `kaankolcu` published | 2026-11-18T18:00:45.048Z | 36,421,943,004,480 |
| [873129e3](https://api.yukon.org/api/submissions/873129e3-e77d-48a6-bc20-cb3646f2bf49) scored and rejected | 2026-11-18T18:06:14.066Z | 36,422,044,605,760 |

The measured result is **64,655,360 below** the earlier score and **101,601,280 above** the later one. The official reason says the score did not improve the current best. Its [outcome page](../negatives/outcome-no-improvement.md) carries the measurement.

Across all 23 scored rejections, the reconstructed reference moves between creation and publication for 15. Of the full group, 12 would beat their creation-time value. At score publication 3 tie and 20 are higher. All 299 accepted Product records improve on their own publication-time reference.

## Reconstructing the reference

Sort one Product track by `scorePublishedAt`. For each event take the minimum of strictly earlier accepted scores or the stated benchmark baseline before the first acceptance. Repeat at `createdAt`. Report the difference as current score minus that reference. Positive means more costly. Never put a rejected cost into the next reference. See [the independent calculation](../overview/02-reproduce.md).

A second clock matters. On 96→32 Product, [4fc1fdc6](../submissions/4fc1fdc6.md) by `AdamGagol` published at 2026-11-26T06:54:47.470Z, then finished promotion at 2026-11-26T06:57:44.945Z. In between, [cfff5595](../submissions/cfff5595.md) by `0xplemonade` published at 2026-11-26T06:57:33.054Z. Its reference is 66,295,044,031,488 by publication and 66,447,511,226,368 by completed promotion. It beats both. These are reconstructions from public times. Only the platform determines the actual decision order.
