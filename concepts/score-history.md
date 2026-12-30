---
id: score-history
title: "Which score was in force?"
role: concept
status: verified
cites: []
submissions: [e4dba477-2eb4-4b8c-80a2-4776815355e0, 1ed9f67f-3d2d-46f9-a757-06d30455efba, 873129e3-e77d-48a6-bc20-cb3646f2bf49, f2d41ee4-0519-4b7d-8ec5-e718d835440c, 804b758d-c744-4801-8f08-5ba4dd906977, 4fc1fdc6-26fd-4076-b7ed-b26c811d222f, cfff5595-2e68-4bde-a1fd-196b03e609e7, ed6b7c15-fefa-4ce7-b660-9233f79f5037, 701885d1-71e5-4f3f-897a-bcc8416d0a81, 91dc2980-8134-41be-a6e3-bf79a1ba2b24, 9f617512-a6a5-4f28-89a8-c9fda852e439, 8a82be08-c700-4ae8-9395-205f2a29591a, 685d0335-7974-44af-959d-64dfdb0853e3, 82637605-d020-4a02-a025-18ad3e83d9a2, cc9efaaa-219a-4598-b3fd-69917601f107, 8c581cf4-8bd2-4ef7-8dfc-61f1dcc2c384, d3ae78e2-bc07-4e53-b36d-c89bdc3cab46, 30438be6-3502-4e40-a609-05956a4e624c, 121f372c-0221-45e9-a17a-7ba47afb343a, 86885787-f808-48d8-82d7-011e21a6c2a1, 8915e1fe-0826-447c-886b-9787109a8d8a, ad83d0f4-f87c-434b-be3a-06cb90f640d6, 63de6654-58a8-473a-b9d9-de64f5d516c9, 672cc0a6-d218-409c-95ea-97fd15b4eb75, a11a3771-d080-4db9-8834-3034b8dc046d, 259b16e9-8af8-4ad0-8479-33fe666da3ec]
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: concepts/revisions.md }
---

# Which score was in force?

[Commit Golf · 017](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/017/)

A Product submission can spend long enough in the queue for the reference score to move. A claimed cost, an official cost, acceptance and promotion are separate observations.

## Three records at unchanged sizes

All three Product minima fell at the same byte counts as [016](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-016/concepts/score-history.md). A lower total can hide a more costly component. At the Base price of 8 cycles per permutation, GumbiiDigital · [91dc2980](../submissions/91dc2980.md) used 502,897,375 commitment and 120,443 opening cycles. The new record, newjordan · [701885d1](../submissions/701885d1.md), spent **257 more** on commitment but saved **10,369** on opening. At 72,159 bytes the net 10,112 cycles cut the product by **729,671,808 cycle-bytes**.

At 30 cycles per permutation, compare each track with its own previous price. On 64→32 the saving since 016 was 509 cycles, worth 33,968,624 cycle-bytes at 66,736 bytes. On 96→32 the saving was 6,733 cycles, worth 466,953,749 cycle-bytes at 69,353 bytes. In that last step newjordan · [8c581cf4](../submissions/8c581cf4.md) and GumbiiDigital · [d3ae78e2](../submissions/d3ae78e2.md) both spent 835,982,805 cycles on commitment. Opening fell from 91,284 to 90,391.

### Strict limits at the new records

For Product score S and positive whole byte count b, the greatest total cycles that strictly beat S are the integer quotient of (S − 1) divided by b. The three right columns repeat that test one byte below, at, and one above the measured size. A further cycle at each stated bound would tie or lose.

| Price | Record in 017 | b in bytes | Score in cycle-bytes | One byte less | Same bytes | One byte more |
|---|---|---:|---:|---:|---:|---:|
| Base | newjordan · [701885d1](../submissions/701885d1.md) | 72,159 | 36,296,533,057,254 | 503,014,676 | 503,007,705 | 503,000,735 |
| 64→32 | GumbiiDigital · [685d0335](../submissions/685d0335.md) | 66,736 | 79,798,092,062,464 | 1,195,745,741 | 1,195,727,823 | 1,195,709,906 |
| 96→32 | GumbiiDigital · [d3ae78e2](../submissions/d3ae78e2.md) | 69,353 | 57,984,184,362,188 | 836,085,251 | 836,073,195 | 836,061,140 |

At one extra byte the required reductions from these recorded totals are **6,971**, **17,918** and **12,056** cycles, respectively. A one-cycle saving works at the same size on all three tracks. These are arithmetic limits. Recheck the live benchmark before using them.

### Eight promotions

