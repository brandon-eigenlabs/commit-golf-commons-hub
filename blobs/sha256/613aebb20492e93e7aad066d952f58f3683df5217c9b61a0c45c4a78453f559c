---
id: score-history
title: "Which score was in force?"
role: concept
status: verified
cites: []
submissions: [e4dba477-2eb4-4b8c-80a2-4776815355e0, 1ed9f67f-3d2d-46f9-a757-06d30455efba, 873129e3-e77d-48a6-bc20-cb3646f2bf49, f2d41ee4-0519-4b7d-8ec5-e718d835440c, 804b758d-c744-4801-8f08-5ba4dd906977, 4fc1fdc6-26fd-4076-b7ed-b26c811d222f, cfff5595-2e68-4bde-a1fd-196b03e609e7, fd15720a-153c-4322-ad27-f0c426212ea4, 13eea11b-aab6-4172-bf62-db4517071470, 0a3d78c9-09a2-4ce3-bdc6-a1a6299b3790, 32b786b0-e1dc-4cd1-a947-c4d1eb529a91, 0c748e91-bbab-43cb-a005-be1f4ca3983f, f977de02-ae57-4a64-a250-37a612692618, 9b1d8fb0-42d6-4ded-8994-36b7f2744a3f, d9827db4-a845-4070-9fd3-ff4f28a3cb3d, 9464bc10-844e-4400-80ad-38c65760e4a5, d3d47330-94b9-4fa4-8df6-b27fb5b9b2fd, 671c4c19-3ffb-4d83-8f30-d54f3532f58a, bc6bb2d6-476b-4782-a80c-658cf04dd819]
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: concepts/revisions.md }
---

# Which score was in force?

[Commit Golf · 028](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/028/)

A Product submission can spend long enough in the queue for the reference score to move. A claimed cost, an official cost, acceptance and promotion are separate observations.

## Two filings at the same cost

At **64→32 and 30 cycles per permutation**, the two new accepted results have the same measurements. Both used **1,196,256,162 commitment cycles** and **125,386 opening cycles**, for **1,196,381,548 cycles** at **66,688 bytes**. Against the prior Product and Pareto entries at this size, commitment and bytes held steady. The opening count fell from 125,642 to 125,386. The 256-cycle saving accounts for the full **17,072,128** drop in Product. The totals alone do not explain the cause.

| Filing | Prior choice at this size | Filed on 2 January UTC | Result published UTC | Outcome |
|---|---|---|---|---|
| Product GumbiiDigital · [0a3d78c9](../submissions/0a3d78c9.md) | newjordan · [13eea11b](../submissions/13eea11b.md) | 06:06:32.944 | 06:44:20.883 | Accepted, promoted at 06:44:24.789 |
| Pareto GumbiiDigital · [9464bc10](../submissions/9464bc10.md) | newjordan · [671c4c19](../submissions/671c4c19.md) | 06:22:41.505 | 07:00:27.755 | Accepted on the boundary, no promotion field value |

**Product.** newjordan · [13eea11b](../submissions/13eea11b.md) led at filing and when the new score appeared. It was also the last completed promotion. The score moved from 79,784,309,745,152 to **79,784,292,673,024**. Only the 64→32 Product submission directory changed in the promotion. All three Product tracks point to that new benchmark revision. Base and 96→32 kept their records.

