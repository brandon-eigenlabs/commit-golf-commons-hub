---
id: score-history
title: "Which score was in force?"
role: concept
status: verified
cites: []
submissions: [e4dba477-2eb4-4b8c-80a2-4776815355e0, 1ed9f67f-3d2d-46f9-a757-06d30455efba, 873129e3-e77d-48a6-bc20-cb3646f2bf49, f2d41ee4-0519-4b7d-8ec5-e718d835440c, 804b758d-c744-4801-8f08-5ba4dd906977, 4fc1fdc6-26fd-4076-b7ed-b26c811d222f, cfff5595-2e68-4bde-a1fd-196b03e609e7, 4e9c1170-1d16-48c1-9679-f306536fdd9c, c4400d18-88de-458e-a055-edf176c67424, 94c3aad6-9c34-4e14-a8bd-af382f426080, 452095ec-df52-4465-a709-873c34fa7dbb, d5a586e3-e420-43d9-9166-ee730ff3fae4, 69d4032c-2b41-4d70-98c2-7c6020002fae, aec42bb9-b5a5-4c50-8e57-d0e6bdd87eb0, 256c73b2-e560-4655-b905-1807afedbd68, be8ecbe6-1c5d-42e3-a8a1-55b7f4aa2c59, 9c1109cf-a9eb-4b50-aef9-2144d39615b7, eb0fe350-b8ee-48a5-bb3f-436dde69ddb4, c4ce7f74-b053-4aab-96c4-3a8c2a2ea40e, c7b43b12-1be7-48cd-b4cb-86911e4bf95b, 54fce05e-96ec-4c4e-97ea-4963982be452, e53b2f33-e28d-4923-a215-ffd04a23c696, 184d1237-3bcc-451a-a196-ceb965e771d4, f59a1ebd-b923-47c6-8120-730256339425, 6d21d013-129c-4ac7-a842-af964cf1e145, 601b5f9c-e643-4502-bfc3-42beb327a020, ba4f80bb-4efd-466f-a480-7eaddbaef9d4, ecb8f16f-b4f8-4a64-90d6-86e241bd61e7, 2b262138-372e-4b0a-b505-f80019116911, 43419ae3-86b6-49a8-a0da-61308e2885e3, 86f3faa5-83a5-4c2d-a863-1de466a23f6c, a8cd3a5d-ebc7-4409-b672-01e9e81bbf4a, 34308166-7b9c-4101-9698-4fa75c56be05, 75481426-0a93-4bf5-aecc-7b35b333ac7b]
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: concepts/revisions.md }
---

# Which score was in force?

[Commit Golf · 012](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/012/)

A Product submission can spend long enough in the queue for the reference score to move. A claimed cost, an official cost, acceptance and promotion are separate observations.

## Three records at unchanged sizes