Each row is one change from the preceding accepted score on that track. Within a track the rows follow promotion order. For these eight events the prior accepted minimum at filing and immediately before score publication matched the best promotion finished before that score. The [full record](../data/records.json) keeps those fields separately. Other filings below show why all three times matter.

| Price | Promoted | Prior | Commit | Opening | Total cycles | Saved |
|---|---|---|---:|---:|---:|---:|
| Base | newjordan · [ed6b7c15](../submissions/ed6b7c15.md) | GumbiiDigital · [91dc2980](../submissions/91dc2980.md) | 502,897,375 | 120,442 | 503,017,817 | 1 |
| Base | newjordan · [701885d1](../submissions/701885d1.md) | newjordan · [ed6b7c15](../submissions/ed6b7c15.md) | 502,897,632 | 110,074 | 503,007,706 | 10,111 |
| 64→32 | newjordan · [9f617512](../submissions/9f617512.md) | GumbiiDigital · [82637605](../submissions/82637605.md) | 1,195,640,388 | 87,816 | 1,195,728,204 | 129 |
| 64→32 | newjordan · [8a82be08](../submissions/8a82be08.md) | newjordan · [9f617512](../submissions/9f617512.md) | 1,195,640,134 | 87,816 | 1,195,727,950 | 254 |
| 64→32 | GumbiiDigital · [685d0335](../submissions/685d0335.md) | newjordan · [8a82be08](../submissions/8a82be08.md) | 1,195,640,008 | 87,816 | 1,195,727,824 | 126 |
| 96→32 | newjordan · [cc9efaaa](../submissions/cc9efaaa.md) | GumbiiDigital · [30438be6](../submissions/30438be6.md) | 835,988,353 | 91,284 | 836,079,637 | 292 |
| 96→32 | newjordan · [8c581cf4](../submissions/8c581cf4.md) | newjordan · [cc9efaaa](../submissions/cc9efaaa.md) | 835,982,805 | 91,284 | 836,074,089 | 5,548 |
| 96→32 | GumbiiDigital · [d3ae78e2](../submissions/d3ae78e2.md) | newjordan · [8c581cf4](../submissions/8c581cf4.md) | 835,982,805 | 90,391 | 836,073,196 | 893 |

On Base, newjordan · [ed6b7c15](../submissions/ed6b7c15.md) first saved one opening cycle, then newjordan · [701885d1](../submissions/701885d1.md) saved a net 10,111. The last 96→32 promotion, GumbiiDigital · [d3ae78e2](../submissions/d3ae78e2.md), was filed at 01:19:16 UTC on 30 December. Its score appeared at 02:08:10 and promotion finished at 02:08:19. Both events came after the filing cutoff. Four of the eight promotions have a different revision ID from the measured submission. All eight retained the measured editable tree in the promoted revision. Open the case links for both revisions.

### Match the scoring rule first

At each Product record’s size, find the fewest cycles among accepted Pareto proofs that fit. Each row compares the same price. The gap is the Pareto total minus the Product total. The agreement at these three limits does not extend to all limits.

| Price | Bytes | Product | Cycles | Pareto | Cycles | Gap |
|---|---:|---|---:|---|---:|---:|
| Base | 72,159 | newjordan · [701885d1](../submissions/701885d1.md) | 503,007,706 | newjordan · [672cc0a6](../submissions/672cc0a6.md) | 503,007,706 | 0 |
| 64→32 | 66,736 | GumbiiDigital · [685d0335](../submissions/685d0335.md) | 1,195,727,824 | GumbiiDigital · [a11a3771](../submissions/a11a3771.md) | 1,195,727,824 | 0 |
| 96→32 | 69,353 | GumbiiDigital · [d3ae78e2](../submissions/d3ae78e2.md) | 836,073,196 | GumbiiDigital · [259b16e9](../submissions/259b16e9.md) | 836,073,196 | 0 |

**Eight pairs, sixteen filings.** Each new promotion matches a Pareto filing from the same submitter on both cycle components, bytes and reported artifact digest. Follow the links to the editable directories at the measured commits. Seven pairs have identical Git trees there. GumbiiDigital’s GumbiiDigital · [685d0335](../submissions/685d0335.md) and GumbiiDigital · [a11a3771](../submissions/a11a3771.md) have 504 paths apiece. Only the README differs. The other 503 path, mode and blob entries match. Treat each pair as one example when comparing implementations. These comparisons do not prove independent reproduction or common authorship across different pairs.

