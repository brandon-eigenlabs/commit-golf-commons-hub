---
id: score-history
title: "Which score was in force?"
role: concept
status: verified
cites: []
submissions: [e4dba477-2eb4-4b8c-80a2-4776815355e0, 1ed9f67f-3d2d-46f9-a757-06d30455efba, 873129e3-e77d-48a6-bc20-cb3646f2bf49, f2d41ee4-0519-4b7d-8ec5-e718d835440c, 804b758d-c744-4801-8f08-5ba4dd906977, 4fc1fdc6-26fd-4076-b7ed-b26c811d222f, cfff5595-2e68-4bde-a1fd-196b03e609e7, 91dc2980-8134-41be-a6e3-bf79a1ba2b24, 98b47203-ee48-4b1c-a511-ca40fd3856c9, 0edaa4ff-7b51-4550-853c-417bbde96e32, 452095ec-df52-4465-a709-873c34fa7dbb, 4e9c1170-1d16-48c1-9679-f306536fdd9c, 94c3aad6-9c34-4e14-a8bd-af382f426080, c4400d18-88de-458e-a055-edf176c67424, 82637605-d020-4a02-a025-18ad3e83d9a2, 30438be6-3502-4e40-a609-05956a4e624c, 281c6de3-2256-46e2-a3a8-2d02ca216545, f86a6fd4-ccf3-4ff7-b8ad-8a3236fbba7e, 6af8ee0a-087d-48fd-8995-f328dfd026fe, 4188f8e6-de24-400c-a078-50ddd9dc9ab5]
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: concepts/revisions.md }
---

# Which score was in force?

[Commit Golf · 016](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/016/)

A Product submission can spend long enough in the queue for the reference score to move. A claimed cost, an official cost, acceptance and promotion are separate observations.

## Three records at unchanged sizes

Only Base moved. At 8 cycles per permutation, newjordan · [98b47203](../submissions/98b47203.md) used 502,898,823 commitment cycles. GumbiiDigital · [91dc2980](../submissions/91dc2980.md) used 502,897,375. Opening stayed at 120,443 cycles and size at 72,159 bytes. That saves **1,448 × 72,159 = 104,486,232 cycle-bytes**. The score here uses the reported total cycles times proof bytes. The total already includes the opening at this price.

### Strict limits at the new records

To beat a Product score `S` with a positive whole byte count `b`, the largest permitted total is `(S − 1) // b` cycles. One more cycle ties or loses. The last three columns use **b − 1, b and b + 1 bytes**, respectively. Recheck the live record before using the cap.

| Price | Current record | b in bytes | Score in cycle-bytes | One byte less | Same bytes | One byte more |
|---|---|---:|---:|---:|---:|---:|
| Base | GumbiiDigital · [91dc2980](../submissions/91dc2980.md) | 72,159 | 36,297,262,729,062 | 503,024,789 | 503,017,817 | 503,010,847 |
| 64→32 | GumbiiDigital · [82637605](../submissions/82637605.md) | 66,736 | 79,798,126,031,088 | 1,195,746,250 | 1,195,728,332 | 1,195,710,415 |
| 96→32 | GumbiiDigital · [30438be6](../submissions/30438be6.md) | 69,353 | 57,984,651,315,937 | 836,091,984 | 836,079,928 | 836,067,873 |

The Base record uses **503,017,818 cycles**. At 72,158 bytes a proof can spend 6,971 more cycles and still beat it. At 72,160 bytes it must save at least **6,971 cycles**. A further saving equal to the latest 1,448 would still leave that larger proof 5,523 cycles above the strict ceiling. These are integer limits for the captured record. Whether a submission can reach them is open.

### One new promotion

