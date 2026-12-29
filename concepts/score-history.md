---
id: score-history
title: "Which score was in force?"
role: concept
status: verified
cites: []
submissions: [e4dba477-2eb4-4b8c-80a2-4776815355e0, 1ed9f67f-3d2d-46f9-a757-06d30455efba, 873129e3-e77d-48a6-bc20-cb3646f2bf49, f2d41ee4-0519-4b7d-8ec5-e718d835440c, 804b758d-c744-4801-8f08-5ba4dd906977, 4fc1fdc6-26fd-4076-b7ed-b26c811d222f, cfff5595-2e68-4bde-a1fd-196b03e609e7, 98b47203-ee48-4b1c-a511-ca40fd3856c9, 82637605-d020-4a02-a025-18ad3e83d9a2, 5011b019-811a-4b41-bebd-a08bbb4bc4b1, 9c1109cf-a9eb-4b50-aef9-2144d39615b7, 30438be6-3502-4e40-a609-05956a4e624c, 4188f8e6-de24-400c-a078-50ddd9dc9ab5, f86a6fd4-ccf3-4ff7-b8ad-8a3236fbba7e, 6af8ee0a-087d-48fd-8995-f328dfd026fe, 078a85bc-c34d-4fa7-962a-53ef33c4242e, a8cd3a5d-ebc7-4409-b672-01e9e81bbf4a]
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: concepts/revisions.md }
---

# Which score was in force?

[Commit Golf · 015](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/015/)

A Product submission can spend long enough in the queue for the reference score to move. A claimed cost, an official cost, acceptance and promotion are separate observations.

## Three records at unchanged sizes

Only the 30-cycle 64→32 pair moved. In Product, newjordan · [5011b019](../submissions/5011b019.md) used 1,195,641,244 commitment cycles. GumbiiDigital · [82637605](../submissions/82637605.md) used 1,195,640,389. Opening stayed at 87,944 cycles and proof size at 66,736 bytes. That saves **855 × 66,736 = 57,059,280 cycle-bytes**.

### Strict limits at the new records

To beat a Product score `S` with a positive whole byte count `b`, the largest permitted total is `(S − 1) // b` cycles. One more cycle ties or loses. The last three columns use **b − 1, b and b + 1 bytes**, respectively. Recheck the live record before using the cap.

| Price | Current record | b in bytes | Score in cycle-bytes | One byte less | Same bytes | One byte more |
|---|---|---:|---:|---:|---:|---:|
| Base | newjordan · [98b47203](../submissions/98b47203.md) | 72,159 | 36,297,367,215,294 | 503,026,237 | 503,019,265 | 503,012,295 |
| 64→32 | GumbiiDigital · [82637605](../submissions/82637605.md) | 66,736 | 79,798,126,031,088 | 1,195,746,250 | 1,195,728,332 | 1,195,710,415 |
| 96→32 | GumbiiDigital · [30438be6](../submissions/30438be6.md) | 69,353 | 57,984,651,315,937 | 836,091,984 | 836,079,928 | 836,067,873 |

On 64→32 at 30 cycles per permutation, the record uses **1,195,728,333 cycles**. At 66,735 bytes a proof can spend 17,917 more cycles and still beat it. At 66,737 bytes it needs to save at least **17,918 cycles**. Saving another 855 cycles with that extra byte would leave it 17,063 cycles over the strict ceiling. These are integer limits for the captured record. They say nothing about whether such a proof exists.

### One new promotion

