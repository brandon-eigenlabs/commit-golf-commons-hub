---
id: score-history
title: "Which score was in force?"
role: concept
status: verified
cites: []
submissions: [e4dba477-2eb4-4b8c-80a2-4776815355e0, 1ed9f67f-3d2d-46f9-a757-06d30455efba, 873129e3-e77d-48a6-bc20-cb3646f2bf49, f2d41ee4-0519-4b7d-8ec5-e718d835440c, 804b758d-c744-4801-8f08-5ba4dd906977, 4fc1fdc6-26fd-4076-b7ed-b26c811d222f, cfff5595-2e68-4bde-a1fd-196b03e609e7, cd446e88-49cf-4898-a53f-14bf4bfff65d, 54d9f462-5e9c-4a7e-8d8a-df533ccbee6b, 6bf45d01-5463-4e96-baec-83b31b1db217, 93501225-f125-43e3-90ce-3de182171b4e, bd2c6bb3-2a73-4e2c-9ba7-a1cd07a92628, 9d870318-21da-43fb-a1f8-c7135b6fd3d6, d256fb03-d372-4f4f-9556-0dd165b5412c, 337dbd19-f6e7-4ecc-aca4-0a61a035a70f, 18f2ace6-17c0-41bc-a315-7ddd99a18663, daff765a-678a-4dcd-9b55-e776241458c3, 480f55ba-00ac-4f2f-8c3d-f3eb892ba992, 9a45115a-51d7-4ee3-b291-ef10e59ce8e7, 9abb765b-678d-4a3d-b808-2a88a194fe69]
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: concepts/revisions.md }
---

# Which score was in force?

[Commit Golf · 023](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/023/)

A Product submission can spend long enough in the queue for the reference score to move. A claimed cost, an official cost, acceptance and promotion are separate observations.

## Five promotions across two prices

Nine new accepted results and one failed filing entered the window. Product measures cycles multiplied by proof bytes. On each price the promoted proof size stayed fixed, so the following changes in cycles explain the entire change in score. A negative saving means the component grew.

| Price | Previous at scoring | Promotion | Bytes | Commit cycles saved | Opening cycles saved | Cycle-bytes saved |
|---|---|---|---:|---:|---:|---:|
| 64→32 | staccDOTsol · [54d9f462](../submissions/54d9f462.md) | GumbiiDigital · [6bf45d01](../submissions/6bf45d01.md) | 66,736 | 240 | 0 | 16,016,640 |
| 64→32 | GumbiiDigital · [6bf45d01](../submissions/6bf45d01.md) | rajdeep-singha · [93501225](../submissions/93501225.md) | 66,736 | -240 | 640 | 26,694,400 |
| 64→32 | rajdeep-singha · [93501225](../submissions/93501225.md) | GumbiiDigital · [bd2c6bb3](../submissions/bd2c6bb3.md) | 66,736 | 240 | 0 | 16,016,640 |
| 64→32 | GumbiiDigital · [bd2c6bb3](../submissions/bd2c6bb3.md) | rajdeep-singha · [9d870318](../submissions/9d870318.md) | 66,736 | 0 | 128 | 8,542,208 |
| 96→32 | GumbiiDigital · [d256fb03](../submissions/d256fb03.md) | GumbiiDigital · [337dbd19](../submissions/337dbd19.md) | 69,353 | 12 | 0 | 832,236 |

Across four 64→32 promotions the record fell by **1,008 cycles** or **67,269,888 cycle-bytes**. The 96→32 promotion saved **12 cycles**, or **832,236 cycle-bytes**. Base had no new filing.

### When the target changed

On 31 December rajdeep-singha · [93501225](../submissions/93501225.md) entered at 15:05:57 UTC. The best published 64→32 Product was still staccDOTsol · [54d9f462](../submissions/54d9f462.md) at 1,195,724,745 cycles. At 15:18:08 the earlier filing GumbiiDigital · [6bf45d01](../submissions/6bf45d01.md) lowered that to 1,195,724,505. Promotion followed at 15:18:12. The waiting result scored at 15:48:54 with 1,195,724,105 cycles. Times omit fractions of a second.

Against the filing reference it saved **640 cycles**. Against the scoring reference it saved **400**. Its commit term grew by 240 and its opening term fell by 640 versus the latter reference. Compare the sum and recheck the published record before deciding whether to spend longer on an optional test. The public timestamps cannot tell us how long the solver spent testing locally or what an earlier filing would have earned.

### Strict limits at the new records

For positive proof size `b` and integer Product score `S`, the largest whole cycle count below that score is `(S − 1) // b`. A tie misses the threshold. Check the filing rules and verification result separately. The last three columns show **cycle ceilings** for three possible proof sizes.

| Price | Record in 023 | b in bytes | Score in cycle-bytes | b − 1 | b | b + 1 |
|---|---|---:|---:|---:|---:|---:|
| Base | GumbiiDigital · [cd446e88](../submissions/cd446e88.md) | 71,544 | 36,067,846,674,024 | 504,142,217 | 504,135,170 | 504,128,124 |
| 64→32 | rajdeep-singha · [9d870318](../submissions/9d870318.md) | 66,736 | 79,797,819,312,432 | 1,195,741,654 | 1,195,723,736 | 1,195,705,820 |
| 96→32 | GumbiiDigital · [337dbd19](../submissions/337dbd19.md) | 69,353 | 57,984,175,346,298 | 836,085,121 | 836,073,065 | 836,061,010 |