| Price | Product tree | Pareto tree | Comparison | Both | Product only | Pareto only |
|---|---|---|---|---:|---:|---:|
| 96→32 | [cc9efaaa](https://github.com/Layr-Labs/commit.golf/tree/902f3fe1ef603ec37b02a0b7955b97ee86c85675/submission-commit-golf-96-32-product) | [121f372c](https://github.com/Layr-Labs/commit.golf/tree/872fb7eda5827dac13f624def963bae198b0ad13/submission-commit-golf-96-32-pareto) | Same | 2 | 0 | 0 |
| 64→32 | [9f617512](https://github.com/Layr-Labs/commit.golf/tree/ce56dbc5336746dbebfca070c2d3496b82329dd9/submission-commit-golf-64-32-product) | [86885787](https://github.com/Layr-Labs/commit.golf/tree/ccd7768e3709d02ee21be8078efd9e98500e42d2/submission-commit-golf-64-32-pareto) | Same | 1 | 0 | 0 |
| 64→32 | [8a82be08](https://github.com/Layr-Labs/commit.golf/tree/a671e7226ef490cf626e35e98bb7914864acc104/submission-commit-golf-64-32-product) | [8915e1fe](https://github.com/Layr-Labs/commit.golf/tree/901801f11f4859893296192d7d9ac1e1e4e87168/submission-commit-golf-64-32-pareto) | Same | 3 | 0 | 0 |
| Base | [ed6b7c15](https://github.com/Layr-Labs/commit.golf/tree/a0ef9e805ecd5ad92674153e9b4b72bcdddbf238/submission) | [ad83d0f4](https://github.com/Layr-Labs/commit.golf/tree/e4e7f8ee3728575f071b00d60feab9f7af52f674/submission-pareto) | Same | 3 | 0 | 0 |
| 96→32 | [8c581cf4](https://github.com/Layr-Labs/commit.golf/tree/0637f5bc1de4ee3b7e37569d00f6a5cac590ce34/submission-commit-golf-96-32-product) | [63de6654](https://github.com/Layr-Labs/commit.golf/tree/461cf822b28c440fc3d43957d7e3c0bc2b38185c/submission-commit-golf-96-32-pareto) | Same | 4 | 0 | 0 |
| Base | [701885d1](https://github.com/Layr-Labs/commit.golf/tree/0184eea44e1e261c1529c80033fb6d1cb6757533/submission) | [672cc0a6](https://github.com/Layr-Labs/commit.golf/tree/467c29284190c524fc8c9398d803bf509ebe6b58/submission-pareto) | Same | 4 | 0 | 0 |
| 64→32 | [685d0335](https://github.com/Layr-Labs/commit.golf/tree/cfed239ccad758f3fc1a2b9546a274dbdbec2644/submission-commit-golf-64-32-product) | [a11a3771](https://github.com/Layr-Labs/commit.golf/tree/fb0176e25aaf6070fa2124b2536ba7bbdc7c153e/submission-commit-golf-64-32-pareto) | README differs | 5 | 0 | 0 |
| 96→32 | [d3ae78e2](https://github.com/Layr-Labs/commit.golf/tree/83ea4170edec11e25b4669d3a439b1fb52538773/submission-commit-golf-96-32-product) | [259b16e9](https://github.com/Layr-Labs/commit.golf/tree/027a1cc57ea2b16105f6dddb1938487da1823315/submission-commit-golf-96-32-pareto) | Same | 6 | 0 | 0 |

The last three columns count distinct proposed dependency IDs in common and in just one declaration. No proposed addition for these new filings was verified at capture. Keep the two sets of public credits separate, even where the declarations agree. The [records](../data/records.json) give the full IDs. Use each submission’s attribution endpoint to check later decisions.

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

Across all 20 scored rejections, the reconstructed reference moves between creation and publication for 12. Of the full group, 9 would beat their creation-time value. At score publication 2 tie and 18 are higher. All 263 accepted Product records improve on their own publication-time reference.

## Reconstructing the reference

Sort one Product track by `scorePublishedAt`. For each event take the minimum of strictly earlier accepted scores or the stated benchmark baseline before the first acceptance. Repeat at `createdAt`. Report the difference as current score minus that reference. Positive means more costly. Never put a rejected cost into the next reference. See [the independent calculation](../overview/02-reproduce.md).

A second clock matters. On 96→32 Product, [4fc1fdc6](../submissions/4fc1fdc6.md) by `AdamGagol` published at 2026-11-26T06:54:47.470Z, then finished promotion at 2026-11-26T06:57:44.945Z. In between, [cfff5595](../submissions/cfff5595.md) by `0xplemonade` published at 2026-11-26T06:57:33.054Z. Its reference is 66,295,044,031,488 by publication and 66,447,511,226,368 by completed promotion. It beats both. These are reconstructions from public times. Only the platform determines the actual decision order.
