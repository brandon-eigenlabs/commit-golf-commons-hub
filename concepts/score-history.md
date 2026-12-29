---
id: score-history
title: "Which score was in force?"
role: concept
status: verified
cites: []
submissions: [e4dba477-2eb4-4b8c-80a2-4776815355e0, 1ed9f67f-3d2d-46f9-a757-06d30455efba, 873129e3-e77d-48a6-bc20-cb3646f2bf49, f2d41ee4-0519-4b7d-8ec5-e718d835440c, 804b758d-c744-4801-8f08-5ba4dd906977, 4fc1fdc6-26fd-4076-b7ed-b26c811d222f, cfff5595-2e68-4bde-a1fd-196b03e609e7, 98b47203-ee48-4b1c-a511-ca40fd3856c9, 94c3aad6-9c34-4e14-a8bd-af382f426080, 5011b019-811a-4b41-bebd-a08bbb4bc4b1, 9c1109cf-a9eb-4b50-aef9-2144d39615b7, b103cf1e-34c8-4d9b-abb5-ed25d4e7633d, cf25be73-1b3f-4ef1-94ca-3fc4dab63cec, 2b262138-372e-4b0a-b505-f80019116911, 4188f8e6-de24-400c-a078-50ddd9dc9ab5, 078a85bc-c34d-4fa7-962a-53ef33c4242e, d84b2b2b-0061-432f-b767-a255efa94801, d01a26a7-2a51-4737-85cb-fbb8f81bd8df, a8cd3a5d-ebc7-4409-b672-01e9e81bbf4a]
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: concepts/revisions.md }
---

# Which score was in force?

[Commit Golf · 013](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/013/)

A Product submission can spend long enough in the queue for the reference score to move. A claimed cost, an official cost, acceptance and promotion are separate observations.

## Three records at unchanged sizes

