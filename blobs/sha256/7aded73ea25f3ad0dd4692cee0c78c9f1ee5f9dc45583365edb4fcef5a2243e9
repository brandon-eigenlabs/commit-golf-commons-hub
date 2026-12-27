---
id: score-history
title: "Which score was in force?"
role: concept
status: verified
cites: []
submissions: [e4dba477-2eb4-4b8c-80a2-4776815355e0, 1ed9f67f-3d2d-46f9-a757-06d30455efba, 873129e3-e77d-48a6-bc20-cb3646f2bf49, f2d41ee4-0519-4b7d-8ec5-e718d835440c, 804b758d-c744-4801-8f08-5ba4dd906977, 4fc1fdc6-26fd-4076-b7ed-b26c811d222f, cfff5595-2e68-4bde-a1fd-196b03e609e7, 22eaf096-77ae-4a72-b30e-f7aefbc2bde6, 1950d963-9eac-410e-9261-de9c4618e901, c6e0dd66-faf9-4e62-8a6a-e821085c914e, b04261e7-73fc-4405-a9ab-986fea4654fd, 452095ec-df52-4465-a709-873c34fa7dbb, d5a586e3-e420-43d9-9166-ee730ff3fae4]
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: concepts/revisions.md }
---

# Which score was in force?

[Commit Golf · 010](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/010/)

A Product submission can spend long enough in the queue for the reference score to move. A claimed cost, an official cost, acceptance and promotion are separate observations.

## One cycle at the same size

At **69,353 bytes**, [009’s strict ceiling](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-009/concepts/score-history.md#strict-limits-at-the-new-records) became the new 96→32 Product record. Add commitment and opening cycles, then multiply by proof bytes. The difference of one commitment cycle is worth 69,353 cycle-bytes.

| Result | Commitment | Opening | Total cycles | Cycle-bytes | Promotion |
|---|---:|---:|---:|---:|---|
| Baker272 · [22eaf096](../submissions/22eaf096.md) | 836,024,877 | 93,585 | 836,118,462 | 57,987,323,695,086 | promoted |
| pepedesigner · [1950d963](../submissions/1950d963.md) | 836,024,876 | 93,585 | 836,118,461 | 57,987,323,625,733 | promoted |

**When did the reference change?** All three comparisons for 1950d963 point to 22eaf096. That was the lowest accepted score at filing (11:55:06.376 UTC on 27 December) and just before score publication (12:25:55.621). It also held the prior promoted record. The new promotion completed at 12:25:58.044, **2.423 seconds after** score publication. These timestamps establish publication and landing order. Execution time is a separate measurement.

**Which source should I inspect?** The [new submission](https://api.yukon.org/api/submissions/1950d963-9eac-410e-9261-de9c4618e901) and its metric and promoted revisions all name [e4b9a119](https://github.com/Layr-Labs/commit.golf/commit/e4b9a119d2aed122925849f1ebdf70bc6a8cf917). Yukon supplies no separate evaluated revision for this row. Its Git parent is [f86a4e12](https://github.com/Layr-Labs/commit.golf/commit/f86a4e12660e10b0256fd06587d6244048e03524), the prior promotion. All eight changed paths are under the 96→32 Product directory. The benchmark manifest, rules and README are unchanged. The two other Product tracks share the new pin without a new result.

**What can you infer?** The [declaration](https://api.yukon.org/api/submissions/1950d963-9eac-410e-9261-de9c4618e901/attribution) names 22eaf096 and has one pending proposal with no confirmed edge. No other accepted row in this capture shares the new artifact digest. This comparison neither establishes independent replication nor isolates the effect of a particular edit.

### Strict limits at the new records

For a positive byte count `b`, compute `(score − 1) // b` using integers. Each entry in the last three columns is the highest total cycle count that strictly improves the corresponding score. Recheck the live track before using these limits.

| Track | Record | Bytes | Score | One byte less | Same bytes | One byte more |
|---|---|---:|---:|---:|---:|---:|
| [Base Product](https://api.yukon.org/api/benchmarks/b469bf0b-606b-4b74-a219-af3b5bbe3c6f/submissions) | newjordan · [452095ec](../submissions/452095ec.md) | 72,159 | 36,298,493,112,171 | 503,041,840 | 503,034,868 | 503,027,897 |
| [64→32 Product](https://api.yukon.org/api/benchmarks/528ec760-76b8-42cf-ab1c-a6c0108cdaac/submissions) | newjordan · [b04261e7](../submissions/b04261e7.md) | 66,736 | 79,798,364,211,872 | 1,195,749,819 | 1,195,731,901 | 1,195,713,984 |
| [96→32 Product](https://api.yukon.org/api/benchmarks/62350845-d2f2-4cc6-be40-dbad59447b6a/submissions) | pepedesigner · [1950d963](../submissions/1950d963.md) | 69,353 | 57,987,323,625,733 | 836,130,517 | 836,118,460 | 836,106,405 |

For 96→32, removing one byte allows 12,056 cycles above the new record’s count. Adding one byte requires saving at least 12,056 cycles. At the original size, saving one more cycle suffices.

The Base Product history still includes newjordan · [d5a586e3](../submissions/d5a586e3.md), whose accepted score counted even though promotion failed. [Compare the two clocks in 008](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-008/concepts/score-history.md#nine-product-steps).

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

Across all 20 scored rejections, the reconstructed reference moves between creation and publication for 12. Of the full group, 9 would beat their creation-time value. At score publication 2 tie and 18 are higher. All 227 accepted Product records improve on their own publication-time reference.

## Reconstructing the reference

Sort one Product track by `scorePublishedAt`. For each event take the minimum of strictly earlier accepted scores or the stated benchmark baseline before the first acceptance. Repeat at `createdAt`. Report the difference as current score minus that reference. Positive means more costly. Never put a rejected cost into the next reference. See [the independent calculation](../overview/02-reproduce.md).

A second clock matters. On 96→32 Product, [4fc1fdc6](../submissions/4fc1fdc6.md) by `AdamGagol` published at 2026-11-26T06:54:47.470Z, then finished promotion at 2026-11-26T06:57:44.945Z. In between, [cfff5595](../submissions/cfff5595.md) by `0xplemonade` published at 2026-11-26T06:57:33.054Z. Its reference is 66,295,044,031,488 by publication and 66,447,511,226,368 by completed promotion. It beats both. These are reconstructions from public times. Only the platform determines the actual decision order.
