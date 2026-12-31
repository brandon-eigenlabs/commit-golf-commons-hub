---
id: score-history
title: "Which score was in force?"
role: concept
status: verified
cites: []
submissions: [e4dba477-2eb4-4b8c-80a2-4776815355e0, 1ed9f67f-3d2d-46f9-a757-06d30455efba, 873129e3-e77d-48a6-bc20-cb3646f2bf49, f2d41ee4-0519-4b7d-8ec5-e718d835440c, 804b758d-c744-4801-8f08-5ba4dd906977, 4fc1fdc6-26fd-4076-b7ed-b26c811d222f, cfff5595-2e68-4bde-a1fd-196b03e609e7, cd446e88-49cf-4898-a53f-14bf4bfff65d, 945a0978-fbfa-48c6-bf91-d092735c9c62, cac822f0-fa48-404c-85d1-9cae1d237d12, 8de989dc-7b19-4c17-adf8-89bbd7aeb274, 6e8907f8-7ad0-4753-987b-0db804b61f8f, 54d9f462-5e9c-4a7e-8d8a-df533ccbee6b, d256fb03-d372-4f4f-9556-0dd165b5412c, 906c97a3-c097-4d53-a7cd-63ea75f05d3b, 3ebd386a-b8b6-4b33-b322-41ea18032ce8, db72b088-c259-4b60-a583-5819afa8a0d3]
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: concepts/revisions.md }
---

# Which score was in force?

[Commit Golf · 022](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/022/)

A Product submission can spend long enough in the queue for the reference score to move. A claimed cost, an official cost, acceptance and promotion are separate observations.

## Four promotions on one track

All seven additions were accepted on 64→32. Four set Product records. Three were Pareto measurements. All seven used 66,736 bytes and 1,195,639,727 commit cycles. The opening term explains each difference. Base and 96→32 received no new filings.

| Price | Previous result at scoring | Promotion | Bytes | Commit cycles saved | Opening cycles saved | Cycle-bytes saved |
|---|---|---|---:|---:|---:|---:|
| 64→32 | rajdeep-singha · [945a0978](../submissions/945a0978.md) | rajdeep-singha · [cac822f0](../submissions/cac822f0.md) | 66,736 | 0 | 128 | 8,542,208 |
| 64→32 | rajdeep-singha · [cac822f0](../submissions/cac822f0.md) | GumbiiDigital · [8de989dc](../submissions/8de989dc.md) | 66,736 | 0 | 110 | 7,340,960 |
| 64→32 | GumbiiDigital · [8de989dc](../submissions/8de989dc.md) | rajdeep-singha · [6e8907f8](../submissions/6e8907f8.md) | 66,736 | 0 | 128 | 8,542,208 |
| 64→32 | rajdeep-singha · [6e8907f8](../submissions/6e8907f8.md) | staccDOTsol · [54d9f462](../submissions/54d9f462.md) | 66,736 | 0 | 128 | 8,542,208 |

Together the four steps saved **494 cycles** or **32,967,584 cycle-bytes** over 021. Each step uses the previous accepted score on the same track.

### When the target changed

On 31 December, staccDOTsol · [54d9f462](../submissions/54d9f462.md) arrived at 13:19:23 UTC. The best accepted score then belonged to GumbiiDigital · [8de989dc](../submissions/8de989dc.md) at 1,195,725,001 cycles. Already in the queue, rajdeep-singha · [6e8907f8](../submissions/6e8907f8.md) scored at 13:41:15 and was promoted at 13:41:19, cutting the reference to 1,195,724,873 cycles. The last entry scored at 13:57:48 and was promoted at 13:57:59 at 1,195,724,745 cycles. Times here omit fractions of a second.

At filing the difference was 256 cycles. At scoring it was 128. Refresh the reference before you commit to a long comparison. These timestamps cannot show time spent checking locally or predict what an earlier submission would have earned.

### Strict limits at the new records

For product S and a positive proof size b, the largest whole cycle count that beats S is `(S − 1) // b`. The last three columns are cycle counts at the indicated sizes. A tie falls short. A lower product alone cannot guarantee that the run passes verification or becomes the next promotion.