Compare the records at the end of [012](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-012/concepts/score-history.md#strict-limits-at-the-new-records) with those in 013. Each gain comes entirely from fewer cycles. At these fixed sizes, multiply the cycle saving by the proof size to find the Product improvement in cycle-bytes.

* **Base**, from Baker272 · [94c3aad6](../submissions/94c3aad6.md) to newjordan · [98b47203](../submissions/98b47203.md). Opening fell by 375 cycles, saving 27,059,625 cycle-bytes.
* **64→32**, from Baker272 · [9c1109cf](../submissions/9c1109cf.md) to newjordan · [5011b019](../submissions/5011b019.md). Opening fell by 256 cycles, saving 17,084,416 cycle-bytes.
* **96→32**, from GumbiiDigital · [2b262138](../submissions/2b262138.md) to newjordan · [cf25be73](../submissions/cf25be73.md). Opening fell by one and commitment by 8,321 cycles, saving 577,155,666 cycle-bytes.

### Strict limits at the new records

To beat a Product score `S` with a positive whole byte count `b`, the largest permitted total is `(S − 1) // b` cycles. One more cycle ties or loses. The last three columns use **b − 1, b and b + 1 bytes**, respectively. Recheck the live record before using the cap.

| Price | Current record | b in bytes | Score in cycle-bytes | One byte less | Same bytes | One byte more |
|---|---|---:|---:|---:|---:|---:|
| Base | newjordan · [98b47203](../submissions/98b47203.md) | 72,159 | 36,297,367,215,294 | 503,026,237 | 503,019,265 | 503,012,295 |
| 64→32 | newjordan · [5011b019](../submissions/5011b019.md) | 66,736 | 79,798,183,090,368 | 1,195,747,105 | 1,195,729,187 | 1,195,711,270 |
| 96→32 | newjordan · [cf25be73](../submissions/cf25be73.md) | 69,353 | 57,985,422,798,709 | 836,103,108 | 836,091,052 | 836,078,997 |

At 69,353 bytes, 836,091,053 cycles ties the new 96→32 record. With one more byte, breaking that record requires at least **12,056 fewer cycles**. Repeating the full 8,322-cycle saving of this edition would fall short by 3,734. With one byte less, even 836,103,108 cycles beats the same record.

### Four promotions by price

The prior result in each row is the best accepted score published on that track before the new score. In each case it also led at filing and was the last completed promotion before the new one. On 96→32 the first change is entirely in opening, the second entirely in commitment. The earlier [Base exception](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-011/submissions/d5a586e3.md) remains accepted without a completed promotion.

| Price | Promoted | Prior | Commit | Opening | Total cycles | Saved |
|---|---|---|---:|---:|---:|---:|
| Base | newjordan · [98b47203](../submissions/98b47203.md) | Baker272 · [94c3aad6](../submissions/94c3aad6.md) | 502,898,823 | 120,443 | 503,019,266 | 375 |
| 64→32 | newjordan · [5011b019](../submissions/5011b019.md) | Baker272 · [9c1109cf](../submissions/9c1109cf.md) | 1,195,641,244 | 87,944 | 1,195,729,188 | 256 |
| 96→32 | newjordan · [b103cf1e](../submissions/b103cf1e.md) | GumbiiDigital · [2b262138](../submissions/2b262138.md) | 836,008,090 | 91,284 | 836,099,374 | 1 |
| 96→32 | newjordan · [cf25be73](../submissions/cf25be73.md) | newjordan · [b103cf1e](../submissions/b103cf1e.md) | 835,999,769 | 91,284 | 836,091,053 | 8,321 |

The four promotions moved the shared Product source from [70de6c5c](https://github.com/Layr-Labs/commit.golf/commit/70de6c5ce4f358ad7e5b01c4d25acac4c8094101) to [24857ee7](https://github.com/Layr-Labs/commit.golf/commit/24857ee76735266c40c1d66402e54167b6c628c1). The benchmark manifest, README and rules stayed identical. The metric and promoted commits differ in three cases. In all four, the editable directory tree was unchanged from measurement to promotion. Where no evaluator revision is reported it remains unknown.

### Match the scoring rule first

At the Product record size, which Pareto result has the fewest cycles among all accepted proofs that fit? Each row uses the same price on both tracks. The gap is the Pareto total minus the Product total.

| Price | Bytes | Product | Cycles | Pareto | Cycles | Gap |
|---|---:|---|---:|---|---:|---:|
| Base | 72,159 | newjordan · [98b47203](../submissions/98b47203.md) | 503,019,266 | newjordan · [4188f8e6](../submissions/4188f8e6.md) | 503,019,266 | 0 |
| 64→32 | 66,736 | newjordan · [5011b019](../submissions/5011b019.md) | 1,195,729,188 | newjordan · [078a85bc](../submissions/078a85bc.md) | 1,195,729,188 | 0 |
| 96→32 | 69,353 | newjordan · [cf25be73](../submissions/cf25be73.md) | 836,091,053 | newjordan · [d01a26a7](../submissions/d01a26a7.md) | 836,091,053 | 0 |

**Same costs under two rules.** At each of these three sizes the Pareto fit now matches the Product record. On 64→32, the old Pareto fit Baker272 · [a8cd3a5d](../submissions/a8cd3a5d.md) cost 919 cycles more than the old Product record. This explains why that Pareto interval improved by 1,175 cycles while Product improved by 256.

There is also an earlier 96→32 pair, newjordan · [b103cf1e](../submissions/b103cf1e.md) and newjordan · [d84b2b2b](../submissions/d84b2b2b.md). Each cost 836,099,374 cycles at 69,353 bytes. Across all four pairs, compare the Git trees of the respective editable directories at the metric commits. Each pair has distinct submission IDs and commits but the same public submitter, artifact digest, commitment and opening counts, byte count, editable tree and set of proposed dependencies. This is useful for checking how the two scoring rules treat the same costs. It does not prove independent reproduction or verified ancestry.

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

Across all 20 scored rejections, the reconstructed reference moves between creation and publication for 12. Of the full group, 9 would beat their creation-time value. At score publication 2 tie and 18 are higher. All 252 accepted Product records improve on their own publication-time reference.

## Reconstructing the reference

Sort one Product track by `scorePublishedAt`. For each event take the minimum of strictly earlier accepted scores or the stated benchmark baseline before the first acceptance. Repeat at `createdAt`. Report the difference as current score minus that reference. Positive means more costly. Never put a rejected cost into the next reference. See [the independent calculation](../overview/02-reproduce.md).

A second clock matters. On 96→32 Product, [4fc1fdc6](../submissions/4fc1fdc6.md) by `AdamGagol` published at 2026-11-26T06:54:47.470Z, then finished promotion at 2026-11-26T06:57:44.945Z. In between, [cfff5595](../submissions/cfff5595.md) by `0xplemonade` published at 2026-11-26T06:57:33.054Z. Its reference is 66,295,044,031,488 by publication and 66,447,511,226,368 by completed promotion. It beats both. These are reconstructions from public times. Only the platform determines the actual decision order.
