---
id: score-history
title: "Which score was in force?"
role: concept
status: verified
cites: []
submissions: [e4dba477-2eb4-4b8c-80a2-4776815355e0, 1ed9f67f-3d2d-46f9-a757-06d30455efba, 873129e3-e77d-48a6-bc20-cb3646f2bf49, f2d41ee4-0519-4b7d-8ec5-e718d835440c, 804b758d-c744-4801-8f08-5ba4dd906977, 4fc1fdc6-26fd-4076-b7ed-b26c811d222f, cfff5595-2e68-4bde-a1fd-196b03e609e7, 28db920a-79f6-43ed-a8a9-f8b15fb14cc9, 701885d1-71e5-4f3f-897a-bcc8416d0a81, 91dc2980-8134-41be-a6e3-bf79a1ba2b24, 685d0335-7974-44af-959d-64dfdb0853e3, d3ae78e2-bc07-4e53-b36d-c89bdc3cab46, 65851e95-ff3c-44cf-b5ce-18a82d84b47a, a11a3771-d080-4db9-8834-3034b8dc046d, 259b16e9-8af8-4ad0-8479-33fe666da3ec, 672cc0a6-d218-409c-95ea-97fd15b4eb75]
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: concepts/revisions.md }
---

# Which score was in force?

[Commit Golf · 018](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/018/)

A Product submission can spend long enough in the queue for the reference score to move. A claimed cost, an official cost, acceptance and promotion are separate observations.

## Three records at unchanged sizes

Only the Base Product record moved since [017](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-017/concepts/score-history.md). At 8 cycles per permutation, newjordan · [701885d1](../submissions/701885d1.md) and GumbiiDigital · [28db920a](../submissions/28db920a.md) both spent 502,897,632 cycles on commitment at 72,159 bytes. Opening fell from 110,074 to 109,819 cycles. That **255-cycle** saving reduced the product by **18,400,545 cycle-bytes**. Both 30-cycle records held.

### Strict limits at the new records

For Product score S and positive whole byte count b, the greatest total cycles that strictly beat S are the integer quotient of (S − 1) divided by b. The three right columns repeat that test one byte below, at, and one above the measured size. A further cycle at each stated bound would tie or lose.

| Price | Record in 018 | b in bytes | Score in cycle-bytes | One byte less | Same bytes | One byte more |
|---|---|---:|---:|---:|---:|---:|
| Base | GumbiiDigital · [28db920a](../submissions/28db920a.md) | 72,159 | 36,296,514,656,709 | 503,014,421 | 503,007,450 | 503,000,480 |
| 64→32 | GumbiiDigital · [685d0335](../submissions/685d0335.md) | 66,736 | 79,798,092,062,464 | 1,195,745,741 | 1,195,727,823 | 1,195,709,906 |
| 96→32 | GumbiiDigital · [d3ae78e2](../submissions/d3ae78e2.md) | 69,353 | 57,984,184,362,188 | 836,085,251 | 836,073,195 | 836,061,140 |

On Base, dropping one byte permits **6,970 extra cycles**, while adding a byte requires **6,971 fewer**. Those magnitudes differ by one. Using 503,000,481 cycles at 72,160 bytes would already lose. On 64→32 and 96→32, one extra byte requires 17,918 and 12,056 fewer cycles respectively. Recheck the live records before using these limits.

### One new promotion