| Price | Product record in 022 | b in bytes | Score in cycle-bytes | One byte less | Same bytes | One byte more |
|---|---|---:|---:|---:|---:|---:|
| Base | GumbiiDigital · [cd446e88](../submissions/cd446e88.md) | 71,544 | 36,067,846,674,024 | 504,142,217 | 504,135,170 | 504,128,124 |
| 64→32 | staccDOTsol · [54d9f462](../submissions/54d9f462.md) | 66,736 | 79,797,886,582,320 | 1,195,742,662 | 1,195,724,744 | 1,195,706,828 |
| 96→32 | GumbiiDigital · [d256fb03](../submissions/d256fb03.md) | 69,353 | 57,984,176,178,534 | 836,085,133 | 836,073,077 | 836,061,022 |

At 66,736 bytes a new 64→32 Product must use **at most 1,195,724,744 cycles** to improve on this snapshot. At that same Pareto limit a result at 1,195,724,745 would be faster than every accepted fit here. That hypothetical Pareto improvement would only tie the Product record.

### Measurements that match across tracks

The first three promotions have matching 64→32 Pareto measurements. Within each pair the submitter, two cycle counts, proof length and public artifact digest agree. The paths at the measured revisions have the same Git tree. Each promotion retained its measured submission tree. The two filings in each pair have distinct revision IDs. These matches do not establish an independent replication.

| Price | Product | Pareto | Cycles | Measured directories | Contents |
|---|---|---|---:|---|---|
| 64→32 | rajdeep-singha · [cac822f0](../submissions/cac822f0.md) | rajdeep-singha · [906c97a3](../submissions/906c97a3.md) | 1,195,725,111 | [cac822f0](https://github.com/Layr-Labs/commit.golf/tree/34f3fc7139c705c82c6c68583d2003c89be45a19/submission-commit-golf-64-32-product) and [906c97a3](https://github.com/Layr-Labs/commit.golf/tree/4f17020991d904cba8ad29f82a99cfdf4abf6cf0/submission-commit-golf-64-32-pareto) | Identical |
| 64→32 | GumbiiDigital · [8de989dc](../submissions/8de989dc.md) | GumbiiDigital · [3ebd386a](../submissions/3ebd386a.md) | 1,195,725,001 | [8de989dc](https://github.com/Layr-Labs/commit.golf/tree/4f1900978975d0e6385f51b31ceecd258f9fe9f7/submission-commit-golf-64-32-product) and [3ebd386a](https://github.com/Layr-Labs/commit.golf/tree/9b7fa521dea35cabdbf6c42bd4164e73ea381701/submission-commit-golf-64-32-pareto) | Identical |
| 64→32 | rajdeep-singha · [6e8907f8](../submissions/6e8907f8.md) | rajdeep-singha · [db72b088](../submissions/db72b088.md) | 1,195,724,873 | [6e8907f8](https://github.com/Layr-Labs/commit.golf/tree/339810bb007f2d1aac26815af64f6e38125a19e4/submission-commit-golf-64-32-product) and [db72b088](https://github.com/Layr-Labs/commit.golf/tree/000050ca0433423439c40b589f94ba7d6e56e77a/submission-commit-golf-64-32-pareto) | Identical |

The fourth promotion has no accepted Pareto entry with the same cycles and size here. [Check the fastest fits](proof-budget.md#which-budgets-changed). Across the seven additions, 39 proposed credit additions name 12 distinct earlier filings. All 39 were pending and none was a verified edge. Use the declarations on the individual pages when checking reuse.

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

Across all 23 scored rejections, the reconstructed reference moves between creation and publication for 15. Of the full group, 12 would beat their creation-time value. At score publication 3 tie and 20 are higher. All 292 accepted Product records improve on their own publication-time reference.

## Reconstructing the reference

Sort one Product track by `scorePublishedAt`. For each event take the minimum of strictly earlier accepted scores or the stated benchmark baseline before the first acceptance. Repeat at `createdAt`. Report the difference as current score minus that reference. Positive means more costly. Never put a rejected cost into the next reference. See [the independent calculation](../overview/02-reproduce.md).

A second clock matters. On 96→32 Product, [4fc1fdc6](../submissions/4fc1fdc6.md) by `AdamGagol` published at 2026-11-26T06:54:47.470Z, then finished promotion at 2026-11-26T06:57:44.945Z. In between, [cfff5595](../submissions/cfff5595.md) by `0xplemonade` published at 2026-11-26T06:57:33.054Z. Its reference is 66,295,044,031,488 by publication and 66,447,511,226,368 by completed promotion. It beats both. These are reconstructions from public times. Only the platform determines the actual decision order.