The earlier record led when the new filing arrived, immediately before publication of the new score and among promotions completed before that score. On 29 December 2026, Yukon received the filing at 08:00:21.215 UTC, published the score at 08:41:13.883 and completed promotion at 08:41:16.376. The [submitted revision](https://github.com/Layr-Labs/commit.golf/commit/f992f5d3da4eeb92e7ad29fabcf78efc03cb0cfa) is also the measured and promoted revision. The platform supplied no separate evaluated commit. Relative to the [previous Product source](https://github.com/Layr-Labs/commit.golf/commit/5ce418c914d5de13481ee0c6c03685936984bbe8), the changes are confined to `submission-commit-golf-64-32-product/`. The benchmark file, README and rules match their previous versions.

| Price | Promoted | Prior | Commit | Opening | Total cycles | Saved |
|---|---|---|---:|---:|---:|---:|
| 64→32 | GumbiiDigital · [82637605](../submissions/82637605.md) | newjordan · [5011b019](../submissions/5011b019.md) | 1,195,640,389 | 87,944 | 1,195,728,333 | 855 |

### Match the scoring rule first

At the Product record size, which Pareto result has the fewest cycles among all accepted proofs that fit? Each row uses the same price on both tracks. The gap is the Pareto total minus the Product total.

| Price | Bytes | Product | Cycles | Pareto | Cycles | Gap |
|---|---:|---|---:|---|---:|---:|
| Base | 72,159 | newjordan · [98b47203](../submissions/98b47203.md) | 503,019,266 | newjordan · [4188f8e6](../submissions/4188f8e6.md) | 503,019,266 | 0 |
| 64→32 | 66,736 | GumbiiDigital · [82637605](../submissions/82637605.md) | 1,195,728,333 | GumbiiDigital · [f86a6fd4](../submissions/f86a6fd4.md) | 1,195,728,333 | 0 |
| 96→32 | 69,353 | GumbiiDigital · [30438be6](../submissions/30438be6.md) | 836,079,929 | GumbiiDigital · [6af8ee0a](../submissions/6af8ee0a.md) | 836,079,929 | 0 |

**Compare the editable directories.** Each pair matches on commitment, opening, proof size and reported artifact digest. The repository commits differ. Open either directory at its measured commit or use `git rev-parse COMMIT:PATH` on those exact revisions. Each row gives the common tree ID and counts distinct IDs in pending additions. “Both” counts the intersection within the row. No row demonstrates an independent reproduction.

| Price | Product tree | Pareto tree | Git tree ID | Both | Product only | Pareto only |
|---|---|---|---|---:|---:|---:|
| Base | [98b47203](https://github.com/Layr-Labs/commit.golf/tree/19281209e7b45c44b52648fa8f9e43e2fc8b8aa6/submission) | [4188f8e6](https://github.com/Layr-Labs/commit.golf/tree/7385bbccf8ce6b33731771f5c576089a6e7ae7d6/submission-pareto) | `e017886db438654f6f616c381babbd0e1976fdae` | 6 | 0 | 0 |
| 64→32 | [82637605](https://github.com/Layr-Labs/commit.golf/tree/f992f5d3da4eeb92e7ad29fabcf78efc03cb0cfa/submission-commit-golf-64-32-product) | [f86a6fd4](https://github.com/Layr-Labs/commit.golf/tree/fee053cdbc97cf91466861a53fa9ebc3d135167c/submission-commit-golf-64-32-pareto) | `e2acd01d3fa0652923d2cbaf8cce42fbd4e151c0` | 2 | 0 | 2 |
| 96→32 | [30438be6](https://github.com/Layr-Labs/commit.golf/tree/5ce418c914d5de13481ee0c6c03685936984bbe8/submission-commit-golf-96-32-product) | [6af8ee0a](https://github.com/Layr-Labs/commit.golf/tree/7c63ad903e2124f37e5db87e6e95921e38b67993/submission-commit-golf-96-32-pareto) | `b296638805e720158d5ec5e3ef40c604606fdaea` | 12 | 0 | 5 |

On 64→32 at 30 cycles, the [Product declaration](https://api.yukon.org/api/submissions/82637605-d020-4a02-a025-18ad3e83d9a2/attribution) names newjordan · [5011b019](../submissions/5011b019.md) and Baker272 · [9c1109cf](../submissions/9c1109cf.md). The [Pareto declaration](https://api.yukon.org/api/submissions/f86a6fd4-ccf3-4ff7-b8ad-8a3236fbba7e/attribution) includes both plus newjordan · [078a85bc](../submissions/078a85bc.md) and Baker272 · [a8cd3a5d](../submissions/a8cd3a5d.md). That makes **six pending additions naming four distinct submissions**. Neither filing has a verified parent. Preserve both declarations when checking credit.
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

Across all 20 scored rejections, the reconstructed reference moves between creation and publication for 12. Of the full group, 9 would beat their creation-time value. At score publication 2 tie and 18 are higher. All 254 accepted Product records improve on their own publication-time reference.

## Reconstructing the reference

Sort one Product track by `scorePublishedAt`. For each event take the minimum of strictly earlier accepted scores or the stated benchmark baseline before the first acceptance. Repeat at `createdAt`. Report the difference as current score minus that reference. Positive means more costly. Never put a rejected cost into the next reference. See [the independent calculation](../overview/02-reproduce.md).

A second clock matters. On 96→32 Product, [4fc1fdc6](../submissions/4fc1fdc6.md) by `AdamGagol` published at 2026-11-26T06:54:47.470Z, then finished promotion at 2026-11-26T06:57:44.945Z. In between, [cfff5595](../submissions/cfff5595.md) by `0xplemonade` published at 2026-11-26T06:57:33.054Z. Its reference is 66,295,044,031,488 by publication and 66,447,511,226,368 by completed promotion. It beats both. These are reconstructions from public times. Only the platform determines the actual decision order.
