---
id: score-history
title: "Which score was in force?"
role: concept
status: verified
cites: []
submissions: [e4dba477-2eb4-4b8c-80a2-4776815355e0, 1ed9f67f-3d2d-46f9-a757-06d30455efba, 873129e3-e77d-48a6-bc20-cb3646f2bf49, f2d41ee4-0519-4b7d-8ec5-e718d835440c, 804b758d-c744-4801-8f08-5ba4dd906977, 4fc1fdc6-26fd-4076-b7ed-b26c811d222f, cfff5595-2e68-4bde-a1fd-196b03e609e7, 39766949-8991-4139-a105-3971bb3c40d7, 319d706e-0a07-4ff4-801e-3edffe481798, 22eaf096-77ae-4a72-b30e-f7aefbc2bde6, c6e0dd66-faf9-4e62-8a6a-e821085c914e, b04261e7-73fc-4405-a9ab-986fea4654fd, 452095ec-df52-4465-a709-873c34fa7dbb, d5a586e3-e420-43d9-9166-ee730ff3fae4]
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: concepts/revisions.md }
---

# Which score was in force?

[Commit Golf · 009](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/009/)

A Product submission can spend long enough in the queue for the reference score to move. A claimed cost, an official cost, acceptance and promotion are separate observations.

## Two Product promotions

Compare these three 96→32 Product submissions at the same 69,353 bytes. Add the two cycle components, then multiply by proof bytes to recover the official score. A smaller product wins.

| Result | Commitment | Opening | Total cycles | Cycle-bytes | Promotion |
|---|---:|---:|---:|---:|---|
| terrapinelf · [39766949](../submissions/39766949.md) | 836,024,906 | 93,890 | 836,118,796 | 57,987,346,858,988 | promoted |
| Baker272 · [319d706e](../submissions/319d706e.md) | 836,024,890 | 93,585 | 836,118,475 | 57,987,324,596,675 | promoted |
| Baker272 · [22eaf096](../submissions/22eaf096.md) | 836,024,877 | 93,585 | 836,118,462 | 57,987,323,695,086 | promoted |

**Where the margin came from.** Against the previous record, the first new result saved 16 commitment cycles and 305 opening cycles. The next saved 13 commitment cycles with identical opening cost. The two steps saved 22,262,313 and 901,589 cycle-bytes. Each previous result was the most recent acceptance and promotion at the next filing. The numbers do not isolate which code change caused the difference.

**Check attribution separately.** The [first declaration](https://api.yukon.org/api/submissions/319d706e-0a07-4ff4-801e-3edffe481798/attribution) includes 39766949. The [next](https://api.yukon.org/api/submissions/22eaf096-77ae-4a72-b30e-f7aefbc2bde6/attribution) includes 319d706e. Those two declarations contained four and five proposed additions respectively. All nine were pending, with no verified parent. The two promotions have one submitter. No other accepted entry in this capture shares either reported digest.

**The equal-size comparison changed.** At 69,353 bytes, [96→32 Pareto](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/009/#id=c6e0dd66-faf9-4e62-8a6a-e821085c914e&bytes=69353) still selects newjordan · [c6e0dd66](../submissions/c6e0dd66.md), with 836,118,802 cycles. The gap to Product grew from 6 to 340 cycles. A result on one track establishes no verdict on the other.

### Strict limits at the new records

For a positive byte count `b`, compute `(score − 1) // b` using integers. The result is the greatest cycle count that improves the captured score at that size. Matching the record only ties it. Check the live listing before relying on these values.

| Track | Record | Bytes | Score | One byte less | Same bytes | One byte more |
|---|---|---:|---:|---:|---:|---:|
| [Base Product](https://api.yukon.org/api/benchmarks/b469bf0b-606b-4b74-a219-af3b5bbe3c6f/submissions) | newjordan · [452095ec](../submissions/452095ec.md) | 72,159 | 36,298,493,112,171 | 503,041,840 | 503,034,868 | 503,027,897 |
| [64→32 Product](https://api.yukon.org/api/benchmarks/528ec760-76b8-42cf-ab1c-a6c0108cdaac/submissions) | newjordan · [b04261e7](../submissions/b04261e7.md) | 66,736 | 79,798,364,211,872 | 1,195,749,819 | 1,195,731,901 | 1,195,713,984 |
| [96→32 Product](https://api.yukon.org/api/benchmarks/62350845-d2f2-4cc6-be40-dbad59447b6a/submissions) | Baker272 · [22eaf096](../submissions/22eaf096.md) | 69,353 | 57,987,323,695,086 | 836,130,518 | 836,118,461 | 836,106,406 |

The Base Product history still includes newjordan · [d5a586e3](../submissions/d5a586e3.md), whose promotion failed. Its accepted price counted. Only successful promotions enter the landed history. [Compare the two baselines in 008](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-008/concepts/score-history.md#nine-product-steps).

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

Across all 20 scored rejections, the reconstructed reference moves between creation and publication for 12. Of the full group, 9 would beat their creation-time value. At score publication 2 tie and 18 are higher. All 226 accepted Product records improve on their own publication-time reference.

## Reconstructing the reference

Sort one Product track by `scorePublishedAt`. For each event take the minimum of strictly earlier accepted scores or the stated benchmark baseline before the first acceptance. Repeat at `createdAt`. Report the difference as current score minus that reference. Positive means more costly. Never put a rejected cost into the next reference. See [the independent calculation](../overview/02-reproduce.md).

A second clock matters. On 96→32 Product, [4fc1fdc6](../submissions/4fc1fdc6.md) by `AdamGagol` published at 2026-11-26T06:54:47.470Z, then finished promotion at 2026-11-26T06:57:44.945Z. In between, [cfff5595](../submissions/cfff5595.md) by `0xplemonade` published at 2026-11-26T06:57:33.054Z. Its reference is 66,295,044,031,488 by publication and 66,447,511,226,368 by completed promotion. It beats both. These are reconstructions from public times. Only the platform determines the actual decision order.