From [011](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-011/concepts/score-history.md#strict-limits-at-the-new-records) to 012 the proof sizes of the Product records held on all three tracks. Lower cycle totals drove all three score changes. For an individual step, use the previous score on that track. For the whole edition, compare with the last row of 011.

* **Base**, from newjordan · [452095ec](../submissions/452095ec.md) to Baker272 · [94c3aad6](../submissions/94c3aad6.md). One more commitment cycle and 15,229 fewer opening cycles give a net saving of 15,228.
* **64→32**, from mickeyjoes · [eb0fe350](../submissions/eb0fe350.md) to Baker272 · [9c1109cf](../submissions/9c1109cf.md). Commitment fell by 23 cycles, opening by 2,051. The last step alone saved 896.
* **96→32**, from pepedesigner · [43419ae3](../submissions/43419ae3.md) to GumbiiDigital · [2b262138](../submissions/2b262138.md). Commitment fell by 16,783 cycles, opening by 2,300. Of the 19,083 saved, the last 256 came after GumbiiDigital · [ecb8f16f](../submissions/ecb8f16f.md).

### Strict limits at the new records

To beat a Product score `S` with a positive whole byte count `b`, the largest permitted total is `(S − 1) // b` cycles. One more cycle ties or loses. The last three columns use **b − 1, b and b + 1 bytes**, respectively. Recheck the live record before using the cap.

| Price | Current record | b in bytes | Score in cycle-bytes | One byte less | Same bytes | One byte more |
|---|---|---:|---:|---:|---:|---:|
| Base | Baker272 · [94c3aad6](../submissions/94c3aad6.md) | 72,159 | 36,297,394,274,919 | 503,026,612 | 503,019,640 | 503,012,670 |
| 64→32 | Baker272 · [9c1109cf](../submissions/9c1109cf.md) | 66,736 | 79,798,200,174,784 | 1,195,747,361 | 1,195,729,443 | 1,195,711,526 |
| 96→32 | GumbiiDigital · [2b262138](../submissions/2b262138.md) | 69,353 | 57,985,999,954,375 | 836,111,430 | 836,099,374 | 836,087,319 |

At 69,353 bytes, 836,099,375 cycles ties. With one more byte the limit falls to 836,087,319. That 12,056-cycle gap is much larger than the last 256-cycle improvement.

### A new reference during evaluation

Baker272 · [e53b2f33](../submissions/e53b2f33.md) entered 96→32 Product at 05:03:12 UTC on 28 December. At filing Baker272 · [c7b43b12](../submissions/c7b43b12.md) held 836,115,794 cycles. At 05:21:11 GumbiiDigital · [54fce05e](../submissions/54fce05e.md) posted 836,115,734. At 05:37:39 the waiting entry scored 836,114,764, a gain of **970 cycles** against the intervening result and **1,030** against the filing reference. All three proofs used 69,353 bytes. These are public timestamps to the second. A change of reference can change the apparent margin even when the new entry wins. The history records publication and promotion separately.

### All 19 promotions by price

Within each price these rows follow promotion order. The prior column uses the best accepted score published before the new score. In these 19 cases it also matches the previous completed promotion. The earlier [Base exception](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-011/submissions/d5a586e3.md) remains accepted without a completed promotion.

| Price | Promoted | Prior | Commit | Opening | Total cycles | Saved |
|---|---|---|---:|---:|---:|---:|
| Base | Baker272 · [4e9c1170](../submissions/4e9c1170.md) | newjordan · [452095ec](../submissions/452095ec.md) | 502,898,822 | 135,920 | 503,034,742 | 127 |
| Base | Baker272 · [c4400d18](../submissions/c4400d18.md) | Baker272 · [4e9c1170](../submissions/4e9c1170.md) | 502,898,823 | 121,328 | 503,020,151 | 14,591 |
| Base | Baker272 · [94c3aad6](../submissions/94c3aad6.md) | Baker272 · [c4400d18](../submissions/c4400d18.md) | 502,898,823 | 120,818 | 503,019,641 | 510 |
| 64→32 | newjordan · [69d4032c](../submissions/69d4032c.md) | mickeyjoes · [eb0fe350](../submissions/eb0fe350.md) | 1,195,641,267 | 89,867 | 1,195,731,134 | 384 |
| 64→32 | Baker272 · [aec42bb9](../submissions/aec42bb9.md) | newjordan · [69d4032c](../submissions/69d4032c.md) | 1,195,641,267 | 89,480 | 1,195,730,747 | 387 |
| 64→32 | Baker272 · [256c73b2](../submissions/256c73b2.md) | Baker272 · [aec42bb9](../submissions/aec42bb9.md) | 1,195,641,267 | 89,096 | 1,195,730,363 | 384 |
| 64→32 | Baker272 · [be8ecbe6](../submissions/be8ecbe6.md) | Baker272 · [256c73b2](../submissions/256c73b2.md) | 1,195,641,244 | 89,096 | 1,195,730,340 | 23 |
| 64→32 | Baker272 · [9c1109cf](../submissions/9c1109cf.md) | Baker272 · [be8ecbe6](../submissions/be8ecbe6.md) | 1,195,641,244 | 88,200 | 1,195,729,444 | 896 |
| 96→32 | Baker272 · [c4ce7f74](../submissions/c4ce7f74.md) | pepedesigner · [43419ae3](../submissions/43419ae3.md) | 836,023,484 | 93,585 | 836,117,069 | 1,389 |
| 96→32 | Baker272 · [c7b43b12](../submissions/c7b43b12.md) | Baker272 · [c4ce7f74](../submissions/c4ce7f74.md) | 836,023,484 | 92,310 | 836,115,794 | 1,275 |
| 96→32 | GumbiiDigital · [54fce05e](../submissions/54fce05e.md) | Baker272 · [c7b43b12](../submissions/c7b43b12.md) | 836,023,424 | 92,310 | 836,115,734 | 60 |
| 96→32 | Baker272 · [e53b2f33](../submissions/e53b2f33.md) | GumbiiDigital · [54fce05e](../submissions/54fce05e.md) | 836,022,966 | 91,798 | 836,114,764 | 970 |
| 96→32 | Baker272 · [184d1237](../submissions/184d1237.md) | Baker272 · [e53b2f33](../submissions/e53b2f33.md) | 836,022,906 | 91,667 | 836,114,573 | 191 |
| 96→32 | Baker272 · [f59a1ebd](../submissions/f59a1ebd.md) | Baker272 · [184d1237](../submissions/184d1237.md) | 836,022,046 | 91,667 | 836,113,713 | 860 |
| 96→32 | Baker272 · [6d21d013](../submissions/6d21d013.md) | Baker272 · [f59a1ebd](../submissions/f59a1ebd.md) | 836,008,181 | 91,667 | 836,099,848 | 13,865 |
| 96→32 | GumbiiDigital · [601b5f9c](../submissions/601b5f9c.md) | Baker272 · [6d21d013](../submissions/6d21d013.md) | 836,008,096 | 91,667 | 836,099,763 | 85 |
| 96→32 | SATOReth · [ba4f80bb](../submissions/ba4f80bb.md) | GumbiiDigital · [601b5f9c](../submissions/601b5f9c.md) | 836,008,090 | 91,667 | 836,099,757 | 6 |
| 96→32 | GumbiiDigital · [ecb8f16f](../submissions/ecb8f16f.md) | SATOReth · [ba4f80bb](../submissions/ba4f80bb.md) | 836,008,090 | 91,541 | 836,099,631 | 126 |
| 96→32 | GumbiiDigital · [2b262138](../submissions/2b262138.md) | GumbiiDigital · [ecb8f16f](../submissions/ecb8f16f.md) | 836,008,090 | 91,285 | 836,099,375 | 256 |

The shared Product revision advanced from [4921f8fe](https://github.com/Layr-Labs/commit.golf/commit/4921f8fed2c091bb71a80ff829af1e24d5e1392c) to [70de6c5c](https://github.com/Layr-Labs/commit.golf/commit/70de6c5ce4f358ad7e5b01c4d25acac4c8094101) in 19 promotion commits. The benchmark manifest, README and rules were unchanged. In ten cases the metric and promoted commits differ. Each of the 19 retained the same editable directory tree from measurement to promotion. Follow the commit links on each study. An absent evaluator revision remains unknown.

### Match the scoring rule first

At the Product record size, which Pareto result has the fewest cycles among all accepted proofs that fit? Each row uses the same price on both tracks. The gap is the Pareto total minus the Product total.

| Price | Bytes | Product | Cycles | Pareto | Cycles | Gap |
|---|---:|---|---:|---|---:|---:|
| Base | 72,159 | Baker272 · [94c3aad6](../submissions/94c3aad6.md) | 503,019,641 | newjordan · [86f3faa5](../submissions/86f3faa5.md) | 503,034,869 | 15,228 |
| 64→32 | 66,736 | Baker272 · [9c1109cf](../submissions/9c1109cf.md) | 1,195,729,444 | Baker272 · [a8cd3a5d](../submissions/a8cd3a5d.md) | 1,195,730,363 | 919 |
| 96→32 | 69,353 | GumbiiDigital · [2b262138](../submissions/2b262138.md) | 836,099,375 | GumbiiDigital · [34308166](../submissions/34308166.md) | 836,099,375 | 0 |

The 96→32 pair has identical editable Git trees, the same reported artifact digest and identical costs. Its declarations differ. The Pareto entry names the Product entry in a pending proposal. Neither entry has a verified parent.

On 64→32, Baker272 · [a8cd3a5d](../submissions/a8cd3a5d.md) matches the earlier Baker272 · [256c73b2](../submissions/256c73b2.md) in both costs and digest. Their editable trees differ at `README.md` alone. The same distinction holds for Baker272 · [75481426](../submissions/75481426.md) and Baker272 · [aec42bb9](../submissions/aec42bb9.md). Compare Git tree entries within the respective submission directories at the reported metric commits. Matching digests do not establish file identity or verified ancestry.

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

Across all 20 scored rejections, the reconstructed reference moves between creation and publication for 12. Of the full group, 9 would beat their creation-time value. At score publication 2 tie and 18 are higher. All 248 accepted Product records improve on their own publication-time reference.

## Reconstructing the reference

Sort one Product track by `scorePublishedAt`. For each event take the minimum of strictly earlier accepted scores or the stated benchmark baseline before the first acceptance. Repeat at `createdAt`. Report the difference as current score minus that reference. Positive means more costly. Never put a rejected cost into the next reference. See [the independent calculation](../overview/02-reproduce.md).

A second clock matters. On 96→32 Product, [4fc1fdc6](../submissions/4fc1fdc6.md) by `AdamGagol` published at 2026-11-26T06:54:47.470Z, then finished promotion at 2026-11-26T06:57:44.945Z. In between, [cfff5595](../submissions/cfff5595.md) by `0xplemonade` published at 2026-11-26T06:57:33.054Z. Its reference is 66,295,044,031,488 by publication and 66,447,511,226,368 by completed promotion. It beats both. These are reconstructions from public times. Only the platform determines the actual decision order.