On 30 December UTC the Base Product filing arrived at 03:14:02.265. Yukon published its score at 04:20:25.601 and recorded promotion at 04:20:29.060. The three reference points agree on newjordan · [701885d1](../submissions/701885d1.md) as the previous result. The [submitted revision](https://github.com/Layr-Labs/commit.golf/commit/9b73c28540d725f4409ca783563e22e1a27e7be4) is also the measured and promoted revision. The separate evaluated commit is absent. Only `submission/` changed from the [previous source](https://github.com/Layr-Labs/commit.golf/commit/0f1f825922b5f36cab696f1e6b088c07ee9421d0). Pricing and benchmark rules held.

| Price | Promoted | Prior | Commit | Opening | Total cycles | Saved |
|---|---|---|---:|---:|---:|---:|
| Base | GumbiiDigital · [28db920a](../submissions/28db920a.md) | newjordan · [701885d1](../submissions/701885d1.md) | 502,897,632 | 109,819 | 503,007,451 | 255 |

### Match the scoring rule first

At the Product record size, which Pareto result has the fewest cycles among all accepted proofs that fit? Each row uses the same price on both tracks. The gap is the Pareto total minus the Product total.

| Price | Bytes | Product | Cycles | Pareto | Cycles | Gap |
|---|---:|---|---:|---|---:|---:|
| Base | 72,159 | GumbiiDigital · [28db920a](../submissions/28db920a.md) | 503,007,451 | GumbiiDigital · [65851e95](../submissions/65851e95.md) | 503,007,451 | 0 |
| 64→32 | 66,736 | GumbiiDigital · [685d0335](../submissions/685d0335.md) | 1,195,727,824 | GumbiiDigital · [a11a3771](../submissions/a11a3771.md) | 1,195,727,824 | 0 |
| 96→32 | 69,353 | GumbiiDigital · [d3ae78e2](../submissions/d3ae78e2.md) | 836,073,196 | GumbiiDigital · [259b16e9](../submissions/259b16e9.md) | 836,073,196 | 0 |

All three pairs match on commitment, opening, size and reported artifact digest. Compare the editable directories at the two measured commits. For 64→32, only the README differs among 504 paths. Count each pair once when comparing implementations. None of these matches establishes independent reproduction.

| Price | Product tree | Pareto tree | Comparison | Both | Product only | Pareto only |
|---|---|---|---|---:|---:|---:|
| Base | [28db920a](https://github.com/Layr-Labs/commit.golf/tree/9b73c28540d725f4409ca783563e22e1a27e7be4/submission) | [65851e95](https://github.com/Layr-Labs/commit.golf/tree/16f9544eb1c6309c3994b2fb17b9aff63b1c8199/submission-pareto) | Same | 1 | 1 | 2 |
| 64→32 | [685d0335](https://github.com/Layr-Labs/commit.golf/tree/cfed239ccad758f3fc1a2b9546a274dbdbec2644/submission-commit-golf-64-32-product) | [a11a3771](https://github.com/Layr-Labs/commit.golf/tree/fb0176e25aaf6070fa2124b2536ba7bbdc7c153e/submission-commit-golf-64-32-pareto) | README differs | 5 | 0 | 0 |
| 96→32 | [d3ae78e2](https://github.com/Layr-Labs/commit.golf/tree/83ea4170edec11e25b4669d3a439b1fb52538773/submission-commit-golf-96-32-product) | [259b16e9](https://github.com/Layr-Labs/commit.golf/tree/027a1cc57ea2b16105f6dddb1938487da1823315/submission-commit-golf-96-32-pareto) | Same | 6 | 0 | 0 |

The last three columns count distinct IDs in the two sets of pending declarations. In Base the [Product filing](https://api.yukon.org/api/submissions/28db920a-79f6-43ed-a8a9-f8b15fb14cc9/attribution) and [Pareto filing](https://api.yukon.org/api/submissions/65851e95-ff3c-44cf-b5ce-18a82d84b47a/attribution) both name newjordan · [701885d1](../submissions/701885d1.md). Product also names GumbiiDigital · [91dc2980](../submissions/91dc2980.md). Pareto also names GumbiiDigital · [281c6de3](../submissions/281c6de3.md) and newjordan · [672cc0a6](../submissions/672cc0a6.md). Keep the credit for both filings. At capture these **five pending additions named four distinct submissions**. Neither filing had a verified parent.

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

Across all 20 scored rejections, the reconstructed reference moves between creation and publication for 12. Of the full group, 9 would beat their creation-time value. At score publication 2 tie and 18 are higher. All 264 accepted Product records improve on their own publication-time reference.

## Reconstructing the reference

Sort one Product track by `scorePublishedAt`. For each event take the minimum of strictly earlier accepted scores or the stated benchmark baseline before the first acceptance. Repeat at `createdAt`. Report the difference as current score minus that reference. Positive means more costly. Never put a rejected cost into the next reference. See [the independent calculation](../overview/02-reproduce.md).

A second clock matters. On 96→32 Product, [4fc1fdc6](../submissions/4fc1fdc6.md) by `AdamGagol` published at 2026-11-26T06:54:47.470Z, then finished promotion at 2026-11-26T06:57:44.945Z. In between, [cfff5595](../submissions/cfff5595.md) by `0xplemonade` published at 2026-11-26T06:57:33.054Z. Its reference is 66,295,044,031,488 by publication and 66,447,511,226,368 by completed promotion. It beats both. These are reconstructions from public times. Only the platform determines the actual decision order.