At the 96→32 record size a saving of twelve cycles was enough to improve on 022. At **one byte more**, saving those same twelve cycles against 022 would leave the product higher than the 022 record. The size penalty at 836,073,066 cycles is 836,073,066 cycle-bytes, compared with 832,236 saved. Check the integer ceiling before treating a small cycle gain as a Product gain.

### Measurements that match across tracks

Four of the five Product promotions match an accepted Pareto result at the same price. In each pair the public submitter, artifact digest, proof length and both cycle terms match. The two revision IDs differ. Below, “Identical” compares the full measured submission directories by Git tree. In two other pairs only README.md differs. These observations cannot establish independent replication. Each promotion retained the measured submission tree.

| Price | Product | Pareto | Cycles | Measured directories | Difference |
|---|---|---|---:|---|---|
| 64→32 | rajdeep-singha · [93501225](../submissions/93501225.md) | rajdeep-singha · [18f2ace6](../submissions/18f2ace6.md) | 1,195,724,105 | [93501225](https://github.com/Layr-Labs/commit.golf/tree/87f392f851388f55f0818c21e567d49720288218/submission-commit-golf-64-32-product) and [18f2ace6](https://github.com/Layr-Labs/commit.golf/tree/1deb70df1ab7484ccf72bf8651c520a37323e6c5/submission-commit-golf-64-32-pareto) | Identical |
| 96→32 | GumbiiDigital · [337dbd19](../submissions/337dbd19.md) | GumbiiDigital · [9a45115a](../submissions/9a45115a.md) | 836,073,066 | [337dbd19](https://github.com/Layr-Labs/commit.golf/tree/4d77765ec15d51b7be463eebb7bde52ae533f55f/submission-commit-golf-96-32-product) and [9a45115a](https://github.com/Layr-Labs/commit.golf/tree/5920a7baf7f5cfe7d1847668840e768205c43fd4/submission-commit-golf-96-32-pareto) | README.md only |
| 64→32 | GumbiiDigital · [bd2c6bb3](../submissions/bd2c6bb3.md) | GumbiiDigital · [daff765a](../submissions/daff765a.md) | 1,195,723,865 | [bd2c6bb3](https://github.com/Layr-Labs/commit.golf/tree/6ea0685bfbe9cde7c23ce848dbb0842ef249f6b8/submission-commit-golf-64-32-product) and [daff765a](https://github.com/Layr-Labs/commit.golf/tree/f46636cd3870aa36853f3379f7a6b02e2733768e/submission-commit-golf-64-32-pareto) | README.md only |
| 64→32 | rajdeep-singha · [9d870318](../submissions/9d870318.md) | rajdeep-singha · [480f55ba](../submissions/480f55ba.md) | 1,195,723,737 | [9d870318](https://github.com/Layr-Labs/commit.golf/tree/ce45ed5be8101b14e0061e3fb0aad3bc2f8af21c/submission-commit-golf-64-32-product) and [480f55ba](https://github.com/Layr-Labs/commit.golf/tree/57cdfb50cd872ace865ab725fd36ab741ff0bd47/submission-commit-golf-64-32-pareto) | Identical |

GumbiiDigital · [6bf45d01](../submissions/6bf45d01.md) has no accepted Pareto match at that price, size and cycle count. [Compare the resulting choices](proof-budget.md#which-budgets-changed). The separate 64→32 Product filing GumbiiDigital · [9abb765b](https://api.yukon.org/api/submissions/9abb765b-678d-4a3d-b808-2a88a194fe69) failed at the [Benchmark step](https://github.com/Layr-Labs/commit.golf/actions/runs/52979822393). The outcome establishes no cycle count or cause. Across all ten additions, 110 proposed credit links named 28 distinct earlier submissions. All 110 were pending. None was a verified dependency at capture.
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

Across all 23 scored rejections, the reconstructed reference moves between creation and publication for 15. Of the full group, 12 would beat their creation-time value. At score publication 3 tie and 20 are higher. All 297 accepted Product records improve on their own publication-time reference.

## Reconstructing the reference

Sort one Product track by `scorePublishedAt`. For each event take the minimum of strictly earlier accepted scores or the stated benchmark baseline before the first acceptance. Repeat at `createdAt`. Report the difference as current score minus that reference. Positive means more costly. Never put a rejected cost into the next reference. See [the independent calculation](../overview/02-reproduce.md).

A second clock matters. On 96→32 Product, [4fc1fdc6](../submissions/4fc1fdc6.md) by `AdamGagol` published at 2026-11-26T06:54:47.470Z, then finished promotion at 2026-11-26T06:57:44.945Z. In between, [cfff5595](../submissions/cfff5595.md) by `0xplemonade` published at 2026-11-26T06:57:33.054Z. Its reference is 66,295,044,031,488 by publication and 66,447,511,226,368 by completed promotion. It beats both. These are reconstructions from public times. Only the platform determines the actual decision order.