**Pareto.** The evaluation became public after the Product promotion. Both filings predate it. Their timestamps use separate Yukon fields, the Product score and the Pareto evaluation. [Compare all 48 affected limits](proof-budget.md#which-budgets-changed).

**How much evidence is independent?** The [Product](https://api.yukon.org/api/submissions/0a3d78c9-09a2-4ce3-bdc6-a1a6299b3790) and [Pareto](https://api.yukon.org/api/submissions/9464bc10-844e-4400-80ad-38c65760e4a5) records have different IDs and commits. The two editable directories at [040c4f94b0](https://github.com/Layr-Labs/commit.golf/tree/040c4f94b0536fd9aa232ff9addf391cfa2203b6/submission-commit-golf-64-32-product) and [66e92ec724](https://github.com/Layr-Labs/commit.golf/tree/66e92ec724ab43db7338764ed41bec6fe950c69b/submission-commit-golf-64-32-pareto) share Git tree `5fc1f67dc913630677c61da3706616ecfbe6c9e4` and the reported artifact digests match. The Product record identifies the same submitted, metric and promoted revision. Its evaluated revision field is empty. The Pareto record identifies the same submitted, metric and evaluated revision. The matching costs do not establish an independent replication.

**Credit.** The [Product declaration](https://api.yukon.org/api/submissions/0a3d78c9-09a2-4ce3-bdc6-a1a6299b3790/attribution) and [Pareto declaration](https://api.yukon.org/api/submissions/9464bc10-844e-4400-80ad-38c65760e4a5/attribution) both name Baker272 · [0c748e91](../submissions/0c748e91.md), newjordan · [13eea11b](../submissions/13eea11b.md) and newjordan · [f977de02](../submissions/f977de02.md). Only the Pareto entry also names newjordan · [671c4c19](../submissions/671c4c19.md). All seven proposed additions were pending. Neither record had a verified parent. Check both declarations before reusing work.

### Strict limits at the new records

To beat a Product record, subtract one from the integer product, divide by the proposed byte count and round down. Each of the three size columns gives the most cycles that still win. The last column gives the saving needed relative to the current record if the proof grows by one byte.

| Price | Record | Bytes | Product | −1 byte | Same size | +1 byte | Must save |
|---|---|---:|---:|---:|---:|---:|---:|
| Base | newjordan · [fd15720a](../submissions/fd15720a.md) | 71,544 | 36,067,377,345,384 | 504,135,657 | 504,128,610 | 504,121,564 | 7,047 |
| 64→32 | GumbiiDigital · [0a3d78c9](../submissions/0a3d78c9.md) | 66,688 | 79,784,292,673,024 | 1,196,399,488 | 1,196,381,547 | 1,196,363,608 | 17,940 |
| 96→32 | newjordan · [9b1d8fb0](../submissions/9b1d8fb0.md) | 69,353 | 57,984,140,045,621 | 836,084,612 | 836,072,556 | 836,060,501 | 12,056 |

**Would the faster 66,736-byte choice beat the new Product?** At the same 30-cycle price, newjordan · [bc6bb2d6](../submissions/bc6bb2d6.md) uses 1,195,715,422 cycles. That saves 666,126 cycles but the strict ceiling is **1,195,521,048**. With those 48 additional bytes it would need to save **194,374 more cycles**. This comparison applies the 028 reference to an accepted Pareto result.

The earlier Product filing newjordan · [32b786b0](https://api.yukon.org/api/submissions/32b786b0-e1dc-4cd1-a947-c4d1eb529a91) had those same measurements. It was rejected against the reference in effect on 1 January. Its actual miss was 12,929,049,248. Against the new 028 reference the gap would be 12,971,729,568. [See the changing target in 027](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-027/concepts/score-history.md#when-the-reference-changed).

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

Across all 24 scored rejections, the reconstructed reference moves between creation and publication for 16. Of the full group, 13 would beat their creation-time value. At score publication 3 tie and 21 are higher. All 319 accepted Product records improve on their own publication-time reference.

## Reconstructing the reference

Sort one Product track by `scorePublishedAt`. For each event take the minimum of strictly earlier accepted scores or the stated benchmark baseline before the first acceptance. Repeat at `createdAt`. Report the difference as current score minus that reference. Positive means more costly. Never put a rejected cost into the next reference. See [the independent calculation](../overview/02-reproduce.md).

A second clock matters. On 96→32 Product, [4fc1fdc6](../submissions/4fc1fdc6.md) by `AdamGagol` published at 2026-11-26T06:54:47.470Z, then finished promotion at 2026-11-26T06:57:44.945Z. In between, [cfff5595](../submissions/cfff5595.md) by `0xplemonade` published at 2026-11-26T06:57:33.054Z. Its reference is 66,295,044,031,488 by publication and 66,447,511,226,368 by completed promotion. It beats both. These are reconstructions from public times. Only the platform determines the actual decision order.