The earlier Base record led when the new filing arrived, immediately before the new score and among promotions completed before that score. On 29 December 2026, Yukon received the filing at 19:23:37.228 UTC, published its score at 20:31:52.160 and completed promotion at 20:31:54.682. Both scores in this update arrived after the filing cutoff. The [submitted revision](https://github.com/Layr-Labs/commit.golf/commit/ddde390d246261794987e6be29d84d7dd16943b8) is also the measured and promoted revision. The platform supplied no separate evaluated commit for Product. Compared with the [previous Product source](https://github.com/Layr-Labs/commit.golf/commit/f992f5d3da4eeb92e7ad29fabcf78efc03cb0cfa), only `submission/` changed. The benchmark file, README and rules held.

| Price | Promoted | Prior | Commit | Opening | Total cycles | Saved |
|---|---|---|---:|---:|---:|---:|
| Base | GumbiiDigital · [91dc2980](../submissions/91dc2980.md) | newjordan · [98b47203](../submissions/98b47203.md) | 502,897,375 | 120,443 | 503,017,818 | 1,448 |

### Match the scoring rule first

At the Product record size, which Pareto result has the fewest cycles among all accepted proofs that fit? Each row uses the same price on both tracks. The gap is the Pareto total minus the Product total.

| Price | Bytes | Product | Cycles | Pareto | Cycles | Gap |
|---|---:|---|---:|---|---:|---:|
| Base | 72,159 | GumbiiDigital · [91dc2980](../submissions/91dc2980.md) | 503,017,818 | GumbiiDigital · [281c6de3](../submissions/281c6de3.md) | 503,017,818 | 0 |
| 64→32 | 66,736 | GumbiiDigital · [82637605](../submissions/82637605.md) | 1,195,728,333 | GumbiiDigital · [f86a6fd4](../submissions/f86a6fd4.md) | 1,195,728,333 | 0 |
| 96→32 | 69,353 | GumbiiDigital · [30438be6](../submissions/30438be6.md) | 836,079,929 | GumbiiDigital · [6af8ee0a](../submissions/6af8ee0a.md) | 836,079,929 | 0 |

**Compare the editable directories.** Each pair matches on commitment, opening, proof size and reported artifact digest. The repository commits differ. Open either directory at its measured commit or use `git rev-parse COMMIT:PATH` on those exact revisions. Each row gives the common tree ID and counts distinct IDs in pending additions. “Both” counts the intersection within the row. No row demonstrates an independent reproduction.

| Price | Product tree | Pareto tree | Git tree ID | Both | Product only | Pareto only |
|---|---|---|---|---:|---:|---:|
| Base | [91dc2980](https://github.com/Layr-Labs/commit.golf/tree/ddde390d246261794987e6be29d84d7dd16943b8/submission) | [281c6de3](https://github.com/Layr-Labs/commit.golf/tree/5d5da0cd18c311e5881f297fc00815bb49dd2c07/submission-pareto) | `caa2d038bd7cfcb72a8905015f8a045cfb90ae1f` | 6 | 0 | 1 |
| 64→32 | [82637605](https://github.com/Layr-Labs/commit.golf/tree/f992f5d3da4eeb92e7ad29fabcf78efc03cb0cfa/submission-commit-golf-64-32-product) | [f86a6fd4](https://github.com/Layr-Labs/commit.golf/tree/fee053cdbc97cf91466861a53fa9ebc3d135167c/submission-commit-golf-64-32-pareto) | `e2acd01d3fa0652923d2cbaf8cce42fbd4e151c0` | 2 | 0 | 2 |
| 96→32 | [30438be6](https://github.com/Layr-Labs/commit.golf/tree/5ce418c914d5de13481ee0c6c03685936984bbe8/submission-commit-golf-96-32-product) | [6af8ee0a](https://github.com/Layr-Labs/commit.golf/tree/7c63ad903e2124f37e5db87e6e95921e38b67993/submission-commit-golf-96-32-pareto) | `b296638805e720158d5ec5e3ef40c604606fdaea` | 12 | 0 | 5 |

**Who did the Base filings credit?** The [Product declaration](https://api.yukon.org/api/submissions/91dc2980-8134-41be-a6e3-bf79a1ba2b24/attribution) and the [Pareto declaration](https://api.yukon.org/api/submissions/281c6de3-2256-46e2-a3a8-2d02ca216545/attribution) both name newjordan · [98b47203](../submissions/98b47203.md), newjordan · [452095ec](../submissions/452095ec.md), newjordan · [0edaa4ff](../submissions/0edaa4ff.md), Baker272 · [4e9c1170](../submissions/4e9c1170.md), Baker272 · [c4400d18](../submissions/c4400d18.md) and Baker272 · [94c3aad6](../submissions/94c3aad6.md). Pareto also names newjordan · [4188f8e6](../submissions/4188f8e6.md), the previous fastest fit at this size. That makes **13 pending additions naming seven distinct submissions**. Neither filing has a verified parent. Preserve each declaration when checking credit.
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

Across all 20 scored rejections, the reconstructed reference moves between creation and publication for 12. Of the full group, 9 would beat their creation-time value. At score publication 2 tie and 18 are higher. All 255 accepted Product records improve on their own publication-time reference.

## Reconstructing the reference

Sort one Product track by `scorePublishedAt`. For each event take the minimum of strictly earlier accepted scores or the stated benchmark baseline before the first acceptance. Repeat at `createdAt`. Report the difference as current score minus that reference. Positive means more costly. Never put a rejected cost into the next reference. See [the independent calculation](../overview/02-reproduce.md).

A second clock matters. On 96→32 Product, [4fc1fdc6](../submissions/4fc1fdc6.md) by `AdamGagol` published at 2026-11-26T06:54:47.470Z, then finished promotion at 2026-11-26T06:57:44.945Z. In between, [cfff5595](../submissions/cfff5595.md) by `0xplemonade` published at 2026-11-26T06:57:33.054Z. Its reference is 66,295,044,031,488 by publication and 66,447,511,226,368 by completed promotion. It beats both. These are reconstructions from public times. Only the platform determines the actual decision order.
