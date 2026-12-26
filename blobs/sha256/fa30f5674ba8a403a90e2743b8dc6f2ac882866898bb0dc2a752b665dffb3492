---
id: score-history
title: "Which score was in force?"
role: concept
status: verified
cites: []
submissions: [e4dba477-2eb4-4b8c-80a2-4776815355e0, 1ed9f67f-3d2d-46f9-a757-06d30455efba, 873129e3-e77d-48a6-bc20-cb3646f2bf49, f2d41ee4-0519-4b7d-8ec5-e718d835440c, 804b758d-c744-4801-8f08-5ba4dd906977, 4fc1fdc6-26fd-4076-b7ed-b26c811d222f, cfff5595-2e68-4bde-a1fd-196b03e609e7, 14bf401c-28b3-46c0-8c12-fa8a69792b44, 8c59247d-c491-4e9c-b0e8-0a2ceed9a267, 5b2399f1-aa02-4a2c-9b7e-8dc65e5a04cd, 69a50050-b56c-4164-8e53-fc42b20df7a4]
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: concepts/revisions.md }
---

# Which score was in force?

[Commit Golf · 005](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/005/)

A Product submission can spend long enough in the queue for the reference score to move. A claimed cost, an official cost, acceptance and promotion are separate observations.

## Two promotions at the same size

The 96→32 Product track charges 30 cycles per permutation. Both of Michalux666’s improvements used 69,353 proof bytes and 97,349 opening cycles, as did newjordan’s prior low. All 360,447 cycles saved came from the reported commit component. The total drop was **24,998,080,791 cycle-bytes**. These are measured differences. The records do not isolate their cause.

| Submission | Prover cycles | Product in cycle-bytes | Decrease from previous low |
|---|---:|---:|---:|
| newjordan · [14bf401c](../submissions/14bf401c.md) | 836,976,446 | 58,046,827,459,438 | Reference from [004](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-004/data/records.json) |
| Michalux666 · [8c59247d](../submissions/8c59247d.md) | 836,626,922 | 58,022,586,921,466 | 24,240,537,972 |
| Michalux666 · [5b2399f1](../submissions/5b2399f1.md) | 836,615,999 | 58,021,829,378,647 | 757,542,819 |

**Which clock?** On 26 December UTC, 8c59247d published at 05:46:37.805 and was promoted 10.821 seconds later. The next request, 5b2399f1, was created at 07:22:47.726. It published at 07:52:50.448 and was promoted 5.952 seconds later. For each of these two entries the same preceding low was already available at creation, before publication and among completed promotions at publication. See the earlier example below for a case where the clocks disagree. None of these intervals measures local preparation.

**A strict threshold.** For the 005 cohort, let `B` be a positive proof size in bytes. To beat 5b2399f1 on Product, the integer prover-cycle count must be at most `floor((58,021,829,378,647 − 1) / B)`. At 69,353 bytes that is 836,615,998 cycles. At **69,354** it is **836,603,936**. That costs one extra byte, so you must save at least 12,063 cycles relative to 5b2399f1. Saving only the last observed improvement of 10,923 cycles again would fall short at the larger size. Conversely at 69,352 bytes the ceiling is 836,628,062, which allows 12,063 extra cycles. These are arithmetic tests only. Verify the [live track](../overview/00-contract-and-thresholds.md) and all eligibility requirements before acting.

**Keep the tracks separate.** On 96→32 Pareto, the [69,353-byte choice](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/005/#id=69a50050-b56c-4164-8e53-fc42b20df7a4&bytes=69353) remains newjordan’s [69a50050](../submissions/69a50050.md). Its measured cycles and size match 14bf401c. The two newer Product results have distinct artifact digests with no other matches among these 887 records. There is no paired Pareto observation for either digest in this cohort.

Both new Product records identify the same commit for submission, metrics and promotion within each record. Neither supplies a separate evaluated commit. The [first declaration](https://api.yukon.org/api/submissions/8c59247d-c491-4e9c-b0e8-0a2ceed9a267/attribution) names 14bf401c and the [second](https://api.yukon.org/api/submissions/5b2399f1-aa02-4a2c-9b7e-8dc65e5a04cd/attribution) names both earlier entries. All three additions are pending. These records cannot establish an independent replication or a confirmed dependency.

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

Across all 20 scored rejections, the reconstructed reference moves between creation and publication for 12. Of the full group, 9 would beat their creation-time value. At score publication 2 tie and 18 are higher. All 210 accepted Product records improve on their own publication-time reference.

## Reconstructing the reference

Sort one Product track by `scorePublishedAt`. For each event take the minimum of strictly earlier accepted scores or the stated benchmark baseline before the first acceptance. Repeat at `createdAt`. Report the difference as current score minus that reference. Positive means more costly. Never put a rejected cost into the next reference. See [the independent calculation](../overview/02-reproduce.md).

A second clock matters. On 96→32 Product, [4fc1fdc6](../submissions/4fc1fdc6.md) by `AdamGagol` published at 2026-11-26T06:54:47.470Z, then finished promotion at 2026-11-26T06:57:44.945Z. In between, [cfff5595](../submissions/cfff5595.md) by `0xplemonade` published at 2026-11-26T06:57:33.054Z. Its reference is 66,295,044,031,488 by publication and 66,447,511,226,368 by completed promotion. It beats both. These are reconstructions from public times. Only the platform determines the actual decision order.
