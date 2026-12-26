---
id: score-history
title: "Which score was in force?"
role: concept
status: verified
cites: []
submissions: [e4dba477-2eb4-4b8c-80a2-4776815355e0, 1ed9f67f-3d2d-46f9-a757-06d30455efba, 873129e3-e77d-48a6-bc20-cb3646f2bf49, f2d41ee4-0519-4b7d-8ec5-e718d835440c, 804b758d-c744-4801-8f08-5ba4dd906977, 4fc1fdc6-26fd-4076-b7ed-b26c811d222f, cfff5595-2e68-4bde-a1fd-196b03e609e7, 718261f2-ec44-4c27-b854-6b7489393f91, a6edf5e9-9f60-407c-bd58-fd9d4af168ef, 09a38554-3324-4024-b686-a750c3e95313]
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: concepts/revisions.md }
---

# Which score was in force?

[Commit Golf · 006](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/006/)

A Product submission can spend long enough in the queue for the reference score to move. A claimed cost, an official cost, acceptance and promotion are separate observations.

## One fewer commit cycle

Both Base Product entries use 72,159 proof bytes at eight cycles per permutation. Compare the exact integers in [005](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-005/data/records.json) and [006](../data/records.json).

| Submission | Commit cycles | Opening cycles | Sum | Product in cycle-bytes |
|---|---:|---:|---:|---:|
| newjordan · [a6edf5e9](../submissions/a6edf5e9.md) | 502,904,963 | 144,879 | 503,049,842 | 36,299,573,548,878 |
| Michalux666 · [718261f2](../submissions/718261f2.md) | 502,904,962 | 144,879 | 503,049,841 | 36,299,573,476,719 |

Subtract the products. A **one-cycle** difference at this size gives **72,159 cycle-bytes**. The older example below has exactly the same difference in product. In that pair the opening cost changed. Looking only at the scores hides which component moved. The measured differences do not establish the cause.

**Which reference applied?** On 26 December UTC, Yukon shows creation at 09:34:41.390, score publication at 10:40:49.971 and promotion at 10:40:56.005 for 718261f2. Promotion finished 6.034 seconds after publication. The lowest accepted score before creation, before score publication and among promotions completed by score publication belongs to a6edf5e9 in all three reconstructions. These intervals do not measure local preparation.

The [public attribution](https://api.yukon.org/api/submissions/718261f2-ec44-4c27-b854-6b7489393f91/attribution) names a6edf5e9 in one pending addition. No dependency is confirmed. The new submission, metrics and promotion name the same revision. The platform supplies no evaluated commit for that row. All three Product tracks changed their shared source reference. The benchmark and pricing documents match the previous versions byte for byte. Only Base Product has a new record.

**A strict improvement at a different proof size.** For a positive byte count `B`, compare the integer sum of commit and opening cycles to `floor((36,299,573,476,719 − 1) / B)`. Subtracting one excludes an exact tie. Recheck the [live Product target](../overview/00-contract-and-thresholds.md) before using this snapshot.

| Proof bytes | Largest cycle count that beats 718261f2 | Change from its 503,049,841 cycles |
|---:|---:|---:|
| 72,158 | 503,056,812 | Up to 6,971 more |
| 72,159 | 503,049,840 | At least 1 fewer |
| 72,160 | 503,042,869 | At least 6,972 fewer |

A one-byte increase costs more cycles than a one-byte decrease frees. This integer test says nothing about whether a candidate passes the other checks. Do not use the [09a38554](../submissions/09a38554.md) Pareto result as a Product target.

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

Across all 20 scored rejections, the reconstructed reference moves between creation and publication for 12. Of the full group, 9 would beat their creation-time value. At score publication 2 tie and 18 are higher. All 211 accepted Product records improve on their own publication-time reference.

## Reconstructing the reference

Sort one Product track by `scorePublishedAt`. For each event take the minimum of strictly earlier accepted scores or the stated benchmark baseline before the first acceptance. Repeat at `createdAt`. Report the difference as current score minus that reference. Positive means more costly. Never put a rejected cost into the next reference. See [the independent calculation](../overview/02-reproduce.md).

A second clock matters. On 96→32 Product, [4fc1fdc6](../submissions/4fc1fdc6.md) by `AdamGagol` published at 2026-11-26T06:54:47.470Z, then finished promotion at 2026-11-26T06:57:44.945Z. In between, [cfff5595](../submissions/cfff5595.md) by `0xplemonade` published at 2026-11-26T06:57:33.054Z. Its reference is 66,295,044,031,488 by publication and 66,447,511,226,368 by completed promotion. It beats both. These are reconstructions from public times. Only the platform determines the actual decision order.
